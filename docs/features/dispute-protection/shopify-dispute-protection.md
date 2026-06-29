# Shopify Dispute Protection — Phát hiện, Cảnh báo & Bảo vệ

## Bản đồ tài liệu

Hệ thống tài liệu Dispute Protection gồm 9 file, chia thành 3 nhóm:

### Nhóm 1: Kiến thức nền tảng

| Tài liệu                                               | Nội dung                                                                                      | Khi nào đọc                             |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------- |
| [shopify-fraud-signals.md](./shopify-fraud-signals.md) | 25 tín hiệu phát hiện rủi ro từ Shopify API, bảng chấm điểm, GraphQL queries                  | Khi xây dựng Risk Scoring Engine        |
| [shopify-dispute-guide.md](./shopify-dispute-guide.md) | Quy trình bảo vệ 5 phase, Shopify Dispute API, evidence fields, template narrative, checklist | Khi cần hiểu tổng quan dispute workflow |
| **shopify-dispute-protection.md** (file này)           | Tổng hợp 3 giai đoạn: Phát hiện → Cảnh báo → Bảo vệ, luồng hoàn chỉnh từ order đến resolution | Đọc đầu tiên — bức tranh toàn cảnh      |

### Nhóm 2: Data Mapping theo từng loại dispute

Mỗi file chứa: GraphQL queries, phân nhóm dữ liệu, quy trình tự động, mapping → evidence fields, template narrative, checklist, xếp hạng bằng chứng S/A/B/C/D.

| Tài liệu                                                               | Dispute Reason          | Chiến lược chính                                                             | Tỉ lệ thắng |
| ---------------------------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------- | ----------- |
| [dispute-product-not-received.md](./dispute-product-not-received.md)   | `PRODUCT_NOT_RECEIVED`  | Chứng minh hàng đã giao: tracking + POD + địa chỉ khớp                       | 60-90%      |
| [dispute-fraudulent.md](./dispute-fraudulent.md)                       | `FRAUDULENT`            | Chứng minh đúng chủ thẻ: AVS/CVV + 3DS + wallet + lịch sử khách              | 30-60%      |
| [dispute-unrecognized.md](./dispute-unrecognized.md)                   | `UNRECOGNIZED`          | Giúp khách nhận ra giao dịch: billing descriptor + mô tả sản phẩm + xác thực | 35-65%      |
| [dispute-duplicate.md](./dispute-duplicate.md)                         | `DUPLICATE`             | Chứng minh 2 đơn khác nhau hoặc đã refund giao dịch thừa                     | 50-90%      |
| [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) | `SUBSCRIPTION_CANCELED` | Chứng minh subscription vẫn active + cancellation policy + lịch sử billing   | 40-70%      |

### Nhóm 3: Implementation Plan

| Tài liệu                                                         | Nội dung                                                                                                                                      | Khi nào đọc                             |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| [plan-dispute-protection.md](./plan-dispute-protection.md)       | Kiến trúc, database schema (6 bảng), 6 luồng dữ liệu, API endpoints, UI wireframes, notification templates, phân chia 28 tasks / 7 phases     | Khi bắt đầu triển khai Shopify Payments |
| [plan-dispute-paypal-stripe.md](./plan-dispute-paypal-stripe.md) | Mở rộng cho PayPal & Stripe Direct — API integration, evidence fields, form sections đặc thù, Provider Pattern, 18 tasks bổ sung (Phase 8-10) | Khi mở rộng sang PayPal/Stripe          |

### Sơ đồ quan hệ giữa các tài liệu

```
                    ┌──────────────────────────────────┐
                    │  shopify-dispute-protection.md    │
                    │  (BẠN ĐANG Ở ĐÂY)                │
                    │  Tổng hợp toàn bộ hệ thống       │
                    └──────────────┬───────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
              ▼                    ▼                    ▼
┌──────────────────┐  ┌─────────────────┐  ┌─────────────────────┐
│ shopify-fraud-   │  │ shopify-dispute │  │ plan-dispute-       │
│ signals.md       │  │ -guide.md       │  │ protection.md       │
│                  │  │                 │  │                     │
│ 25 tín hiệu     │  │ Dispute API     │  │ Kiến trúc hệ thống  │
│ Risk scoring     │  │ Evidence fields │  │ Database schema     │
│ GraphQL queries  │  │ 5 Phase bảo vệ  │  │ API endpoints       │
│                  │  │ Checklist       │  │ UI wireframes       │
│  Dùng cho:       │  │                 │  │ 28 tasks / 7 phases │
│  Phase A         │  │  Dùng cho:      │  │                     │
│  (Phát hiện)     │  │  Phase C        │  │  Dùng cho:          │
│                  │  │  (Bảo vệ)       │  │  Development        │
└──────────────────┘  └────────┬────────┘  └─────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
┌──────────────────┐ ┌──────────────┐ ┌──────────────────┐
│ dispute-product- │ │ dispute-     │ │ dispute-         │
│ not-received.md  │ │ fraudulent   │ │ unrecognized.md  │
│                  │ │ .md          │ │                  │
│ Tracking + POD   │ │ AVS/CVV/3DS │ │ Billing          │
│ Delivery events  │ │ Wallet/BIN  │ │ descriptor       │
│ Carrier URLs     │ │ IP/Customer │ │ Nhận diện GD     │
└──────────────────┘ └──────────────┘ └──────────────────┘

┌──────────────────┐ ┌──────────────────────────────────┐
│ dispute-         │ │ dispute-subscription-            │
│ duplicate.md     │ │ canceled.md                      │
│                  │ │                                  │
│ So sánh 2 đơn    │ │ Subscription Contract            │
│ Refund receipt   │ │ Cancellation Policy              │
│ Auth vs Capture  │ │ Billing History                  │
└──────────────────┘ └──────────────────────────────────┘
```

