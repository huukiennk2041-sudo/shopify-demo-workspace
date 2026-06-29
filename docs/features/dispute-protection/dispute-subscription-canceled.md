# Data Mapping: SUBSCRIPTION_CANCELED — Chứng minh subscription chưa bị huỷ hợp lệ

## Mục tiêu

> Chứng minh khách hàng CHƯA huỷ subscription trước khi bị charge, hoặc đã đồng ý với điều khoản subscription (billing cycle, cancellation policy) tại thời điểm đăng ký.

**Tỉ lệ thắng tham chiếu:**

| Mức bằng chứng                                                            | Tỉ lệ thắng |
| ------------------------------------------------------------------------- | ----------- |
| Chứng minh khách chưa huỷ + ToS có checkbox + cancellation policy rõ ràng | 60-70%      |
| Khách đã sử dụng dịch vụ sau ngày claim huỷ + access log                  | 50-60%      |
| Có cancellation policy + khách chưa follow đúng quy trình huỷ             | 40-50%      |
| Chỉ có policy, không có bằng chứng khách đồng ý                           | 20-30%      |
| Không có cancellation policy rõ ràng                                      | < 15%       |

**Lưu ý:** SUBSCRIPTION_CANCELED đòi hỏi merchant phải có **chính sách huỷ rõ ràng** và **bằng chứng khách đã đồng ý** với chính sách đó. Nếu thiếu → tỉ lệ thắng rất thấp.

---

## 1. Cấu trúc dữ liệu Shopify API cần thu thập

### 1.1 GraphQL Query — Thông tin đơn hàng & Subscription

```graphql
query OrderSubscriptionEvidence($id: ID!) {
  order(id: $id) {
    name
    email
    phone
    createdAt
    clientIp
    note
    tags
    customerAcceptsMarketing

    # --- Tổng giá trị ---
    totalPriceSet {
      shopMoney {
        amount
        currencyCode
      }
    }

    # --- Sản phẩm (xác định subscription product) ---
    lineItems(first: 50) {
      edges {
        node {
          title
          sku
          quantity
          variant {
            price
            title
          }
          product {
            id
            productType
            vendor
          }
          # Kiểm tra có phải selling plan (subscription) không
          sellingPlanAllocation {
            sellingPlan {
              id
              name # Tên plan (vd: "Monthly subscription")
            }
          }
        }
      }
    }

    # --- Giao dịch thanh toán ---
    transactions(first: 10) {
      kind
      status
      amount
      gateway
      createdAt
      paymentDetails {
        ... on CardPaymentDetails {
          company
          name
          number
        }
      }
    }

    # --- Refund ---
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

    # --- Giao hàng ---
    fulfillments {
      status
      displayStatus
      deliveredAt
      trackingInfo {
        number
        company
        url
      }
    }

    # --- Khách hàng ---
    customer {
      id
      createdAt
      numberOfOrders
      verifiedEmail
      tags
      amountSpent {
        amount
        currencyCode
      }
    }
  }
}
```

### 1.2 GraphQL Query — Subscription Contract (nếu dùng Shopify Subscriptions)

```graphql
query SubscriptionContract($id: ID!) {
  subscriptionContract(id: $id) {
    id
    status # ACTIVE, PAUSED, CANCELLED, EXPIRED, FAILED
    createdAt
    updatedAt

    # --- Chu kỳ thanh toán ---
    billingPolicy {
      interval # WEEK, MONTH, YEAR
      intervalCount # Số lượng (vd: 1 = mỗi tháng)
      anchors {
        day
        month
        type # MONTHDAY, YEARDAY, WEEKDAY
      }
    }

    # --- Chu kỳ giao hàng ---
    deliveryPolicy {
      interval
      intervalCount
    }

    # --- Thông tin thanh toán ---
    customerPaymentMethod {
      id
      instrument {
        ... on CustomerCreditCard {
          brand
          lastDigits
          expiryMonth
          expiryYear
        }
      }
    }

    # --- Lịch sử billing ---
    orders(first: 20) {
      edges {
        node {
          id
          name
          createdAt
          totalPriceSet {
            shopMoney {
              amount
            }
          }
        }
      }
    }

    # --- Khách hàng ---
    customer {
      id
      email
      firstName
      lastName
    }

    # --- Sản phẩm subscription ---
    lines(first: 10) {
      edges {
        node {
          title
          quantity
          currentPrice {
            amount
            currencyCode
          }
          sellingPlanName
        }
      }
    }

    # --- Ngày billing tiếp theo ---
    nextBillingDate
  }
}
```

