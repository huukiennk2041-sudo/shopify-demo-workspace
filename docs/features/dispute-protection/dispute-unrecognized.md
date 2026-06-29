# Data Mapping: UNRECOGNIZED — Chứng minh khách hàng đã thực hiện giao dịch

## Mục tiêu

> Chứng minh khách hàng thực sự đã đặt đơn hàng này — họ chỉ không nhận ra giao dịch trên sao kê ngân hàng (do tên merchant hiển thị khác, quên mua, hoặc người thân mua hộ).

**Tỉ lệ thắng tham chiếu:**

| Mức bằng chứng                                                | Tỉ lệ thắng |
| ------------------------------------------------------------- | ----------- |
| Khách reply email xác nhận + AVS/CVV khớp + POD + lịch sử mua | 55-65%      |
| AVS/CVV khớp + billing descriptor giải thích + POD            | 45-55%      |
| AVS/CVV khớp + tracking DELIVERED                             | 35-45%      |
| Chỉ có tracking, không có xác thực danh tính                  | 15-25%      |
| Không có bằng chứng xác thực                                  | < 10%       |

**Lưu ý:** UNRECOGNIZED khác FRAUDULENT ở chỗ: khách không nói "tôi không mua" mà nói "tôi không nhận ra giao dịch này". Nguyên nhân thường gặp:

- **Billing descriptor** trên sao kê khác tên store (vd: store tên "MyShop" nhưng sao kê hiện "SHOPIFY\* MYSHOP")
- Khách **quên** đã mua (mua lâu rồi, mua khi say, impulse buy)
- **Người thân** dùng thẻ mua hộ (vợ/chồng, con cái)
- Khách **nhầm lẫn** với giao dịch khác

Chiến lược chính: **Giúp khách nhận ra giao dịch** bằng cách cung cấp đầy đủ context (tên store, sản phẩm, ngày mua, billing descriptor) + xác thực danh tính.

---

## 1. Cấu trúc dữ liệu Shopify API cần thu thập

### 1.1 GraphQL Query — Thông tin đơn hàng & Xác thực

```graphql
query OrderUnrecognizedEvidence($id: ID!) {
  order(id: $id) {
    name
    email
    phone
    createdAt
    clientIp
    browserIp
    confirmed
    customerAcceptsMarketing

    # --- Tổng giá trị ---
    totalPriceSet {
      shopMoney {
        amount
        currencyCode
      }
    }

    # --- Sản phẩm ---
    lineItems(first: 50) {
      edges {
        node {
          title
          sku
          quantity
          variant {
            price
            title
            image {
              url
            }
          }
          product {
            id
            productType
            vendor
            featuredImage {
              url
            }
          }
        }
      }
    }

    # --- Giao dịch thanh toán & xác thực ---
    transactions(first: 10) {
      kind
      status
      amount
      gateway
      createdAt
      authorizationCode
      paymentDetails {
        ... on CardPaymentDetails {
          avsResultCode
          cvvResultCode
          bin
          company
          name
          number
          wallet
        }
      }
    }

    # --- Đánh giá rủi ro ---
    risk {
      recommendation
      assessments {
        riskLevel
        provider {
          name
        }
        facts {
          description
          sentiment
        }
      }
    }

    # --- Khách hàng ---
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

    # --- Giao hàng ---
    fulfillments {
      status
      displayStatus
      deliveredAt
      createdAt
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

### 1.2 Query bổ sung — Billing Descriptor & Shop Info

```graphql
query ShopBillingInfo {
  shop {
    name
    url
    billingAddress {
      company
      city
      provinceCode
      countryCodeV2
    }
    paymentSettings {
      supportedDigitalWallets
    }
  }

  # Lấy Shopify Payments account info (nếu có quyền)
  shopifyPaymentsAccount {
    statementDescriptor # Tên hiển thị trên sao kê ngân hàng
  }
}
```

### 1.3 Query bổ sung — Lịch sử mua hàng của khách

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
          lineItems(first: 5) {
            edges {
              node {
                title
                quantity
              }
            }
          }
        }
      }
    }
  }
}
```

---

## 2. Các trường dữ liệu quan trọng — Phân tích theo nhóm

### 2.1 Nhóm 1: Billing Descriptor & Nhận diện giao dịch (ĐẶC THÙ UNRECOGNIZED)

