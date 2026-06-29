# Plan: Dispute Protection — PayPal & Stripe (Direct)

> Mở rộng từ [plan-dispute-protection.md](./plan-dispute-protection.md) (Shopify Payments). File này cover PayPal và Stripe direct — 2 payment gateway phổ biến nhất ngoài Shopify Payments.

---

## Tổng quan 3 Payment Providers

### So sánh kiến trúc dispute

|                             | Shopify Payments                     | PayPal                                                                              | Stripe (Direct)                                                             |
| --------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **Processor phía sau**      | Stripe (do Shopify quản lý)          | PayPal                                                                              | Stripe (merchant tự quản lý)                                                |
| **Dispute API**             | `ShopifyPaymentsDispute` (GraphQL)   | PayPal Disputes API v1 (REST)                                                       | Stripe Disputes API (REST)                                                  |
| **Webhook dispute**         | `disputes/create`, `disputes/update` | `CUSTOMER.DISPUTE.CREATED`, `CUSTOMER.DISPUTE.UPDATED`, `CUSTOMER.DISPUTE.RESOLVED` | `charge.dispute.created`, `charge.dispute.updated`, `charge.dispute.closed` |
| **Submit evidence qua API** | `disputeEvidenceUpdate` mutation     | `POST /v1/customer/disputes/{id}/provide-evidence`                                  | `POST /v1/disputes/{id}` (update with evidence)                             |
| **Wallets bao gồm**         | Apple Pay, Google Pay, Shop Pay      | PayPal balance, Venmo, PayPal Credit                                                | Apple Pay, Google Pay, Link                                                 |
| **Quản lý trên**            | Shopify Admin                        | PayPal Resolution Center                                                            | Stripe Dashboard                                                            |
| **Phí chargeback**          | $15 USD                              | $20 USD (cố định, hoàn nếu thắng)                                                   | $15 USD (hoàn nếu thắng)                                                    |
| **Deadline phản hồi**       | 7-21 ngày                            | 10-30 ngày (tuỳ loại)                                                               | 7-21 ngày                                                                   |

### Flow dispute khác nhau

```
SHOPIFY PAYMENTS:
  Dispute → NEEDS_RESPONSE → Submit Evidence → UNDER_REVIEW → WON/LOST
  (Đơn giản, 1 bước submit)

PAYPAL (phức tạp hơn — 3 giai đoạn):
  Inquiry → Merchant phản hồi hoặc Offer refund
     ├── Giải quyết → Đóng
     └── Không giải quyết → Khách escalate lên Claim
  Claim → PayPal yêu cầu evidence → Submit evidence
     ├── PayPal quyết định → WON/LOST
     └── Chargeback (nếu khách dùng thẻ qua PayPal)
  Chargeback → Giống bank chargeback, qua card network

STRIPE (DIRECT):
  Dispute → needs_response → Submit Evidence → under_review → won/lost
  (Tương tự Shopify Payments vì cùng dùng Stripe engine)
  + Có thêm: warning_needs_response, warning_under_review, warning_closed
    (Early Fraud Warning — cảnh báo sớm, chưa phải dispute chính thức)
```

---

## PHẦN 1: PAYPAL DISPUTES

### 1.1 PayPal Dispute Types & Reasons

**3 loại dispute trên PayPal:**

| Type         | Mô tả                                                  | Flow                                                                     |
| ------------ | ------------------------------------------------------ | ------------------------------------------------------------------------ |
| `INQUIRY`    | Khách hỏi thăm — chưa chính thức                       | Merchant có thể liên hệ khách trực tiếp, offer refund, hoặc provide info |
| `CLAIM`      | Khách escalate lên PayPal — PayPal quyết định          | Phải submit evidence qua API, PayPal review và quyết định                |
| `CHARGEBACK` | Khách dùng thẻ qua PayPal rồi chargeback qua ngân hàng | Giống bank chargeback, xử lý qua card network                            |

**Reasons trên PayPal:**

| PayPal Reason                             | Tương đương Shopify     | Mô tả                              |
| ----------------------------------------- | ----------------------- | ---------------------------------- |
| `MERCHANDISE_OR_SERVICE_NOT_RECEIVED`     | `PRODUCT_NOT_RECEIVED`  | Chưa nhận hàng/dịch vụ             |
| `MERCHANDISE_OR_SERVICE_NOT_AS_DESCRIBED` | (không có trên Shopify) | Hàng không đúng mô tả              |
| `UNAUTHORIZED`                            | `FRAUDULENT`            | Giao dịch trái phép                |
| `CREDIT_NOT_PROCESSED`                    | (không có trên Shopify) | Đã trả hàng nhưng chưa nhận refund |
| `DUPLICATE_TRANSACTION`                   | `DUPLICATE`             | Bị charge trùng                    |
| `INCORRECT_AMOUNT`                        | (không có trên Shopify) | Số tiền sai                        |
| `BILLING_DISPUTE`                         | `SUBSCRIPTION_CANCELED` | Tranh chấp billing/subscription    |