**Scope yêu cầu:** `read_orders`, `read_customers`, `read_own_subscription_contracts` (nếu dùng Shopify Subscriptions API)

### 1.3 Query bổ sung — Lịch sử billing của subscription

```graphql
query SubscriptionBillingHistory($contractId: ID!) {
  subscriptionBillingAttempts(subscriptionContractId: $contractId, first: 20, sortKey: CREATED_AT, reverse: true) {
    edges {
      node {
        id
        createdAt
        ready
        errorMessage
        order {
          id
          name
        }
      }
    }
  }
}
```

---

## 2. Các trường dữ liệu quan trọng — Phân tích theo nhóm

### 2.1 Nhóm 1: Trạng thái Subscription (QUYẾT ĐỊNH)

Chứng minh subscription vẫn ACTIVE tại thời điểm bị charge.

| Trường Shopify                         | Ý nghĩa               | Giá trị tốt (cho merchant)         | Giá trị xấu                   | Độ quan trọng |
| -------------------------------------- | --------------------- | ---------------------------------- | ----------------------------- | ------------- |
| `subscriptionContract.status`          | Trạng thái hiện tại   | `ACTIVE` tại thời điểm charge      | `CANCELLED` trước ngày charge | Quyết định    |
| `subscriptionContract.createdAt`       | Ngày tạo subscription | Khách tự đăng ký                   | —                             | Cao           |
| `subscriptionContract.updatedAt`       | Lần cập nhật cuối     | Không có thay đổi huỷ trước charge | Có thay đổi huỷ trước charge  | Cao           |
| `subscriptionContract.nextBillingDate` | Ngày billing tiếp     | Charge đúng ngày billing           | Charge sau ngày đã huỷ        | Quyết định    |

### 2.2 Nhóm 2: Chính sách huỷ & Điều khoản (QUYẾT ĐỊNH)

Đây là nhóm bằng chứng quyết định — cần có chính sách rõ ràng VÀ khách đã đồng ý.

| Bằng chứng                 | Nguồn                   | Cách sử dụng                                                                                           | Độ quan trọng |
| -------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------ | ------------- |
| **Cancellation policy**    | Website store           | Screenshot trang chính sách huỷ — phải rõ ràng: cách huỷ, deadline huỷ, hậu quả nếu không huỷ đúng hạn | Quyết định    |
| **Terms of Service (ToS)** | Checkout page           | Screenshot checkout page có checkbox "I agree to ToS"                                                  | Quyết định    |
| **Subscription terms**     | Product page / Checkout | Screenshot hiển thị rõ: billing frequency, price, cancellation terms                                   | Cao           |
| **Confirmation email**     | Email hệ thống          | Email xác nhận đăng ký subscription — ghi rõ terms                                                     | Cao           |
| **Khách đã đồng ý ToS**    | Checkout flow           | Bằng chứng khách đã tick checkbox hoặc click "Subscribe"                                               | Quyết định    |

### 2.3 Nhóm 3: Lịch sử Billing & Sử dụng (CAO)

Chứng minh khách đã sử dụng dịch vụ/nhận sản phẩm qua nhiều chu kỳ.

| Trường Shopify                    | Ý nghĩa                         | Cách sử dụng                                                                    | Độ quan trọng |
| --------------------------------- | ------------------------------- | ------------------------------------------------------------------------------- | ------------- |
| `subscriptionContract.orders[]`   | Các đơn hàng từ subscription    | Liệt kê lịch sử billing — khách đã được charge X lần trước đó mà không phản đối | Cao           |
| `subscriptionBillingAttempts[]`   | Lịch sử billing attempts        | Cho thấy pattern billing nhất quán                                              | Trung bình    |
| Fulfillment của các đơn trước     | Giao hàng subscription trước đó | Khách đã nhận hàng X lần = đã sử dụng dịch vụ                                   | Cao           |
| `accessActivityLog` (nếu digital) | Log truy cập dịch vụ            | Khách vẫn truy cập dịch vụ sau ngày claim huỷ                                   | Rất cao       |