Đây là nhóm bằng chứng **đặc thù** cho UNRECOGNIZED — giúp khách nhận ra giao dịch.

| Bằng chứng                  | Nguồn                                        | Cách sử dụng                                                                                      | Độ quan trọng |
| --------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------- |
| **Statement descriptor**    | `shopifyPaymentsAccount.statementDescriptor` | Giải thích: "Giao dịch hiển thị trên sao kê là [descriptor]" — khách có thể không nhận ra tên này | Quyết định    |
| **Tên store**               | `shop.name`                                  | So sánh tên store vs descriptor — nếu khác nhau, giải thích rõ                                    | Cao           |
| **URL store**               | `shop.url`                                   | Cung cấp link store để khách nhận ra                                                              | Cao           |
| **Email xác nhận đơn hàng** | Email system                                 | Email gửi từ store khi đặt hàng — khách có thể tìm lại trong inbox                                | Quyết định    |
| **Sản phẩm đã mua**         | `order.lineItems[]`                          | Mô tả chi tiết + hình ảnh sản phẩm — giúp khách nhớ lại                                           | Cao           |
| **Ngày & giờ mua**          | `order.createdAt`                            | Thời điểm cụ thể — khách có thể nhớ lại                                                           | Trung bình    |
| **Số tiền**                 | `order.totalPriceSet`                        | Khớp với số tiền trên sao kê                                                                      | Trung bình    |

### 2.2 Nhóm 2: Xác thực danh tính thanh toán (QUYẾT ĐỊNH)

Giống FRAUDULENT — chứng minh người mua có thông tin chủ thẻ.

| Trường Shopify                  | Ý nghĩa               | Giá trị tốt                | Giá trị xấu       | Độ quan trọng |
| ------------------------------- | --------------------- | -------------------------- | ----------------- | ------------- |
| `paymentDetails.avsResultCode`  | Xác minh địa chỉ thẻ  | `Y` (cả street + ZIP khớp) | `N` (không khớp)  | Quyết định    |
| `paymentDetails.cvvResultCode`  | Xác minh mã CVV       | `M` (khớp)                 | `N` (không khớp)  | Quyết định    |
| `paymentDetails.wallet`         | Ví điện tử            | `APPLE_PAY`, `GOOGLE_PAY`  | `null` (nhập tay) | Cao           |
| `paymentDetails.name`           | Tên trên thẻ          | Khớp billing/shipping name | Khác hoàn toàn    | Cao           |
| `transaction.authorizationCode` | Mã ủy quyền ngân hàng | Có giá trị                 | Trống             | Cao           |
| `paymentDetails.bin`            | 6 số đầu thẻ          | Quốc gia khớp shipping     | Quốc gia khác     | Trung bình    |

**Giải thích AVS Result Code:**

| Code | Ý nghĩa                           | Sức mạnh bằng chứng                                     |
| ---- | --------------------------------- | ------------------------------------------------------- |
| `Y`  | Cả street address VÀ ZIP đều khớp | Rất mạnh — người mua biết chính xác địa chỉ đăng ký thẻ |
| `A`  | Chỉ street khớp, ZIP không khớp   | Trung bình                                              |
| `Z`  | Chỉ ZIP khớp, street không khớp   | Trung bình                                              |
| `N`  | Cả hai đều KHÔNG khớp             | Yếu                                                     |
| `U`  | Không thể xác minh                | Không xác định                                          |

**Giải thích CVV Result Code:**

| Code | Ý nghĩa             | Sức mạnh bằng chứng            |
| ---- | ------------------- | ------------------------------ |
| `M`  | CVV khớp            | Mạnh — người mua có thẻ vật lý |
| `N`  | CVV KHÔNG khớp      | Yếu                            |
| `P`  | Không xử lý được    | Không xác định                 |
| `U`  | Issuer không hỗ trợ | Không xác định                 |

### 2.3 Nhóm 3: Xác minh danh tính khách hàng (CAO)

