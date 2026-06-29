# Data Mapping: FRAUDULENT — Chứng minh giao dịch hợp lệ, đúng chủ thẻ

## Mục tiêu

> Chứng minh giao dịch được thực hiện bởi chính chủ thẻ (hoặc người được ủy quyền), với đầy đủ xác thực danh tính, địa chỉ khớp, và khách hàng đã nhận/sử dụng sản phẩm.

**Tỉ lệ thắng tham chiếu:**

| Mức bằng chứng                                      | Tỉ lệ thắng |
| --------------------------------------------------- | ----------- |
| AVS + CVV khớp + 3DS pass + khách reply email + POD | 50-60%      |
| AVS + CVV khớp + khách có lịch sử mua hàng + POD    | 40-50%      |
| AVS + CVV khớp + tracking DELIVERED                 | 30-40%      |
| Chỉ có tracking, không có xác thực danh tính        | 15-25%      |
| Không có AVS/CVV, không có tracking                 | < 10%       |

**Lưu ý:** FRAUDULENT là loại dispute khó thắng nhất (tỉ lệ trung bình 30-40%) vì ngân hàng mặc định thiên về bảo vệ chủ thẻ. Cần tập trung vào **bằng chứng xác thực danh tính** kết hợp **bằng chứng giao hàng**.

---

## 1. Cấu trúc dữ liệu Shopify API cần thu thập

### 1.1 GraphQL Query — Xác thực danh tính & Thanh toán

```graphql
query OrderFraudEvidence($id: ID!) {
  order(id: $id) {
    name
    email
    phone
    createdAt
    clientIp
    browserIp
    cancelReason
    confirmed
    customerAcceptsMarketing

    # --- Thông tin thanh toán & xác thực ---
    transactions(first: 10) {
      kind # SALE, AUTHORIZATION, CAPTURE, REFUND
      status # SUCCESS, FAILURE, ERROR, PENDING
      gateway
      createdAt
      authorizationCode # Mã ủy quyền từ ngân hàng
      paymentDetails {
        ... on CardPaymentDetails {
          avsResultCode # Kết quả xác minh địa chỉ
          cvvResultCode # Kết quả xác minh CVV
          bin # 6 số đầu thẻ → tra quốc gia phát hành
          company # Visa, Mastercard, Amex...
          name # Tên trên thẻ
          number # 4 số cuối thẻ
          wallet # APPLE_PAY, GOOGLE_PAY, SHOPIFY_PAY, null
        }
      }
    }

    # --- Đánh giá rủi ro từ Shopify ---
    risk {
      recommendation # ACCEPT, INVESTIGATE, CANCEL
      assessments {
        riskLevel # HIGH, MEDIUM, LOW, NONE
        provider {
          name
        }
        facts {
          description
          sentiment # POSITIVE, NEGATIVE, NEUTRAL
        }
      }
    }

    # --- Thông tin khách hàng ---
    customer {
      id
      createdAt
      numberOfOrders
      amountSpent {
        amount
        currencyCode
      }
      verifiedEmail
      tags
      defaultAddress {
        countryCodeV2
        provinceCode
        city
      }
    }

    # --- Địa chỉ ---
    billingAddress {
      firstName
      lastName
      address1
      address2
      city
      provinceCode
      countryCodeV2
      zip
      phone
    }
    shippingAddress {
      firstName
      lastName
      address1
      address2
      city
      provinceCode
      countryCodeV2
      zip
      phone
    }

    # --- Thông tin giao hàng ---
    fulfillments {
      status
      displayStatus
      deliveredAt
      trackingInfo {
        number
        company
        url
      }
      events(first: 50) {
        edges {
          node {
            happenedAt
            status
            message
            city
            province
            zip
          }
        }
      }
    }

    # --- Sản phẩm ---
    lineItems(first: 50) {
      edges {
        node {
          title
          quantity
          variant {
            price
          }
          product {
            productType
            vendor
          }
        }
      }
    }

    # --- Lịch sử dispute ---
    disputes {
      id
      initiatedAs
      status
    }
  }
}
```

**Scope yêu cầu:** `read_orders`, `read_fulfillments`, `read_customers`

### 1.2 Query bổ sung — Lịch sử mua hàng của khách