---

## Tổng quan tính năng

Hệ thống bảo vệ merchant khỏi dispute/chargeback theo 3 giai đoạn:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   PHASE A                    PHASE B                    PHASE C             │
│   PHÁT HIỆN                  CẢNH BÁO                   BẢO VỆ              │
│                                                                             │
│   Order được tạo             Thông báo merchant         Chuẩn bị bằng chứng │
│   ↓                          ↓                          ↓                   │
│   Webhook orders/create      Email / In-app / Push      Checklist + Guide   │
│   ↓                          ↓                          ↓                   │
│   Phân tích 25 tín hiệu     Hiển thị risk score        Hướng dẫn hành động │
│   ↓                          + tín hiệu cụ thể         theo từng mức rủi ro │
│   Chấm điểm rủi ro          + gợi ý hành động          + template evidence  │
│                                                                             │
│   ═══════════════════════════════════════════════════════════════════════    │
│   TỰ ĐỘNG                   TỰ ĐỘNG                    MERCHANT THỰC HIỆN   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## PHASE A: PHÁT HIỆN — Phân tích rủi ro khi Order được tạo

### Luồng xử lý

```
Shopify webhook: orders/create
    ↓
Backend nhận order data
    ↓
Query bổ sung: order.risk, order.transactions, customer history
    ↓
Chạy 25 tín hiệu qua Rule-based Scoring Engine
    ↓
Tính tổng điểm rủi ro → xác định mức cảnh báo
    ↓
Lưu kết quả vào DB → Trigger Phase B (nếu rủi ro >= TRUNG BÌNH)
```

### Danh sách 25 tín hiệu phân tích

#### Nhóm 1: Shopify Risk Assessment (có sẵn)

| #   | Tín hiệu                        | API Query    | Trường                                       | Điểm |
| --- | ------------------------------- | ------------ | -------------------------------------------- | ---- |
| 1   | Shopify khuyến nghị CANCEL      | `order.risk` | `recommendation = CANCEL`                    | +30  |
| 2   | Shopify khuyến nghị INVESTIGATE | `order.risk` | `recommendation = INVESTIGATE`               | +20  |
| 3   | Risk level HIGH                 | `order.risk` | `assessments[].riskLevel = HIGH`             | +30  |
| 4   | Risk facts NEGATIVE             | `order.risk` | `assessments[].facts[].sentiment = NEGATIVE` | +20  |

**GraphQL Query:**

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

#### Nhóm 2: Payment / Transaction

| #   | Tín hiệu                                   | API Query                    | Trường                              | Điểm        |
| --- | ------------------------------------------ | ---------------------------- | ----------------------------------- | ----------- |
| 5a  | FAILURE count: 1-2 lần                     | `order.transactions`         | `status = FAILURE` (đếm)            | +15         |
| 5b  | FAILURE count: 3-5 lần                     | `order.transactions`         | `status = FAILURE` (đếm)            | +25         |
| 5c  | FAILURE count: 6+ lần                      | `order.transactions`         | `status = FAILURE` (đếm)            | +35         |
| 5d  | Error codes đa dạng (nhiều loại khác nhau) | `order.transactions`         | Đếm số `errorCode` distinct         | +15 (bonus) |
| 6   | Error: Card testing                        | `order.transactions`         | `errorCode = CARD_TESTING`          | +30         |
| 7   | Error: Fraud suspected                     | `order.transactions`         | `errorCode = FRAUD_SUSPECTED`       | +30         |
| 8   | Error: Pick up card (thẻ mất/cắp)          | `order.transactions`         | `errorCode = PICK_UP_CARD`          | +30         |
| 9   | Error: Sai CVV                             | `order.transactions`         | `errorCode = INCORRECT_CVC`         | +20         |
| 10  | Error: 3DS thất bại                        | `order.transactions`         | `errorCode = AUTHENTICATION_FAILED` | +20         |
| 11  | AVS không khớp                             | `transaction.paymentDetails` | `avsResultCode = N`                 | +20         |
| 12  | CVV không khớp                             | `transaction.paymentDetails` | `cvvResultCode = N`                 | +25         |
| 13  | Thanh toán thẻ nhập tay (không wallet)     | `transaction.paymentDetails` | `wallet = null`                     | +10         |

**Cơ chế lưu trữ Transaction của Shopify:**

- Mỗi lần thử thanh toán = **1 transaction record mới** (KHÔNG ghi đè)
- Tối đa **100 transactions / order**
- Nếu khách thử 10 lần sai rồi lần 11 đúng → order có 11 records
- Tuy nhiên: chỉ ghi được các lần thử **trong cùng checkout session** hoặc sau khi order đã tạo (capture fail). Các lần thử ở session trước có thể không được ghi

**Phân loại độ tin cậy tín hiệu:**

```
TIN CẬY CAO (luôn có trên order):
  avsResultCode, cvvResultCode, wallet, bin, gateway
  → Dùng làm tín hiệu chính

TIN CẬY TRUNG BÌNH (có khi fail cùng session hoặc capture fail):
  FAILURE count, errorCode
  → Nếu CÓ = tín hiệu rất mạnh
  → Nếu KHÔNG CÓ ≠ an toàn (có thể fail ở session trước)
```

