# Hướng dẫn Thắng Dispute Shopify — Quy trình & Bằng chứng

## Mục lục

1. [Tổng quan Dispute](#1-tổng-quan-dispute)
2. [Shopify Dispute API — Các trường dữ liệu](#2-shopify-dispute-api--các-trường-dữ-liệu)
3. [Shopify Dispute Evidence — Tất cả fields cần submit](#3-shopify-dispute-evidence--tất-cả-fields-cần-submit)
4. [Quy trình bảo vệ đơn hàng — 5 Phase](#4-quy-trình-bảo-vệ-đơn-hàng--5-phase)
5. [Chiến lược thắng Dispute theo từng loại](#5-chiến-lược-thắng-dispute-theo-từng-loại)
6. [Hệ thống bằng chứng 3 lớp](#6-hệ-thống-bằng-chứng-3-lớp)
7. [Template Narrative](#7-template-narrative)
8. [Checklist trước khi Submit](#8-checklist-trước-khi-submit)
9. [Những điều quan trọng nhất](#9-những-điều-quan-trọng-nhất)

---

## 1. Tổng quan Dispute

Dispute (khiếu nại/chargeback) xảy ra khi khách hàng liên hệ ngân hàng phát hành thẻ để phản đối một giao dịch. Shopify Payments cho phép merchant nộp bằng chứng để bảo vệ giao dịch.

**Nguyên tắc vàng:**

> Dispute không phải là "ai đúng ai sai" — mà là "ai có bằng chứng mạnh hơn". Ngân hàng phát hành thẻ sẽ xem xét bằng chứng từ cả 2 phía. Bạn cần chứng minh rằng giao dịch là hợp lệ, hàng đã giao, và khách đã nhận/sử dụng.

**Các loại dispute phổ biến:**

| Reason                  | Mô tả                         |
| ----------------------- | ----------------------------- |
| `FRAUDULENT`            | Khách nói không phải mình mua |
| `UNRECOGNIZED`          | Khách không nhận ra giao dịch |
| `PRODUCT_NOT_RECEIVED`  | Khách nói chưa nhận hàng      |
| `DUPLICATE`             | Khách nói bị charge 2 lần     |
| `SUBSCRIPTION_CANCELED` | Khách nói đã huỷ subscription |

**Trạng thái dispute (`DisputeStatus`):**

| Status           | Mô tả              |
| ---------------- | ------------------ |
| `NEEDS_RESPONSE` | Cần nộp bằng chứng |
| `UNDER_REVIEW`   | Đang xem xét       |
| `WON`            | Thắng              |
| `LOST`           | Thua               |

**Loại dispute (`DisputeType`):**

| Type         | Mô tả                                                                   |
| ------------ | ----------------------------------------------------------------------- |
| `inquiry`    | Đang trong giai đoạn hỏi — có thể giải quyết trước khi thành chargeback |
| `chargeback` | Đã chính thức thành khiếu nại hoàn tiền                                 |

---

## 2. Shopify Dispute API — Các trường dữ liệu

Object: `ShopifyPaymentsDispute`

| Field              | Type          | Mô tả                                           |
| ------------------ | ------------- | ----------------------------------------------- |
| `id`               | ID            | Định danh duy nhất                              |
| `amount`           | MoneyV2       | Số tiền bị dispute                              |
| `status`           | DisputeStatus | Trạng thái hiện tại                             |
| `type`             | DisputeType   | `inquiry` hoặc `chargeback`                     |
| `reasonDetails`    | ReasonDetails | Lý do dispute                                   |
| `evidenceDueBy`    | DateTime      | **Deadline nộp bằng chứng** — cực kỳ quan trọng |
| `evidenceSentOn`   | DateTime      | Ngày đã gửi bằng chứng                          |
| `finalizedOn`      | DateTime      | Ngày có kết quả cuối cùng                       |
| `order`            | Order         | Đơn hàng liên quan                              |
| `disputeEvidence`  | Evidence      | Object chứa toàn bộ bằng chứng                  |
| `initiatedAt`      | DateTime      | Ngày dispute bắt đầu                            |
| `legacyResourceId` | UnsignedInt64 | REST API resource ID                            |

Yêu cầu quyền: `read_shopify_payments_disputes`

---

## 3. Shopify Dispute Evidence — Tất cả fields cần submit

Object: `ShopifyPaymentsDisputeEvidence`

### Thông tin khách hàng

| Field                  | Type   | Mô tả            |
| ---------------------- | ------ | ---------------- |
| `customerEmailAddress` | String | Email khách hàng |
| `customerFirstName`    | String | Tên khách        |
| `customerLastName`     | String | Họ khách         |
| `customerPurchaseIp`   | String | IP lúc mua hàng  |

### Địa chỉ

| Field             | Type           | Mô tả              |
| ----------------- | -------------- | ------------------ |
| `billingAddress`  | MailingAddress | Địa chỉ thanh toán |
| `shippingAddress` | MailingAddress | Địa chỉ giao hàng  |

### Vận chuyển & Giao hàng

| Field                       | Type          | Mô tả                                                 |
| --------------------------- | ------------- | ----------------------------------------------------- |
| `fulfillments`              | [Fulfillment] | Tracking number, carrier, URL, trạng thái giao hàng   |
| `shippingDocumentationFile` | FileUpload    | File chứng minh vận chuyển (screenshot POD, video...) |

### Sản phẩm & Dịch vụ

| Field                      | Type       | Mô tả                                |
| -------------------------- | ---------- | ------------------------------------ |
| `productDescription`       | String     | Mô tả sản phẩm đã bán                |
| `accessActivityLog`        | String     | Log hoạt động (cho sản phẩm digital) |
| `serviceDocumentationFile` | FileUpload | File chứng minh dịch vụ hoàn thành   |

### Chính sách của store

| Field                          | Type       | Mô tả                              |
| ------------------------------ | ---------- | ---------------------------------- |
| `cancellationPolicyDisclosure` | String     | Chính sách huỷ đơn                 |
| `cancellationPolicyFile`       | FileUpload | File chính sách huỷ                |
| `cancellationRebuttal`         | String     | Phản bác lý do huỷ                 |
| `refundPolicyDisclosure`       | String     | Chính sách hoàn tiền               |
| `refundPolicyFile`             | FileUpload | File chính sách hoàn tiền          |
| `refundRefusalExplanation`     | String     | Giải thích lý do từ chối hoàn tiền |

### Giao tiếp & Bằng chứng bổ sung

| Field                       | Type         | Mô tả                                            |
| --------------------------- | ------------ | ------------------------------------------------ |
| `customerCommunicationFile` | FileUpload   | File chat/email với khách                        |
| `uncategorizedFile`         | FileUpload   | Bằng chứng bổ sung (video đóng gói, bóc hàng...) |
| `uncategorizedText`         | String       | Narrative giải thích tổng hợp                    |
| `disputeFileUploads`        | [FileUpload] | Tất cả file đã upload                            |

### Trạng thái

| Field       | Type    | Mô tả             |
| ----------- | ------- | ----------------- |
| `submitted` | Boolean | Đã submit chưa    |
| `dispute`   | Dispute | Dispute liên quan |

---

## 4. Quy trình bảo vệ đơn hàng — 5 Phase

### Phase 1: Ngay khi tạo đơn (TRƯỚC khi giao cho vận chuyển)

Mục đích: Tạo "snapshot" trạng thái đơn hàng làm bằng chứng gốc.

| Hành động                             | Lý do                                     | Dùng cho field nào                           |
| ------------------------------------- | ----------------------------------------- | -------------------------------------------- |
| Screenshot/lưu lại thông tin đơn hàng | Chứng minh đơn hàng hợp lệ, sản phẩm đúng | `productDescription`                         |
| Lưu email + tên + IP khách            | Xác minh danh tính người mua              | `customerEmailAddress`, `customerPurchaseIp` |
| Lưu billing & shipping address        | So khớp địa chỉ                           | `billingAddress`, `shippingAddress`          |
| Chụp ảnh sản phẩm trước đóng gói      | Chứng minh hàng đúng mô tả, không lỗi     | `uncategorizedFile`                          |

### Phase 2: Đóng gói & giao vận chuyển

Mục đích: Tạo bằng chứng hàng đúng, đủ, nguyên vẹn khi rời tay bạn.

| Hành động                | Chi tiết                                                                  | Dùng cho field nào          |
| ------------------------ | ------------------------------------------------------------------------- | --------------------------- |
| **Quay video đóng gói**  | Quay liên tục, rõ sản phẩm, đóng hộp, dán label, ghi rõ mã đơn trên video | `shippingDocumentationFile` |
| Chụp ảnh 6 mặt kiện hàng | Rõ nhãn vận chuyển, mã vận đơn                                            | `shippingDocumentationFile` |
| Ghi nhận tracking number | Ngay khi carrier nhận hàng                                                | `fulfillments`              |

**Lưu ý quan trọng:**

- Quay video 1 mạch không cắt, có timestamp hiển thị
- Đây là bằng chứng mạnh nhất khi khách claim "hàng sai/thiếu/lỗi"
- Làm cho MỌI đơn, không phải chỉ đơn lớn

### Phase 3: Theo dõi vận chuyển

| Hành động                                     | Chi tiết                                         |
| --------------------------------------------- | ------------------------------------------------ |
| Screenshot trạng thái "Delivered" từ carrier  | Proof of Delivery — bằng chứng giao hàng         |
| Lưu lại signed confirmation (nếu có)          | Bằng chứng tuyệt đối                             |
| Theo dõi bất thường (delay, return to sender) | Chủ động liên hệ carrier trước khi khách dispute |

### Phase 4: Khi nhận đơn trả về (Return)

Đây là lúc dễ bị lừa nhất — khách trả hàng sai/tráo hàng rồi dispute.

| Hành động                               | Chi tiết                                    | Tại sao quan trọng            |
| --------------------------------------- | ------------------------------------------- | ----------------------------- |
| **KHÔNG mở hộp khi không có camera**    | Luôn quay video trước khi mở                | Tránh mất bằng chứng          |
| **Quay video bóc hàng — rõ 6 mặt kiện** | Rõ nhãn, mã đơn, seal nguyên vẹn hay đã bóc | Chứng minh nhận được gì       |
| **Quay liên tục khi mở hộp**            | Không cắt, rõ sản phẩm bên trong            | Chứng minh hàng bị tráo/thiếu |
| **So sánh với video đóng gói ban đầu**  | Đối chiếu sản phẩm gửi đi vs nhận về        | Bằng chứng tráo hàng          |

### Phase 5: Khi nhận Dispute

```
Ngày 0 ── Nhận notification
           Bắt đầu thu thập TẤT CẢ bằng chứng đã lưu từ Phase 1-4

Ngày 1-3 ── Chuẩn bị evidence package:
           - Video đóng gói        -> shippingDocumentationFile
           - Video bóc hàng trả về -> uncategorizedFile
           - Screenshot tracking   -> shippingDocumentationFile
           - Email trao đổi        -> customerCommunicationFile
           - Chính sách refund     -> refundPolicyFile
           - Narrative tổng hợp    -> uncategorizedText

Ngày 4-5 ── SUBMIT (trước deadline 2-3 ngày)
           CHỈ 1 LẦN DUY NHẤT — kiểm tra kỹ
```

---

## 5. Chiến lược thắng Dispute theo từng loại

### Reason: PRODUCT_NOT_RECEIVED (Khách nói chưa nhận hàng)

| Bằng chứng                        | Cách lấy                                           | Độ quan trọng |
| --------------------------------- | -------------------------------------------------- | ------------- |
| **Tracking number + carrier**     | Fulfillment data                                   | Quyết định    |
| **Proof of delivery (POD)**       | Screenshot từ carrier website cho thấy "Delivered" | Quyết định    |
| **Shipping address khớp billing** | So sánh 2 địa chỉ                                  | Cao           |
| Signed delivery confirmation      | Yêu cầu carrier                                    | Tuyệt đối     |

**Tỷ lệ thắng:** 60-70% (nếu có tracking + POD), 80%+ (nếu có signed delivery)

### Reason: FRAUDULENT / UNRECOGNIZED (Khách nói không phải mình mua)

| Bằng chứng                                  | Cách lấy                    | Độ quan trọng |
| ------------------------------------------- | --------------------------- | ------------- |
| **AVS match** (Address Verification)        | Payment gateway data        | Quyết định    |
| **CVV match**                               | Payment gateway data        | Quyết định    |
| **IP address** lúc mua                      | `customerPurchaseIp`        | Cao           |
| **Email xác nhận** khách đã reply/tương tác | `customerCommunicationFile` | Quyết định    |
| Khách đã mua nhiều lần trước đó             | Order history screenshot    | Cao           |
| IP geolocation khớp shipping address        | Tra cứu IP                  | Cao           |

**Tỷ lệ thắng:** 30-40%

### Reason: DUPLICATE (Khách nói bị charge 2 lần)

| Bằng chứng               | Mô tả                                              |
| ------------------------ | -------------------------------------------------- |
| **2 đơn hàng khác nhau** | Chứng minh 2 transaction là cho 2 order riêng biệt |
| **Refund receipt**       | Nếu đã refund 1 trong 2, show proof                |

### Reason: SUBSCRIPTION_CANCELED (Khách nói đã huỷ subscription)

| Bằng chứng                           | Mô tả                                                     |
| ------------------------------------ | --------------------------------------------------------- |
| **Cancellation policy**              | `cancellationPolicyDisclosure` + `cancellationPolicyFile` |
| **Proof khách chưa huỷ**             | Screenshot hệ thống cho thấy subscription vẫn active      |
| **Terms of Service** khách đã đồng ý | Screenshot checkout page có ToS checkbox                  |

---

## 6. Hệ thống bằng chứng 3 lớp

```
Lớp 1: Digital (Shopify tự có)
  - IP, email, AVS/CVV match, tracking number
  - Tự động có, chỉ cần đảm bảo fulfillment đầy đủ

Lớp 2: Vật lý — Ghi lại chủ động
  - Video đóng gói (trước giao)
  - Ảnh 6 mặt kiện hàng
  - Video bóc hàng trả về (rõ 6 mặt, rõ mã đơn)
  - Phải TẠO THÓI QUEN, làm cho MỌI đơn

Lớp 3: Giao tiếp
  - Email xác nhận đơn hàng
  - Chat/email trao đổi với khách
  - Chính sách refund/cancellation trên website
  - Lưu lại mọi tương tác
```

**Lớp 2 (Vật lý)** chính là thứ mà nhiều seller bỏ qua nhưng lại là **yếu tố quyết định** trong các case "hàng sai/thiếu/tráo".

---

## 7. Template Narrative

Sử dụng cho field `uncategorizedText` — đây là thứ reviewer đọc đầu tiên:

```
This order (#[order_number]) was placed on [date] by [customer_name]
using [payment_method].

IDENTITY VERIFICATION:
- The billing address and shipping address match.
- AVS (Address Verification System) check: PASSED.
- CVV verification: PASSED.
- Customer purchase IP: [ip_address].

FULFILLMENT:
- The order was fulfilled on [fulfillment_date] via [carrier]
  with tracking number [tracking_number].
- According to carrier records, the package was delivered
  on [delivery_date] to [delivery_address].
- Proof of delivery is attached in the shipping documentation.

PRODUCT:
- Product ordered: [product_description].
- Video of product packaging is attached, showing the correct
  item being packed and sealed (timestamp: [video_timestamp]).

COMMUNICATION:
- Order confirmation was sent to [customer_email] on [date].
- No communication requesting cancellation or refund was received
  prior to this dispute.

POLICIES:
- Our store's refund policy (attached) clearly states:
  [policy_summary].
- The customer agreed to these terms at checkout.

CONCLUSION:
Based on the evidence provided, this transaction was legitimate
and the product was successfully delivered as described.
```

**Nếu là case hàng trả về bị tráo:**

```
RETURN EVIDENCE:
- We received the returned package on [date].
- Unboxing video (attached) clearly shows:
  - Package exterior: 6 sides recorded, shipping label with
    order number [order_number] visible.
  - Package interior: product received does NOT match the
    original product shipped.
- Comparison with our packing video (attached) confirms the
  item was swapped by the customer.
- Original item shipped: [original_product].
- Item received in return: [returned_item].
```

---

## 8. Checklist trước khi Submit

```
[ ] customerEmailAddress — có và chính xác
[ ] customerFirstName + customerLastName
[ ] customerPurchaseIp — IP lúc checkout
[ ] billingAddress — đầy đủ
[ ] shippingAddress — đầy đủ
[ ] fulfillments — tracking number, carrier, delivery status
[ ] productDescription — mô tả rõ ràng sản phẩm
[ ] shippingDocumentationFile — screenshot POD từ carrier
                                 và/hoặc video đóng gói
[ ] customerCommunicationFile — email/chat exchanges
[ ] refundPolicyDisclosure — chính sách refund store
[ ] refundPolicyFile — file chính sách
[ ] cancellationPolicyDisclosure — chính sách huỷ (nếu applicable)
[ ] uncategorizedText — narrative giải thích tổng hợp
[ ] uncategorizedFile — video bóc hàng trả về (nếu có return)
[ ] Kiểm tra tất cả file upload — rõ nét, đúng định dạng
[ ] Đọc lại narrative — logic, mạch lạc, không mâu thuẫn
[ ] Còn trước deadline ít nhất 2-3 ngày
```

---

## 9. Những điều quan trọng nhất

| #   | Điều cần nhớ                                                          |
| --- | --------------------------------------------------------------------- |
| 1   | **Thu thập bằng chứng NGAY khi nhận dispute** — không chờ             |
| 2   | **Tracking + Proof of Delivery** là vũ khí số 1                       |
| 3   | **Chỉ được submit 1 lần** — chuẩn bị kỹ rồi mới gửi                   |
| 4   | **Viết narrative rõ ràng** trong `uncategorizedText`                  |
| 5   | **Gửi trước deadline 2-3 ngày**, KHÔNG để sát hạn                     |
| 6   | **Quay video đóng gói MỌI đơn** — tạo thói quen                       |
| 7   | **Quay video bóc hàng trả về** — rõ 6 mặt, rõ mã đơn                  |
| 8   | **ĐỪNG refund sau khi dispute đã mở** — refund = thừa nhận sai        |
| 9   | **Hình ảnh/video thuyết phục hơn text** — upload vào file fields      |
| 10  | **Lớp bằng chứng vật lý** là yếu tố quyết định mà nhiều seller bỏ qua |

---

## Tham khảo

- [Shopify API: ShopifyPaymentsDispute](https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDispute)
- [Shopify API: ShopifyPaymentsDisputeEvidence](https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence)
- Kinh nghiệm thực tế từ người bán hàng lâu năm
