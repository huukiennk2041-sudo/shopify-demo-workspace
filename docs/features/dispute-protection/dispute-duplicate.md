# Data Mapping: DUPLICATE — Chứng minh không bị tính phí trùng

## Mục tiêu

> Chứng minh mỗi giao dịch tương ứng với một đơn hàng riêng biệt, hoặc nếu thực sự bị charge trùng thì đã hoàn tiền cho giao dịch thừa.

**Tỉ lệ thắng tham chiếu:**

| Mức bằng chứng                                             | Tỉ lệ thắng |
| ---------------------------------------------------------- | ----------- |
| 2 đơn hàng khác nhau + sản phẩm khác nhau + khách xác nhận | 70-80%      |
| 2 đơn hàng khác nhau + tracking riêng + POD riêng          | 60-70%      |
| 2 đơn hàng khác nhau + chứng minh sản phẩm/số lượng khác   | 50-60%      |
| Đã refund giao dịch thừa + receipt                         | 80-90%      |
| Chỉ có narrative giải thích, không có bằng chứng rõ ràng   | 20-30%      |

**Lưu ý:** DUPLICATE thường dễ thắng hơn FRAUDULENT nếu merchant có đầy đủ dữ liệu 2 đơn hàng. Chiến lược chính là **chứng minh 2 transaction = 2 đơn khác nhau** hoặc **đã refund giao dịch thừa**.

---

## 1. Cấu trúc dữ liệu Shopify API cần thu thập

### 1.1 GraphQL Query — Thông tin đơn hàng bị dispute

```graphql
query OrderDuplicateEvidence($id: ID!) {
  order(id: $id) {
    name # Số đơn hàng (#1234)
    createdAt
    email
    phone
    clientIp

    # --- Tổng giá trị ---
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

    # --- Sản phẩm (quan trọng — phân biệt 2 đơn) ---
    lineItems(first: 50) {
      edges {
        node {
          title
          sku
          quantity
          variant {
            price
            title # Tên biến thể (size, color...)
          }
          product {
            id
            productType
            vendor
          }
        }
      }
    }

    # --- Giao dịch thanh toán ---
    transactions(first: 20) {
      id
      kind # SALE, AUTHORIZATION, CAPTURE, REFUND
      status # SUCCESS, FAILURE, ERROR, PENDING
      amount # Số tiền giao dịch
      gateway
      createdAt
      authorizationCode
      receiptJson # Receipt chi tiết từ gateway
      paymentDetails {
        ... on CardPaymentDetails {
          bin
          company
          name
          number # 4 số cuối thẻ
        }
      }
    }

    # --- Refund (nếu đã hoàn tiền) ---
    refunds {
      id
      createdAt
      totalRefundedSet {
        shopMoney {
          amount
          currencyCode
        }
      }
      note
      refundLineItems(first: 50) {
        edges {
          node {
            quantity
            lineItem {
              title
              sku
            }
          }
        }
      }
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
    }

    # --- Địa chỉ ---
    billingAddress {
      firstName
      lastName
      address1
      city
      provinceCode
      countryCodeV2
      zip
    }
    shippingAddress {
      firstName
      lastName
      address1
      city
      provinceCode
      countryCodeV2
      zip
    }

    # --- Khách hàng ---
    customer {
      id
      numberOfOrders
      orders(first: 10, sortKey: CREATED_AT, reverse: true) {
        edges {
          node {
            name
            createdAt
            totalPriceSet {
              shopMoney {
                amount
              }
            }
            lineItems(first: 10) {
              edges {
                node {
                  title
                  quantity
                }
              }
            }
            transactions(first: 5) {
              kind
              status
              amount
              createdAt
              paymentDetails {
                ... on CardPaymentDetails {
                  number
                }
              }
            }
          }
        }
      }
    }
  }
}
```

**Scope yêu cầu:** `read_orders`, `read_fulfillments`, `read_customers`