```graphql
query CustomerOrderHistory($customerId: ID!) {
  customer(id: $customerId) {
    numberOfOrders
    amountSpent {
      amount
      currencyCode
    }
    orders(first: 20, sortKey: CREATED_AT, reverse: true) {
      edges {
        node {
          name
          createdAt
          displayFinancialStatus
          displayFulfillmentStatus
          totalPriceSet {
            shopMoney {
              amount
            }
          }
          disputes {
            status
            initiatedAs
          }
          shippingAddress {
            address1
            city
            countryCodeV2
          }
        }
      }
    }
  }
}
```

---

## 2. Các trường dữ liệu quan trọng — Phân tích theo nhóm

### 2.1 Nhóm 1: Xác thực danh tính thanh toán (QUYẾT ĐỊNH)

Đây là nhóm bằng chứng quan trọng nhất cho FRAUDULENT — chứng minh người mua là chủ thẻ.

| Trường Shopify                  | Ý nghĩa               | Giá trị tốt                              | Giá trị xấu       | Độ quan trọng |
| ------------------------------- | --------------------- | ---------------------------------------- | ----------------- | ------------- |
| `paymentDetails.avsResultCode`  | Xác minh địa chỉ thẻ  | `Y` (cả street + ZIP khớp)               | `N` (không khớp)  | Quyết định    |
| `paymentDetails.cvvResultCode`  | Xác minh mã CVV       | `M` (khớp)                               | `N` (không khớp)  | Quyết định    |
| `transaction.authorizationCode` | Mã ủy quyền ngân hàng | Có giá trị = ngân hàng đã duyệt          | Trống             | Cao           |
| `paymentDetails.wallet`         | Ví điện tử            | `APPLE_PAY`, `GOOGLE_PAY`, `SHOPIFY_PAY` | `null` (nhập tay) | Cao           |
| `paymentDetails.name`           | Tên trên thẻ          | Khớp với billing/shipping name           | Khác hoàn toàn    | Cao           |
| `paymentDetails.bin`            | 6 số đầu thẻ          | Quốc gia phát hành khớp shipping         | Quốc gia khác hẳn | Cao           |

**Giải thích AVS Result Code:**

| Code | Ý nghĩa                                   | Sức mạnh bằng chứng                                     |
| ---- | ----------------------------------------- | ------------------------------------------------------- |
| `Y`  | Cả street address VÀ ZIP đều khớp         | Rất mạnh — người mua biết chính xác địa chỉ đăng ký thẻ |
| `A`  | Chỉ street khớp, ZIP không khớp           | Trung bình                                              |
| `Z`  | Chỉ ZIP khớp, street không khớp           | Trung bình                                              |
| `N`  | Cả hai đều KHÔNG khớp                     | Yếu — cần bù bằng bằng chứng khác                       |
| `U`  | Không thể xác minh (ngân hàng nước ngoài) | Không xác định                                          |

**Giải thích CVV Result Code:**

| Code | Ý nghĩa             | Sức mạnh bằng chứng                      |
| ---- | ------------------- | ---------------------------------------- |
| `M`  | CVV khớp            | Mạnh — người mua có thẻ vật lý trong tay |
| `N`  | CVV KHÔNG khớp      | Yếu — nghi ngờ không phải chủ thẻ        |
| `P`  | Không xử lý được    | Không xác định                           |
| `U`  | Issuer không hỗ trợ | Không xác định                           |

### 2.2 Nhóm 2: Xác minh danh tính khách hàng (CAO)

| Trường Shopify                       | Ý nghĩa                 | Cách sử dụng cho dispute                                                            | Độ quan trọng |
| ------------------------------------ | ----------------------- | ----------------------------------------------------------------------------------- | ------------- |
| `order.clientIp` / `order.browserIp` | IP lúc checkout         | Tra geolocation → so sánh với shipping address. IP ở cùng khu vực = bằng chứng mạnh | Cao           |
| `order.email`                        | Email khách             | Kiểm tra: email có tên thật? Có domain uy tín? Khách đã reply email xác nhận?       | Cao           |
| `customer.verifiedEmail`             | Email đã xác minh       | `true` = email hoạt động, khách đã click verify link                                | Cao           |
| `customer.numberOfOrders`            | Số đơn lịch sử          | > 1 đơn = khách quen, rất khó claim "không phải tôi mua"                            | Rất cao       |
| `customer.amountSpent`               | Tổng chi tiêu           | Khách đã chi tiêu nhiều trước đó = quan hệ lâu dài                                  | Cao           |
| `customer.createdAt`                 | Ngày tạo tài khoản      | Tài khoản lâu năm + nhiều đơn = uy tín cao                                          | Trung bình    |
| `risk.recommendation`                | Đánh giá rủi ro Shopify | `ACCEPT` = Shopify đánh giá an toàn                                                 | Trung bình    |
| `risk.assessments[].facts[]`         | Chi tiết đánh giá       | Các `POSITIVE` facts = bằng chứng bổ trợ                                            | Trung bình    |

