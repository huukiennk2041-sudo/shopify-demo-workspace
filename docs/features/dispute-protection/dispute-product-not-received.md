# Data Mapping: PRODUCT_NOT_RECEIVED — Chứng minh hàng đã giao

## Mục tiêu

> Chứng minh hàng đã được giao đến tận tay khách hàng, tại đúng địa chỉ, đúng thời gian.

**Tỉ lệ thắng tham chiếu:**

| Mức bằng chứng                                     | Tỉ lệ thắng |
| -------------------------------------------------- | ----------- |
| Xác nhận giao hàng có chữ ký (tên người ký)        | 80-90%      |
| Ảnh POD + tracking DELIVERED                       | 75-85%      |
| Tracking DELIVERED + địa chỉ khớp shipping address | 60-70%      |
| Tracking DELIVERED nhưng địa chỉ không rõ ràng     | 40-50%      |
| Có tracking nhưng status chưa DELIVERED            | 10-20%      |
| Không có tracking                                  | < 5%        |

---

## 1. Cấu trúc dữ liệu Shopify Fulfillment API

### 1.1 GraphQL Query lấy Fulfillment + Delivery Events

```graphql
query OrderFulfillmentsForDispute($id: ID!) {
  order(id: $id) {
    name
    email
    createdAt
    clientIp
    fulfillments {
      id
      status # SUCCESS, CANCELLED, ERROR, FAILURE
      displayStatus # CONFIRMED, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, ATTEMPTED_DELIVERY, FAILURE
      createdAt
      updatedAt
      deliveredAt # Timestamp giao thành công
      estimatedDeliveryAt
      trackingInfo {
        number # Mã vận đơn (vd: "1Z999AA10123456784")
        company # Tên hãng vận chuyển (vd: "UPS", "FedEx", "USPS")
        url # Link tracking trực tiếp đến carrier
      }
      events(first: 50) {
        edges {
          node {
            happenedAt
            status # CONFIRMED, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, ATTEMPTED_DELIVERY, FAILURE
            message # Mô tả chi tiết từ carrier
            city
            province
            country
            zip
            address1
            latitude
            longitude
          }
        }
      }
      originAddress {
        address1
        city
        provinceCode
        countryCode
        zip
      }
    }
    shippingAddress {
      address1
      address2
      city
      provinceCode
      countryCodeV2
      zip
      name
      phone
    }
    billingAddress {
      address1
      city
      provinceCode
      countryCodeV2
      zip
      name
    }
    transactions(first: 10) {
      paymentDetails {
        ... on CardPaymentDetails {
          avsResultCode
          cvvResultCode
        }
      }
    }
  }
}
```

**Scope yêu cầu:** `read_orders`, `read_fulfillments`

### 1.2 Các trường dữ liệu quan trọng

| Trường Shopify                                | Ý nghĩa                                                  | Độ quan trọng |
| --------------------------------------------- | -------------------------------------------------------- | ------------- |
| `fulfillments[].status` = `SUCCESS`           | Fulfillment đã hoàn tất                                  | Quyết định    |
| `fulfillments[].displayStatus` = `DELIVERED`  | Carrier xác nhận đã giao                                 | Quyết định    |
| `fulfillments[].deliveredAt`                  | Timestamp giao thành công                                | Quyết định    |
| `fulfillments[].trackingInfo.number`          | Mã vận đơn                                               | Quyết định    |
| `fulfillments[].trackingInfo.company`         | Tên hãng vận chuyển                                      | Quyết định    |
| `fulfillments[].trackingInfo.url`             | Link POD trực tiếp                                       | Quyết định    |
| `fulfillments[].events[]` (status=DELIVERED)  | Chi tiết event giao hàng + địa chỉ                       | Cao           |
| `order.shippingAddress`                       | Địa chỉ đích — so khớp với POD                           | Cao           |
| `order.billingAddress`                        | Địa chỉ thanh toán — nếu khớp shipping thì tăng sức mạnh | Trung bình    |
| `transactions[].paymentDetails.avsResultCode` | Kết quả xác minh địa chỉ                                 | Trung bình    |

---

## 2. Proof of Delivery (POD) — Cách lấy & xác minh

### 2.1 Từ Shopify Fulfillment Events

Khi carrier cập nhật trạng thái, Shopify lưu lại trong `fulfillments[].events[]`:

```
fulfillments[].events[] WHERE status = "DELIVERED"
  → happenedAt    = thời điểm giao
  → city, province, zip = địa chỉ giao (phải khớp shippingAddress)
  → message       = mô tả từ carrier (vd: "Delivered, Front Door")
  → latitude, longitude = toạ độ GPS (nếu carrier cung cấp)
```

**So khớp địa chỉ — logic kiểm tra:**