### 1.2 Query bổ sung — Tìm đơn hàng "trùng" theo thời gian

Khách thường claim duplicate khi thấy 2 charge gần nhau. Cần query các đơn cùng khách trong khoảng thời gian ngắn:

```graphql
query CustomerRecentOrders($customerId: ID!, $query: String!) {
  customer(id: $customerId) {
    orders(first: 10, query: $query, sortKey: CREATED_AT) {
      edges {
        node {
          name
          createdAt
          totalPriceSet {
            shopMoney {
              amount
              currencyCode
            }
          }
          displayFinancialStatus
          displayFulfillmentStatus
          lineItems(first: 10) {
            edges {
              node {
                title
                sku
                quantity
              }
            }
          }
          transactions(first: 5) {
            kind
            status
            amount
            createdAt
            paymentDetails {
              ... on CardPaymentDetails {
                number
                company
              }
            }
          }
          fulfillments {
            trackingInfo {
              number
              company
            }
            displayStatus
          }
          refunds {
            totalRefundedSet {
              shopMoney {
                amount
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

### 2.1 Nhóm 1: Phân biệt 2 đơn hàng (QUYẾT ĐỊNH)

Đây là nhóm bằng chứng quan trọng nhất — chứng minh 2 giao dịch là cho 2 đơn hàng khác nhau.

| Điểm so sánh                     | Trường Shopify                       | Cách chứng minh                                    | Độ quan trọng |
| -------------------------------- | ------------------------------------ | -------------------------------------------------- | ------------- |
| **Số đơn hàng khác nhau**        | `order.name`                         | #1234 vs #1235 — 2 order riêng biệt                | Quyết định    |
| **Thời gian đặt hàng khác nhau** | `order.createdAt`                    | Timestamp khác nhau, có thể cách vài phút/giờ/ngày | Quyết định    |
| **Sản phẩm khác nhau**           | `order.lineItems[]`                  | Khác title, SKU, quantity, hoặc variant            | Quyết định    |
| **Tổng tiền khác nhau**          | `order.totalPriceSet`                | Số tiền khác nhau = rõ ràng 2 đơn khác nhau        | Cao           |
| **Tracking number khác nhau**    | `fulfillments[].trackingInfo.number` | 2 tracking riêng = 2 lần giao hàng riêng           | Cao           |
| **Transaction ID khác nhau**     | `transactions[].id`                  | 2 transaction riêng biệt trong hệ thống            | Cao           |

### 2.2 Nhóm 2: Chứng minh đã Refund (nếu thực sự trùng)

Nếu thực sự có charge trùng, chứng minh đã hoàn tiền là cách thắng nhanh nhất.

| Trường Shopify                   | Ý nghĩa                   | Cách sử dụng                                                | Độ quan trọng |
| -------------------------------- | ------------------------- | ----------------------------------------------------------- | ------------- |
| `order.refunds[]`                | Danh sách refund trên đơn | Nếu đã refund → chứng minh đã hoàn tiền                     | Quyết định    |
| `refunds[].createdAt`            | Thời điểm refund          | So sánh với thời điểm dispute — refund trước dispute = mạnh | Cao           |
| `refunds[].totalRefundedSet`     | Số tiền đã refund         | Khớp với số tiền dispute = đã xử lý                         | Quyết định    |
| `refunds[].note`                 | Ghi chú refund            | Ghi rõ lý do refund (duplicate charge)                      | Trung bình    |
| `transactions[].kind` = `REFUND` | Giao dịch hoàn tiền       | Có refund transaction = bằng chứng xác thực                 | Cao           |

### 2.3 Nhóm 3: Chi tiết giao dịch thanh toán

| Trường Shopify                     | Ý nghĩa               | Cách sử dụng                              | Độ quan trọng |
| ---------------------------------- | --------------------- | ----------------------------------------- | ------------- |
| `transactions[].amount`            | Số tiền mỗi giao dịch | So sánh amount giữa 2 đơn                 | Cao           |
| `transactions[].createdAt`         | Thời điểm charge      | 2 charge ở thời điểm khác nhau            | Cao           |
| `transactions[].authorizationCode` | Mã ủy quyền           | 2 auth code khác nhau = 2 giao dịch riêng | Cao           |
| `transactions[].receiptJson`       | Receipt từ gateway    | Chi tiết gateway cho mỗi giao dịch        | Trung bình    |
| `paymentDetails.number`            | 4 số cuối thẻ         | Cùng thẻ nhưng 2 giao dịch khác nhau      | Trung bình    |

### 2.4 Nhóm 4: Bằng chứng giao hàng riêng biệt (BỔ TRỢ)

| Trường Shopify                       | Ý nghĩa         | Cách sử dụng                             | Độ quan trọng |
| ------------------------------------ | --------------- | ---------------------------------------- | ------------- |
| `fulfillments[].trackingInfo.number` | Tracking number | 2 tracking khác nhau = 2 kiện hàng riêng | Cao           |
| `fulfillments[].displayStatus`       | Trạng thái giao | Cả 2 đơn đều DELIVERED                   | Trung bình    |
| `fulfillments[].deliveredAt`         | Thời điểm giao  | Giao ở thời điểm khác nhau               | Trung bình    |

---

## 3. Quy trình tự động thu thập bằng chứng

### 3.1 Flow tổng quan

```
+----------------------------------------------------------+
|  TRIGGER: Dispute nhận về với reason DUPLICATE             |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 1: Query đơn hàng bị dispute                       |
|  → order: name, createdAt, lineItems, transactions        |
|  → refunds: đã hoàn tiền chưa?                            |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------+-----------------------------+
|  BƯỚC 2: Kiểm tra có Refund không?                        |
|  order.refunds.length > 0 ?                                |
|  ├── CÓ  → Chuyển NHÁNH A (đã refund)                     |
|  └── KHÔNG → Chuyển NHÁNH B (2 đơn khác nhau)             |
+----------------------------+-----------------------------+
          |                                |
          v                                v
