# Tín hiệu Phát hiện Nguy cơ Dispute — Dữ liệu từ Shopify API

## Mục đích

Khi một Order được tạo, app phân tích các tín hiệu từ Shopify API để **chấm điểm rủi ro** và **cảnh báo merchant** chuẩn bị bằng chứng sớm (xem `shopify-dispute-guide.md`).

## Mục lục

1. [Tín hiệu từ Shopify Risk Assessment](#1-tín-hiệu-từ-shopify-risk-assessment)
2. [Tín hiệu từ Payment / Transaction](#2-tín-hiệu-từ-payment--transaction)
3. [Tín hiệu từ Customer Profile](#3-tín-hiệu-từ-customer-profile)
4. [Tín hiệu từ Order Data](#4-tín-hiệu-từ-order-data)
5. [Tín hiệu từ Địa chỉ](#5-tín-hiệu-từ-địa-chỉ)
6. [Tín hiệu từ Dispute History](#6-tín-hiệu-từ-dispute-history)
7. [Bảng tổng hợp tất cả tín hiệu](#7-bảng-tổng-hợp-tất-cả-tín-hiệu)
8. [Gợi ý Rule-based Scoring](#8-gợi-ý-rule-based-scoring)

---

## 1. Tín hiệu từ Shopify Risk Assessment

Shopify tự phân tích mỗi đơn hàng và cung cấp kết quả qua `order.risk`.

### API & Query

```graphql
query OrderRisk($id: ID!) {
  order(id: $id) {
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
  }
}
```

**Scope yêu cầu:** `read_orders`

### Các trường dữ liệu

#### `order.risk.recommendation` — Khuyến nghị tổng hợp

| Giá trị       | Ý nghĩa                               | Mức rủi ro     |
| ------------- | ------------------------------------- | -------------- |
| `ACCEPT`      | Khuyến nghị fulfill đơn hàng          | Thấp           |
| `INVESTIGATE` | Khuyến nghị liên hệ khách để xác minh | Trung bình     |
| `CANCEL`      | Khuyến nghị huỷ đơn                   | Cao            |
| `NONE`        | Không có khuyến nghị                  | Không xác định |

**Ý nghĩa cho fraud detection:** Đây là tín hiệu mạnh nhất và tổng quát nhất. Nếu `CANCEL` hoặc `INVESTIGATE` → cảnh báo merchant ngay.

#### `order.risk.assessments[]` — Chi tiết từng đánh giá

Note : Có thể thêm tính năng "Thêm quốc gia có rủi ro dispute"
| Trường | Type | Ý nghĩa |
| --------------------- | ------ | --------------------------------------------------------------------- |
| `riskLevel` | Enum | `HIGH`, `MEDIUM`, `LOW`, `NONE`, `PENDING` |
| `provider.name` | String | Ai đánh giá: `"Shopify"` (built-in) hoặc tên app bên thứ 3 |
| `facts[].description` | String | Mô tả cụ thể, ví dụ: "Billing address doesn't match shipping address" |
| `facts[].sentiment` | Enum | `NEGATIVE` (tăng rủi ro), `POSITIVE` (giảm rủi ro), `NEUTRAL` |

**Ý nghĩa cho fraud detection:** `facts` chứa các lý do cụ thể giải thích vì sao Shopify đánh giá rủi ro. App có thể hiển thị trực tiếp cho merchant.

**Ví dụ facts thường gặp:**

```
NEGATIVE: "The billing address doesn't match the shipping address"
NEGATIVE: "The billing address ZIP or postal code doesn't match the credit card's registered address"
NEGATIVE: "The CVV check failed"
POSITIVE: "The billing address matches the credit card's registered address"
POSITIVE: "The CVV check was successful"
```

---

## 2. Tín hiệu từ Payment / Transaction

### 2.1 Transaction Status & Error Codes

#### API & Query

```graphql
query OrderTransactions($id: ID!) {
  order(id: $id) {
    transactions {
      kind
      status
      errorCode
      gateway
      createdAt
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
  }
}
```

#### `transaction.status` — Trạng thái giao dịch

| Giá trị   | Ý nghĩa              |
| --------- | -------------------- |
| `SUCCESS` | Giao dịch thành công |
| `FAILURE` | Giao dịch thất bại   |
| `ERROR`   | Lỗi xử lý            |
| `PENDING` | Đang chờ             |

**Cách dùng:** Đếm số transaction có `status = FAILURE` trên cùng order. Nhiều lần thất bại trước khi thành công → tín hiệu đáng ngờ.

#### `transaction.errorCode` — Lý do thất bại

**Nhóm rủi ro CAO (fraud indicators):**

| Error Code              | Ý nghĩa               | Tại sao đáng ngờ                |
| ----------------------- | --------------------- | ------------------------------- |
| `CARD_TESTING`          | Nghi thử thẻ          | Kẻ gian thử nhiều thẻ ăn cắp    |
| `FRAUD_SUSPECTED`       | Gateway nghi gian lận | Gateway đã phát hiện pattern lạ |
| `PICK_UP_CARD`          | Thẻ báo mất/cắp       | Thẻ bị stolen                   |
| `AUTHENTICATION_FAILED` | 3DS thất bại          | Không qua được xác thực 2 lớp   |

**Nhóm rủi ro TRUNG BÌNH:**

| Error Code          | Ý nghĩa                   | Tại sao đáng ngờ               |
| ------------------- | ------------------------- | ------------------------------ |
| `INCORRECT_CVC`     | Sai CVV                   | Có thể không phải chủ thẻ      |
| `INCORRECT_NUMBER`  | Sai số thẻ                | Đang thử nhiều số thẻ          |
| `INCORRECT_ZIP`     | Sai ZIP code              | Địa chỉ không khớp             |
| `INCORRECT_ADDRESS` | Sai địa chỉ               | Không biết địa chỉ đăng ký thẻ |
| `CALL_ISSUER`       | Ngân hàng yêu cầu liên hệ | Ngân hàng thấy bất thường      |
| `DO_NOT_HONOR`      | Ngân hàng từ chối         | Có thể nhiều lý do             |
| `CARD_DECLINED`     | Thẻ bị từ chối            | Chung chung nhưng cần chú ý    |

**Nhóm rủi ro THẤP (thường không liên quan fraud):**

| Error Code           | Ý nghĩa              |
| -------------------- | -------------------- |
| `INSUFFICIENT_FUNDS` | Không đủ tiền        |
| `EXPIRED_CARD`       | Thẻ hết hạn          |
| `INVALID_AMOUNT`     | Số tiền không hợp lệ |

### 2.2 Card Payment Details — AVS & CVV

#### `paymentDetails.avsResultCode` — Kết quả xác minh địa chỉ

| Code | Ý nghĩa                                   | Rủi ro         |
| ---- | ----------------------------------------- | -------------- |
| `Y`  | Cả street address VÀ ZIP đều khớp         | Thấp           |
| `A`  | Chỉ street address khớp, ZIP không khớp   | Trung bình     |
| `Z`  | Chỉ ZIP khớp, street address không khớp   | Trung bình     |
| `N`  | Cả hai đều KHÔNG khớp                     | Cao            |
| `U`  | Không thể xác minh (ngân hàng nước ngoài) | Trung bình     |
| `R`  | Hệ thống AVS không khả dụng               | Không xác định |
| `S`  | AVS không được hỗ trợ                     | Không xác định |

**Ý nghĩa:** AVS code `N` kết hợp với các tín hiệu khác → rủi ro fraud rất cao.

#### `paymentDetails.cvvResultCode` — Kết quả xác minh CVV

| Code | Ý nghĩa                                  | Rủi ro         |
| ---- | ---------------------------------------- | -------------- |
| `M`  | CVV khớp                                 | Thấp           |
| `N`  | CVV KHÔNG khớp                           | Cao            |
| `P`  | Không xử lý được                         | Trung bình     |
| `S`  | CVV lẽ ra phải có nhưng issuer nói không | Trung bình     |
| `U`  | Issuer không hỗ trợ CVV check            | Không xác định |

**Ý nghĩa:** CVV `N` = người mua không biết mã bảo mật thẻ → rất có thể không phải chủ thẻ.

#### `paymentDetails.bin` — Bank Identification Number (6 số đầu thẻ)

| Thông tin từ BIN                | Ý nghĩa                                              |
| ------------------------------- | ---------------------------------------------------- |
| Quốc gia phát hành thẻ          | So sánh với shipping country → không khớp = đáng ngờ |
| Loại thẻ (credit/debit/prepaid) | Prepaid card → rủi ro cao hơn                        |
| Ngân hàng phát hành             | Một số bank có tỷ lệ chargeback cao                  |

**Cách dùng:** Tra BIN qua dịch vụ bên ngoài (binlist.net, etc.) để lấy thông tin quốc gia. So sánh quốc gia thẻ vs quốc gia shipping.

#### `paymentDetails.company` — Tổ chức phát hành

Visa, Mastercard, Amex, etc. Một số loại thẻ có tỷ lệ chargeback khác nhau.

#### `paymentDetails.wallet` — Ví điện tử

| Giá trị                | Ý nghĩa cho fraud                          |
| ---------------------- | ------------------------------------------ |
| `APPLE_PAY`            | Rủi ro thấp — yêu cầu Face ID/Touch ID     |
| `GOOGLE_PAY`           | Rủi ro thấp — yêu cầu xác thực thiết bị    |
| `SHOPIFY_PAY`          | Rủi ro thấp — tài khoản đã xác minh        |
| `null` (nhập thủ công) | Rủi ro cao hơn — không có xác thực bổ sung |

**Ý nghĩa:** Thanh toán qua digital wallet có thêm lớp xác thực sinh trắc học → ít bị fraud hơn.

---

## 3. Tín hiệu từ Customer Profile

### API & Query

```graphql
query OrderCustomer($id: ID!) {
  order(id: $id) {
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
      state
      statistics {
        predictedSpendTier
      }
      defaultAddress {
        countryCodeV2
        provinceCode
        city
      }
    }
  }
}
```

### Các trường dữ liệu

#### `customer.createdAt` — Ngày tạo tài khoản

| Tình huống                           | Rủi ro     |
| ------------------------------------ | ---------- |
| Tài khoản tạo cùng ngày với đơn hàng | Cao        |
| Tài khoản < 7 ngày                   | Trung bình |
| Tài khoản > 30 ngày                  | Thấp       |

**Ý nghĩa:** Kẻ gian thường tạo tài khoản mới để mua hàng bằng thẻ ăn cắp.

#### `customer.numberOfOrders` — Số đơn hàng lịch sử

| Tình huống                | Rủi ro   |
| ------------------------- | -------- |
| Đơn hàng đầu tiên (`= 1`) | Cao hơn  |
| Đã mua 5+ đơn trước đó    | Thấp     |
| Đã mua 10+ đơn            | Rất thấp |

**Ý nghĩa:** Khách hàng trung thành ít khi fraud. Khách mới cần chú ý hơn.

#### `customer.amountSpent` — Tổng chi tiêu

| Tình huống                                    | Rủi ro |
| --------------------------------------------- | ------ |
| Khách mới + đơn hàng đầu tiên giá trị rất cao | Cao    |
| Khách cũ + chi tiêu ổn định                   | Thấp   |

**Ý nghĩa:** Đơn hàng đầu tiên có giá trị bất thường so với trung bình shop → đáng ngờ.

#### `customer.verifiedEmail` — Email đã xác minh?

| Giá trị | Rủi ro   |
| ------- | -------- |
| `true`  | Thấp hơn |
| `false` | Cao hơn  |

**Ý nghĩa:** Email chưa xác minh = có thể dùng email giả/tạm thời.

#### `customer.tags` — Nhãn khách hàng

Merchant có thể tự gắn tag như `"suspicious"`, `"VIP"`, `"repeat-buyer"`. App có thể đọc tags để bổ sung context.

#### `customer.statistics.predictedSpendTier` — Dự đoán mức chi tiêu

| Giá trị  | Ý nghĩa                                 |
| -------- | --------------------------------------- |
| `HIGH`   | Shopify dự đoán khách sẽ chi tiêu nhiều |
| `MEDIUM` | Mức trung bình                          |
| `LOW`    | Mức thấp                                |

**Ý nghĩa:** Khách `LOW` spend tier nhưng đặt đơn giá trị cao → bất thường.

#### `customer` = `null` — Khách mua không đăng nhập (guest checkout)

| Tình huống                         | Rủi ro   |
| ---------------------------------- | -------- |
| Guest checkout (không có customer) | Cao hơn  |
| Đã đăng nhập                       | Thấp hơn |

**Ý nghĩa:** Guest checkout không có lịch sử → khó đánh giá → rủi ro mặc định cao hơn.

---

## 4. Tín hiệu từ Order Data

### API & Query

```graphql
query OrderDetails($id: ID!) {
  order(id: $id) {
    name
    createdAt
    totalPriceSet {
      shopMoney {
        amount
        currencyCode
      }
    }
    subtotalPriceSet {
      shopMoney {
        amount
        currencyCode
      }
    }
    currentTotalDiscountsSet {
      shopMoney {
        amount
        currencyCode
      }
    }
    paymentGatewayNames
    cancelReason
    note
    tags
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
    shippingLine {
      title
      discountedPriceSet {
        shopMoney {
          amount
        }
      }
    }
    billingAddress {
      address1
      city
      provinceCode
      countryCodeV2
      zip
    }
    shippingAddress {
      address1
      city
      provinceCode
      countryCodeV2
      zip
      phone
    }
  }
}
```

### Các trường dữ liệu

#### `order.totalPriceSet` — Tổng giá trị đơn hàng

| Tình huống                                                       | Rủi ro |
| ---------------------------------------------------------------- | ------ |
| Giá trị cao bất thường so với AOV (Average Order Value) của shop | Cao    |
| Giá trị bình thường                                              | Thấp   |

**Cách dùng:** So sánh giá trị đơn với AOV trung bình. Nếu > 3x AOV → flag.

#### `order.lineItems` — Chi tiết sản phẩm

| Tình huống                                                         | Rủi ro     |
| ------------------------------------------------------------------ | ---------- |
| Mua nhiều cùng 1 SKU (số lượng lớn bất thường)                     | Cao        |
| Mua sản phẩm giá trị cao, dễ bán lại (điện tử, thời trang cao cấp) | Trung bình |
| Mua sản phẩm bình thường, số lượng hợp lý                          | Thấp       |

**Ý nghĩa:** Kẻ gian thường mua hàng dễ resell, số lượng lớn.

#### `order.paymentGatewayNames` — Phương thức thanh toán

| Gateway                           | Rủi ro chargeback                        |
| --------------------------------- | ---------------------------------------- |
| Credit card (manual entry)        | Cao nhất                                 |
| PayPal                            | Trung bình (có dispute riêng của PayPal) |
| Shop Pay / Apple Pay / Google Pay | Thấp (có xác thực bổ sung)               |
| COD (Cash on Delivery)            | Không có chargeback risk                 |
| Bank transfer                     | Rất thấp                                 |

#### `order.currentTotalDiscountsSet` — Tổng giảm giá

| Tình huống                        | Rủi ro     |
| --------------------------------- | ---------- |
| Dùng discount code lớn bất thường | Trung bình |
| Không dùng discount               | Thấp       |

**Ý nghĩa:** Kẻ gian đôi khi dùng stolen discount codes hoặc exploit promo.

#### `order.shippingLine` — Phương thức vận chuyển

| Tình huống                                   | Rủi ro                                                     |
| -------------------------------------------- | ---------------------------------------------------------- |
| Chọn shipping nhanh nhất (express/overnight) | Trung bình — kẻ gian muốn nhận hàng trước khi bị phát hiện |
| Shipping bình thường                         | Thấp                                                       |

---

## 5. Tín hiệu từ Địa chỉ

### So sánh Billing vs Shipping Address

```graphql
# Đã có trong query Order ở mục 4
order {
  billingAddress {
    address1 city provinceCode countryCodeV2 zip
    firstName lastName
  }
  shippingAddress {
    address1 city provinceCode countryCodeV2 zip
    firstName lastName
  }
}
```

#### Các kiểm tra cần thực hiện

| Kiểm tra                            | Cách so sánh                                                      | Rủi ro nếu không khớp |
| ----------------------------------- | ----------------------------------------------------------------- | --------------------- |
| **Quốc gia khác nhau**              | `billingAddress.countryCodeV2` vs `shippingAddress.countryCodeV2` | Cao                   |
| **Thành phố/tỉnh khác nhau**        | `city` + `provinceCode`                                           | Trung bình            |
| **Tên người nhận khác tên billing** | `firstName` + `lastName`                                          | Trung bình            |
| **ZIP/postal code khác nhau**       | `zip`                                                             | Trung bình            |
| **Hoàn toàn khác nhau**             | Tất cả trường đều khác                                            | Cao                   |

#### So sánh BIN country vs Shipping country

| Tình huống                            | Rủi ro  |
| ------------------------------------- | ------- |
| Thẻ phát hành ở US, ship sang Nigeria | Rất cao |
| Thẻ phát hành ở US, ship trong US     | Thấp    |
| Thẻ phát hành ở EU, ship trong EU     | Thấp    |

**Cách lấy:** `paymentDetails.bin` → tra BIN lookup service → lấy country → so sánh với `shippingAddress.countryCodeV2`.

#### Shipping đến khu vực rủi ro cao

App có thể maintain danh sách các quốc gia/khu vực có tỷ lệ fraud cao để flag.

---

## 6. Tín hiệu từ Dispute History

### API & Query

```graphql
query OrderDisputes($id: ID!) {
  order(id: $id) {
    disputes {
      id
      initiatedAs
      status
    }
  }
}
```

#### `order.disputes` — Lịch sử dispute trên đơn

| Trường        | Ý nghĩa                                         |
| ------------- | ----------------------------------------------- |
| `initiatedAs` | `CHARGEBACK` hoặc `INQUIRY`                     |
| `status`      | `NEEDS_RESPONSE`, `UNDER_REVIEW`, `WON`, `LOST` |

**Cách dùng nâng cao:** Kiểm tra lịch sử dispute của cùng customer qua các đơn hàng trước:

```graphql
query CustomerDisputeHistory($customerId: ID!) {
  customer(id: $customerId) {
    orders(first: 50) {
      edges {
        node {
          disputes {
            status
            initiatedAs
          }
        }
      }
    }
  }
}
```

| Tình huống                                        | Rủi ro  |
| ------------------------------------------------- | ------- |
| Customer từng có dispute trước đó                 | Rất cao |
| Customer từng có dispute và THẮNG (merchant thua) | Rất cao |
| Customer chưa bao giờ dispute                     | Thấp    |

---

## 7. Bảng tổng hợp tất cả tín hiệu

| #   | Tín hiệu                                    | API Source                                | Trường cụ thể                                                   | Rủi ro     |
| --- | ------------------------------------------- | ----------------------------------------- | --------------------------------------------------------------- | ---------- |
| 1   | Shopify khuyến nghị CANCEL                  | `order.risk`                              | `recommendation = CANCEL`                                       | Rất cao    |
| 2   | Shopify khuyến nghị INVESTIGATE             | `order.risk`                              | `recommendation = INVESTIGATE`                                  | Cao        |
| 3   | Risk level HIGH                             | `order.risk`                              | `assessments[].riskLevel = HIGH`                                | Rất cao    |
| 4   | Risk facts NEGATIVE                         | `order.risk`                              | `assessments[].facts[].sentiment = NEGATIVE`                    | Cao        |
| 5   | Transaction thất bại trên order             | `order.transactions`                      | `status = FAILURE`                                              | Cao        |
| 6   | Error: Card testing                         | `order.transactions`                      | `errorCode = CARD_TESTING`                                      | Rất cao    |
| 7   | Error: Fraud suspected                      | `order.transactions`                      | `errorCode = FRAUD_SUSPECTED`                                   | Rất cao    |
| 8   | Error: Pick up card                         | `order.transactions`                      | `errorCode = PICK_UP_CARD`                                      | Rất cao    |
| 9   | Error: Sai CVV                              | `order.transactions`                      | `errorCode = INCORRECT_CVC`                                     | Cao        |
| 10  | Error: 3DS thất bại                         | `order.transactions`                      | `errorCode = AUTHENTICATION_FAILED`                             | Cao        |
| 11  | AVS không khớp                              | `transaction.paymentDetails`              | `avsResultCode = N`                                             | Cao        |
| 12  | CVV không khớp                              | `transaction.paymentDetails`              | `cvvResultCode = N`                                             | Cao        |
| 13  | Thanh toán bằng thẻ nhập tay (không wallet) | `transaction.paymentDetails`              | `wallet = null`                                                 | Trung bình |
| 14  | Billing country khác Shipping country       | `order`                                   | `billingAddress.countryCodeV2 != shippingAddress.countryCodeV2` | Cao        |
| 15  | Billing address khác Shipping address       | `order`                                   | So sánh toàn bộ address fields                                  | Trung bình |
| 16  | Tên billing khác tên shipping               | `order`                                   | `billingAddress.name != shippingAddress.name`                   | Trung bình |
| 17  | Guest checkout (không có customer)          | `order`                                   | `customer = null`                                               | Trung bình |
| 18  | Khách mới (đơn đầu tiên)                    | `order.customer`                          | `numberOfOrders = 1`                                            | Trung bình |
| 19  | Tài khoản mới tạo (< 1 ngày)                | `order.customer`                          | `createdAt` gần với `order.createdAt`                           | Cao        |
| 20  | Email chưa xác minh                         | `order.customer`                          | `verifiedEmail = false`                                         | Trung bình |
| 21  | Giá trị đơn hàng cao bất thường             | `order`                                   | `totalPriceSet` > 3x AOV                                        | Cao        |
| 22  | Số lượng sản phẩm lớn bất thường            | `order.lineItems`                         | `quantity` cao                                                  | Trung bình |
| 23  | Chọn express shipping                       | `order.shippingLine`                      | Shipping method nhanh nhất                                      | Trung bình |
| 24  | Customer từng có dispute                    | `customer.orders`                         | `disputes[].status` tồn tại                                     | Rất cao    |
| 25  | BIN country khác Shipping country           | `transaction.paymentDetails` + BIN lookup | `bin` → country vs `shippingAddress.countryCodeV2`              | Cao        |

---

## 8. Gợi ý Rule-based Scoring

### Cách chấm điểm đơn giản

Mỗi tín hiệu được gán điểm rủi ro. Tổng điểm quyết định mức cảnh báo.

```
Điểm rủi ro:
  Rất cao  = +30 điểm
  Cao      = +20 điểm
  Trung bình = +10 điểm
  Thấp     = +0 điểm

Mức cảnh báo:
  0-19   → Rủi ro THẤP   (xanh)  → Không cần hành động
  20-39  → Rủi ro TRUNG BÌNH (vàng) → Nên xác minh thêm
  40-59  → Rủi ro CAO    (cam)   → Chuẩn bị bằng chứng ngay
  60+    → Rủi ro RẤT CAO (đỏ)   → Cân nhắc huỷ đơn hoặc xác minh kỹ
```

### Ví dụ chấm điểm

```
Đơn hàng #1234:
  [+30] Shopify recommendation = CANCEL
  [+20] AVS result = N (không khớp)
  [+20] Billing country khác Shipping country
  [+10] Khách mới, đơn đầu tiên
  [+10] Email chưa xác minh
  ────────────────────────
  Tổng = 90 điểm → RẤT CAO (đỏ)

  → Cảnh báo: "Đơn hàng này có nguy cơ dispute rất cao.
     Hãy xác minh với khách hàng trước khi fulfill.
     Nếu quyết định fulfill, hãy chuẩn bị bằng chứng
     theo hướng dẫn trong Dispute Guide."
```

### Liên kết với Dispute Guide

Khi mức rủi ro >= TRUNG BÌNH, app nên:

1. **Hiển thị cảnh báo** với danh sách tín hiệu đáng ngờ cụ thể
2. **Gợi ý hành động** dựa trên mức rủi ro:
   - TRUNG BÌNH → "Xác minh email/SĐT khách trước khi giao hàng"
   - CAO → "Quay video đóng gói, lưu tracking có signed delivery"
   - RẤT CAO → "Cân nhắc huỷ đơn hoặc yêu cầu khách xác minh danh tính"
3. **Link đến checklist** chuẩn bị bằng chứng (từ `shopify-dispute-guide.md` mục 8)

---

## Tham khảo API

| Object              | URL                                                                           |
| ------------------- | ----------------------------------------------------------------------------- |
| Order               | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order               |
| OrderRiskSummary    | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskSummary    |
| OrderRiskAssessment | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskAssessment |
| OrderTransaction    | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderTransaction    |
| CardPaymentDetails  | https://shopify.dev/docs/api/admin-graphql/latest/objects/CardPaymentDetails  |
| Customer            | https://shopify.dev/docs/api/admin-graphql/latest/objects/Customer            |
| OrderDisputeSummary | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderDisputeSummary |
| MailingAddress      | https://shopify.dev/docs/api/admin-graphql/latest/objects/MailingAddress      |