**GraphQL Query:**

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

**Logic đếm FAILURE và tính điểm:**

```
failureCount = transactions.filter(t => t.status === "FAILURE").length
distinctErrors = new Set(transactions.filter(t => t.errorCode).map(t => t.errorCode)).size

Chấm điểm:
  if failureCount === 0  → +0
  if failureCount <= 2   → +15
  if failureCount <= 5   → +25
  if failureCount >= 6   → +35

Bonus nếu error codes đa dạng:
  if distinctErrors >= 3  → +15 (thêm)
  // Nhiều loại error khác nhau = đang thử nhiều thẻ/phương thức
  // Ví dụ: INCORRECT_CVC + INCORRECT_NUMBER + CARD_DECLINED
  //       = thử nhiều thẻ ăn cắp khác nhau
```

**Giải thích AVS Result Code:**

| Code | Ý nghĩa               | Rủi ro     |
| ---- | --------------------- | ---------- |
| `Y`  | Street + ZIP đều khớp | Thấp       |
| `A`  | Chỉ street khớp       | Trung bình |
| `Z`  | Chỉ ZIP khớp          | Trung bình |
| `N`  | Cả hai KHÔNG khớp     | Cao        |
| `U`  | Không thể xác minh    | Trung bình |

**Giải thích CVV Result Code:**

| Code | Ý nghĩa             | Rủi ro         |
| ---- | ------------------- | -------------- |
| `M`  | CVV khớp            | Thấp           |
| `N`  | CVV KHÔNG khớp      | Cao            |
| `P`  | Không xử lý được    | Trung bình     |
| `U`  | Issuer không hỗ trợ | Không xác định |

**Giải thích Error Code (fraud-related):**

| Error Code              | Ý nghĩa                   | Tại sao đáng ngờ               | Tần suất thấy trên order                  |
| ----------------------- | ------------------------- | ------------------------------ | ----------------------------------------- |
| `CARD_TESTING`          | Nghi thử thẻ              | Kẻ gian thử nhiều thẻ ăn cắp   | Thấp — thường bị chặn trước khi tạo order |
| `FRAUD_SUSPECTED`       | Gateway nghi gian lận     | Gateway phát hiện pattern lạ   | Thấp — gateway thường block luôn          |
| `PICK_UP_CARD`          | Thẻ báo mất/cắp           | Thẻ bị stolen                  | Thấp — thường bị block                    |
| `AUTHENTICATION_FAILED` | 3DS thất bại              | Không qua xác thực 2 lớp       | Trung bình — nếu retry cùng session       |
| `INCORRECT_CVC`         | Sai CVV                   | Có thể không phải chủ thẻ      | Trung bình — nhập sai rồi sửa             |
| `INCORRECT_NUMBER`      | Sai số thẻ                | Đang thử nhiều số thẻ          | Trung bình                                |
| `CARD_DECLINED`         | Thẻ bị từ chối            | Chung chung, nhiều nguyên nhân | Cao — thường thấy khi capture fail        |
| `CALL_ISSUER`           | Ngân hàng yêu cầu liên hệ | Ngân hàng thấy bất thường      | Trung bình                                |
| `INSUFFICIENT_FUNDS`    | Không đủ tiền             | Ít liên quan fraud             | Cao — auth OK nhưng capture fail          |

#### Nhóm 3: Customer Profile

| #   | Tín hiệu                           | API Query         | Trường                            | Điểm |
| --- | ---------------------------------- | ----------------- | --------------------------------- | ---- |
| 14  | Guest checkout (không có customer) | `order`           | `customer = null`                 | +10  |
| 15  | Khách mới (đơn đầu tiên)           | `order.customer`  | `numberOfOrders = 1`              | +10  |
| 16  | Tài khoản mới tạo (< 1 ngày)       | `order.customer`  | `createdAt` gần `order.createdAt` | +20  |
| 17  | Email chưa xác minh                | `order.customer`  | `verifiedEmail = false`           | +10  |
| 18  | Customer từng có dispute           | `customer.orders` | `disputes[]` tồn tại              | +30  |

**GraphQL Query:**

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
      statistics {
        predictedSpendTier
      }
    }
  }
}

# Query riêng cho dispute history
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

#### Nhóm 4: Order Data

| #   | Tín hiệu                         | API Query            | Trường                     | Điểm |
| --- | -------------------------------- | -------------------- | -------------------------- | ---- |
| 19  | Giá trị đơn hàng cao bất thường  | `order`              | `totalPriceSet` > 3x AOV   | +20  |
| 20  | Số lượng sản phẩm lớn bất thường | `order.lineItems`    | `quantity` cao             | +10  |
| 21  | Chọn express shipping            | `order.shippingLine` | Shipping method nhanh nhất | +10  |

#### Nhóm 5: Địa chỉ

| #   | Tín hiệu                              | API Query                         | Trường                                                          | Điểm |
| --- | ------------------------------------- | --------------------------------- | --------------------------------------------------------------- | ---- |
| 22  | Billing country khác Shipping country | `order`                           | `billingAddress.countryCodeV2 != shippingAddress.countryCodeV2` | +20  |
| 23  | Billing address khác Shipping address | `order`                           | So sánh toàn bộ address                                         | +10  |
| 24  | Tên billing khác tên shipping         | `order`                           | `billingAddress.name != shippingAddress.name`                   | +10  |
| 25  | BIN country khác Shipping country     | `paymentDetails.bin` + BIN lookup | `bin` → country vs shipping country                             | +20  |