+-------------------+        +----------------------------+
| NHÁNH A:          |        | NHÁNH B:                   |
| Đã Refund         |        | 2 đơn khác nhau            |
+-------------------+        +----------------------------+
          |                                |
          v                                v
+-------------------+        +----------------------------+
| BƯỚC A3:          |        | BƯỚC B3: Tìm đơn "trùng"  |
| Thu thập bằng     |        | Query đơn cùng khách       |
| chứng refund      |        | trong khoảng ±7 ngày       |
| - refund receipt  |        | So sánh: name, lineItems,  |
| - refund amount   |        | amount, transactions       |
| - refund date     |        +----------------------------+
+-------------------+                     |
          |                                v
          |               +----------------------------+
          |               | BƯỚC B4: Lập bảng so sánh  |
          |               | Đơn A vs Đơn B:            |
          |               | - Số đơn, ngày, sản phẩm   |
          |               | - Số tiền, tracking         |
          |               | - Transaction ID, auth code |
          |               +----------------------------+
          |                                |
          v                                v
+-----------------------------------------------------------+
|  BƯỚC 5: Map vào Dispute Evidence fields                   |
|  → Tự động tạo narrative (xem mục 4)                      |
|  → Review → Submit dispute evidence                        |
+-----------------------------------------------------------+
```

### 3.2 Mapping dữ liệu nguồn → Dispute Evidence fields

| Dispute Evidence Field      | Dữ liệu nguồn                      | Chi tiết                                                                       |
| --------------------------- | ---------------------------------- | ------------------------------------------------------------------------------ |
| `customerEmailAddress`      | `order.email`                      | Email khách hàng                                                               |
| `customerFirstName`         | `order.billingAddress.firstName`   | Tên khách                                                                      |
| `customerLastName`          | `order.billingAddress.lastName`    | Họ khách                                                                       |
| `customerPurchaseIp`        | `order.clientIp`                   | IP lúc checkout                                                                |
| `billingAddress`            | `order.billingAddress`             | Địa chỉ thanh toán                                                             |
| `shippingAddress`           | `order.shippingAddress`            | Địa chỉ giao hàng                                                              |
| `productDescription`        | `order.lineItems[]` của CẢ HAI đơn | **Quan trọng:** Mô tả sản phẩm từng đơn để chứng minh khác nhau                |
| `fulfillments`              | `order.fulfillments[]`             | Tracking riêng cho từng đơn                                                    |
| `shippingDocumentationFile` | Screenshot so sánh 2 đơn           | **QUYẾT ĐỊNH:** Screenshot cạnh nhau 2 đơn hàng khác nhau, hoặc refund receipt |
| `customerCommunicationFile` | Email/chat trao đổi                | Email xác nhận cho TỪNG đơn riêng biệt                                         |
| `uncategorizedText`         | Tự động tạo narrative              | Bảng so sánh 2 đơn + giải thích rõ ràng (xem template mục 4)                   |
| `uncategorizedFile`         | Screenshot bổ sung                 | Screenshot chi tiết 2 đơn hàng, transaction history, refund receipt            |
| `refundPolicyDisclosure`    | Nội dung chính sách hoàn tiền      | Chính sách hoàn tiền của store                                                 |
| `refundRefusalExplanation`  | Giải thích                         | Nếu từ chối refund: giải thích vì sao (2 đơn khác nhau, không phải duplicate)  |

### 3.3 Logic xử lý các trường hợp đặc biệt

| Trường hợp                                      | Xử lý                                                                                                                                     |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Thực sự bị charge trùng (cùng đơn)**          | Kiểm tra `transactions[]` — nếu có 2 SALE/CAPTURE cho cùng 1 order → refund 1 giao dịch thừa → submit refund receipt làm bằng chứng       |
| **2 đơn cùng sản phẩm, cùng số tiền**           | Rất khó phân biệt. Tập trung vào: (1) thời gian đặt khác nhau, (2) tracking khác nhau, (3) 2 đơn 2 lần giao hàng                          |
| **Khách đặt nhầm 2 lần (click đúp)**            | Kiểm tra `createdAt` — nếu 2 đơn tạo trong vài giây → có thể thực sự là click đúp → nên refund 1 đơn và submit bằng chứng refund          |
| **1 đơn đã cancel/refund, 1 đơn thành công**    | Submit bằng chứng: đơn bị cancel có refund, đơn còn lại đã fulfill → không có charge trùng                                                |
| **Khách chỉ thấy 1 charge nhưng system hiện 2** | Kiểm tra `transactions[].kind` — có thể 1 là AUTHORIZATION (chưa capture), 1 là SALE. Authorization sẽ tự hết hạn, không phải charge thật |

---

## 4. Template Narrative cho DUPLICATE

### Biến thể A: 2 đơn hàng khác nhau (không phải duplicate)

Sử dụng cho field `uncategorizedText`:

```
This dispute claims a duplicate charge for order #[order_name_A].
We respectfully disagree — the two charges correspond to two
separate, distinct orders.