| Trường Shopify               | Ý nghĩa            | Cách sử dụng                                     | Độ quan trọng |
| ---------------------------- | ------------------ | ------------------------------------------------ | ------------- |
| `order.clientIp`             | IP lúc checkout    | Tra geolocation → so sánh với shipping address   | Cao           |
| `order.email`                | Email khách        | Email domain uy tín? Khách đã reply?             | Cao           |
| `customer.verifiedEmail`     | Email đã xác minh  | `true` = email hoạt động                         | Cao           |
| `customer.numberOfOrders`    | Số đơn lịch sử     | > 1 = khách quen, đã mua trước đó tại cùng store | Rất cao       |
| `customer.amountSpent`       | Tổng chi tiêu      | Khách cũ chi tiêu nhiều = quan hệ lâu dài        | Cao           |
| `customer.createdAt`         | Ngày tạo tài khoản | Tài khoản lâu = uy tín                           | Trung bình    |
| `risk.recommendation`        | Đánh giá Shopify   | `ACCEPT` = Shopify đánh giá an toàn              | Trung bình    |
| `risk.assessments[].facts[]` | Chi tiết đánh giá  | Các `POSITIVE` facts                             | Trung bình    |

### 2.4 Nhóm 4: So khớp địa chỉ (CAO)

| So sánh                         | Cách kiểm tra                                                | Nếu KHỚP                 | Nếu KHÔNG KHỚP                |
| ------------------------------- | ------------------------------------------------------------ | ------------------------ | ----------------------------- |
| Billing vs Shipping             | `billingAddress.*` vs `shippingAddress.*`                    | Cùng người, cùng địa chỉ | Quà tặng, ship cho người khác |
| Billing name vs Card name       | `billingAddress.firstName/lastName` vs `paymentDetails.name` | Đúng chủ thẻ             | Cần giải thích                |
| BIN country vs Shipping country | Tra `paymentDetails.bin` vs `shippingAddress.countryCodeV2`  | Bình thường              | Cần giải thích                |
| IP geolocation vs Shipping      | Tra `clientIp` vs `shippingAddress`                          | Khách ở cùng khu vực     | VPN, du lịch                  |