**Lưu ý về BIN lookup:** Shopify chỉ trả về 6 số đầu thẻ (`paymentDetails.bin`). Cần tra qua dịch vụ bên ngoài (binlist.net, bincheck.io) để lấy quốc gia phát hành. So sánh với `shippingAddress.countryCodeV2`.

**Digital Wallet giảm rủi ro:**

| Wallet            | Ý nghĩa                                    |
| ----------------- | ------------------------------------------ |
| `APPLE_PAY`       | Rủi ro thấp — yêu cầu Face ID/Touch ID     |
| `GOOGLE_PAY`      | Rủi ro thấp — xác thực thiết bị            |
| `SHOPIFY_PAY`     | Rủi ro thấp — tài khoản đã xác minh        |
| `null` (nhập tay) | Rủi ro cao hơn — không có xác thực bổ sung |

### Bảng chấm điểm

```
Điểm rủi ro:
  Rất cao    = +30~35 điểm
  Cao        = +20~25 điểm
  Trung bình = +10~15 điểm

Mức cảnh báo (tổng điểm):
  0-19   → THẤP       (xanh)  → Không cần hành động
  20-39  → TRUNG BÌNH (vàng)  → Xác minh thêm
  40-59  → CAO        (cam)   → Chuẩn bị bằng chứng ngay
  60+    → RẤT CAO    (đỏ)    → Cân nhắc huỷ đơn

Lưu ý: Tín hiệu #5a-5d (FAILURE count) chỉ tính 1 mức cao nhất,
không cộng dồn. Ví dụ: 4 lần FAILURE → chỉ +25 (5b), không phải +15+25.
Bonus #5d (error codes đa dạng) được cộng thêm nếu >= 3 loại error khác nhau.
```

### Ví dụ chấm điểm

**Ví dụ 1 — Đơn hàng bình thường nhưng có tín hiệu rủi ro:**

```
Đơn hàng #1234:
  [+30] Shopify recommendation = CANCEL
  [+20] AVS result = N (không khớp)
  [+20] Billing country ≠ Shipping country
  [+10] Khách mới, đơn đầu tiên
  [+10] Email chưa xác minh
  ─────────────────────────────
  Tổng = 90 → RẤT CAO (đỏ)
```

**Ví dụ 2 — Đơn hàng có nhiều lần thử thẻ thất bại:**

```
Đơn hàng #5678:
  order.transactions = [
    { status: FAILURE, errorCode: INCORRECT_CVC }      ← Lần 1: sai CVV
    { status: FAILURE, errorCode: INCORRECT_NUMBER }    ← Lần 2: sai số thẻ
    { status: FAILURE, errorCode: CARD_DECLINED }       ← Lần 3: thẻ bị từ chối
    { status: FAILURE, errorCode: CARD_DECLINED }       ← Lần 4: thử lại
    { status: FAILURE, errorCode: INCORRECT_CVC }       ← Lần 5: thẻ khác, sai CVV
    { status: FAILURE, errorCode: CALL_ISSUER }         ← Lần 6: ngân hàng cảnh báo
    { status: FAILURE, errorCode: CARD_DECLINED }       ← Lần 7: bị từ chối
    { status: SUCCESS, errorCode: null }                ← Lần 8: thành công
  ]

  failureCount = 7       → +35 (6+ lần FAILURE)
  distinctErrors = 4     → +15 (bonus: INCORRECT_CVC, INCORRECT_NUMBER,
    (INCORRECT_CVC,           CARD_DECLINED, CALL_ISSUER = 4 loại khác nhau)
     INCORRECT_NUMBER,
     CARD_DECLINED,
     CALL_ISSUER)

  Chấm điểm:
  [+35] 7 lần FAILURE trên order
  [+15] Error codes đa dạng (4 loại khác nhau)
  [+20] Error: INCORRECT_CVC xuất hiện
  [+25] CVV result = N (trên transaction SUCCESS)
  [+10] Khách mới, đơn đầu tiên
  ─────────────────────────────
  Tổng = 105 → RẤT CAO (đỏ)

  → Cảnh báo: "Đơn hàng có 7 lần thanh toán thất bại với 4 loại
     lỗi khác nhau. Pattern này cho thấy khả năng thử nhiều thẻ
     ăn cắp (card testing). Khuyến nghị huỷ đơn hoặc xác minh
     danh tính khách hàng trước khi fulfill."
```

---

## PHASE B: CẢNH BÁO — Thông báo Merchant

### Khi nào cảnh báo?

| Mức rủi ro         | Hành động notification                      |
| ------------------ | ------------------------------------------- |
| THẤP (0-19)        | Không thông báo. Lưu log để tham khảo       |
| TRUNG BÌNH (20-39) | In-app notification (badge trên order)      |
| CAO (40-59)        | In-app notification + Email                 |
| RẤT CAO (60+)      | In-app notification + Email + Push (nếu có) |

### Nội dung cảnh báo

Mỗi cảnh báo bao gồm 4 phần:

#### 1. Risk Score & Mức cảnh báo

```
┌──────────────────────────────────────────────────┐
│  ⚠️  ĐƠN HÀNG #1234 — RỦI RO CAO (65 điểm)     │
│                                                  │
│  Đơn hàng này có nguy cơ trở thành dispute.      │
│  Hãy xem chi tiết và chuẩn bị bằng chứng.       │
└──────────────────────────────────────────────────┘
```