**Lưu ý:** PayPal có thêm reason `MERCHANDISE_OR_SERVICE_NOT_AS_DESCRIBED` và `CREDIT_NOT_PROCESSED` mà Shopify không có. Cần form/template riêng cho 2 reason này.

### 1.2 PayPal API Integration

**Base URL:** `https://api-m.paypal.com` (production) / `https://api-m.sandbox.paypal.com` (sandbox)

**Authentication:** OAuth 2.0 Client Credentials

```
POST /v1/oauth2/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic {base64(client_id:secret)}

grant_type=client_credentials
```

**Webhooks đăng ký:**

| Event                       | Mô tả                               | Action                         |
| --------------------------- | ----------------------------------- | ------------------------------ |
| `CUSTOMER.DISPUTE.CREATED`  | Dispute mới tạo                     | Tạo record + notification      |
| `CUSTOMER.DISPUTE.UPDATED`  | Dispute cập nhật (status, messages) | Sync status                    |
| `CUSTOMER.DISPUTE.RESOLVED` | Dispute kết thúc                    | Ghi analytics, đăng ký cleanup |

**Query dispute chi tiết:**

```
GET /v1/customer/disputes/{dispute_id}
Authorization: Bearer {access_token}
```

Response chính:

```json
{
  "dispute_id": "PP-D-12345",
  "create_time": "2026-05-20T10:00:00Z",
  "update_time": "2026-05-20T10:00:00Z",
  "status": "WAITING_FOR_SELLER_RESPONSE",
  "reason": "MERCHANDISE_OR_SERVICE_NOT_RECEIVED",
  "dispute_amount": {
    "currency_code": "USD",
    "value": "150.00"
  },
  "dispute_life_cycle_stage": "INQUIRY",
  "dispute_channel": "INTERNAL",
  "seller_response_due_date": "2026-06-10T10:00:00Z",
  "buyer": {
    "name": "John Doe",
    "email": "john@example.com"
  },
  "disputed_transactions": [
    {
      "seller_transaction_id": "TXN-123",
      "buyer_transaction_id": "BTN-456",
      "create_time": "2026-05-10T10:00:00Z",
      "transaction_status": "COMPLETED",
      "gross_amount": { "currency_code": "USD", "value": "150.00" }
    }
  ],
  "messages": [
    {
      "posted_by": "BUYER",
      "content": "I never received my order",
      "time_posted": "2026-05-20T10:00:00Z"
    }
  ],
  "extensions": {
    "merchandize_dispute_properties": {
      "issue_type": "PRODUCT",
      "service_details": { "sub_reasons": ["INCOMPLETE_ORDER"] }
    }
  }
}
```

**Submit evidence:**

```
POST /v1/customer/disputes/{dispute_id}/provide-evidence
Authorization: Bearer {access_token}
Content-Type: multipart/form-data

Parts:
  input: (JSON) evidence metadata
  evidence_file: (binary) file bằng chứng
```

Evidence input JSON:

```json
{
  "evidence_type": "PROOF_OF_FULFILLMENT",
  "evidence_info": {
    "tracking_info": [
      {
        "carrier_name": "UPS",
        "tracking_number": "1Z999AA10123456784",
        "tracking_url": "https://ups.com/track?tracknum=...",
        "carrier_name_other": ""
      }
    ],
    "refund_ids": []
  },
  "notes": "Order was fulfilled and delivered on 2026-05-15..."
}
```

**Evidence types PayPal hỗ trợ:**

| Evidence Type                        | Mô tả                            | Dùng cho reason                             |
| ------------------------------------ | -------------------------------- | ------------------------------------------- |
| `PROOF_OF_FULFILLMENT`               | Tracking + delivery proof        | MERCHANDISE_NOT_RECEIVED                    |
| `PROOF_OF_FULFILLMENT_DIGITAL_GOODS` | Bằng chứng giao sản phẩm digital | MERCHANDISE_NOT_RECEIVED (digital)          |
| `PROOF_OF_REFUND`                    | Đã refund                        | DUPLICATE_TRANSACTION, CREDIT_NOT_PROCESSED |
| `PROOF_OF_DELIVERY_SIGNATURE`        | Chữ ký giao hàng                 | MERCHANDISE_NOT_RECEIVED                    |
| `PROOF_OF_RETURN_DELIVERY`           | Bằng chứng khách chưa trả hàng   | CREDIT_NOT_PROCESSED                        |
| `OTHER`                              | Bằng chứng khác                  | Tất cả                                      |

**PayPal Actions (ngoài submit evidence):**