### 2.5 Nhóm 5: Bằng chứng giao hàng (BỔ TRỢ)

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
|  TRIGGER: Dispute nhận về với reason UNRECOGNIZED          |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 1: Query thông tin store & billing descriptor       |
|  → shop.name, shop.url                                    |
|  → shopifyPaymentsAccount.statementDescriptor             |
|  → So sánh: tên store vs descriptor trên sao kê          |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 2: Query thông tin đơn hàng                         |
|  → order: name, createdAt, email, lineItems, total        |
|  → transactions: AVS, CVV, wallet, card name, BIN         |
|  → risk: recommendation, assessments                      |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 3: Xác minh danh tính & xác thực                    |
|  AVS = Y && CVV = M ?                                     |
|  ├── CÓ  → Xác thực MẠNH                                 |
|  └── KHÔNG → Cần bù bằng bằng chứng khác                 |
|                                                            |
|  Wallet = APPLE_PAY/GOOGLE_PAY ?                          |
|  ├── CÓ  → Xác thực sinh trắc học → rất mạnh             |
|  └── KHÔNG → Tiếp tục                                     |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 4: Xác minh khách hàng                              |
|  → customer: numberOfOrders, amountSpent, verifiedEmail   |
|  → Lịch sử đơn hàng trước đó (cùng thẻ, cùng địa chỉ?)  |
|  → IP geolocation vs shipping address                     |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 5: Thu thập bằng chứng giao hàng                    |
|  → fulfillments: tracking, carrier, deliveredAt           |
|  → Screenshot carrier page hiển thị DELIVERED             |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 6: Thu thập giao tiếp với khách                     |
|  → Email xác nhận đơn hàng (khách đã mở/reply?)          |
|  → Bất kỳ tương tác nào từ khách                          |
|  → Email shipping confirmation                            |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 7: Map vào Dispute Evidence fields                  |
|  → Tự động tạo narrative (xem mục 4)                     |
|  → Nhấn mạnh billing descriptor + context nhận diện       |
|  → Review → Submit dispute evidence                       |
+----------------------------+-----------------------------+
```

### 3.2 Mapping dữ liệu nguồn → Dispute Evidence fields

| Dispute Evidence Field      | Dữ liệu nguồn                           | Chi tiết                                                                                   |
| --------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------ |
| `customerEmailAddress`      | `order.email`                           | Email khách hàng — **bắt buộc**                                                            |
| `customerFirstName`         | `order.billingAddress.firstName`        | Tên khách                                                                                  |
| `customerLastName`          | `order.billingAddress.lastName`         | Họ khách                                                                                   |
| `customerPurchaseIp`        | `order.clientIp` hoặc `order.browserIp` | IP lúc checkout                                                                            |
| `billingAddress`            | `order.billingAddress`                  | Địa chỉ thanh toán — so khớp với AVS                                                       |
| `shippingAddress`           | `order.shippingAddress`                 | Địa chỉ giao hàng                                                                          |
| `fulfillments`              | `order.fulfillments[]`                  | Tracking number, carrier, URL, status                                                      |
| `shippingDocumentationFile` | Screenshot carrier tracking + POD       | Chụp trang carrier hiển thị "Delivered"                                                    |
| `productDescription`        | `order.lineItems[]`                     | **ĐẶC THÙ UNRECOGNIZED:** Mô tả chi tiết sản phẩm + hình ảnh để khách nhớ lại              |
| `customerCommunicationFile` | Email/chat trao đổi                     | **QUYẾT ĐỊNH:** Email xác nhận đơn + shipping confirmation + bất kỳ reply nào              |
| `uncategorizedText`         | Tự động tạo narrative                   | **Nhấn mạnh:** billing descriptor, tên store, sản phẩm, ngày mua (xem template mục 4)      |
| `uncategorizedFile`         | Screenshot bổ sung                      | Screenshot: billing descriptor settings, lịch sử đơn hàng, IP geolocation, sản phẩm đã mua |
| `refundPolicyDisclosure`    | Nội dung chính sách hoàn tiền           | Chính sách hoàn tiền của store                                                             |
| `refundPolicyFile`          | Screenshot chính sách hoàn tiền         | File chính sách                                                                            |

### 3.3 Logic xử lý các trường hợp đặc biệt

| Trường hợp                              | Xử lý                                                                                                                                                                                                   |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Billing descriptor khác tên store**   | **Nguyên nhân #1 của UNRECOGNIZED.** Giải thích rõ trong narrative: "Our store name is [store_name], but charges appear as [descriptor] on bank statements." Đính kèm screenshot settings.              |
| **Khách có lịch sử mua hàng**           | Bằng chứng rất mạnh. "Customer has [X] previous orders with our store, indicating familiarity with our billing descriptor."                                                                             |
| **Thanh toán qua Digital Wallet**       | Rất mạnh. Xác thực sinh trắc học = chính chủ thẻ đã duyệt.                                                                                                                                              |
| **Khách đã reply email xác nhận**       | **Bằng chứng quyết định.** Chứng minh khách biết về đơn hàng.                                                                                                                                           |
| **Guest checkout (customer = null)**    | Không có lịch sử → bù bằng AVS/CVV + IP + email + POD.                                                                                                                                                  |
| **Khách đã mở email nhưng không reply** | Nếu có email tracking data (open rate) → bằng chứng khách đã nhận và mở email xác nhận.                                                                                                                 |
| **Có thể người thân mua hộ**            | Ghi trong narrative: "The order may have been placed by a household member. The billing and shipping addresses match, and the AVS/CVV checks passed, confirming the cardholder's information was used." |
| **Shopify risk = ACCEPT**               | Ghi vào narrative để bổ trợ.                                                                                                                                                                            |

---

## 4. Template Narrative cho UNRECOGNIZED

Sử dụng cho field `uncategorizedText`. **Lưu ý:** Narrative cho UNRECOGNIZED phải **giúp khách nhận ra giao dịch** trước, rồi mới đến xác thực danh tính.

### Biến thể A: Chính (billing descriptor + xác thực + giao hàng)

```
This dispute is for order #[order_name], placed on [order_date]
for [order_total] by [customer_name] ([customer_email]).

The cardholder reports not recognizing this transaction.
We believe this is because our billing descriptor differs
from our store name.

TRANSACTION IDENTIFICATION:
- Our store name: [shop_name] ([shop_url])
- Billing descriptor on bank statements: "[statement_descriptor]"
- The charge of [order_total] on [charge_date] corresponds
  to order #[order_name] from our store.
- An order confirmation email was sent to [customer_email]
  on [order_date] with full order details.
[IF shipping_confirmation_sent]
- A shipping confirmation email with tracking information
  was also sent on [fulfillment_date].
[END IF]

PRODUCTS ORDERED:
[foreach line_item]
- [quantity]x [product_title] ([variant_title]) — [price]
[end foreach]
- Total: [order_total]

PAYMENT AUTHENTICATION:
- Payment method: [card_company] ending in [card_last4]
  [IF wallet]
  - Paid via [wallet_name], requiring biometric authentication
    (Face ID/Touch ID/fingerprint), confirming the cardholder
    physically authorized this transaction.
  [END IF]