#### 2. Danh sách tín hiệu đáng ngờ (cụ thể)

```
Tín hiệu phát hiện:
  ✗ Shopify đánh giá rủi ro CAO — khuyến nghị điều tra
  ✗ Địa chỉ thanh toán không khớp với thẻ (AVS: N)
  ✗ Quốc gia billing (US) khác quốc gia shipping (NG)
  ✗ Khách hàng mới — đơn hàng đầu tiên
  ✗ Email chưa được xác minh
  ✓ CVV khớp
  ✓ Thanh toán qua Apple Pay
```

#### 3. Gợi ý hành động (theo mức rủi ro)

| Mức rủi ro | Gợi ý hành động                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------- |
| TRUNG BÌNH | "Xác minh email hoặc SĐT khách hàng trước khi fulfill"                                         |
| CAO        | "Tạm giữ đơn. Liên hệ khách xác minh. Nếu fulfill → quay video đóng gói, dùng signed delivery" |
| RẤT CAO    | "Cân nhắc huỷ đơn hàng. Nếu vẫn fulfill → thực hiện đầy đủ checklist bảo vệ bên dưới"          |

#### 4. Link đến Checklist bảo vệ (Phase C)

```
→ Xem Checklist chuẩn bị bằng chứng
→ Xem Hướng dẫn thắng dispute
```

### Kênh thông báo

#### Email notification

```
Subject: [Cảnh báo RỦI RO CAO] Đơn hàng #1234 — {shop_name}

Đơn hàng #1234 vừa được tạo với điểm rủi ro 65/100.

Tín hiệu đáng ngờ:
• Shopify khuyến nghị: INVESTIGATE
• AVS check: KHÔNG KHỚP
• Khách hàng mới, chưa có lịch sử mua hàng

Gợi ý: Tạm giữ đơn hàng. Liên hệ khách tại [email]
        để xác minh trước khi giao hàng.

[Xem chi tiết đơn hàng]  [Xem checklist bảo vệ]
```

#### In-app notification

Hiển thị trên trang Order List và Order Detail:

- **Order List:** Badge màu (xanh/vàng/cam/đỏ) cạnh mã đơn hàng
- **Order Detail:** Banner cảnh báo ở đầu trang với tín hiệu cụ thể + gợi ý hành động

#### Dashboard tổng hợp

```
┌─────────────────────────────────────────────┐
│  DISPUTE RISK OVERVIEW (30 ngày gần nhất)   │
│                                             │
│  Tổng đơn hàng:        1,234                │
│  Rủi ro THẤP:          1,180 (95.6%)        │
│  Rủi ro TRUNG BÌNH:       38 (3.1%)         │
│  Rủi ro CAO:              12 (1.0%)         │
│  Rủi ro RẤT CAO:           4 (0.3%)         │
│                                             │
│  Dispute thực tế:          2                 │
│  Tỷ lệ phát hiện đúng:   100%              │
└─────────────────────────────────────────────┘
```

---

## PHASE C: BẢO VỆ — Chuẩn bị bằng chứng & Xử lý Dispute

### Quy trình bảo vệ đơn hàng — 5 bước

```
Bước 1: TẠO ĐƠN                    Bước 2: ĐÓNG GÓI
(Lưu snapshot đơn hàng)             (Quay video đóng gói)
    │                                   │
    ▼                                   ▼
┌──────────────────┐             ┌──────────────────┐
│ Lưu thông tin:   │             │ Video đóng gói:  │
│ • Email, IP      │             │ • 1 mạch, rõ SP  │
│ • Billing addr   │             │ • Rõ mã đơn      │
│ • Shipping addr  │             │ • Có timestamp    │
│ • Ảnh sản phẩm   │             │ Ảnh 6 mặt kiện   │
│ • AVS/CVV result │             │ Tracking number   │
└──────────────────┘             └──────────────────┘
    │                                   │
    ▼                                   ▼
Bước 3: THEO DÕI                   Bước 4: NHẬN TRẢ VỀ
(Screenshot tracking)               (Quay video bóc hàng)
    │                                   │
    ▼                                   ▼
┌──────────────────┐             ┌──────────────────┐
│ Screenshot POD   │             │ KHÔNG mở khi     │
│ Signed delivery  │             │ không có camera   │
│ Theo dõi delay   │             │ Quay rõ 6 mặt    │
│                  │             │ Quay liên tục     │
│                  │             │ So sánh video gốc │
└──────────────────┘             └──────────────────┘
    │                                   │
    └──────────────┬────────────────────┘
                   ▼
            Bước 5: KHI NHẬN DISPUTE
            (Submit evidence)
                   │
                   ▼
          ┌──────────────────┐
          │ Ngày 0: Thu thập │
          │ Ngày 1-3: Soạn  │
          │ Ngày 4-5: Submit│
          │ CHỈ 1 LẦN       │
          └──────────────────┘
```

### Bảng map: Bằng chứng → Shopify Evidence Field → DB Column

Các cột DB map 1:1 với `ShopifyPaymentsDisputeEvidenceUpdateInput`. Khi submit chỉ cần đọc cột DB → gán vào mutation input, không cần transform.