| Action       | API                                            | Mô tả                                |
| ------------ | ---------------------------------------------- | ------------------------------------ |
| Accept Claim | `POST /v1/customer/disputes/{id}/accept-claim` | Chấp nhận thua, refund cho khách     |
| Send Message | `POST /v1/customer/disputes/{id}/send-message` | Gửi tin nhắn cho khách (chỉ INQUIRY) |
| Make Offer   | `POST /v1/customer/disputes/{id}/make-offer`   | Offer partial/full refund            |
| Escalate     | `POST /v1/customer/disputes/{id}/escalate`     | Khách escalate INQUIRY → CLAIM       |
| Appeal       | `POST /v1/customer/disputes/{id}/appeal`       | Merchant appeal kết quả (nếu thua)   |

### 1.3 PayPal Dispute Status Flow

```
OPEN
  → WAITING_FOR_BUYER_RESPONSE     Chờ khách phản hồi
  → WAITING_FOR_SELLER_RESPONSE    Chờ merchant phản hồi (CẦN HÀNH ĐỘNG)
  → UNDER_REVIEW                   PayPal đang xem xét
  → RESOLVED                       Đã giải quyết (thắng hoặc thua)

Kết quả (trong dispute.outcome):
  outcome.outcome_code:
    RESOLVED_BUYER_FAVOUR           Khách thắng (merchant thua)
    RESOLVED_SELLER_FAVOUR          Merchant thắng
    RESOLVED_WITH_PAYOUT            Đã refund/partial refund
    CANCELED_BY_BUYER               Khách tự cancel dispute
    ACCEPTED                        Merchant chấp nhận thua
```

### 1.4 Mapping PayPal → DB Schema

**Bảng `dispute_records` — thêm cột cho PayPal:**

```sql
-- Thêm vào dispute_records:
  payment_provider              ENUM('SHOPIFY_PAYMENTS', 'PAYPAL', 'STRIPE') NOT NULL,

  -- PayPal-specific fields
  paypal_dispute_id             VARCHAR(255),        -- PP-D-12345
  paypal_transaction_id         VARCHAR(255),        -- Seller transaction ID
  paypal_life_cycle_stage       VARCHAR(50),         -- INQUIRY, CHARGEBACK, PRE_ARBITRATION
  paypal_outcome_code           VARCHAR(50),         -- RESOLVED_BUYER_FAVOUR, RESOLVED_SELLER_FAVOUR...

  -- Stripe-specific fields (xem Phần 2)
  stripe_dispute_id             VARCHAR(255),        -- dp_xxx
  stripe_charge_id              VARCHAR(255),        -- ch_xxx
  stripe_payment_intent_id      VARCHAR(255),        -- pi_xxx
```

**Bảng `dispute_evidence_drafts` — thêm draft fields cho PayPal-specific evidence:**

```sql
  -- PayPal-specific draft fields
  draft_paypal_tracking_info    JSON,           -- [{carrier, tracking_number, tracking_url}]
  draft_paypal_messages         JSON,           -- Tin nhắn trao đổi với khách qua PayPal
  draft_item_description        JSON,           -- Mô tả chi tiết hàng hoá (PayPal format)
  paypal_evidence_type          VARCHAR(50),    -- PROOF_OF_FULFILLMENT, PROOF_OF_REFUND...
  paypal_notes                  TEXT,           -- Ghi chú cho PayPal reviewer
```

---

## PHẦN 2: STRIPE DISPUTES (Direct)

### 2.1 Stripe Dispute — Khi nào merchant dùng Stripe direct?

Merchant dùng Stripe direct (không qua Shopify Payments) khi:

- Custom checkout (headless commerce)
- Shopify Plus với Stripe custom integration
- Multi-platform (bán trên nhiều nền tảng, dùng chung 1 Stripe account)

**Lưu ý:** Nếu merchant dùng Shopify Payments (powered by Stripe), dispute đã được xử lý qua Shopify API — KHÔNG cần dùng Stripe API trực tiếp.

### 2.2 Stripe Dispute Types & Reasons

**Stripe dispute reasons:**

| Stripe Reason           | Tương đương Shopify     | Tương đương PayPal         | Mô tả                    |
| ----------------------- | ----------------------- | -------------------------- | ------------------------ |
| `fraudulent`            | `FRAUDULENT`            | `UNAUTHORIZED`             | Giao dịch trái phép      |
| `unrecognized`          | `UNRECOGNIZED`          | `UNAUTHORIZED`             | Không nhận ra giao dịch  |
| `product_not_received`  | `PRODUCT_NOT_RECEIVED`  | `MERCHANDISE_NOT_RECEIVED` | Chưa nhận hàng           |
| `duplicate`             | `DUPLICATE`             | `DUPLICATE_TRANSACTION`    | Charge trùng             |
| `subscription_canceled` | `SUBSCRIPTION_CANCELED` | `BILLING_DISPUTE`          | Đã huỷ subscription      |
| `product_unacceptable`  | (không có)              | `NOT_AS_DESCRIBED`         | Hàng không đúng mô tả    |
| `credit_not_processed`  | (không có)              | `CREDIT_NOT_PROCESSED`     | Đã trả hàng, chưa refund |
| `general`               | (không có)              | (không có)                 | Không phân loại          |