- Authorization code: [auth_code]
- AVS (Address Verification): [avs_code] — [avs_description]
  [IF avs_Y]
  - Both street address AND postal code match the card's
    registered address.
  [END IF]
- CVV verification: [cvv_code] — [cvv_description]
  [IF cvv_M]
  - CVV matched, confirming physical access to the card.
  [END IF]

IDENTITY VERIFICATION:
- Billing address: [billing_address_full]
- Shipping address: [shipping_address_full]
- Billing vs Shipping: [MATCH/DIFFERENT]
- Customer IP: [customer_ip]
  - IP geolocation: [ip_city], [ip_country]
  [IF ip_matches_shipping]
  - IP location consistent with shipping address.
  [END IF]
- Email: [customer_email] (verified: [verified_email])

[IF has_customer_history]
CUSTOMER HISTORY:
- Account created: [customer_createdAt]
- Total orders with our store: [numberOfOrders]
- Total spent: [amountSpent]
- The customer has previously purchased from our store,
  indicating familiarity with our billing descriptor
  "[statement_descriptor]".
[END IF]

[IF has_risk_accept]
RISK ASSESSMENT:
- Shopify risk recommendation: ACCEPT
- Shopify's risk analysis indicated low fraud risk.
[END IF]

FULFILLMENT & DELIVERY:
- Order fulfilled on [fulfillment_date] via [carrier_name]
- Tracking number: [tracking_number]
- Tracking URL: [tracking_url]
  [IF delivered]
- Package DELIVERED on [deliveredAt] to [delivery_address]
- Delivery address matches the shipping address on the order.
  [END IF]
  [IF signed_delivery]
- Signed for by: [signer_name]
  [END IF]

[IF has_communication]
CUSTOMER COMMUNICATION:
- Order confirmation email sent on [order_date]
- Shipping confirmation email sent on [fulfillment_date]
  [foreach additional_communication]
  - [date]: [summary]
  [end foreach]
[END IF]

CONCLUSION:
We believe the cardholder did not recognize this transaction
due to our billing descriptor "[statement_descriptor]" appearing
differently from our store name "[shop_name]".

The payment was properly authenticated with [auth_methods].
[IF delivered]
The order was delivered to the cardholder's address.
[END IF]
[IF has_customer_history]
The customer has [numberOfOrders] previous orders with our store.
[END IF]

All evidence confirms this was a legitimate transaction.
We respectfully request this dispute be resolved in our favor.
```

### Biến thể B: Khi nghi ngờ người thân mua hộ

Thêm vào sau phần IDENTITY VERIFICATION:

```
POSSIBLE HOUSEHOLD PURCHASE:
- The billing and shipping addresses are identical, suggesting
  the order was placed from the cardholder's household.
- It is possible that a household member (spouse, family member)
  placed this order using the cardholder's payment method.
- The AVS and CVV checks both passed, confirming the person
  who placed the order had physical access to the card and
  knew the cardholder's registered billing address.
- The order was delivered to the cardholder's own address.
```

### Biến thể C: Khi khách có lịch sử mua hàng dài

Thêm nhấn mạnh vào phần CUSTOMER HISTORY:

```
ESTABLISHED PURCHASING PATTERN:
- This customer has been purchasing from our store since
  [customer_createdAt] ([X months/years]).
- They have completed [numberOfOrders] orders totaling
  [amountSpent].
- All previous orders were charged under the same billing
  descriptor "[statement_descriptor]".
- None of their previous [numberOfOrders] orders were disputed.
- This strongly suggests the customer is familiar with our
  store and billing descriptor, and the current "unrecognized"
  claim may be a misunderstanding.