### 2.3 Nhóm 3: So khớp địa chỉ (CAO)

| So sánh                         | Cách kiểm tra                                                                    | Nếu KHỚP                                  | Nếu KHÔNG KHỚP                                 |
| ------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------- |
| Billing vs Shipping             | `billingAddress.*` vs `shippingAddress.*`                                        | Bằng chứng mạnh: cùng người, cùng địa chỉ | Cần giải thích (quà tặng, ship cho người khác) |
| Billing name vs Card name       | `billingAddress.firstName/lastName` vs `paymentDetails.name`                     | Xác nhận đúng chủ thẻ                     | Đáng ngờ                                       |
| BIN country vs Shipping country | Tra `paymentDetails.bin` → quốc gia phát hành vs `shippingAddress.countryCodeV2` | Bình thường                               | Rủi ro cao — cần giải thích                    |
| IP geolocation vs Shipping      | Tra `clientIp` → khu vực vs `shippingAddress`                                    | Mạnh: khách ở cùng khu vực                | Cần giải thích (VPN, đi du lịch)               |

### 2.4 Nhóm 4: Bằng chứng giao hàng (BỔ TRỢ)

Với FRAUDULENT, POD không phải bằng chứng chính nhưng là **bổ trợ quan trọng** — chứng minh khách đã nhận hàng tại đúng địa chỉ.

| Trường Shopify                               | Ý nghĩa                      | Độ quan trọng |
| -------------------------------------------- | ---------------------------- | ------------- |
| `fulfillments[].displayStatus` = `DELIVERED` | Hàng đã giao                 | Cao           |
| `fulfillments[].deliveredAt`                 | Thời điểm giao               | Cao           |
| `fulfillments[].trackingInfo.number`         | Mã vận đơn                   | Cao           |
| `fulfillments[].trackingInfo.url`            | Link tracking                | Cao           |
| `fulfillments[].events[]` (DELIVERED)        | Chi tiết giao hàng + địa chỉ | Trung bình    |

---

## 3. Quy trình tự động thu thập bằng chứng

### 3.1 Flow tổng quan

```
+----------------------------------------------------------+
|  TRIGGER: Dispute nhận về với reason FRAUDULENT            |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 1: Query thông tin thanh toán & xác thực            |
|  → transactions: AVS, CVV, wallet, BIN, card name         |
|  → risk: recommendation, assessments, facts               |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 2: Đánh giá sức mạnh xác thực                      |
|  AVS = Y && CVV = M ?                                     |
|  ├── CÓ  → Bằng chứng xác thực MẠNH                      |
|  └── KHÔNG → Cần bù bằng bằng chứng khác                  |
|                                                            |
|  Wallet = APPLE_PAY/GOOGLE_PAY ?                           |
|  ├── CÓ  → Xác thực sinh trắc học → rất mạnh              |
|  └── KHÔNG → Tiếp tục thu thập bằng chứng khác            |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 3: Xác minh danh tính khách hàng                    |
|  → customer: numberOfOrders, amountSpent, verifiedEmail    |
|  → So sánh: billing vs shipping, card name vs billing name |
|  → IP geolocation vs shipping address                      |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 4: Thu thập bằng chứng giao hàng                    |
|  → fulfillments: tracking, carrier, deliveredAt            |
|  → Screenshot carrier page hiển thị DELIVERED              |
|  → Địa chỉ giao khớp với shipping address                  |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 5: Thu thập lịch sử khách hàng (nếu có)             |
|  → Các đơn hàng trước đó thành công                       |
|  → Cùng thẻ, cùng địa chỉ, cùng email                     |
|  → Screenshot lịch sử đơn hàng                             |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 6: Thu thập giao tiếp với khách                      |
|  → Email xác nhận đơn hàng (khách đã nhận/mở?)            |
|  → Bất kỳ reply/tương tác nào từ khách                     |
|  → Chat support (nếu có)                                   |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 7: Map vào Dispute Evidence fields                   |
|  → Tự động tạo narrative (xem mục 4)                      |
|  → Review → Submit dispute evidence                       |
+----------------------------+-----------------------------+
```