```
POD (event.city + event.zip)  ===  order.shippingAddress (city + zip)
  → MATCH    = bằng chứng mạnh, ghi vào narrative
  → MISMATCH = cảnh báo, cần điều tra thêm và giải thích trong narrative
```

### 2.2 Từ Carrier Tracking URL

`fulfillments[].trackingInfo.url` dẫn trực tiếp đến trang tracking của carrier.

| Carrier            | URL Format                                                                | Thông tin POD cung cấp                                            |
| ------------------ | ------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **FedEx**          | `fedex.com/fedextrack/?trknbr={number}`                                   | Trạng thái Delivered, địa chỉ, ngày/giờ, chữ ký (nếu có), ảnh POD |
| **UPS**            | `ups.com/track?tracknum={number}`                                         | Trạng thái Delivered, "Left At" location, signed by name          |
| **USPS**           | `tools.usps.com/go/TrackConfirmAction?tLabels={number}`                   | Trạng thái Delivered, city/state/zip, delivery location           |
| **DHL**            | `dhl.com/en/express/tracking.html?AWB={number}`                           | Delivered, signed by, ảnh POD                                     |
| **Canada Post**    | `canadapost-postescanada.ca/track-reperage/en#/search?searchFor={number}` | Delivered, xác nhận giao hàng                                     |
| **Royal Mail**     | `royalmail.com/track-your-item#/tracking-results/{number}`                | Delivered, signed for by                                          |
| **Australia Post** | `auspost.com.au/mypost/track/#/details/{number}`                          | Delivered, ảnh safe drop                                          |

**Cách sử dụng:** Screenshot trang carrier hiển thị trạng thái "Delivered" + địa chỉ + ngày giờ. Upload vào `shippingDocumentationFile`.

### 2.3 Xác nhận giao hàng nâng cao (Ảnh/Chữ ký)

Một số carrier cung cấp thêm qua URL hoặc API riêng:

| Loại                                         | Carrier hỗ trợ                                                                                                      | Mô tả                                    | Cách lấy                                                        |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| **Ảnh chứng minh giao hàng (Photo POD)**     | FedEx, UPS, Amazon Logistics, Australia Post                                                                        | Ảnh gói hàng tại cửa nhà khách           | Screenshot từ tracking URL hoặc carrier app                     |
| **Xác nhận chữ ký (Signature Confirmation)** | FedEx (Direct/Indirect Signature), UPS (Signature Required), USPS (Signature Confirmation), DHL (Proof of Delivery) | Tên người ký hiển thị trên tracking page | Screenshot từ tracking URL                                      |
| **Xác nhận GPS**                             | FedEx, UPS                                                                                                          | Toạ độ giao hàng                         | So khớp `event.latitude/longitude` với shipping address geocode |

**Lưu ý:** Merchant nên sử dụng dịch vụ **Signature Required** cho đơn hàng giá trị cao để đảm bảo tỉ lệ thắng tối đa.

---

## 3. Quy trình tự động truy vấn trạng thái vận chuyển

### 3.1 Flow tổng quan

```
+-----------------------------------------------------------+
|  TRIGGER: Dispute nhận về với reason PRODUCT_NOT_RECEIVED  |
+----------------------------+------------------------------+
                             |
                             v
+----------------------------+------------------------------+
|  BƯỚC 1: Query Order Fulfillments                         |
|  GraphQL: order(id) → fulfillments, shippingAddress       |
|  Lấy: tracking number, carrier, events, deliveredAt       |
+----------------------------+------------------------------+
                             |
                             v
+----------------------------+------------------------------+
|  BƯỚC 2: Kiểm tra Delivery Status                         |
|  fulfillment.displayStatus === "DELIVERED" ?               |
|  ├── CÓ  → Chuyển BƯỚC 3                                  |
|  └── KHÔNG → Flag: "Chưa có POD, tỉ lệ thắng thấp"       |
|              Kiểm tra event cuối cùng để biết trạng thái   |
+----------------------------+------------------------------+
                             |
                             v
+----------------------------+------------------------------+
|  BƯỚC 3: So khớp địa chỉ                                  |
|  event(DELIVERED).city/zip === shippingAddress.city/zip     |
|  ├── KHỚP      → Bằng chứng mạnh                          |
|  └── KHÔNG KHỚP → Cảnh báo, cần giải thích thêm           |
+----------------------------+------------------------------+
                             |
                             v
+----------------------------+------------------------------+
|  BƯỚC 4: Thu thập POD evidence                             |
|  - trackingInfo.url → screenshot trang carrier             |
|  - Ảnh POD / chữ ký (nếu carrier cung cấp)                |
|  - Timeline đầy đủ từ fulfillment events                   |
|  - Video đóng gói (nếu có, từ Phase 2 dispute guide)       |
+----------------------------+------------------------------+
                             |
                             v
+----------------------------+------------------------------+
|  BƯỚC 5: Map vào Dispute Evidence fields                   |
|  (xem bảng mapping mục 3.2)                               |
+----------------------------+------------------------------+
                             |
                             v
+----------------------------+------------------------------+
|  BƯỚC 6: Tự động tạo narrative                             |
|  Điền dữ liệu vào template (xem mục 4)                    |
|  Review → Submit dispute evidence                          |
+----------------------------+------------------------------+
```