| Bằng chứng                          | Shopify Evidence Field                  | DB Column (`dispute_evidence_drafts`)  | Auto-fill?          |
| ----------------------------------- | --------------------------------------- | -------------------------------------- | ------------------- |
| Email khách hàng                    | `customerEmailAddress`                  | `customer_email_address`               | ✓ từ order.email    |
| Tên khách hàng                      | `customerFirstName`                     | `customer_first_name`                  | ✓ từ order          |
| Họ khách hàng                       | `customerLastName`                      | `customer_last_name`                   | ✓ từ order          |
| IP lúc mua                          | `customerPurchaseIp`                    | `customer_purchase_ip`                 | ✓ từ order.clientIp |
| Địa chỉ thanh toán                  | `billingAddress` (MailingAddressInput)  | `billing_address_*` (10 cột flatten)   | ✓ từ order          |
| Địa chỉ giao hàng                   | `shippingAddress` (MailingAddressInput) | `shipping_address_*` (10 cột flatten)  | ✓ từ order          |
| Mô tả sản phẩm                      | `productDescription`                    | `product_description`                  | ✓ từ lineItems      |
| Narrative tổng hợp                  | `uncategorizedText`                     | `uncategorized_text`                   | ✓ auto-generate     |
| Log hoạt động (digital)             | `accessActivityLog`                     | `access_activity_log`                  | Merchant nhập       |
| Chính sách huỷ đơn                  | `cancellationPolicyDisclosure`          | `cancellation_policy_disclosure`       | Merchant nhập       |
| Phản bác lý do huỷ                  | `cancellationRebuttal`                  | `cancellation_rebuttal`                | Merchant nhập       |
| Chính sách hoàn tiền                | `refundPolicyDisclosure`                | `refund_policy_disclosure`             | Merchant nhập       |
| Lý do từ chối refund                | `refundRefusalExplanation`              | `refund_refusal_explanation`           | Merchant nhập       |
| Screenshot POD / Video đóng gói     | `shippingDocumentationFile`             | `shipping_documentation_file` (1 file) | Merchant upload     |
| File chính sách huỷ                 | `cancellationPolicyFile`                | `cancellation_policy_file` (1 file)    | Merchant upload     |
| File chính sách hoàn tiền           | `refundPolicyFile`                      | `refund_policy_file` (1 file)          | Merchant upload     |
| Email/chat với khách                | `customerCommunicationFile`             | `customer_communication_file` (1 file) | Merchant upload     |
| File dịch vụ hoàn thành             | `serviceDocumentationFile`              | `service_documentation_file` (1 file)  | Merchant upload     |
| Video bóc hàng / Bằng chứng bổ sung | `uncategorizedFile`                     | `uncategorized_file` (1 file)          | Merchant upload     |

**Lưu ý quan trọng:**

- `fulfillments` là **read-only** — Shopify tự fill từ fulfillment data, KHÔNG cần submit và KHÔNG lưu trong draft
- Mỗi file field của Shopify chỉ nhận **1 file duy nhất** (không phải array)
- `billingAddress` được flatten thành 10 cột: `billing_address_first_name`, `billing_address_last_name`, `billing_address_address1`, `billing_address_address2`, `billing_address_city`, `billing_address_province_code`, `billing_address_country_code`, `billing_address_zip`, `billing_address_phone`, `billing_address_company` (tương tự cho `shippingAddress`)

### Chiến lược theo từng loại dispute

Chi tiết đầy đủ xem tại các file mapping riêng. Dưới đây là tóm tắt:

#### PRODUCT_NOT_RECEIVED — "Chưa nhận hàng" → [Chi tiết](./dispute-product-not-received.md)

| Bằng chứng cần có             | Độ quan trọng | DB Column                                  |
| ----------------------------- | ------------- | ------------------------------------------ |
| Tracking number + carrier     | Quyết định    | Shopify tự fill `fulfillments` (read-only) |
| Proof of Delivery (POD)       | Quyết định    | `shipping_documentation_file`              |
| Shipping address khớp billing | Cao           | `shipping_address_*` + `billing_address_*` |
| Signed delivery confirmation  | Tuyệt đối     | `shipping_documentation_file`              |

Tỷ lệ thắng: **60-70%** (có tracking + POD), **80%+** (có signed delivery)

#### FRAUDULENT — "Không phải mình mua" → [Chi tiết](./dispute-fraudulent.md)

| Bằng chứng cần có    | Độ quan trọng | DB Column                                  |
| -------------------- | ------------- | ------------------------------------------ |
| AVS/CVV match        | Quyết định    | Ghi trong `uncategorized_text` (narrative) |
| IP address lúc mua   | Cao           | `customer_purchase_ip`                     |
| Email khách đã reply | Quyết định    | `customer_communication_file`              |
| Lịch sử mua hàng     | Cao           | `uncategorized_file` (screenshot)          |

Tỷ lệ thắng: **30-60%**

#### UNRECOGNIZED — "Không nhận ra giao dịch" → [Chi tiết](./dispute-unrecognized.md)

| Bằng chứng cần có             | Độ quan trọng | DB Column                      |
| ----------------------------- | ------------- | ------------------------------ |
| Billing descriptor giải thích | Quyết định    | Ghi trong `uncategorized_text` |
| Mô tả sản phẩm chi tiết       | Cao           | `product_description`          |
| Email xác nhận đơn hàng       | Quyết định    | `customer_communication_file`  |
| AVS/CVV match                 | Cao           | Ghi trong `uncategorized_text` |

Tỷ lệ thắng: **35-65%**

#### DUPLICATE — "Bị charge 2 lần" → [Chi tiết](./dispute-duplicate.md)

| Bằng chứng cần có              | Độ quan trọng | DB Column                                   |
| ------------------------------ | ------------- | ------------------------------------------- |
| So sánh 2 đơn hàng             | Quyết định    | `uncategorized_text` + `uncategorized_file` |
| Refund receipt (nếu đã refund) | Quyết định    | `uncategorized_file`                        |
| Sản phẩm từng đơn              | Cao           | `product_description`                       |