### 2.4 Nhóm 4: Giao tiếp về việc huỷ (CAO)

| Bằng chứng                           | Nguồn                    | Ý nghĩa                                                               | Độ quan trọng |
| ------------------------------------ | ------------------------ | --------------------------------------------------------------------- | ------------- |
| **Không có yêu cầu huỷ**             | Email/chat/ticket system | Khách chưa bao giờ gửi yêu cầu huỷ = chưa huỷ                         | Quyết định    |
| **Yêu cầu huỷ sau ngày charge**      | Email/chat               | Khách yêu cầu huỷ SAU khi bị charge → charge hợp lệ                   | Cao           |
| **Yêu cầu huỷ không đúng quy trình** | Email/chat               | Khách gửi email nhưng policy yêu cầu huỷ qua portal → chưa huỷ hợp lệ | Trung bình    |
| **Xác nhận huỷ chưa được gửi**       | Email system             | Không có "cancellation confirmation" email → chưa huỷ thành công      | Cao           |

---

## 3. Quy trình tự động thu thập bằng chứng

### 3.1 Flow tổng quan

```
+--------------------------------------------------------------+
|  TRIGGER: Dispute nhận về với reason SUBSCRIPTION_CANCELED     |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 1: Query đơn hàng bị dispute                           |
|  → order: name, lineItems (có sellingPlanAllocation?),        |
|    transactions, refunds                                       |
|  → Xác định: đây có phải đơn subscription không?              |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 2: Query Subscription Contract                          |
|  → status: ACTIVE hay CANCELLED?                              |
|  → createdAt, updatedAt, nextBillingDate                      |
|  → billingPolicy: interval, frequency                         |
|  → Lịch sử orders từ contract                                 |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 3: Kiểm tra trạng thái tại thời điểm charge            |
|  Contract vẫn ACTIVE khi charge?                               |
|  ├── CÓ  → Bằng chứng mạnh: khách chưa huỷ                   |
|  └── KHÔNG → Kiểm tra: huỷ TRƯỚC hay SAU charge?              |
|       ├── Huỷ SAU charge → Charge hợp lệ                      |
|       └── Huỷ TRƯỚC charge → Cần xem xét thêm                 |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 4: Thu thập chính sách & điều khoản                     |
|  → Cancellation policy (screenshot trang web)                  |
|  → Terms of Service                                            |
|  → Subscription terms hiển thị lúc checkout                    |
|  → Confirmation email gửi khi đăng ký                          |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 5: Thu thập lịch sử billing & sử dụng                   |
|  → Các đơn subscription trước đó (order history)               |
|  → Billing attempts                                            |
|  → Fulfillment/delivery cho mỗi chu kỳ                        |
|  → Access log (nếu sản phẩm digital)                           |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 6: Kiểm tra giao tiếp về huỷ                            |
|  → Khách có gửi yêu cầu huỷ không? (email/chat/ticket)        |
|  → Nếu có: gửi trước hay sau charge?                          |
|  → Có cancellation confirmation email không?                    |
+-----------------------------+--------------------------------+
                              |
                              v
+-----------------------------+--------------------------------+
|  BƯỚC 7: Map vào Dispute Evidence fields                       |
|  → Tự động tạo narrative (xem mục 4)                          |
|  → Review → Submit dispute evidence                            |
+-----------------------------+--------------------------------+
```

### 3.2 Mapping dữ liệu nguồn → Dispute Evidence fields