**Stripe dispute statuses:**

| Status                   | Mô tả                                                 | Action                  |
| ------------------------ | ----------------------------------------------------- | ----------------------- |
| `warning_needs_response` | Early Fraud Warning — cảnh báo sớm, chưa phải dispute | Chuẩn bị evidence phòng |
| `warning_under_review`   | EFW đang review                                       | Chờ                     |
| `warning_closed`         | EFW đóng                                              | Không cần action        |
| `needs_response`         | Dispute chính thức — cần submit evidence              | **HÀNH ĐỘNG NGAY**      |
| `under_review`           | Đang review bởi card network                          | Chờ                     |
| `charge_refunded`        | Merchant đã refund                                    | Dispute đóng            |
| `won`                    | Merchant thắng                                        | Analytics               |
| `lost`                   | Merchant thua                                         | Analytics               |

**Early Fraud Warning (EFW)** — Tính năng đặc biệt của Stripe:

- Stripe nhận cảnh báo sớm từ card network (Visa TC40, Mastercard SAFE)
- CHƯA phải dispute chính thức, tiền CHƯA bị rút
- Merchant có cơ hội refund proactively trước khi thành dispute chính thức
- Nếu refund ở giai đoạn này → KHÔNG bị phí chargeback

### 2.3 Stripe API Integration

**Base URL:** `https://api.stripe.com`

**Authentication:** API Key (Bearer token)

```
Authorization: Bearer sk_live_xxx
```

**Webhooks đăng ký:**

| Event                               | Mô tả                    | Action                        |
| ----------------------------------- | ------------------------ | ----------------------------- |
| `charge.dispute.created`            | Dispute mới              | Tạo record + notification     |
| `charge.dispute.updated`            | Dispute cập nhật         | Sync status + evidence_due_by |
| `charge.dispute.closed`             | Dispute đóng (won/lost)  | Ghi analytics, cleanup        |
| `charge.dispute.funds_withdrawn`    | Tiền bị rút (chargeback) | Update record                 |
| `charge.dispute.funds_reinstated`   | Tiền trả lại (thắng)     | Update record                 |
| `radar.early_fraud_warning.created` | Early Fraud Warning      | Cảnh báo merchant             |

**Query dispute chi tiết:**

```
GET /v1/disputes/{dispute_id}
Authorization: Bearer sk_live_xxx
```

Response chính:

```json
{
  "id": "dp_xxx",
  "object": "dispute",
  "amount": 15000,
  "currency": "usd",
  "status": "needs_response",
  "reason": "product_not_received",
  "charge": "ch_xxx",
  "payment_intent": "pi_xxx",
  "created": 1716200000,
  "evidence_due_by": 1717200000,
  "is_charge_refundable": false,
  "evidence": {
    "customer_name": "John Doe",
    "customer_email_address": "john@example.com",
    "customer_purchase_ip": "192.168.1.1",
    "billing_address": "123 Main St",
    "shipping_address": "123 Main St",
    "shipping_carrier": "UPS",
    "shipping_tracking_number": "1Z999AA10123456784",
    "product_description": "Blue Cotton T-Shirt",
    "uncategorized_text": "",
    "access_activity_log": "",
    "cancellation_policy": "",
    "cancellation_rebuttal": "",
    "refund_policy": "",
    "refund_refusal_explanation": "",
    "customer_communication": null,
    "shipping_documentation": null,
    "uncategorized_file": null,
    "service_documentation": null,
    "cancellation_policy_disclosure": null,
    "refund_policy_disclosure": null
  },
  "evidence_details": {
    "due_by": 1717200000,
    "has_evidence": false,
    "past_due": false,
    "submission_count": 0
  },
  "metadata": {}
}
```

**Submit evidence:**

```
POST /v1/disputes/{dispute_id}
Authorization: Bearer sk_live_xxx
Content-Type: application/x-www-form-urlencoded

evidence[customer_name]=John+Doe
evidence[customer_email_address]=john@example.com
evidence[shipping_carrier]=UPS
evidence[shipping_tracking_number]=1Z999AA10123456784
evidence[uncategorized_text]=This+order+was+delivered...
evidence[shipping_documentation]=file_xxx
submit=true
```

**Upload file (trước khi submit evidence):**

```
POST /v1/files
Authorization: Bearer sk_live_xxx
Content-Type: multipart/form-data

purpose=dispute_evidence
file=@screenshot.png
```

### 2.4 Stripe Evidence Fields — So sánh với Shopify