```

---

## 5. Billing Descriptor — Hướng dẫn chi tiết

### 5.1 Billing Descriptor là gì?

Billing descriptor (hay statement descriptor) là tên hiển thị trên sao kê ngân hàng/thẻ tín dụng khi khách bị charge. Đây là **nguyên nhân #1** gây ra dispute UNRECOGNIZED.

### 5.2 Format Shopify Payments

Shopify Payments thường hiển thị trên sao kê theo format:

```
SHOPIFY* [STATEMENT_DESCRIPTOR]
```

hoặc:

```
SP * [STATEMENT_DESCRIPTOR]
```

Ví dụ:

- Store tên "Cute Pet Supplies" → sao kê hiện: `SHOPIFY* CUTEPETSUP`
- Store tên "Fashion Forward" → sao kê hiện: `SP * FASHIONFORW`

### 5.3 Cách lấy Statement Descriptor

```graphql
query {
  shopifyPaymentsAccount {
    statementDescriptor
  }
}
```

### 5.4 Cách dùng trong narrative

```
BILLING DESCRIPTOR EXPLANATION:
- Our store: [shop_name] ([shop_url])
- Statement descriptor: "[statement_descriptor]"
- On the cardholder's bank statement, this charge appears as:
  "SHOPIFY* [statement_descriptor]" or "SP * [statement_descriptor]"
- This may differ from what the cardholder expects to see,
  which is likely why the transaction was not recognized.
```

---

## 6. Tra cứu IP Geolocation

### 6.1 Mục đích

IP lúc checkout (`order.clientIp`) xác minh vị trí người mua → so sánh với shipping address → chứng minh khách ở cùng khu vực.

### 6.2 Cách tra cứu

| Dịch vụ        | Loại                     | Thông tin trả về                    |
| -------------- | ------------------------ | ----------------------------------- |
| ip-api.com     | Miễn phí (giới hạn rate) | Quốc gia, thành phố, ISP, proxy/VPN |
| ipinfo.io      | Miễn phí / Trả phí       | Quốc gia, thành phố, ASN, privacy   |
| MaxMind GeoIP2 | Trả phí                  | Chi tiết nhất, proxy/VPN detection  |

### 6.3 Cách dùng trong narrative

```
IP GEOLOCATION:
- Purchase IP: [ip_address]
- Location: [ip_city], [ip_region], [ip_country]
[IF ip_near_shipping]
- The IP location is consistent with the shipping/billing
  address, confirming the buyer was in the expected area.
[END IF]
[IF not_vpn]
- No VPN or proxy detected.
[END IF]
```

---

## 7. Checklist trước khi Submit (UNRECOGNIZED)

```
BẰNG CHỨNG NHẬN DIỆN GIAO DỊCH (đặc thù UNRECOGNIZED):
[ ] Statement descriptor — giải thích rõ trong narrative
[ ] Tên store vs descriptor — so sánh, giải thích nếu khác
[ ] Screenshot billing descriptor settings
[ ] Mô tả sản phẩm chi tiết (giúp khách nhớ lại)
[ ] Ngày & giờ đặt hàng
[ ] Số tiền charge khớp với đơn hàng

BẰNG CHỨNG XÁC THỰC DANH TÍNH:
[ ] AVS result code — ghi rõ code + giải thích
[ ] CVV result code — ghi rõ code + giải thích
[ ] Authorization code từ ngân hàng
[ ] Digital wallet (Apple Pay/Google Pay) nếu có
[ ] Tên trên thẻ khớp với billing name
[ ] BIN country khớp shipping country

BẰNG CHỨNG DANH TÍNH KHÁCH HÀNG:
[ ] customerEmailAddress — email đã xác minh?
[ ] customerPurchaseIp — IP geolocation khớp shipping?
[ ] Lịch sử mua hàng (numberOfOrders, amountSpent)
[ ] Các đơn hàng trước đó (screenshot)

BẰNG CHỨNG GIAO TIẾP:
[ ] Email xác nhận đơn hàng đã gửi
[ ] Email shipping confirmation đã gửi
[ ] Khách đã reply/mở email? (nếu có data)
[ ] customerCommunicationFile — toàn bộ email trao đổi

BẰNG CHỨNG ĐỊA CHỈ:
[ ] billingAddress đầy đủ
[ ] shippingAddress đầy đủ
[ ] Billing vs Shipping — KHỚP hay KHÁC

BẰNG CHỨNG GIAO HÀNG (bổ trợ):
[ ] Tracking number + carrier
[ ] Tracking status = DELIVERED
[ ] Screenshot carrier tracking page
[ ] Địa chỉ giao khớp shipping address

BẰNG CHỨNG BỔ SUNG:
[ ] Shopify risk recommendation
[ ] productDescription — mô tả sản phẩm
[ ] refundPolicyDisclosure + refundPolicyFile
[ ] uncategorizedText — narrative (dùng template mục 4)
[ ] uncategorizedFile — screenshots bổ sung