ORDER COMPARISON:

Order A: #[order_name_A]
- Placed on: [order_A_createdAt]
- Products: [order_A_lineItems_summary]
- Total: [order_A_total] [currency]
- Transaction ID: [order_A_transaction_id]
- Authorization code: [order_A_auth_code]
- Tracking: [order_A_tracking] via [order_A_carrier]
- Delivery status: [order_A_delivery_status]

Order B: #[order_name_B]
- Placed on: [order_B_createdAt]
- Products: [order_B_lineItems_summary]
- Total: [order_B_total] [currency]
- Transaction ID: [order_B_transaction_id]
- Authorization code: [order_B_auth_code]
- Tracking: [order_B_tracking] via [order_B_carrier]
- Delivery status: [order_B_delivery_status]

KEY DIFFERENCES:
[IF different_products]
- The orders contain DIFFERENT products:
  Order A: [products_A]
  Order B: [products_B]
[END IF]
[IF different_amounts]
- The order totals are DIFFERENT:
  Order A: [total_A]
  Order B: [total_B]
[END IF]
[IF different_tracking]
- Each order was shipped separately with DIFFERENT tracking:
  Order A: [tracking_A]
  Order B: [tracking_B]
[END IF]
- The orders have different order numbers, transaction IDs,
  and authorization codes, confirming they are separate purchases.