**Stripe evidence fields GẦN NHƯ GIỐNG Shopify** (vì Shopify Payments dùng Stripe):

| Stripe Evidence Field            | Shopify Evidence Field                   | Giống?                                                    |
| -------------------------------- | ---------------------------------------- | --------------------------------------------------------- |
| `customer_name`                  | `customerFirstName` + `customerLastName` | Tương tự (Stripe gộp, Shopify tách)                       |
| `customer_email_address`         | `customerEmailAddress`                   | Giống                                                     |
| `customer_purchase_ip`           | `customerPurchaseIp`                     | Giống                                                     |
| `billing_address`                | `billingAddress`                         | Tương tự (Stripe = string, Shopify = MailingAddressInput) |
| `shipping_address`               | `shippingAddress`                        | Tương tự                                                  |
| `shipping_carrier`               | (trong `fulfillments`)                   | Khác format                                               |
| `shipping_tracking_number`       | (trong `fulfillments`)                   | Khác format                                               |
| `shipping_date`                  | (trong `fulfillments`)                   | Khác format                                               |
| `product_description`            | `productDescription`                     | Giống                                                     |
| `uncategorized_text`             | `uncategorizedText`                      | Giống                                                     |
| `access_activity_log`            | `accessActivityLog`                      | Giống                                                     |
| `cancellation_policy`            | `cancellationPolicyDisclosure`           | Giống                                                     |
| `cancellation_policy_disclosure` | `cancellationPolicyFile`                 | Tương tự                                                  |
| `cancellation_rebuttal`          | `cancellationRebuttal`                   | Giống                                                     |
| `refund_policy`                  | `refundPolicyDisclosure`                 | Giống                                                     |
| `refund_policy_disclosure`       | `refundPolicyFile`                       | Tương tự                                                  |
| `refund_refusal_explanation`     | `refundRefusalExplanation`               | Giống                                                     |
| `customer_communication`         | `customerCommunicationFile`              | Giống                                                     |
| `shipping_documentation`         | `shippingDocumentationFile`              | Giống                                                     |
| `uncategorized_file`             | `uncategorizedFile`                      | Giống                                                     |
| `service_documentation`          | `serviceDocumentationFile`               | Giống                                                     |
| `duplicate_charge_id`            | (không có)                               | Stripe có, Shopify không                                  |
| `duplicate_charge_explanation`   | (không có)                               | Stripe có, Shopify không                                  |
| `duplicate_charge_documentation` | (không có)                               | Stripe có, Shopify không                                  |

**Kết luận:** Stripe evidence gần như 1:1 với Shopify evidence. Draft data trong DB có thể **dùng chung**, chỉ khác ở bước submit (Shopify GraphQL mutation vs Stripe REST API).

### 2.5 Mapping Stripe → DB Schema

```sql
-- Thêm vào dispute_records (đã có ở phần PayPal):
  stripe_dispute_id             VARCHAR(255),        -- dp_xxx
  stripe_charge_id              VARCHAR(255),        -- ch_xxx
  stripe_payment_intent_id      VARCHAR(255),        -- pi_xxx
  stripe_is_early_warning       BOOLEAN DEFAULT FALSE, -- Early Fraud Warning?
```

**Stripe-specific draft fields:**

```sql
  -- Stripe-specific (DUPLICATE reason)
  stripe_duplicate_charge_id    VARCHAR(255),        -- charge ID của giao dịch "trùng"
  draft_duplicate_explanation   TEXT,                 -- Giải thích duplicate
  draft_duplicate_documentation JSON,                 -- Screenshot chứng minh
```

---

## PHẦN 3: KIẾN TRÚC TÍCH HỢP ĐA PROVIDER

### 3.1 Kiến trúc Provider Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                     DISPUTE SERVICE (Unified)                    │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ DisputeProviderInterface                                  │  │
│  │                                                           │  │
│  │ + receiveWebhook(payload): DisputeRecord                  │  │
│  │ + fetchDisputeDetails(id): DisputeDetail                  │  │
│  │ + submitEvidence(draft): SubmitResult                     │  │
│  │ + acceptDispute(id): void                                 │  │
│  │ + getEvidenceFields(): FieldDefinition[]                  │  │
│  └───────────────┬───────────────────────────────────────────┘  │
│                   │                                             │
│       ┌───────────┼───────────────┐                             │
│       │           │               │                             │
│       ▼           ▼               ▼                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                        │
│  │ Shopify  │ │ PayPal   │ │ Stripe   │                        │
│  │ Provider │ │ Provider │ │ Provider │                        │
│  │          │ │          │ │          │                        │
│  │ GraphQL  │ │ REST v1  │ │ REST v1  │                        │
│  │ Mutation │ │ OAuth2   │ │ API Key  │                        │
│  └──────────┘ └──────────┘ └──────────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Cập nhật DB Schema cho đa provider