| Dispute Evidence Field         | Dữ liệu nguồn                                 | Chi tiết                                                                         |
| ------------------------------ | --------------------------------------------- | -------------------------------------------------------------------------------- |
| `customerEmailAddress`         | `order.email`                                 | Email khách hàng                                                                 |
| `customerFirstName`            | `order.billingAddress.firstName`              | Tên khách                                                                        |
| `customerLastName`             | `order.billingAddress.lastName`               | Họ khách                                                                         |
| `customerPurchaseIp`           | `order.clientIp`                              | IP lúc đăng ký subscription (đơn đầu tiên)                                       |
| `billingAddress`               | `order.billingAddress`                        | Địa chỉ thanh toán                                                               |
| `shippingAddress`              | `order.shippingAddress`                       | Địa chỉ giao hàng                                                                |
| `productDescription`           | `order.lineItems[]` + `sellingPlanAllocation` | Mô tả sản phẩm + tên plan subscription                                           |
| `cancellationPolicyDisclosure` | Nội dung chính sách huỷ                       | **QUYẾT ĐỊNH:** Text chính sách huỷ — cách huỷ, deadline, hậu quả                |
| `cancellationPolicyFile`       | Screenshot trang chính sách huỷ               | **QUYẾT ĐỊNH:** Screenshot rõ ràng từ website                                    |
| `cancellationRebuttal`         | Giải thích phản bác                           | **QUYẾT ĐỊNH:** Giải thích vì sao subscription chưa được huỷ hợp lệ              |
| `refundPolicyDisclosure`       | Nội dung chính sách hoàn tiền                 | Chính sách refund liên quan subscription                                         |
| `refundPolicyFile`             | Screenshot chính sách hoàn tiền               | File chính sách                                                                  |
| `refundRefusalExplanation`     | Giải thích từ chối refund                     | Vì sao không refund: subscription vẫn active, khách chưa huỷ                     |
| `accessActivityLog`            | Log truy cập/sử dụng                          | **RẤT MẠNH (sản phẩm digital):** Log cho thấy khách vẫn sử dụng dịch vụ          |
| `serviceDocumentationFile`     | Screenshot bằng chứng dịch vụ                 | Screenshot cho thấy dịch vụ đã được cung cấp (dashboard, account page)           |
| `customerCommunicationFile`    | Email/chat trao đổi                           | Email xác nhận đăng ký + bất kỳ trao đổi nào về huỷ                              |
| `uncategorizedText`            | Tự động tạo narrative                         | Tập trung vào: subscription status, policy, lịch sử billing (xem template mục 4) |
| `uncategorizedFile`            | Screenshot bổ sung                            | Subscription contract details, billing history, checkout page với ToS checkbox   |
| `fulfillments`                 | `order.fulfillments[]`                        | Tracking cho đơn bị dispute (nếu là sản phẩm vật lý)                             |
| `shippingDocumentationFile`    | Screenshot tracking                           | POD cho đơn bị dispute                                                           |

### 3.3 Logic xử lý các trường hợp đặc biệt

| Trường hợp                                              | Xử lý                                                                                                                                                |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Khách đã huỷ TRƯỚC ngày charge**                      | Tỉ lệ thắng rất thấp. Kiểm tra: (1) huỷ có đúng quy trình không? (2) có cancellation confirmation? Nếu hệ thống lỗi charge sau khi huỷ → nên refund. |
| **Khách huỷ SAU ngày charge**                           | Bằng chứng mạnh. Ghi rõ timeline: charge date → cancellation date. Charge hợp lệ vì subscription vẫn active.                                         |
| **Khách gửi email yêu cầu huỷ nhưng không dùng portal** | Tuỳ thuộc cancellation policy. Nếu policy yêu cầu huỷ qua portal → email không đủ → chưa huỷ hợp lệ. Nhưng cần có policy rõ ràng.                    |
| **Sản phẩm digital — khách vẫn truy cập**               | Bằng chứng cực mạnh. Export access log cho thấy khách vẫn dùng dịch vụ SAU ngày claim huỷ. Upload vào `accessActivityLog`.                           |
| **Sản phẩm vật lý — đã giao**                           | Giống PRODUCT_NOT_RECEIVED — có tracking + POD. Khách đã nhận hàng subscription.                                                                     |
| **Không có Shopify Subscription Contract**              | Merchant dùng app subscription bên thứ 3 → cần lấy dữ liệu từ app đó (export, screenshot). Không query được qua Shopify API.                         |
| **Khách chưa bao giờ yêu cầu huỷ**                      | Bằng chứng mạnh. Ghi rõ: "We have no record of a cancellation request from this customer through any channel."                                       |
| **Subscription trial đã hết**                           | Ghi rõ: trial terms, ngày hết trial, khách đã được thông báo trước, billing bắt đầu tự động sau trial.                                               |