Tỷ lệ thắng: **50-90%**

#### SUBSCRIPTION_CANCELED — "Đã huỷ subscription" → [Chi tiết](./dispute-subscription-canceled.md)

| Bằng chứng cần có    | Độ quan trọng | DB Column                                                     |
| -------------------- | ------------- | ------------------------------------------------------------- |
| Cancellation policy  | Quyết định    | `cancellation_policy_disclosure` + `cancellation_policy_file` |
| Phản bác lý do huỷ   | Quyết định    | `cancellation_rebuttal`                                       |
| Proof chưa huỷ / ToS | Cao           | `uncategorized_file`                                          |
| Lịch sử billing      | Cao           | Ghi trong `uncategorized_text`                                |

Tỷ lệ thắng: **40-70%**

### Template Narrative (cho `uncategorizedText`)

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

**Bổ sung khi hàng trả về bị tráo:**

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

### Checklist trước khi Submit Evidence

Tên trong ngoặc = DB column trong `dispute_evidence_drafts`, map 1:1 với Shopify API.

```
Thông tin tự động (app tự điền từ order data):
  [ ] customer_email_address        → customerEmailAddress
  [ ] customer_first_name           → customerFirstName
  [ ] customer_last_name            → customerLastName
  [ ] customer_purchase_ip          → customerPurchaseIp
  [ ] billing_address_* (10 cột)    → billingAddress (MailingAddressInput)
  [ ] shipping_address_* (10 cột)   → shippingAddress (MailingAddressInput)
  [ ] product_description           → productDescription
  [ ] uncategorized_text            → uncategorizedText (auto-generate narrative)
  * fulfillments → Shopify tự fill, KHÔNG cần submit

Bằng chứng merchant cung cấp (mỗi file field = 1 file duy nhất):
  [ ] shipping_documentation_file   → shippingDocumentationFile (screenshot POD / video đóng gói)
  [ ] customer_communication_file   → customerCommunicationFile (email/chat với khách)
  [ ] refund_policy_disclosure      → refundPolicyDisclosure (text chính sách)
  [ ] refund_policy_file            → refundPolicyFile (screenshot chính sách)
  [ ] refund_refusal_explanation    → refundRefusalExplanation (lý do từ chối refund)
  [ ] cancellation_policy_disclosure→ cancellationPolicyDisclosure (text chính sách huỷ, nếu cần)
  [ ] cancellation_policy_file      → cancellationPolicyFile (screenshot chính sách huỷ)
  [ ] cancellation_rebuttal         → cancellationRebuttal (phản bác lý do huỷ)
  [ ] access_activity_log           → accessActivityLog (log hoạt động, sản phẩm digital)
  [ ] service_documentation_file    → serviceDocumentationFile (file dịch vụ hoàn thành)
  [ ] uncategorized_file            → uncategorizedFile (video bóc hàng / bằng chứng bổ sung)

Kiểm tra cuối:
  [ ] Tất cả file upload rõ nét, đúng định dạng, tối đa 1MB/file
  [ ] Narrative (uncategorized_text) logic, mạch lạc, không mâu thuẫn
  [ ] Còn trước deadline ít nhất 2-3 ngày
  [ ] ĐÃ ĐỌC LẠI TOÀN BỘ trước khi submit
  [ ] Submit CHỈ 1 LẦN — không thể sửa sau khi gửi
```

### Hệ thống bằng chứng 3 lớp

```
Lớp 1: Digital (app tự động thu thập)
  ├── IP, email, tên khách hàng
  ├── AVS/CVV result codes
  ├── Tracking number, carrier, delivery status
  ├── Billing & shipping address
  └── Product description từ line items

Lớp 2: Vật lý (merchant ghi lại — QUAN TRỌNG NHẤT)
  ├── Video đóng gói — 1 mạch, rõ sản phẩm, có timestamp
  ├── Ảnh 6 mặt kiện hàng — rõ nhãn, mã vận đơn
  ├── Video bóc hàng trả về — rõ 6 mặt, rõ mã đơn
  └── Screenshot POD từ carrier

Lớp 3: Giao tiếp (merchant lưu lại)
  ├── Email xác nhận đơn hàng
  ├── Chat/email trao đổi với khách
  ├── Chính sách refund/cancellation trên website
  └── Mọi tương tác liên quan đơn hàng
```

---

## Luồng hoàn chỉnh — Từ Order đến Dispute Resolution