[IF both_delivered]
DELIVERY CONFIRMATION:
- Both orders were fulfilled and delivered:
  Order A: Delivered on [delivered_A] via [carrier_A]
  Order B: Delivered on [delivered_B] via [carrier_B]
- The customer received both shipments at [shipping_address].
[END IF]

CONCLUSION:
These are two legitimate, separate orders — not a duplicate charge.
Each order has its own order number, unique transaction,
distinct tracking number, and was individually delivered.
We respectfully request this dispute be resolved in our favor.
```

### Biến thể B: Đã hoàn tiền giao dịch thừa

```
This dispute claims a duplicate charge for order #[order_name].

We acknowledge that a duplicate charge occurred and have already
processed a full refund for the extra charge.

REFUND DETAILS:
- Original charge: [original_amount] on [original_date]
  Transaction ID: [original_transaction_id]
- Duplicate charge: [duplicate_amount] on [duplicate_date]
  Transaction ID: [duplicate_transaction_id]
- Refund processed: [refund_amount] on [refund_date]
  Refund ID: [refund_id]

The refund of [refund_amount] was processed on [refund_date],
which is [X days] BEFORE this dispute was filed on [dispute_date].

The customer's account should already reflect this refund.
We kindly request this dispute be resolved in our favor as the
duplicate charge has been fully refunded.

[IF refund_receipt_attached]
Refund receipt is attached in the shipping documentation file.
[END IF]
```

### Biến thể C: Authorization vs Capture (không phải charge trùng)

```
This dispute claims a duplicate charge for order #[order_name].

Upon investigation, we found that the customer is seeing TWO
entries on their statement, but only ONE is an actual charge:

1. AUTHORIZATION HOLD: [auth_amount] on [auth_date]
   - This is a temporary hold placed by the payment processor
     to verify the card. It is NOT a charge.
   - Authorization holds typically expire within 3-7 business days.

2. ACTUAL CHARGE (CAPTURE): [capture_amount] on [capture_date]
   - This is the only actual charge for order #[order_name].
   - Transaction ID: [capture_transaction_id]
   - Authorization code: [capture_auth_code]

The customer was only charged ONCE for [capture_amount].
The authorization hold is temporary and will be released
by their bank automatically.

CONCLUSION:
There is no duplicate charge. The customer sees one authorization
hold (temporary) and one actual charge. Only one payment was
collected. We respectfully request this dispute be resolved
in our favor.
```

---

## 5. Checklist trước khi Submit (DUPLICATE)

```
XÁC ĐỊNH LOẠI CASE:
[ ] Case A: 2 đơn hàng khác nhau (không phải duplicate)
[ ] Case B: Thực sự charge trùng, đã refund
[ ] Case C: Authorization hold + Capture (không phải trùng)

BẰNG CHỨNG CHO CASE A (2 đơn khác nhau):
[ ] Số đơn hàng khác nhau (order name)
[ ] Thời gian đặt hàng khác nhau (createdAt)
[ ] Sản phẩm khác nhau (lineItems — title, SKU, quantity)
[ ] Tổng tiền (nếu khác nhau)
[ ] Transaction ID + authorization code khác nhau
[ ] Tracking number khác nhau (nếu đã ship)
[ ] Screenshot so sánh 2 đơn cạnh nhau
    → Upload vào shippingDocumentationFile hoặc uncategorizedFile
[ ] productDescription mô tả sản phẩm TỪNG đơn