KIỂM TRA CUỐI:
[ ] Narrative MỞ ĐẦU bằng giải thích billing descriptor
[ ] Mô tả sản phẩm chi tiết giúp khách nhận ra
[ ] Tất cả file upload rõ nét, đúng định dạng
[ ] Còn trước deadline ít nhất 2-3 ngày
[ ] Chỉ submit 1 lần duy nhất — kiểm tra kỹ
```

---

## 8. Xếp hạng bằng chứng theo sức mạnh (cho UNRECOGNIZED)

| Hạng  | Bằng chứng                                                         | Tác động                               |
| ----- | ------------------------------------------------------------------ | -------------------------------------- |
| **S** | Khách reply email xác nhận đơn hàng (chứng minh biết về giao dịch) | Chứng minh trực tiếp khách nhận ra     |
| **S** | Digital Wallet (Apple Pay/Google Pay) — xác thực sinh trắc học     | Chủ thẻ đã duyệt giao dịch             |
| **A** | AVS = Y + CVV = M + billing descriptor giải thích rõ               | Xác thực mạnh + context nhận diện      |
| **A** | Khách có lịch sử mua hàng dài (quen thuộc với store & descriptor)  | Không hợp lý khi claim "không nhận ra" |
| **A** | Billing = Shipping address + POD delivered tại địa chỉ đó          | Hàng giao đến đúng nhà khách           |
| **B** | IP geolocation khớp shipping address                               | Người mua ở cùng khu vực               |
| **B** | Email đã verified + order confirmation sent                        | Khách nhận được thông báo              |
| **B** | Shopify risk = ACCEPT + positive risk facts                        | Bổ trợ                                 |
| **C** | Chỉ có tracking DELIVERED, không có xác thực                       | Bổ trợ nhưng không đủ                  |
| **D** | Chỉ có narrative, không có screenshot/bằng chứng                   | Rất yếu                                |

---

## 9. So sánh UNRECOGNIZED vs FRAUDULENT

| Điểm                       | UNRECOGNIZED                                                    | FRAUDULENT                                   |
| -------------------------- | --------------------------------------------------------------- | -------------------------------------------- |
| **Khách nói**              | "Tôi không nhận ra giao dịch này"                               | "Tôi không thực hiện giao dịch này"          |
| **Nguyên nhân thường gặp** | Billing descriptor khác tên store, quên mua, người thân mua hộ  | Thẻ bị đánh cắp, friendly fraud              |
| **Chiến lược chính**       | Giúp khách NHẬN RA + xác thực danh tính                         | Chứng minh ĐÚNG CHỦ THẺ + xác thực danh tính |
| **Bằng chứng đặc thù**     | Billing descriptor, mô tả sản phẩm chi tiết, email confirmation | AVS/CVV, 3DS, digital wallet, lịch sử khách  |
| **Narrative mở đầu**       | Giải thích billing descriptor                                   | Xác thực thanh toán                          |
| **Tỉ lệ thắng**            | Cao hơn FRAUDULENT (~35-55%)                                    | Thấp nhất (~30-40%)                          |

---

## 10. Tham khảo API

| Object                         | URL                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Order                          | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order                          |
| OrderTransaction               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderTransaction               |
| CardPaymentDetails             | https://shopify.dev/docs/api/admin-graphql/latest/objects/CardPaymentDetails             |
| OrderRiskSummary               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskSummary               |
| Customer                       | https://shopify.dev/docs/api/admin-graphql/latest/objects/Customer                       |
| Fulfillment                    | https://shopify.dev/docs/api/admin-graphql/latest/objects/Fulfillment                    |
| ShopifyPaymentsAccount         | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsAccount         |
| ShopifyPaymentsDisputeEvidence | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence |

---

## Liên kết tài liệu liên quan

- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — Tín hiệu phát hiện nguy cơ dispute
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Hướng dẫn thắng dispute tổng quát (5 Phase, template, checklist)
- [dispute-product-not-received.md](./dispute-product-not-received.md) — Data mapping cho mã lỗi PRODUCT_NOT_RECEIVED
- [dispute-fraudulent.md](./dispute-fraudulent.md) — Data mapping cho mã lỗi FRAUDULENT
- [dispute-duplicate.md](./dispute-duplicate.md) — Data mapping cho mã lỗi DUPLICATE
- [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) — Data mapping cho mã lỗi SUBSCRIPTION_CANCELED