```
┌─────────────┐
│ ORDER CREATED│
└──────┬──────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│ PHASE A: PHÁT HIỆN                                           │
│                                                              │
│ 1. Webhook orders/create → Backend nhận order                │
│ 2. Query: order.risk + transactions + customer               │
│ 3. Chạy 25 tín hiệu → Tính risk score                       │
│ 4. Phân loại: THẤP / TRUNG BÌNH / CAO / RẤT CAO            │
└──────────────────────────┬───────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
         Score < 20               Score >= 20
              │                         │
              ▼                         ▼
    ┌──────────────┐    ┌──────────────────────────────────────┐
    │ Lưu log.     │    │ PHASE B: CẢNH BÁO                    │
    │ Không thông  │    │                                      │
    │ báo.         │    │ 1. In-app: Badge màu trên order      │
    └──────────────┘    │ 2. Email: Tín hiệu + gợi ý hành động│
                        │ 3. Dashboard: Cập nhật thống kê      │
                        │ 4. Push notification (nếu RẤT CAO)   │
                        └──────────────┬───────────────────────┘
                                       │
                                       ▼
                        ┌──────────────────────────────────────┐
                        │ MERCHANT QUYẾT ĐỊNH                   │
                        │                                      │
                        │ • Huỷ đơn?                           │
                        │ • Liên hệ xác minh khách?            │
                        │ • Fulfill + chuẩn bị bằng chứng?     │
                        └──────────────┬───────────────────────┘
                                       │
                              Chọn fulfill
                                       │
                                       ▼
                        ┌──────────────────────────────────────┐
                        │ PHASE C: BẢO VỆ                      │
                        │                                      │
                        │ Bước 1: Lưu snapshot đơn hàng        │
                        │ Bước 2: Quay video đóng gói          │
                        │ Bước 3: Theo dõi vận chuyển          │
                        │ Bước 4: Quay video bóc hàng trả về   │
                        └──────────────┬───────────────────────┘
                                       │
                              Nếu dispute xảy ra
                                       │
                                       ▼
                        ┌──────────────────────────────────────┐
                        │ PHASE C: SUBMIT EVIDENCE              │
                        │                                      │
                        │ Ngày 0:   Thu thập bằng chứng        │
                        │ Ngày 1-3: Soạn evidence package      │
                        │ Ngày 4-5: Submit (CHỈ 1 LẦN)        │
                        │                                      │
                        │ App hỗ trợ:                          │
                        │ • Tự điền fields từ order data       │
                        │ • Cung cấp template narrative        │
                        │ • Checklist đảm bảo không thiếu      │
                        │ • Nhắc deadline                      │
                        └──────────────────────────────────────┘
```

---

## 10 điều quan trọng nhất

| #   | Điều cần nhớ                                                                         |
| --- | ------------------------------------------------------------------------------------ |
| 1   | **Phát hiện sớm = bảo vệ tốt** — phân tích ngay khi order tạo, không chờ dispute     |
| 2   | **25 tín hiệu** từ Shopify API đủ để chấm điểm rủi ro chính xác                      |
| 3   | **Cảnh báo cụ thể** — không chỉ nói "rủi ro cao" mà chỉ rõ TẠI SAO                   |
| 4   | **Gợi ý hành động** phù hợp theo từng mức rủi ro                                     |
| 5   | **Tracking + Proof of Delivery** là vũ khí số 1 khi dispute                          |
| 6   | **Quay video đóng gói MỌI đơn rủi ro** — tạo thói quen                               |
| 7   | **Quay video bóc hàng trả về** — rõ 6 mặt, rõ mã đơn                                 |
| 8   | **Chỉ được submit evidence 1 lần** — chuẩn bị kỹ rồi mới gửi                         |
| 9   | **App tự điền được 8/19 evidence fields** (+ 20 cột địa chỉ) — giảm tải cho merchant |
| 10  | **ĐỪNG refund sau khi dispute đã mở** — refund = thừa nhận sai                       |

---

## Tham khảo API

| Object                         | URL                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Order                          | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order                          |
| OrderRiskSummary               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskSummary               |
| OrderRiskAssessment            | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderRiskAssessment            |
| OrderTransaction               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderTransaction               |
| CardPaymentDetails             | https://shopify.dev/docs/api/admin-graphql/latest/objects/CardPaymentDetails             |
| Customer                       | https://shopify.dev/docs/api/admin-graphql/latest/objects/Customer                       |
| OrderDisputeSummary            | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderDisputeSummary            |
| ShopifyPaymentsDispute         | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDispute         |
| ShopifyPaymentsDisputeEvidence | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence |
| MailingAddress                 | https://shopify.dev/docs/api/admin-graphql/latest/objects/MailingAddress                 |
| Fulfillment                    | https://shopify.dev/docs/api/admin-graphql/latest/objects/Fulfillment                    |
| FulfillmentEvent               | https://shopify.dev/docs/api/admin-graphql/latest/objects/FulfillmentEvent               |
| SubscriptionContract           | https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionContract           |
| ShopifyPaymentsAccount         | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsAccount         |
| Refund                         | https://shopify.dev/docs/api/admin-graphql/latest/objects/Refund                         |

---

## Tài liệu liên quan

### Kiến thức nền tảng

- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — 25 tín hiệu phát hiện rủi ro, bảng chấm điểm, GraphQL queries
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Quy trình bảo vệ 5 phase, Dispute API, evidence fields, checklist

### Data Mapping theo dispute reason

- [dispute-product-not-received.md](./dispute-product-not-received.md) — PRODUCT_NOT_RECEIVED: Fulfillment API, POD, carrier tracking
- [dispute-fraudulent.md](./dispute-fraudulent.md) — FRAUDULENT: AVS/CVV, 3DS, wallet, BIN lookup, IP geolocation
- [dispute-unrecognized.md](./dispute-unrecognized.md) — UNRECOGNIZED: Billing descriptor, nhận diện giao dịch, so sánh với FRAUDULENT
- [dispute-duplicate.md](./dispute-duplicate.md) — DUPLICATE: So sánh 2 đơn, refund receipt, authorization vs capture
- [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) — SUBSCRIPTION_CANCELED: Subscription Contract, cancellation policy, billing history

### Implementation

- [plan-dispute-protection.md](./plan-dispute-protection.md) — Kiến trúc, database, API, UI wireframes, 28 tasks / 7 phases