---

## 4. Template Narrative cho SUBSCRIPTION_CANCELED

Sử dụng cho field `uncategorizedText`. **Lưu ý:** Narrative cho SUBSCRIPTION_CANCELED phải tập trung vào TRẠNG THÁI SUBSCRIPTION + CHÍNH SÁCH HUỶ + LỊCH SỬ BILLING.

### Biến thể A: Subscription vẫn ACTIVE, khách chưa huỷ

```
This dispute claims the subscription was canceled for order
#[order_name], charged on [charge_date] for [charge_amount].

SUBSCRIPTION STATUS:
- Subscription ID: [contract_id]
- Plan: [plan_name] ([billing_interval])
- Created on: [subscription_createdAt]
- Status at time of charge: ACTIVE
- Status currently: [current_status]
- The subscription was NOT canceled prior to the charge date
  of [charge_date].

SUBSCRIPTION TERMS:
- The customer subscribed to [plan_name] on [subscription_createdAt].
- Billing frequency: [interval] (every [intervalCount] [interval])
- Price per cycle: [price_per_cycle]
- The customer agreed to these terms at checkout.
[IF has_tos_checkbox]
- Terms of Service were presented and accepted at checkout
  (screenshot attached).
[END IF]

BILLING HISTORY:
The customer has been successfully billed for [X] cycles
without dispute:
[foreach subscription_order]
- [order_name] — [order_date] — [order_amount] — [status]
[end foreach]
- This consistent billing history shows the customer was aware
  of and accepted the recurring charges.

[IF product_physical]
DELIVERY CONFIRMATION:
- The subscription order #[order_name] was fulfilled on
  [fulfillment_date] via [carrier] with tracking [tracking_number].
- Delivery status: [delivery_status]
[END IF]

[IF product_digital]
SERVICE ACCESS:
- The customer's account remained active and was accessed
  on the following dates after the charge:
  [foreach access_log_entry]
  - [date]: [activity_description]
  [end foreach]
- This confirms the customer continued to use the service
  after the charge date.
[END IF]

CANCELLATION POLICY:
- Our cancellation policy (attached) clearly states:
  "[cancellation_policy_summary]"
- The customer can cancel at any time by [cancellation_method].
- We have NO record of a cancellation request from this customer
  through any of our supported channels (portal, email, chat)
  prior to this dispute.

[IF no_cancellation_request]
NO CANCELLATION REQUEST:
- We have searched all communication channels (email, chat,
  support tickets) and found no cancellation request from
  [customer_email] prior to [charge_date].
- No cancellation confirmation email was sent because no
  cancellation was initiated.
[END IF]

CONCLUSION:
The subscription was active and had not been canceled at the
time of the disputed charge on [charge_date]. The customer
agreed to the subscription terms at checkout, has been billed
successfully for [X] previous cycles, and
[received the product / continued using the service].
Our cancellation policy is clearly posted and the customer
did not follow the cancellation process prior to being charged.
We respectfully request this dispute be resolved in our favor.
```

### Biến thể B: Khách huỷ SAU ngày charge

```
This dispute claims the subscription was canceled for order
#[order_name], charged on [charge_date].

TIMELINE:
- Subscription created: [subscription_createdAt]
- Charge date (disputed): [charge_date]
- Cancellation date: [cancellation_date]
- The cancellation occurred [X days] AFTER the charge date.

At the time of the charge on [charge_date], the subscription
was ACTIVE. The customer only canceled on [cancellation_date],
which is after the billing cycle had already been processed.

CANCELLATION POLICY:
- Our policy states: "[policy_quote]"
- Cancellations take effect at the end of the current billing
  cycle. Charges already processed are not refundable.
- The customer was informed of this policy at checkout
  (screenshot attached).

[rest of evidence as in Variant A]

CONCLUSION:
The charge on [charge_date] was processed while the subscription
was still active. The customer canceled on [cancellation_date],
[X days] after the charge. Per our cancellation policy, the
charge is valid. We respectfully request this dispute be
resolved in our favor.
```