### 3.2 Mapping dữ liệu nguồn → Dispute Evidence fields

| Dispute Evidence Field      | Dữ liệu nguồn                       | Chi tiết                                                                                                   |
| --------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `fulfillments`              | `order.fulfillments[]`              | Tracking number, carrier, URL, status — **Shopify tự fill khi submit**                                     |
| `shippingDocumentationFile` | Screenshot trang tracking carrier   | Chụp trang carrier hiển thị **"Delivered"** + địa chỉ + ngày giờ. Nếu có ảnh POD hoặc chữ ký thì chụp thêm |
| `shippingAddress`           | `order.shippingAddress`             | Địa chỉ giao hàng — **so khớp với POD**                                                                    |
| `billingAddress`            | `order.billingAddress`              | Nếu khớp shipping → tăng sức mạnh bằng chứng                                                               |
| `productDescription`        | `order.lineItems[]`                 | Mô tả sản phẩm đã giao: tên, số lượng, giá                                                                 |
| `customerEmailAddress`      | `order.email`                       | Email khách hàng                                                                                           |
| `customerFirstName`         | `order.shippingAddress.name` (tách) | Tên khách                                                                                                  |
| `customerLastName`          | `order.shippingAddress.name` (tách) | Họ khách                                                                                                   |
| `customerPurchaseIp`        | `order.clientIp`                    | IP lúc checkout                                                                                            |
| `customerCommunicationFile` | Email/chat trao đổi                 | Email xác nhận đơn + bất kỳ trao đổi nào với khách                                                         |
| `uncategorizedText`         | Tự động tạo narrative               | Timeline: đặt hàng → fulfillment → vận chuyển → giao hàng (xem template mục 4)                             |
| `uncategorizedFile`         | Video đóng gói (nếu có)             | Bổ sung thêm — không bắt buộc cho case này nhưng tăng sức mạnh                                             |
| `refundPolicyDisclosure`    | Nội dung chính sách hoàn tiền       | Chính sách hoàn tiền của store                                                                             |
| `refundPolicyFile`          | Screenshot chính sách hoàn tiền     | File chính sách                                                                                            |

### 3.3 Logic xử lý các trường hợp đặc biệt

| Trường hợp                                   | Xử lý                                                                                                                                           |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nhiều fulfillments** (partial fulfillment) | Kiểm tra TỪNG fulfillment, chỉ cần 1 cái có status DELIVERED là đủ. Ghi rõ trong narrative "Order was fulfilled in X shipments, all delivered." |
| **Tracking không có event DELIVERED**        | Kiểm tra `displayStatus`. Nếu vẫn là `IN_TRANSIT` → cảnh báo merchant tỉ lệ thắng thấp. Gợi ý liên hệ carrier để xác nhận.                      |
| **Địa chỉ POD không khớp**                   | Carrier có thể giao đến post office hoặc neighbor. Giải thích trong narrative và đính kèm carrier policy về redirect/hold.                      |
| **Nhiều tracking numbers**                   | Liệt kê tất cả tracking numbers trong narrative, mỗi cái với status riêng.                                                                      |
| **Carrier không có trong Shopify**           | Dùng `trackingInfo.url` để truy cập trực tiếp. Nếu không có URL, merchant phải tự cung cấp screenshot.                                          |

---

## 4. Template Narrative cho PRODUCT_NOT_RECEIVED

Sử dụng cho field `uncategorizedText`:

```
This dispute is for order #[order_name], placed on [order_createdAt]
by [customer_name] ([customer_email]) from IP [customer_ip].

DELIVERY PROOF:
- Order was fulfilled on [fulfillment_createdAt] via [carrier_name].
- Tracking number: [tracking_number]
- Tracking URL: [tracking_url]
- According to [carrier_name] records, the package was DELIVERED
  on [deliveredAt] to [delivery_city], [delivery_state] [delivery_zip].
- The delivery address matches the shipping address provided
  by the customer at checkout:
  [shipping_address_full]
[IF signed_delivery]
- Delivery was signed for by: [signer_name]
[END IF]
[IF photo_pod]
- Photo proof of delivery is attached, showing the package
  at the customer's delivery location.
[END IF]

SHIPPING TIMELINE:
[foreach fulfillment_event ordered by happenedAt]
- [event_happenedAt]: [event_status] - [event_message] ([event_city], [event_province])
[end foreach]

ADDRESS VERIFICATION:
- Shipping address: [shipping_address_full]
- Billing address: [billing_address_full]
- Billing vs Shipping: [MATCH/DIFFERENT]
- AVS check result: [avs_result_code] ([avs_description])

CUSTOMER INFORMATION:
- Email: [customer_email]
- Purchase IP: [customer_ip]
- Order confirmation email was sent on [order_createdAt].
[IF has_communication]
- Customer communication history is attached.
[END IF]
[IF no_prior_complaint]
- No communication requesting cancellation, refund, or reporting
  non-delivery was received prior to this dispute.
[END IF]

CONCLUSION:
The carrier ([carrier_name]) has confirmed successful delivery
on [deliveredAt] to the exact address provided by the customer
at checkout. Tracking records and proof of delivery documentation
are attached. We respectfully request this dispute be resolved
in our favor.
```

### Biến thể: Khi có Signed Delivery

Thêm vào phần DELIVERY PROOF:

```
SIGNED DELIVERY CONFIRMATION:
- The package required a signature upon delivery.
- [carrier_name] records confirm the package was signed for
  by [signer_name] on [deliveredAt].
- This confirms the package was physically received by a person
  at the delivery address.
```

### Biến thể: Khi có Photo POD

Thêm vào phần DELIVERY PROOF:

```
PHOTO PROOF OF DELIVERY:
- [carrier_name] provides photo documentation of deliveries.
- The attached photo (from [carrier_name] tracking page) shows
  the package placed at the customer's delivery location
  on [deliveredAt].
- Screenshot of carrier tracking page with photo POD is included
  in the shipping documentation file.
```

---

## 5. Checklist trước khi Submit (PRODUCT_NOT_RECEIVED)

```
BẰNG CHỨNG QUYẾT ĐỊNH (bắt buộc):
[ ] Tracking number có trong fulfillment data
[ ] Carrier name xác định rõ ràng
[ ] Tracking status = DELIVERED (từ Shopify hoặc carrier page)
[ ] deliveredAt timestamp có giá trị
[ ] Screenshot trang tracking carrier hiển thị "Delivered"
    → Upload vào shippingDocumentationFile

BẰNG CHỨNG MẠNH (nên có):
[ ] Địa chỉ trong POD khớp với shippingAddress
[ ] Xác nhận giao hàng có chữ ký (tên người ký)
[ ] Ảnh POD (ảnh gói hàng tại cửa)
[ ] Billing address khớp Shipping address
[ ] AVS result = Y (địa chỉ khớp)
[ ] Timeline shipping events đầy đủ

BẰNG CHỨNG BỔ SUNG:
[ ] customerEmailAddress
[ ] customerPurchaseIp
[ ] productDescription — mô tả sản phẩm
[ ] customerCommunicationFile — email xác nhận đơn hàng
[ ] refundPolicyDisclosure — chính sách hoàn tiền
[ ] Video đóng gói (nếu có) → uncategorizedFile
[ ] uncategorizedText — narrative tổng hợp (dùng template mục 4)

KIỂM TRA CUỐI:
[ ] Narrative logic, mạch lạc, không mâu thuẫn
[ ] Tất cả file upload rõ nét, đúng định dạng
[ ] Còn trước deadline ít nhất 2-3 ngày
[ ] Chỉ submit 1 lần duy nhất — kiểm tra kỹ
```

---

## 6. Tham khảo API

| Object                         | URL                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Fulfillment                    | https://shopify.dev/docs/api/admin-graphql/latest/objects/Fulfillment                    |
| FulfillmentEvent               | https://shopify.dev/docs/api/admin-graphql/latest/objects/FulfillmentEvent               |
| FulfillmentTrackingInfo        | https://shopify.dev/docs/api/admin-graphql/latest/objects/FulfillmentTrackingInfo        |
| ShopifyPaymentsDisputeEvidence | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence |
| Order                          | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order                          |

---

## Liên kết tài liệu liên quan

- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — Tín hiệu phát hiện nguy cơ dispute
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Hướng dẫn thắng dispute tổng quát (5 Phase, template, checklist)
- [dispute-fraudulent.md](./dispute-fraudulent.md) — Data mapping cho mã lỗi FRAUDULENT
- [dispute-duplicate.md](./dispute-duplicate.md) — Data mapping cho mã lỗi DUPLICATE
- [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) — Data mapping cho mã lỗi SUBSCRIPTION_CANCELED
- [dispute-unrecognized.md](./dispute-unrecognized.md) — Data mapping cho mã lỗi UNRECOGNIZED