### 3.2 Mapping dữ liệu nguồn → Dispute Evidence fields

| Dispute Evidence Field      | Dữ liệu nguồn                           | Chi tiết                                                                            |
| --------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------- |
| `customerEmailAddress`      | `order.email`                           | Email khách hàng — **bắt buộc**                                                     |
| `customerFirstName`         | `order.billingAddress.firstName`        | Tên khách (lấy từ billing, ưu tiên hơn shipping)                                    |
| `customerLastName`          | `order.billingAddress.lastName`         | Họ khách                                                                            |
| `customerPurchaseIp`        | `order.clientIp` hoặc `order.browserIp` | IP lúc checkout — **rất quan trọng cho FRAUDULENT**                                 |
| `billingAddress`            | `order.billingAddress`                  | Địa chỉ thanh toán — **so khớp với AVS và card info**                               |
| `shippingAddress`           | `order.shippingAddress`                 | Địa chỉ giao hàng                                                                   |
| `fulfillments`              | `order.fulfillments[]`                  | Tracking number, carrier, URL, status                                               |
| `shippingDocumentationFile` | Screenshot carrier tracking + POD       | Chụp trang carrier hiển thị "Delivered"                                             |
| `productDescription`        | `order.lineItems[]`                     | Mô tả sản phẩm: tên, số lượng, giá                                                  |
| `customerCommunicationFile` | Email/chat trao đổi                     | **QUYẾT ĐỊNH**: Email khách đã reply/tương tác = chứng minh khách biết đơn hàng     |
| `uncategorizedText`         | Tự động tạo narrative                   | Tập trung vào xác thực danh tính + so khớp địa chỉ + giao hàng (xem template mục 4) |
| `uncategorizedFile`         | Screenshot bổ sung                      | Lịch sử đơn hàng khách, IP geolocation, BIN lookup, risk assessment                 |
| `refundPolicyDisclosure`    | Nội dung chính sách hoàn tiền           | Chính sách hoàn tiền của store                                                      |
| `refundPolicyFile`          | Screenshot chính sách hoàn tiền         | File chính sách                                                                     |

### 3.3 Logic xử lý các trường hợp đặc biệt

| Trường hợp                            | Xử lý                                                                                                                                                                                                                |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AVS = N, CVV = N**                  | Tỉ lệ thắng rất thấp. Tập trung vào: (1) khách có lịch sử mua? (2) email reply? (3) POD có chữ ký?                                                                                                                   |
| **Thanh toán qua Digital Wallet**     | Bằng chứng rất mạnh. Ghi rõ: "Payment was made via [Apple Pay/Google Pay] which requires biometric authentication (Face ID/Touch ID/fingerprint), confirming the cardholder physically authorized this transaction." |
| **3DS/3D Secure đã pass**             | Bằng chứng mạnh. Ghi rõ: "Transaction was authenticated via 3D Secure, requiring the cardholder to verify their identity through their issuing bank."                                                                |
| **Khách có lịch sử mua hàng**         | Bằng chứng rất mạnh. Liệt kê các đơn trước: ngày, số tiền, cùng thẻ/địa chỉ. Screenshot lịch sử.                                                                                                                     |
| **Guest checkout (customer = null)**  | Không có lịch sử → yếu hơn. Bù bằng AVS/CVV + IP + email + POD.                                                                                                                                                      |
| **BIN country khác shipping country** | Cần giải thích hợp lý trong narrative (du lịch, quà tặng, expat). Nếu không giải thích được → tỉ lệ thắng thấp.                                                                                                      |
| **Shopify risk = ACCEPT**             | Ghi vào narrative: "Shopify's own risk assessment recommended accepting this order, indicating low fraud risk at the time of purchase."                                                                              |
| **Khách đã reply email/chat**         | **Bằng chứng quyết định.** Upload toàn bộ conversation. Chứng minh khách biết về đơn hàng.                                                                                                                           |

---

## 4. Template Narrative cho FRAUDULENT

Sử dụng cho field `uncategorizedText`. **Lưu ý:** Narrative cho FRAUDULENT phải tập trung vào XÁC THỰC DANH TÍNH trước, giao hàng sau.