### Biến thể C: Khách yêu cầu huỷ không đúng quy trình

```
This dispute claims the subscription was canceled for order
#[order_name].

CANCELLATION REQUEST REVIEW:
- We received a [email/message] from the customer on [date]
  requesting cancellation.
- However, our cancellation policy requires customers to cancel
  through [required_method — e.g., "the account portal at
  [URL]" or "by clicking the cancellation link in their
  subscription management page"].
- The customer's [email/message] did not constitute a valid
  cancellation per our published policy.
- We responded to the customer on [response_date] with
  instructions on how to properly cancel (attached).

CANCELLATION POLICY:
- Our cancellation policy (attached) clearly states:
  "[cancellation_method_quote]"
- This policy was presented to the customer at checkout.

[rest of evidence]

CONCLUSION:
While the customer expressed intent to cancel, the cancellation
was not completed through the required process as outlined in
our clearly published cancellation policy. The subscription
remained active at the time of charge. We respectfully request
this dispute be resolved in our favor.
```

---

## 5. Checklist trước khi Submit (SUBSCRIPTION_CANCELED)

```
BẰNG CHỨNG TRẠNG THÁI SUBSCRIPTION (ưu tiên cao nhất):
[ ] Subscription contract status tại thời điểm charge (ACTIVE?)
[ ] Subscription createdAt — ngày tạo
[ ] Charge date vs cancellation date (nếu đã huỷ)
[ ] Billing policy: frequency, interval
[ ] Next billing date tại thời điểm charge

BẰNG CHỨNG CHÍNH SÁCH (QUYẾT ĐỊNH):
[ ] cancellationPolicyDisclosure — text chính sách huỷ
[ ] cancellationPolicyFile — screenshot trang chính sách huỷ
[ ] cancellationRebuttal — giải thích phản bác lý do huỷ
[ ] Terms of Service screenshot (checkout page với checkbox)
[ ] Subscription terms hiển thị lúc đăng ký/checkout
[ ] Confirmation email khi đăng ký subscription

BẰNG CHỨNG LỊCH SỬ BILLING:
[ ] Danh sách các đơn subscription trước đó (order history)
[ ] Số chu kỳ đã charge thành công mà không có dispute
[ ] Billing attempts history

BẰNG CHỨNG SỬ DỤNG DỊCH VỤ:
[ ] accessActivityLog — log truy cập (sản phẩm digital)
[ ] serviceDocumentationFile — screenshot dịch vụ đã cung cấp
[ ] Fulfillment + tracking (sản phẩm vật lý)
[ ] Screenshot account/dashboard khách hàng (nếu applicable)

BẰNG CHỨNG GIAO TIẾP:
[ ] Không có yêu cầu huỷ → ghi rõ "no record found"
[ ] Có yêu cầu huỷ → ghi rõ thời gian (trước/sau charge)
[ ] customerCommunicationFile — toàn bộ email/chat trao đổi
[ ] Cancellation confirmation email (nếu có) — ngày gửi

BẰNG CHỨNG BỔ SUNG:
[ ] customerEmailAddress
[ ] customerPurchaseIp
[ ] billingAddress + shippingAddress
[ ] productDescription — mô tả sản phẩm subscription
[ ] refundPolicyDisclosure + refundPolicyFile
[ ] refundRefusalExplanation — lý do từ chối refund
[ ] uncategorizedText — narrative tổng hợp (dùng template mục 4)
[ ] uncategorizedFile — screenshot subscription contract, billing history

KIỂM TRA CUỐI:
[ ] Narrative tập trung vào: status subscription + policy + lịch sử
[ ] Timeline rõ ràng: tạo → billing → (huỷ?) → dispute
[ ] Tất cả file upload rõ nét, đúng định dạng
[ ] Còn trước deadline ít nhất 2-3 ngày
[ ] Chỉ submit 1 lần duy nhất — kiểm tra kỹ
```

---

## 6. Xếp hạng bằng chứng theo sức mạnh (cho SUBSCRIPTION_CANCELED)