**`dispute_records` — thêm cột provider + provider-specific IDs:**

```sql
ALTER TABLE dispute_records ADD COLUMN
  payment_provider              ENUM('SHOPIFY_PAYMENTS', 'PAYPAL', 'STRIPE') NOT NULL DEFAULT 'SHOPIFY_PAYMENTS',

  -- PayPal-specific
  paypal_dispute_id             VARCHAR(255),
  paypal_transaction_id         VARCHAR(255),
  paypal_life_cycle_stage       VARCHAR(50),
  paypal_outcome_code           VARCHAR(50),

  -- Stripe-specific
  stripe_dispute_id             VARCHAR(255),
  stripe_charge_id              VARCHAR(255),
  stripe_payment_intent_id      VARCHAR(255),
  stripe_is_early_warning       BOOLEAN DEFAULT FALSE;
```

**`dispute_records` — mở rộng reason ENUM:**

```sql
-- Thêm reasons chỉ có trên PayPal/Stripe
ALTER TABLE dispute_records MODIFY COLUMN reason ENUM(
  -- Shopify + PayPal + Stripe (chung)
  'FRAUDULENT',
  'UNRECOGNIZED',
  'PRODUCT_NOT_RECEIVED',
  'DUPLICATE',
  'SUBSCRIPTION_CANCELED',
  -- PayPal / Stripe only
  'PRODUCT_NOT_AS_DESCRIBED',     -- Hàng không đúng mô tả
  'CREDIT_NOT_PROCESSED',         -- Đã trả hàng, chưa nhận refund
  'INCORRECT_AMOUNT',             -- Số tiền sai (PayPal)
  'GENERAL'                       -- Không phân loại (Stripe)
);
```

**`dispute_evidence_drafts` — thêm draft fields cho provider-specific:**

```sql
  -- PayPal-specific
  draft_paypal_tracking_info    JSON,
  draft_paypal_messages         JSON,
  paypal_evidence_type          VARCHAR(50),
  paypal_notes                  TEXT,

  -- Stripe-specific (DUPLICATE reason)
  stripe_duplicate_charge_id    VARCHAR(255),
  draft_duplicate_explanation   TEXT,
  draft_duplicate_documentation JSON,

  -- NOT_AS_DESCRIBED (PayPal + Stripe, không có trên Shopify)
  draft_product_comparison      JSON,           -- Ảnh so sánh: mô tả vs thực tế
  draft_quality_proof           JSON,           -- Bằng chứng chất lượng sản phẩm
```

**`shop_dispute_settings` — thêm config cho mỗi provider:**

```sql
ALTER TABLE shop_dispute_settings ADD COLUMN
  paypal_enabled                BOOLEAN DEFAULT FALSE,
  paypal_client_id              VARCHAR(255),        -- Encrypted
  paypal_client_secret          VARCHAR(255),        -- Encrypted
  paypal_webhook_id             VARCHAR(255),
  stripe_enabled                BOOLEAN DEFAULT FALSE,
  stripe_api_key                VARCHAR(255),        -- Encrypted
  stripe_webhook_secret         VARCHAR(255);        -- Encrypted
```

### 3.3 Webhook Endpoints

| Method | Endpoint                            | Provider | Mô tả                 |
| ------ | ----------------------------------- | -------- | --------------------- |
| POST   | `/webhooks/shopify/orders-create`   | Shopify  | Phân tích rủi ro      |
| POST   | `/webhooks/shopify/disputes-create` | Shopify  | Dispute mới           |
| POST   | `/webhooks/shopify/disputes-update` | Shopify  | Cập nhật status       |
| POST   | `/webhooks/paypal/dispute`          | PayPal   | Tất cả dispute events |
| POST   | `/webhooks/stripe/dispute`          | Stripe   | Tất cả dispute events |
| POST   | `/webhooks/stripe/early-warning`    | Stripe   | Early Fraud Warning   |

### 3.4 Submit Evidence — Provider-specific logic

```typescript
interface DisputeProvider {
  submitEvidence(draft: DisputeEvidenceDraft): Promise<SubmitResult>;
}

class ShopifyProvider implements DisputeProvider {
  async submitEvidence(draft) {
    // GraphQL mutation disputeEvidenceUpdate
    // Map draft → ShopifyPaymentsDisputeEvidenceUpdateInput
    // 1 lần submit, không thể sửa
  }
}

class PayPalProvider implements DisputeProvider {
  async submitEvidence(draft) {
    // 1. Upload file: POST /v1/customer/disputes/{id}/provide-evidence (multipart)
    // 2. Có thể submit nhiều lần (thêm evidence)
    // 3. Evidence type khác: PROOF_OF_FULFILLMENT, PROOF_OF_REFUND...
    // 4. Có thể gửi message cho khách (INQUIRY stage)
  }
}

class StripeProvider implements DisputeProvider {
  async submitEvidence(draft) {
    // 1. Upload files trước: POST /v1/files (purpose=dispute_evidence)
    // 2. Submit evidence: POST /v1/disputes/{id} (submit=true)
    // 3. Fields gần giống Shopify, chỉ khác format
    // 4. Có thêm duplicate_charge_id cho DUPLICATE reason
  }
}
```