```
This dispute is for order #[order_name], placed on [order_createdAt]
by [customer_name] ([customer_email]) from IP [customer_ip].

PAYMENT AUTHENTICATION:
- Payment method: [card_company] ending in [card_last4]
  [IF wallet]
  - Paid via [wallet_name], which requires biometric authentication
    (Face ID/Touch ID/fingerprint), confirming the cardholder
    physically authorized this transaction.
  [END IF]
  [IF 3ds_passed]
  - Transaction was authenticated via 3D Secure (3DS),
    requiring the cardholder to verify their identity
    through their issuing bank.
  [END IF]
- Authorization code: [auth_code] (bank approved this transaction)
- AVS (Address Verification): [avs_code] — [avs_description]
  [IF avs_Y]
  - Both street address AND postal code match the card's
    registered address, confirming the buyer knows the
    cardholder's billing address.
  [END IF]
- CVV verification: [cvv_code] — [cvv_description]
  [IF cvv_M]
  - CVV matched, confirming the buyer had physical access
    to the payment card.
  [END IF]
- Card name: [card_name]
  [IF card_name_matches_billing]
  - The name on the card matches the billing name on the order.
  [END IF]

IDENTITY VERIFICATION:
- Billing address: [billing_address_full]
- Shipping address: [shipping_address_full]
- Billing vs Shipping address: [MATCH/DIFFERENT]
  [IF match]
  - Billing and shipping addresses are identical, indicating
    the buyer is shipping to their own registered address.
  [END IF]
- Customer IP: [customer_ip]
  - IP geolocation: [ip_city], [ip_region], [ip_country]
  [IF ip_matches_shipping]
  - The IP location is consistent with the shipping address,
    indicating the buyer was in the expected geographic area.
  [END IF]
- Email: [customer_email] (verified: [verified_email])

[IF has_customer_history]
CUSTOMER HISTORY:
- Account created: [customer_createdAt]
- Total orders: [numberOfOrders]
- Total spent: [amountSpent]
- Previous successful orders:
  [foreach previous_order]
  - Order #[order_name] on [order_date] — [amount] — [fulfillment_status]
  [end foreach]
- This customer has a proven purchase history with our store,
  making a fraudulent claim highly unlikely.
[END IF]

RISK ASSESSMENT:
- Shopify risk recommendation: [risk_recommendation]
  [IF risk_accept]
  - Shopify's own risk analysis recommended accepting this order,
    indicating low fraud risk at the time of purchase.
  [END IF]
- Risk factors:
  [foreach risk_fact]
  - [sentiment]: [description]
  [end foreach]

FULFILLMENT & DELIVERY:
- Order fulfilled on [fulfillment_date] via [carrier_name]
- Tracking number: [tracking_number]
- Tracking URL: [tracking_url]
  [IF delivered]
- Package was DELIVERED on [deliveredAt]
  to [delivery_city], [delivery_state] [delivery_zip]
- Delivery address matches the shipping address on the order.
  [END IF]
  [IF signed_delivery]
- Signed for by: [signer_name]
  [END IF]

[IF has_communication]
CUSTOMER COMMUNICATION:
- Customer communication is attached, showing the buyer
  acknowledged and engaged with this order.
  [foreach communication_summary]
  - [date]: [summary]
  [end foreach]
[END IF]

CONCLUSION:
The payment was properly authenticated with [auth_methods_summary].
[IF has_customer_history]
The customer has [numberOfOrders] previous orders totaling
[amountSpent], establishing a trusted relationship with our store.
[END IF]
The order was fulfilled and delivered to the address provided
by the buyer. Based on the authentication data and delivery
confirmation, this transaction was legitimate and authorized
by the cardholder. We respectfully request this dispute be
resolved in our favor.
```

### Biến thể: Khi có Digital Wallet

Thêm nhấn mạnh vào phần PAYMENT AUTHENTICATION:

```
BIOMETRIC AUTHENTICATION:
- This transaction was completed using [Apple Pay / Google Pay /
  Shop Pay], which requires:
  - Device authentication (the buyer's personal device)
  - Biometric verification (Face ID, Touch ID, or fingerprint)
  - This means the cardholder physically held their authenticated
    device and verified their identity biometrically to approve
    this specific transaction.
- Digital wallet transactions have significantly lower fraud rates
  due to this multi-factor authentication requirement.
```