| Hạng  | Bằng chứng                                                                            | Tác động                                           |
| ----- | ------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **S** | Access log cho thấy khách vẫn sử dụng dịch vụ sau ngày claim huỷ                      | Chứng minh trực tiếp khách vẫn dùng, chưa huỷ thật |
| **S** | Subscription status ACTIVE + khách chưa gửi yêu cầu huỷ + cancellation policy rõ ràng | Bộ bằng chứng đầy đủ nhất                          |
| **A** | Cancellation policy rõ ràng + ToS checkbox tại checkout + confirmation email          | Chứng minh khách đã đồng ý terms                   |
| **A** | Lịch sử billing X chu kỳ thành công không dispute + delivery mỗi chu kỳ               | Mô hình sử dụng nhất quán                          |
| **A** | Khách huỷ SAU ngày charge + timeline rõ ràng                                          | Charge hợp lệ theo thời gian                       |
| **B** | Khách yêu cầu huỷ không đúng quy trình + hướng dẫn đã gửi                             | Tuỳ thuộc reviewer đánh giá policy                 |
| **B** | Chỉ có cancellation policy, không có bằng chứng khách đã đồng ý                       | Thiếu phần quan trọng                              |
| **C** | Chỉ có narrative giải thích, thiếu policy + screenshot                                | Rất yếu                                            |
| **D** | Không có cancellation policy                                                          | Gần như không thể thắng                            |

---

## 7. Lưu ý đặc biệt cho Shopify Subscriptions

### 7.1 Selling Plans vs Subscription Contracts

- **Selling Plan**: Cấu hình trên sản phẩm (tần suất, giảm giá, tên plan). Kiểm tra qua `lineItems[].sellingPlanAllocation`.
- **Subscription Contract**: Hợp đồng thực tế giữa store và khách. Chứa trạng thái, lịch sử billing, payment method.
- Cần CẢ HAI để chứng minh đầy đủ.

### 7.2 App Subscription bên thứ 3

Nếu merchant dùng app subscription bên thứ 3 (ReCharge, Bold Subscriptions, Loop...) thay vì Shopify native:

- Không query được Subscription Contract qua Shopify API
- Cần export dữ liệu từ app: subscription status, billing history, cancellation log
- Screenshot dashboard app làm bằng chứng
- Lấy email xác nhận từ app (subscription created, billing confirmation)

### 7.3 Trial Period

Nếu subscription có trial:

- Ghi rõ: trial start date, trial end date, billing start date
- Screenshot trial terms hiển thị cho khách
- Email thông báo trial sắp hết (nếu có)
- Bằng chứng khách đã được thông báo trước khi billing bắt đầu

---

## 8. Tham khảo API

| Object                         | URL                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Order                          | https://shopify.dev/docs/api/admin-graphql/latest/objects/Order                          |
| SubscriptionContract           | https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionContract           |
| SubscriptionBillingAttempt     | https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionBillingAttempt     |
| SubscriptionBillingPolicy      | https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionBillingPolicy      |
| SellingPlanAllocation          | https://shopify.dev/docs/api/admin-graphql/latest/objects/SellingPlanAllocation          |
| ShopifyPaymentsDisputeEvidence | https://shopify.dev/docs/api/admin-graphql/latest/objects/ShopifyPaymentsDisputeEvidence |
| Customer                       | https://shopify.dev/docs/api/admin-graphql/latest/objects/Customer                       |

---

## Liên kết tài liệu liên quan

- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — Tín hiệu phát hiện nguy cơ dispute
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Hướng dẫn thắng dispute tổng quát (5 Phase, template, checklist)
- [dispute-product-not-received.md](./dispute-product-not-received.md) — Data mapping cho mã lỗi PRODUCT_NOT_RECEIVED
- [dispute-fraudulent.md](./dispute-fraudulent.md) — Data mapping cho mã lỗi FRAUDULENT
- [dispute-duplicate.md](./dispute-duplicate.md) — Data mapping cho mã lỗi DUPLICATE
- [dispute-unrecognized.md](./dispute-unrecognized.md) — Data mapping cho mã lỗi UNRECOGNIZED