BẰNG CHỨNG CHO CASE B (đã refund):
[ ] Refund receipt/screenshot
    → Upload vào shippingDocumentationFile
[ ] Refund amount khớp với số tiền dispute
[ ] Refund date (trước hay sau dispute?)
[ ] Transaction showing REFUND kind + SUCCESS status

BẰNG CHỨNG CHO CASE C (authorization + capture):
[ ] Screenshot transaction list cho thấy 1 AUTH + 1 CAPTURE
[ ] Giải thích authorization hold vs actual charge
[ ] Chỉ có 1 charge thực tế

BẰNG CHỨNG BỔ SUNG (tất cả case):
[ ] customerEmailAddress
[ ] customerPurchaseIp
[ ] billingAddress + shippingAddress
[ ] customerCommunicationFile — email xác nhận từng đơn
[ ] refundPolicyDisclosure + refundPolicyFile
[ ] uncategorizedText — narrative tổng hợp (dùng template mục 4)

KIỂM TRA CUỐI:
[ ] Narrative rõ ràng phân biệt 2 đơn hoặc chứng minh đã refund
[ ] Bảng so sánh 2 đơn dễ đọc, dễ hiểu
[ ] Tất cả file upload rõ nét, đúng định dạng
[ ] Còn trước deadline ít nhất 2-3 ngày
[ ] Chỉ submit 1 lần duy nhất — kiểm tra kỹ
```

---

## 6. Xếp hạng bằng chứng theo sức mạnh (cho DUPLICATE)

| Hạng  | Bằng chứng                                                        | Tác động                                |
| ----- | ----------------------------------------------------------------- | --------------------------------------- |
| **S** | Refund receipt cho giao dịch thừa (đã refund trước dispute)       | Gần như chắc chắn thắng                 |
| **S** | 2 đơn có sản phẩm khác nhau + tracking khác nhau + cả 2 delivered | Chứng minh rõ ràng không phải duplicate |
| **A** | 2 đơn có order number + transaction ID + auth code khác nhau      | Bằng chứng hệ thống rõ ràng             |
| **A** | Screenshot chi tiết so sánh 2 đơn cạnh nhau                       | Trực quan, dễ hiểu cho reviewer         |
| **B** | 2 đơn cùng sản phẩm nhưng tracking khác nhau                      | Khá mạnh nhưng cần giải thích thêm      |
| **B** | Authorization hold + Capture giải thích rõ                        | Phụ thuộc reviewer có hiểu không        |
| **C** | Chỉ có narrative giải thích, thiếu screenshot                     | Yếu — reviewer cần bằng chứng trực quan |

---

## 7. Tham khảo API

| Object                         | URL                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Order                          | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order                          |
| OrderTransaction               | https://shopify.dev/docs/api/admin-graphql/latest/objects/OrderTransaction               |
| Refund                         | https://shopify.dev/docs/api/admin-graphql/latest/objects/Refund                         |
| CardPaymentDetails             | https://shopify.dev/docs/api/admin-graphql/latest/objects/CardPaymentDetails             |
| Fulfillment                    | https://shopify.dev/docs/api/admin-graphql/latest/objects/Fulfillment                    |
| ShopifyPaymentsDisputeEvidence | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence |

---

## Liên kết tài liệu liên quan

- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — Tín hiệu phát hiện nguy cơ dispute
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Hướng dẫn thắng dispute tổng quát (5 Phase, template, checklist)
- [dispute-product-not-received.md](./dispute-product-not-received.md) — Data mapping cho mã lỗi PRODUCT_NOT_RECEIVED
- [dispute-fraudulent.md](./dispute-fraudulent.md) — Data mapping cho mã lỗi FRAUDULENT
- [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) — Data mapping cho mã lỗi SUBSCRIPTION_CANCELED
- [dispute-unrecognized.md](./dispute-unrecognized.md) — Data mapping cho mã lỗi UNRECOGNIZED