### Biến thể: Khi khách có lịch sử mua hàng dài

Thêm vào phần CUSTOMER HISTORY:

```
ESTABLISHED CUSTOMER RELATIONSHIP:
- This customer has been a member since [customer_createdAt]
  ([X months/years]).
- They have completed [numberOfOrders] orders with a total
  spend of [amountSpent].
- [X] of these orders used the same payment card ending in [last4].
- [X] of these orders shipped to the same address.
- None of their previous orders have been disputed.
- This established purchasing pattern is inconsistent with
  a fraudulent transaction claim.
```

---

## 5. Tra cứu BIN (Bank Identification Number)

### 5.1 Mục đích

6 số đầu thẻ (`paymentDetails.bin`) cho biết:

- **Quốc gia phát hành thẻ** — so sánh với shipping country
- **Loại thẻ** — credit, debit, prepaid (prepaid = rủi ro cao hơn)
- **Ngân hàng phát hành** — context bổ sung

### 5.2 Cách tra cứu

Sử dụng dịch vụ BIN lookup (API hoặc database):

| Dịch vụ                     | Loại                     | Thông tin trả về                        |
| --------------------------- | ------------------------ | --------------------------------------- |
| binlist.net                 | Miễn phí (giới hạn rate) | Quốc gia, loại thẻ, ngân hàng, scheme   |
| bincheck.io                 | Miễn phí / Trả phí       | Quốc gia, loại thẻ, ngân hàng, level    |
| Các BIN database thương mại | Trả phí                  | Đầy đủ thông tin, cập nhật thường xuyên |

### 5.3 Cách dùng trong narrative

```
CARD ISSUING INFORMATION:
- Card BIN: [bin_first6]
- Issuing country: [bin_country]
- Card type: [credit/debit/prepaid]
- Issuing bank: [bank_name]
[IF bin_country_matches_shipping]
- The card was issued in [bin_country], matching the shipping
  country ([shipping_country]), which is consistent with
  a legitimate transaction.
[END IF]
```

---

## 6. Tra cứu IP Geolocation

### 6.1 Mục đích

IP lúc checkout (`order.clientIp`) cho biết vị trí địa lý của người mua → so sánh với shipping address.

### 6.2 Cách tra cứu

| Dịch vụ        | Loại                     | Thông tin trả về                              |
| -------------- | ------------------------ | --------------------------------------------- |
| ip-api.com     | Miễn phí (giới hạn rate) | Quốc gia, thành phố, ISP, proxy/VPN detection |
| ipinfo.io      | Miễn phí / Trả phí       | Quốc gia, thành phố, ASN, privacy detection   |
| MaxMind GeoIP2 | Trả phí                  | Chi tiết nhất, proxy/VPN/hosting detection    |

### 6.3 Cách dùng trong narrative

```
IP GEOLOCATION:
- Purchase IP: [ip_address]
- Location: [ip_city], [ip_region], [ip_country]
- ISP: [isp_name]
[IF not_vpn_proxy]
- No VPN or proxy detected — this appears to be the buyer's
  actual location.
[END IF]
[IF ip_near_shipping]
- The IP location ([ip_city], [ip_country]) is geographically
  consistent with the shipping address ([shipping_city],
  [shipping_country]), supporting that the buyer placed the
  order from a location near the delivery address.
[END IF]
```

---

## 7. Checklist trước khi Submit (FRAUDULENT)