---

## PHẦN 4: FORM DIFFERENCES THEO PROVIDER

### 4.1 Form sections chỉ có trên PayPal

```
═══════════════════════════════════════════════════════════
SECTION: TIN NHẮN PAYPAL                    (chỉ PayPal)
═══════════════════════════════════════════════════════════
ⓘ PayPal cho phép trao đổi tin nhắn trực tiếp với khách
  trong dispute. Đây là cơ hội giải quyết nhanh.

Lịch sử tin nhắn:
┌─────────────────────────────────────────┐
│ BUYER (20/05): "I never received..."    │ auto
│ SELLER: (chưa phản hồi)                │
└─────────────────────────────────────────┘

Gửi tin nhắn:
┌─────────────────────────────────────────┐
│  (Nhập tin nhắn phản hồi)              │
└─────────────────────────────────────────┘
[Gửi tin nhắn]


═══════════════════════════════════════════════════════════
SECTION: ĐỀ NGHỊ GIẢI QUYẾT               (chỉ PayPal)
═══════════════════════════════════════════════════════════
ⓘ PayPal cho phép offer refund trực tiếp.
  Nếu khách chấp nhận → dispute đóng ngay.

[ ] Offer full refund ([amount])
[ ] Offer partial refund: [___] [currency]
[ ] Gửi hàng thay thế + tracking mới
[Gửi đề nghị]
```

### 4.2 Form sections chỉ có trên Stripe

```
═══════════════════════════════════════════════════════════
SECTION: EARLY FRAUD WARNING               (chỉ Stripe)
═══════════════════════════════════════════════════════════
⚠️ Đây là cảnh báo sớm, CHƯA phải dispute chính thức.
   Nếu refund ngay → KHÔNG bị phí chargeback.

Hành động khuyến nghị:
[ ] Refund proactively (tránh phí $15)
[ ] Bỏ qua, chờ xem có thành dispute không
[ ] Liên hệ khách trước

═══════════════════════════════════════════════════════════
SECTION: DUPLICATE CHARGE PROOF             (chỉ Stripe)
═══════════════════════════════════════════════════════════

Original charge ID: [___________]
ⓘ Stripe yêu cầu cung cấp charge ID của giao dịch
  mà khách claim bị charge trùng.

Giải thích:
┌─────────────────────────────────────────┐
│  (Giải thích vì sao không phải trùng)  │
└─────────────────────────────────────────┘
```

### 4.3 Reason mới: PRODUCT_NOT_AS_DESCRIBED

```
═══════════════════════════════════════════════════════════
SECTION: BẰNG CHỨNG SẢN PHẨM ĐÚNG MÔ TẢ   ⚠️ QUYẾT ĐỊNH
(PayPal: NOT_AS_DESCRIBED / Stripe: product_unacceptable)
═══════════════════════════════════════════════════════════

Mô tả sản phẩm trên website *
┌─────────────────────────────────────────┐
│  📎 Screenshot trang sản phẩm          │  ⚠️ BẮT BUỘC
└─────────────────────────────────────────┘
ⓘ Screenshot trang sản phẩm hiển thị: ảnh, mô tả,
  thông số kỹ thuật, chính sách chất lượng.

Ảnh sản phẩm thực tế đã giao
┌─────────────────────────────────────────┐
│  📎 Upload ảnh (nhiều file)            │  ⚠️ BẮT BUỘC
└─────────────────────────────────────────┘
ⓘ Ảnh sản phẩm trước khi đóng gói → chứng minh
  hàng khớp với mô tả trên website.

Video đóng gói (đã ghi từ trước)
┌─────────────────────────────────────────┐
│  📎 Upload video                       │  (khuyến khích)
└─────────────────────────────────────────┘
ⓘ Video cho thấy sản phẩm đúng mô tả khi đóng gói.

Chứng nhận chất lượng / QC report
┌─────────────────────────────────────────┐
│  📎 Upload file                        │  (khuyến khích)
└─────────────────────────────────────────┘
ⓘ Nếu có QC report, certificate → tăng sức mạnh.
```

### 4.4 Reason mới: CREDIT_NOT_PROCESSED