```
BẰNG CHỨNG XÁC THỰC DANH TÍNH (ưu tiên cao nhất):
[ ] AVS result code — ghi rõ code + giải thích
[ ] CVV result code — ghi rõ code + giải thích
[ ] Authorization code từ ngân hàng
[ ] Digital wallet (Apple Pay/Google Pay) nếu có
[ ] 3D Secure pass nếu có
[ ] Tên trên thẻ khớp với billing name
[ ] BIN country khớp shipping country (tra BIN lookup)

BẰNG CHỨNG DANH TÍNH KHÁCH HÀNG:
[ ] customerEmailAddress — email đã xác minh?
[ ] customerPurchaseIp — IP geolocation khớp shipping?
[ ] Lịch sử khách hàng (numberOfOrders, amountSpent)
[ ] Các đơn hàng trước đó thành công (screenshot)
[ ] Khách đã reply email/chat (upload customerCommunicationFile)

BẰNG CHỨNG ĐỊA CHỈ:
[ ] billingAddress đầy đủ
[ ] shippingAddress đầy đủ
[ ] Billing vs Shipping — KHỚP hay KHÁC (giải thích nếu khác)

BẰNG CHỨNG GIAO HÀNG (bổ trợ):
[ ] Tracking number + carrier
[ ] Tracking status = DELIVERED
[ ] Screenshot carrier tracking page
[ ] Địa chỉ giao khớp shipping address
[ ] Signed delivery / Photo POD nếu có

BẰNG CHỨNG BỔ SUNG:
[ ] Shopify risk recommendation (screenshot nếu ACCEPT)
[ ] Risk facts (liệt kê các POSITIVE)
[ ] productDescription — mô tả sản phẩm
[ ] refundPolicyDisclosure + refundPolicyFile
[ ] Video đóng gói nếu có → uncategorizedFile
[ ] uncategorizedText — narrative tổng hợp (dùng template mục 4)

KIỂM TRA CUỐI:
[ ] Narrative tập trung vào XÁC THỰC DANH TÍNH trước, giao hàng sau
[ ] Tất cả file upload rõ nét, đúng định dạng
[ ] Còn trước deadline ít nhất 2-3 ngày
[ ] Chỉ submit 1 lần duy nhất — kiểm tra kỹ
```

---

## 8. Xếp hạng bằng chứng theo sức mạnh (cho FRAUDULENT)

| Hạng  | Bằng chứng                                                                    | Tác động                                     |
| ----- | ----------------------------------------------------------------------------- | -------------------------------------------- |
| **S** | Thanh toán qua Digital Wallet (Apple Pay/Google Pay) — xác thực sinh trắc học | Gần như chứng minh chủ thẻ đã ủy quyền       |
| **S** | 3D Secure pass — xác thực qua ngân hàng phát hành                             | Ngân hàng đã xác nhận danh tính              |
| **S** | Khách đã reply email/chat thừa nhận đơn hàng                                  | Chứng minh trực tiếp khách biết về giao dịch |
| **A** | AVS = Y + CVV = M                                                             | Người mua biết địa chỉ thẻ + có thẻ vật lý   |
| **A** | Khách có lịch sử mua hàng dài (5+ đơn, cùng thẻ/địa chỉ)                      | Mô hình mua hàng nhất quán                   |
| **B** | IP geolocation khớp shipping address                                          | Người mua ở cùng khu vực                     |
| **B** | BIN country khớp shipping country                                             | Thẻ phát hành cùng quốc gia                  |
| **B** | Billing = Shipping address                                                    | Cùng người, cùng địa chỉ                     |
| **C** | Tracking DELIVERED + POD                                                      | Bổ trợ — chứng minh đã nhận hàng             |
| **C** | Shopify risk = ACCEPT                                                         | Đánh giá tự động, tham khảo                  |
| **D** | Chỉ có email + tên khách                                                      | Rất yếu cho FRAUDULENT                       |

---

## 9. Tham khảo API

| Object                         | URL                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Order                          | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order                          |
| OrderTransaction               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderTransaction               |
| CardPaymentDetails             | https://shopify.dev/docs/api/admin-graphql/latest/objects/CardPaymentDetails             |
| OrderRiskSummary               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskSummary               |
| OrderRiskAssessment            | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskAssessment            |
| Customer                       | https://shopify.dev/docs/api/admin-graphql/latest/objects/Customer                       |
| Fulfillment                    | https://shopify.dev/docs/api/admin-graphql/latest/objects/Fulfillment                    |
| ShopifyPaymentsDisputeEvidence | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence |

---

## Liên kết tài liệu liên quan

- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — Tín hiệu phát hiện nguy cơ dispute
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Hướng dẫn thắng dispute tổng quát (5 Phase, template, checklist)
- [dispute-product-not-received.md](./dispute-product-not-received.md) — Data mapping cho mã lỗi PRODUCT_NOT_RECEIVED
- [dispute-duplicate.md](./dispute-duplicate.md) — Data mapping cho mã lỗi DUPLICATE
- [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) — Data mapping cho mã lỗi SUBSCRIPTION_CANCELED
- [dispute-unrecognized.md](./dispute-unrecognized.md) — Data mapping cho mã lỗi UNRECOGNIZED