```
═══════════════════════════════════════════════════════════
SECTION: BẰNG CHỨNG ĐÃ HOÀN TIỀN          ⚠️ QUYẾT ĐỊNH
(PayPal: CREDIT_NOT_PROCESSED / Stripe: credit_not_processed)
═══════════════════════════════════════════════════════════

Đã hoàn tiền?
[ ] Đã hoàn tiền → Upload receipt
[ ] Chưa hoàn vì khách chưa trả hàng
[ ] Chưa hoàn vì không đủ điều kiện (theo policy)

Refund receipt
┌─────────────────────────────────────────┐
│  📎 Upload receipt                     │
└─────────────────────────────────────────┘

Nếu chưa hoàn — Bằng chứng khách chưa trả hàng
┌─────────────────────────────────────────┐
│  📎 Upload screenshot tracking return  │
└─────────────────────────────────────────┘
ⓘ Nếu return tracking không có hoặc chưa delivered
  → khách chưa trả hàng → chưa đủ điều kiện refund.

Return policy *
┌─────────────────────────────────────────┐
│  (Nhập nội dung chính sách trả hàng)   │  ⚠️ BẮT BUỘC
└─────────────────────────────────────────┘
```

---

## PHẦN 5: PHÂN CHIA TASK BỔ SUNG

> Các task dưới đây bổ sung cho [plan-dispute-protection.md](./plan-dispute-protection.md) — chạy sau Phase 7 (Frontend) hoặc song song từ Phase 4.

### Phase 8: PayPal Integration

| #   | Task                   | Mô tả                                                | Phụ thuộc |
| --- | ---------------------- | ---------------------------------------------------- | --------- |
| 8.1 | PayPal OAuth2 module   | Quản lý token, refresh, sandbox/production           | 1.1       |
| 8.2 | PayPal webhook handler | Nhận 3 events, verify signature, tạo/update record   | 8.1, 4.1  |
| 8.3 | PayPal evidence submit | Upload file + submit evidence qua PayPal API         | 8.1, 4.6  |
| 8.4 | PayPal message/offer   | Gửi tin nhắn, offer refund (INQUIRY stage)           | 8.1       |
| 8.5 | PayPal form sections   | UI sections đặc thù: messages, offer, evidence types | 7.2, 8.3  |
| 8.6 | PayPal settings UI     | Config client_id/secret, enable/disable              | 7.8, 8.1  |

### Phase 9: Stripe Direct Integration

| #   | Task                   | Mô tả                                                        | Phụ thuộc |
| --- | ---------------------- | ------------------------------------------------------------ | --------- |
| 9.1 | Stripe API module      | Auth, file upload, dispute query                             | 1.1       |
| 9.2 | Stripe webhook handler | Nhận dispute + EFW events, verify signature                  | 9.1, 4.1  |
| 9.3 | Stripe evidence submit | Upload files + submit evidence qua Stripe API                | 9.1, 4.6  |
| 9.4 | Stripe EFW handler     | Early Fraud Warning → notification + proactive refund option | 9.1, 5.1  |
| 9.5 | Stripe form sections   | UI: EFW section, duplicate charge proof                      | 7.2, 9.3  |
| 9.6 | Stripe settings UI     | Config API key, webhook secret                               | 7.8, 9.1  |

### Phase 10: New Reasons & Cross-provider

| #    | Task                      | Mô tả                                                 | Phụ thuộc |
| ---- | ------------------------- | ----------------------------------------------------- | --------- |
| 10.1 | NOT_AS_DESCRIBED form     | Form + narrative template cho reason mới              | 7.3       |
| 10.2 | CREDIT_NOT_PROCESSED form | Form + narrative template cho reason mới              | 7.3       |
| 10.3 | Provider switcher         | UI chọn provider khi có dispute từ nhiều provider     | 7.2       |
| 10.4 | Unified analytics         | Analytics gộp tất cả providers, lọc theo provider     | 6.1       |
| 10.5 | Provider health check     | Kiểm tra kết nối provider, cảnh báo nếu token hết hạn | 8.1, 9.1  |

---

## Tài liệu liên quan

- [plan-dispute-protection.md](./plan-dispute-protection.md) — Plan gốc (Shopify Payments) — DB schema, luồng dữ liệu, UI, 28 tasks
- [shopify-dispute-protection.md](./shopify-dispute-protection.md) — Tổng hợp 3 phase: Phát hiện → Cảnh báo → Bảo vệ
- [shopify-dispute-guide.md](./shopify-dispute-guide.md) — Hướng dẫn thắng dispute tổng quát
- [shopify-fraud-signals.md](./shopify-fraud-signals.md) — 25 tín hiệu rủi ro
- [dispute-product-not-received.md](./dispute-product-not-received.md) — PRODUCT_NOT_RECEIVED
- [dispute-fraudulent.md](./dispute-fraudulent.md) — FRAUDULENT
- [dispute-unrecognized.md](./dispute-unrecognized.md) — UNRECOGNIZED
- [dispute-duplicate.md](./dispute-duplicate.md) — DUPLICATE
- [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) — SUBSCRIPTION_CANCELED
