# US-DP02 — Thu thập bằng chứng tự động & Submit Evidence

> **Story:** [US-DP02-evidence-collection-submission](../US-DP02-evidence-collection-submission.md)
> **Test Cases:** [TC-DP02-evidence-collection-submission](../TC-DP02-evidence-collection-submission.md) — 27 cases (13H / 7E / 7R)
> **Status:** DRAFT

---

## Tổng quan

Khi dispute xảy ra, hệ thống cần có sẵn bằng chứng để merchant submit lên Shopify. Thiết kế này xây dựng:

1. **Proactive evidence collection** — thu thập data liên tục từ webhooks (`orders/create`, `orders/fulfilled`, `orders/updated`) vào bảng `pre_dispute_evidence`, trước khi dispute xảy ra.
2. **Reactive evidence collection** — khi dispute tạo, merge `pre_dispute_evidence` + query Shopify API bổ sung → tạo `dispute_evidence_drafts`.
3. **Evidence form UI** — form Polaris dynamic theo dispute reason, auto-filled, merchant bổ sung file + narrative.
4. **PDF generation** — HTML-to-PDF với Handlebars, upload lên Shopify Files API.
5. **Submit evidence** — gọi `disputeEvidenceUpdate` mutation 1 lần duy nhất, form chuyển read-only.

**Phụ thuộc:** US-DP01 (dispute record phải tồn tại).
**Scope:** Chỉ physical product. Chỉ Shopify Payments.

---

## Quyết định kiến trúc

| Quyết định          | Lựa chọn                                   | Lý do                                                                                            |
| ------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| File upload flow    | Direct to Shopify Files API                | Đơn giản, không cần temp storage. Draft lưu Shopify file URL.                                    |
| PDF generation      | HTML-to-PDF + Handlebars (`html-pdf-node`) | Consistent với email templates (MJML + Handlebars). Nhẹ hơn Puppeteer. Template dễ maintain.     |
| Routing             | `/dispute-protection/:id` nested route     | Full page cho form phức tạp (30+ fields). URL shareable từ email notification.                   |
| Collection strategy | Continuous proactive + reactive merge      | Evidence luôn sẵn sàng. Webhooks `orders/*` thu thập liên tục, merge vào draft khi dispute tạo.  |
| Submit flow         | Sync (manual)                              | `disputeEvidenceUpdate` là 1 mutation call. Merchant click → kết quả ngay. Retry nếu fail (AC9). |

---

## 1. Database Schema

### 1.1 Bảng `pre_dispute_evidence` (mới)

Lưu proactive data từ webhooks trước khi dispute xảy ra. Mỗi order 1 record, cập nhật liên tục.

| Column                 | Type                  | Source             | Notes                                                               |
| ---------------------- | --------------------- | ------------------ | ------------------------------------------------------------------- |
| `id`                   | BIGINT AUTO_INCREMENT | —                  | PK                                                                  |
| `identifier_id`        | VARCHAR(255)          | Shop domain        | Multi-tenant key                                                    |
| `shopify_order_id`     | VARCHAR(255)          | `orders/*` webhook | GID format                                                          |
| `order_name`           | VARCHAR(50)           | webhook payload    | Display format (#1234)                                              |
| `customer_email`       | VARCHAR(255)          | `orders/create`    |                                                                     |
| `customer_first_name`  | VARCHAR(255)          | `orders/create`    |                                                                     |
| `customer_last_name`   | VARCHAR(255)          | `orders/create`    |                                                                     |
| `customer_purchase_ip` | VARCHAR(45)           | `orders/create`    | IPv4/IPv6                                                           |
| `billing_address`      | JSON                  | `orders/create`    | 10 fields as JSON object                                            |
| `shipping_address`     | JSON                  | `orders/create`    | 10 fields as JSON object                                            |
| `product_description`  | TEXT                  | `orders/create`    | Concatenated line items                                             |
| `fulfillment_data`     | JSON                  | `orders/fulfilled` | `[{tracking_number, tracking_url, carrier, shipping_date, status}]` |
| `transaction_data`     | JSON                  | `orders/create`    | AVS/CVV results, payment method                                     |
| `collected_fields`     | JSON                  | —                  | Tracks which fields filled                                          |
| `created_at`           | DATETIME              | —                  |                                                                     |
| `updated_at`           | DATETIME              | —                  |                                                                     |

**Index:** `UNIQUE(identifier_id, shopify_order_id)` — upsert pattern.
**Cleanup:** Records > 120 ngày không có dispute → soft delete bằng cron.

### 1.2 Bảng `dispute_evidence_drafts` (mới)

Lưu evidence draft khi dispute đã tồn tại. Map 1:1 với `ShopifyPaymentsDisputeEvidenceUpdateInput`.

| Column                                | Type                  | Notes                              |
| ------------------------------------- | --------------------- | ---------------------------------- |
| `id`                                  | BIGINT AUTO_INCREMENT | PK                                 |
| `identifier_id`                       | VARCHAR(255)          | Multi-tenant                       |
| `dispute_id`                          | BIGINT                | FK → `dispute_records.id`, UNIQUE  |
| `shopify_order_id`                    | VARCHAR(255)          | Join key với pre_dispute           |
| **Text evidence — auto-fill**         |                       |                                    |
| `customer_email_address`              | VARCHAR(255)          |                                    |
| `customer_first_name`                 | VARCHAR(255)          |                                    |
| `customer_last_name`                  | VARCHAR(255)          |                                    |
| `customer_purchase_ip`                | VARCHAR(45)           |                                    |
| `billing_address_first_name`          | VARCHAR(255)          |                                    |
| `billing_address_last_name`           | VARCHAR(255)          |                                    |
| `billing_address_address1`            | VARCHAR(255)          |                                    |
| `billing_address_address2`            | VARCHAR(255)          |                                    |
| `billing_address_city`                | VARCHAR(255)          |                                    |
| `billing_address_province`            | VARCHAR(255)          |                                    |
| `billing_address_province_code`       | VARCHAR(10)           |                                    |
| `billing_address_country`             | VARCHAR(255)          |                                    |
| `billing_address_country_code`        | VARCHAR(10)           |                                    |
| `billing_address_zip`                 | VARCHAR(20)           |                                    |
| `shipping_address_first_name`         | VARCHAR(255)          |                                    |
| `shipping_address_last_name`          | VARCHAR(255)          |                                    |
| `shipping_address_address1`           | VARCHAR(255)          |                                    |
| `shipping_address_address2`           | VARCHAR(255)          |                                    |
| `shipping_address_city`               | VARCHAR(255)          |                                    |
| `shipping_address_province`           | VARCHAR(255)          |                                    |
| `shipping_address_province_code`      | VARCHAR(10)           |                                    |
| `shipping_address_country`            | VARCHAR(255)          |                                    |
| `shipping_address_country_code`       | VARCHAR(10)           |                                    |
| `shipping_address_zip`                | VARCHAR(20)           |                                    |
| `product_description`                 | TEXT                  | Line items concatenated            |
| **Text evidence — merchant-editable** |                       |                                    |
| `uncategorized_text`                  | TEXT                  | Auto-generated narrative, editable |
| `access_activity_log`                 | TEXT                  | Manual                             |
| `cancellation_policy_disclosure`      | TEXT                  | Manual                             |
| `cancellation_rebuttal`               | TEXT                  | Manual                             |
| `refund_policy_disclosure`            | TEXT                  | Manual                             |
| `refund_refusal_explanation`          | TEXT                  | Manual                             |
| **File fields (Shopify Files URL)**   |                       |                                    |
| `shipping_documentation_file_url`     | VARCHAR(500)          |                                    |
| `customer_communication_file_url`     | VARCHAR(500)          |                                    |
| `refund_policy_file_url`              | VARCHAR(500)          |                                    |
| `cancellation_policy_file_url`        | VARCHAR(500)          |                                    |
| `service_documentation_file_url`      | VARCHAR(500)          |                                    |
| `uncategorized_file_url`              | VARCHAR(500)          |                                    |
| **PDF**                               |                       |                                    |
| `generated_pdf_url`                   | VARCHAR(500)          | URL of generated PDF               |
| `pdf_generated_at`                    | DATETIME              |                                    |
| **Meta**                              |                       |                                    |
| `auto_filled_fields`                  | JSON                  | `["customer_email_address",...]`   |
| `merchant_edited_fields`              | JSON                  | Tracks what merchant changed       |
| `is_submitted`                        | BOOLEAN DEFAULT FALSE |                                    |
| `submitted_at`                        | DATETIME              |                                    |
| `last_saved_at`                       | DATETIME              |                                    |
| `created_at`                          | DATETIME              |                                    |
| `updated_at`                          | DATETIME              |                                    |

**Indexes:** `UNIQUE(dispute_id)`, `idx_identifier_order(identifier_id, shopify_order_id)`.
**Zero-transform:** Column names → `ShopifyPaymentsDisputeEvidenceUpdateInput` fields (snake_case → camelCase).

---

## 2. Backend Architecture

### 2.1 Module structure

```
backend/src/modules/dispute/
  ├── dispute.module.ts                # (update) import thêm entities + services
  ├── dispute.controller.ts            # (update) thêm evidence endpoints
  ├── dispute.service.ts               # (giữ nguyên)
  ├── dispute-notification.service.ts  # (giữ nguyên)
  ├── evidence/
  │   ├── evidence.service.ts           # CRUD draft, upload file, orchestrate submit
  │   ├── evidence-collector.service.ts # Thu thập data từ webhooks, merge logic
  │   ├── evidence-narrative.service.ts # Generate narrative template (Handlebars)
  │   ├── evidence-pdf.service.ts       # HTML-to-PDF generation + Shopify Files upload
  │   └── evidence-checklist.service.ts # Validate checklist trước submit
  ├── entities/
  │   ├── dispute-record.entity.ts      # (giữ nguyên)
  │   ├── shop-dispute-setting.entity.ts # (giữ nguyên)
  │   ├── pre-dispute-evidence.entity.ts # (mới)
  │   └── dispute-evidence-draft.entity.ts # (mới)
  ├── dto/
  │   ├── dispute.dto.ts                # (giữ nguyên)
  │   ├── evidence.dto.ts               # (mới) Save draft, submit, response DTOs
  │   └── evidence-file.dto.ts          # (mới) File upload validation
  ├── templates/
  │   ├── email/                        # (giữ nguyên)
  │   └── pdf/
  │       ├── evidence-report.hbs       # Main PDF template
  │       └── partials/                 # cover, fulfillment, identity...
  └── types/
      └── dispute.constant.ts           # (update) thêm webhook topics, patterns

backend/src/worker/rmq/
  ├── processors/
  │   ├── dispute.processor.ts          # (giữ nguyên)
  │   └── order-evidence.processor.ts   # (mới) orders/* → evidence collection
```

### 2.2 Service responsibilities

| Service                    | Trách nhiệm                                                                                                                                     | Dependencies                                            |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `EvidenceCollectorService` | Thu thập data từ webhook payload, query Shopify API bổ sung, upsert `pre_dispute_evidence`, merge vào `dispute_evidence_drafts` khi dispute tạo | `ShopifyGraphQLApiService`, TypeORM repos               |
| `EvidenceService`          | CRUD draft (get, save, submit), upload/delete file qua Shopify Files API, orchestrate submit flow                                               | Collector, Narrative, Pdf, Checklist services           |
| `EvidenceNarrativeService` | Generate narrative template bằng Handlebars, interpolate order data                                                                             | Handlebars                                              |
| `EvidencePdfService`       | Render HTML → PDF, upload PDF lên Shopify Files                                                                                                 | Handlebars, `html-pdf-node`, `ShopifyGraphQLApiService` |
| `EvidenceChecklistService` | Validate required fields theo dispute reason, check deadline                                                                                    | TypeORM repos                                           |

### 2.3 Webhook registration

Cập nhật `dispute.service.ts` `toggleSettings()` — khi enable Dispute Protection, đăng ký thêm 3 topics bên cạnh `disputes/create` + `disputes/update` đã có:

- `orders/create`
- `orders/fulfilled`
- `orders/updated`

---

## 3. API Endpoints

Tất cả protected bằng `@UseGuards(HeaderAuthGuard)`, scoped bằng `identifierId`.

| Method | Path                                        | Purpose                        | TC Coverage |
| ------ | ------------------------------------------- | ------------------------------ | ----------- |
| GET    | `/disputes/:id/evidence`                    | Lấy evidence draft + checklist | H05, E03    |
| PUT    | `/disputes/:id/evidence`                    | Save draft                     | H10, E05    |
| POST   | `/disputes/:id/evidence/upload-file`        | Upload file lên Shopify Files  | H06, E01    |
| DELETE | `/disputes/:id/evidence/file/:fieldName`    | Xóa file                       | —           |
| POST   | `/disputes/:id/evidence/generate-narrative` | Re-generate narrative          | H07         |
| POST   | `/disputes/:id/evidence/generate-pdf`       | Generate PDF từ draft          | H12, E04    |
| POST   | `/disputes/:id/evidence/submit`             | Submit lên Shopify             | H13         |

### 3.1 Validation rules

**Upload file:**

- `fieldName` ∈ {`shipping_documentation_file`, `customer_communication_file`, `refund_policy_file`, `cancellation_policy_file`, `service_documentation_file`, `uncategorized_file`}
- File size ≤ 5MB, MIME ∈ {`application/pdf`, `image/png`, `image/jpeg`}
- Dispute thuộc shop hiện tại, `is_submitted = false`

**Save draft:**

- Partial update text fields. Cập nhật `merchant_edited_fields` metadata.
- Dispute chưa submit.

**Submit:**

1. `EvidenceChecklistService.validate()` — fail → 400 + items chưa đạt
2. Dispute phải `NEEDS_RESPONSE`, `is_submitted = false`
3. Gọi `disputeEvidenceUpdate` mutation
4. Thành công → `is_submitted = true`, `submitted_at = now()`, update `dispute_record.evidence_sent_on`
5. Shopify `userErrors` → 400 + errors
6. Timeout/network → 502 + retry message

**Multi-tenant:** Mọi query `WHERE identifier_id = :identifierId AND dispute_id = :id`.

---

## 4. Evidence Auto-Collection Pipeline

### 4.1 Flow tổng quan

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROACTIVE COLLECTION                         │
│                (trước khi dispute xảy ra)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  orders/create ──→ order_evidence_queue ──→ Collector:          │
│    • customer_email, first/last name, IP                        │
│    • billing_address, shipping_address                          │
│    • product_description (line items)                           │
│    • transaction_data (AVS/CVV)                                 │
│    → UPSERT pre_dispute_evidence                                │
│                                                                 │
│  orders/fulfilled ──→ order_evidence_queue ──→ Collector:       │
│    • tracking_number, tracking_url, carrier, shipping_date      │
│    → UPDATE pre_dispute_evidence.fulfillment_data (append)      │
│                                                                 │
│  orders/updated ──→ order_evidence_queue ──→ Collector:         │
│    • Re-collect customer/address nếu thay đổi                   │
│    • Re-collect fulfillment nếu tracking update                 │
│    → UPDATE pre_dispute_evidence                                │
│    → IF order có dispute NEEDS_RESPONSE:                        │
│        UPDATE dispute_evidence_drafts với data mới              │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    REACTIVE COLLECTION                          │
│                 (khi dispute xảy ra)                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  disputes/create ──→ dispute_queue ──→ existing processor:      │
│    1. Tạo dispute_record (US-DP01 — giữ nguyên)                │
│    2. EvidenceCollectorService.onDisputeCreated():              │
│       a. Lookup pre_dispute_evidence by order_id                │
│       b. Query Shopify API bổ sung data còn thiếu              │
│       c. Tạo dispute_evidence_drafts (merge all)               │
│       d. Generate narrative template                            │
│    3. Gửi notification (US-DP01 — giữ nguyên)                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Core methods

```typescript
class EvidenceCollectorService {
  // Proactive — từ order webhooks
  async collectFromOrderCreated(
    identifierId: string,
    orderPayload: any,
  ): Promise<void>;
  async collectFromOrderFulfilled(
    identifierId: string,
    fulfillPayload: any,
  ): Promise<void>;
  async collectFromOrderUpdated(
    identifierId: string,
    updatePayload: any,
  ): Promise<void>;

  // Reactive — từ dispute processor
  async onDisputeCreated(
    identifierId: string,
    disputeRecord: DisputeRecord,
  ): Promise<void>;

  // Internal
  private mergePreDisputeIntoDraft(
    preEvidence: PreDisputeEvidence,
    draft: DisputeEvidenceDraft,
  ): void;
  private queryShopifyOrderData(
    identifierId: string,
    orderId: string,
  ): Promise<OrderEvidenceData>;
  private buildProductDescription(lineItems: any[]): string;
}
```

### 4.3 Merge strategy

```
pre_dispute_evidence (nếu có)
  ↓ copy all fields
dispute_evidence_drafts (tạo mới)
  ↓ query Shopify API bổ sung
  ↓ fill gaps (fields null trong pre_dispute mà Shopify API có)
  ↓ generate narrative template
  ↓ set auto_filled_fields = [list of filled field names]
```

**Conflict resolution:** `pre_dispute_evidence` ưu tiên (real-time data gần hơn). Shopify API chỉ fill gaps.
**Idempotency:** UNIQUE constraints → upsert, no duplicates.

### 4.4 RabbitMQ queue

Queue mới `order_evidence_queue` — cùng pattern retry 1m/5m/15m, DLQ after 3 retries, giống `dispute_queue` từ US-DP01.

---

## 5. PDF Generation & Narrative

### 5.1 Narrative template

Template Handlebars tiếng Anh. Dynamic theo dispute reason.

```handlebars
IDENTITY VERIFICATION The customer
{{customer_first_name}}
{{customer_last_name}}
({{customer_email}}) placed order
{{order_name}}
on
{{order_date}}
from IP
{{customer_purchase_ip}}.
{{#if avs_match}}AVS verification: billing address matched.{{/if}}
{{#if cvv_match}}CVV verification: confirmed.{{/if}}

FULFILLMENT & DELIVERY
{{#each fulfillments}}
  Shipment via
  {{this.carrier}}, tracking
  {{this.tracking_number}}. Tracking URL:
  {{this.tracking_url}}
  Shipped on
  {{this.shipping_date}}. Status:
  {{this.status}}.
{{/each}}

PRODUCT DETAILS
{{product_description}}

{{#if has_customer_communication}}
  CUSTOMER COMMUNICATION Customer communication evidence has been provided as
  attachment.
{{/if}}

POLICIES
{{#if cancellation_policy_disclosure}}Cancellation policy:
  {{cancellation_policy_disclosure}}{{/if}}
{{#if refund_policy_disclosure}}Refund policy:
  {{refund_policy_disclosure}}{{/if}}

CONCLUSION Based on the evidence provided, this order was legitimately placed
and fulfilled. We respectfully request that this dispute be resolved in our
favor.
```

**Reason-specific sections:**

- `PRODUCT_NOT_RECEIVED` → focus fulfillment, delivery proof
- `FRAUDULENT` → focus identity, AVS/CVV, IP
- `DUPLICATE` → thêm comparison section
- `SUBSCRIPTION_CANCELED` → focus cancellation policy

### 5.2 PDF structure

```
┌──────────────────────────────────┐
│ (1) COVER PAGE                   │
│   Shop name, order #, date       │
│   Dispute type, reason, amount   │
│   Evidence due by                │
├──────────────────────────────────┤
│ (2) EVIDENCE BY REASON           │
│   Dynamic sections tuỳ reason    │
│   Text fields có data            │
├──────────────────────────────────┤
│ (3) FILE UPLOADS                 │
│   Images: inline embed (base64)  │
│   PDFs: noted as "See attached"  │
├──────────────────────────────────┤
│ (4) NARRATIVE                    │
│   Full uncategorized_text        │
├──────────────────────────────────┤
│ (5) FULFILLMENT TIMELINE         │
│   Tracking #, URL, carrier       │
│   Shipping date, status          │
└──────────────────────────────────┘
```

### 5.3 PDF generation flow

```
POST /disputes/:id/evidence/generate-pdf
  → EvidencePdfService:
    1. Load draft từ DB
    2. Fetch uploaded images từ Shopify Files URLs → convert base64
    3. Render evidence-report.hbs (HTML string)
    4. html-pdf-node: HTML → PDF buffer
    5. Upload PDF lên Shopify Files API:
       a. stagedUploadsCreate mutation → {url, resourceUrl, parameters[]}
       b. HTTP POST multipart → staged URL
       c. fileCreate mutation → permanent Shopify file URL
    6. Lưu URL vào draft.generated_pdf_url + pdf_generated_at
    7. Trả { pdf_url }
```

### 5.4 PDF assignment khi submit (AC7c)

- Merchant chưa upload file riêng cho specific fields → PDF gộp vào `uncategorizedFile`
- Merchant đã upload riêng (VD: `shipping_documentation_file`) → giữ nguyên, PDF gộp phần còn lại vào `uncategorizedFile`

---

## 6. Frontend Architecture

### 6.1 Feature structure

```
frontend/src/features/dispute-evidence/
├── api/
│   └── dispute-evidence.api.ts        # RTK Query inject endpoints
├── model/
│   ├── types.ts                        # EvidenceDraft, Checklist, FileField
│   ├── dispute-evidence.slice.ts       # UI state: form dirty, upload progress
│   └── index.ts
├── lib/
│   ├── hooks/
│   │   ├── useEvidenceForm.ts          # Form state, save draft
│   │   ├── useFileUpload.ts            # Upload + delete, validation
│   │   ├── useChecklist.ts             # Derive checklist từ draft
│   │   └── index.ts
│   ├── constants.ts                    # File fields config, reason→sections
│   └── utils.ts                        # Field mapping helpers
├── ui/
│   ├── DisputeEvidencePage.tsx         # Main page
│   ├── components/
│   │   ├── EvidenceFormSection.tsx      # Dynamic section (collapse/expand)
│   │   ├── AutoFilledFields.tsx        # Auto-collected fields display
│   │   ├── FileUploadField.tsx         # Single file upload (DropZone)
│   │   ├── NarrativeEditor.tsx         # TextField multiline + Regenerate
│   │   ├── EvidenceChecklist.tsx       # Checklist display
│   │   ├── PdfPreview.tsx              # Generate + preview PDF
│   │   ├── SubmitEvidenceBar.tsx       # Sticky bar: Save Draft + Submit
│   │   └── ReadOnlyEvidence.tsx        # Post-submit view
│   ├── styles/
│   │   └── DisputeEvidence.styled.ts
│   └── index.ts
└── index.ts
```

### 6.2 RTK Query endpoints

```typescript
const evidenceApi = apiCaller.injectEndpoints({
  endpoints: (builder) => ({
    getEvidenceDraft: builder.query<
      EvidenceDraftResponse,
      { disputeId: number }
    >({
      query: ({ disputeId }) => ({
        url: `disputes/${disputeId}/evidence`,
        params: apiRequestParams,
      }),
      providesTags: (_, __, { disputeId }) => [
        { type: "DISPUTE_EVIDENCE", id: disputeId },
      ],
    }),
    saveEvidenceDraft: builder.mutation<
      EvidenceDraftResponse,
      { disputeId: number; body: Partial<EvidenceDraft> }
    >({
      query: ({ disputeId, body }) => ({
        url: `disputes/${disputeId}/evidence`,
        method: "PUT",
        params: apiRequestParams,
        body,
      }),
      invalidatesTags: (_, __, { disputeId }) => [
        { type: "DISPUTE_EVIDENCE", id: disputeId },
      ],
    }),
    uploadEvidenceFile: builder.mutation<
      FileUploadResponse,
      { disputeId: number; fieldName: string; file: File }
    >({
      query: ({ disputeId, fieldName, file }) => {
        const formData = new FormData();
        formData.append("file", file);
        return {
          url: `disputes/${disputeId}/evidence/upload-file?fieldName=${fieldName}`,
          method: "POST",
          params: apiRequestParams,
          body: formData,
        };
      },
      invalidatesTags: (_, __, { disputeId }) => [
        { type: "DISPUTE_EVIDENCE", id: disputeId },
      ],
    }),
    deleteEvidenceFile: builder.mutation({
      /* DELETE /disputes/:id/evidence/file/:fieldName */
    }),
    generateNarrative: builder.mutation({
      /* POST /disputes/:id/evidence/generate-narrative */
    }),
    generatePdf: builder.mutation({
      /* POST /disputes/:id/evidence/generate-pdf */
    }),
    submitEvidence: builder.mutation({
      /* POST /disputes/:id/evidence/submit */
    }),
  }),
});
```

**Cache tag mới:** `DISPUTE_EVIDENCE` — thêm vào `tagTypes.ts`.

### 6.3 Page flow

```
/dispute-protection/:id
  → useParams() → disputeId
  → useGetEvidenceDraftQuery({ disputeId })
  → loading → SkeletonPage
  → error 404 → Banner "Dispute not found"
  → draft.is_submitted → <ReadOnlyEvidence />
  → else → <EvidenceForm />
```

### 6.4 Form layout

```
┌─ Page: "Evidence for Order #1234" ─────────────────────────┐
│                                                             │
│  Banner: "Respond by June 15, 2026 (X days left)"          │
│                                                             │
│  ┌─ Card: Customer & Order Info (auto-filled) ────────────┐│
│  │  Email, Name, IP, Billing Address, Shipping Address     ││
│  │  [Auto-filled badge] — editable                         ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─ Card: Fulfillment ────────────────────────────────────┐│
│  │  Tracking #, Tracking URL, Carrier, Ship date, Status   ││
│  │  [Auto-filled badge]                                    ││
│  │  📎 Shipping Documentation [Upload]                     ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─ Card: Additional Evidence ─────────────────────────────┐│
│  │  📎 Customer Communication [Upload]                     ││
│  │  📎 Cancellation Policy [Upload]                        ││
│  │  📎 Refund Policy [Upload]                              ││
│  │  📎 Service Documentation [Upload]                      ││
│  │  📎 Other Evidence [Upload]                             ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─ Card: Narrative ───────────────────────────────────────┐│
│  │  [Auto-generated text — editable]                       ││
│  │  Button: "Regenerate Narrative"                         ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─ Card: Review & Submit ─────────────────────────────────┐│
│  │  ☑ Required fields filled                               ││
│  │  ☑ Files uploaded                                       ││
│  │  ☑ Narrative reviewed                                   ││
│  │  ☑ Deadline >= 2 days                                   ││
│  │  [Generate PDF]  [Preview PDF]                          ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─ Sticky Bottom Bar ────────────────────────────────────┐│
│  │              [Save Draft]     [Submit Evidence]          ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

**Dynamic sections theo reason:**

- `PRODUCT_NOT_RECEIVED` → Fulfillment card đầu, highlight tracking/POD
- `FRAUDULENT` → Customer & Order Info đầu, highlight IP/AVS/CVV
- `DUPLICATE` → Thêm card "Comparison with Original Order"
- `SUBSCRIPTION_CANCELED` → Thêm card "Cancellation Policy & Billing"

Cards không relevant cho reason vẫn hiển thị nhưng collapsed.

### 6.5 Routing

Thêm vào `routes/index.tsx`:

```typescript
<Route path={`${PATH.DISPUTE_PROTECTION}/:id`} element={<DisputeEvidencePage />} />
```

---

## 7. Error Handling & Edge Cases

### 7.1 Frontend

| Scenario                  | Xử lý                                                                       | TC  |
| ------------------------- | --------------------------------------------------------------------------- | --- |
| File > 5MB                | Client-side validate. Banner: "File size exceeds 5MB limit"                 | R01 |
| File sai format           | Client-side MIME check. Banner: "Only PDF, PNG, and JPG files are accepted" | R02 |
| Save draft fail           | Toast error. Draft data giữ nguyên trong form                               | —   |
| Submit fail (API/timeout) | Toast error. Form vẫn editable, Submit vẫn enable                           | R03 |
| Submit khi đã submitted   | Backend 409. Frontend: `is_submitted = true` → ReadOnlyEvidence             | R04 |
| Dispute shop khác         | Backend 403/404. Banner: "Dispute not found"                                | R05 |
| Checklist chưa đủ         | Submit disabled. Hiển thị items chưa đạt                                    | R06 |
| PDF generation fail       | Toast error. Form không ảnh hưởng                                           | R07 |

### 7.2 Backend

| Scenario                                  | Xử lý                                   |
| ----------------------------------------- | --------------------------------------- |
| Shopify API rate limit (429)              | Retry sau `Retry-After`. Max 3 retries  |
| Shopify Files upload fail                 | Trả 502 + message                       |
| `disputeEvidenceUpdate` userErrors        | Trả 400 + errors array                  |
| Webhook duplicate                         | Upsert → idempotent                     |
| No `pre_dispute_evidence` khi dispute tạo | Skip merge, query Shopify API trực tiếp |
| Order không tồn tại trên Shopify          | Log error, draft với fields trống       |
| Concurrent save draft                     | Last-write-wins                         |

### 7.3 Edge cases

| Case                              | Xử lý                                                            | TC  |
| --------------------------------- | ---------------------------------------------------------------- | --- |
| File đúng 5MB                     | Pass (≤ 5MB, not <)                                              | E01 |
| Order thiếu data                  | Narrative skip sections thiếu, không để `{{...}}`                | E02 |
| Order chưa fulfill                | Draft OK, fulfillment fields trống                               | E03 |
| Re-generate PDF                   | PDF cũ bị replace                                                | E04 |
| Save draft nhiều lần              | PUT overwrite text, file URLs quản lý riêng                      | E05 |
| Deadline đúng 2 ngày              | `dueBy - now() >= 48h` → passed. `< 48h` → warning (không block) | E06 |
| `orders/updated` không có dispute | Update `pre_dispute_evidence`, no-op cho draft                   | E07 |

### 7.4 Submit flow chi tiết

```
Merchant click "Submit Evidence"
  → Confirm dialog: "Evidence can only be submitted once. Continue?"
  → POST /disputes/:id/evidence/submit
  → EvidenceService.submit():
    1. Load draft, verify is_submitted = false
    2. Verify dispute NEEDS_RESPONSE
    3. EvidenceChecklistService.validate() → fail → 400
    4. Build ShopifyPaymentsDisputeEvidenceUpdateInput:
       - Map text fields (snake_case → camelCase)
       - Map file URLs (đã trên Shopify Files)
       - Gán PDF vào uncategorizedFile (hoặc tách theo AC7c)
    5. Call disputeEvidenceUpdate mutation
    6. Success → is_submitted = true, submitted_at = now()
    7. userErrors → 400
    8. Timeout → 502
  → Frontend: success → toast + ReadOnlyEvidence; error → toast + form editable
```

---

## 8. TC Coverage Cross-Check

| TC ID                                   | Spec section                                                                               | Covered? |
| --------------------------------------- | ------------------------------------------------------------------------------------------ | -------- |
| **HAPPY**                               |                                                                                            |          |
| H01 — Auto-collect order data           | §4.1 orders/create → UPSERT pre_dispute_evidence + §4.1 disputes/create → onDisputeCreated | ✅       |
| H02 — Proactive fulfill collect         | §4.1 orders/fulfilled → UPDATE fulfillment_data                                            | ✅       |
| H03 — Merge pre_dispute vào draft       | §4.3 merge strategy                                                                        | ✅       |
| H04 — Update evidence on orders/updated | §4.1 orders/updated → IF dispute NEEDS_RESPONSE                                            | ✅       |
| H05 — Form auto-fill                    | §6.3 page flow + §6.4 form layout                                                          | ✅       |
| H06 — Upload file                       | §3 POST upload-file + §6.1 FileUploadField                                                 | ✅       |
| H07 — Narrative generate                | §5.1 narrative template + §3 POST generate-narrative                                       | ✅       |
| H08 — Form reason PRODUCT_NOT_RECEIVED  | §6.4 dynamic sections                                                                      | ✅       |
| H09 — Form reason FRAUDULENT            | §6.4 dynamic sections                                                                      | ✅       |
| H10 — Save draft                        | §3 PUT /evidence + §6.1 useEvidenceForm                                                    | ✅       |
| H11 — Checklist                         | §6.4 Review & Submit card + EvidenceChecklistService                                       | ✅       |
| H12 — Generate PDF                      | §5.2 + §5.3 PDF flow                                                                       | ✅       |
| H13 — Submit + read-only                | §7.4 submit flow + §6.3 ReadOnlyEvidence                                                   | ✅       |
| **EDGE**                                |                                                                                            |          |
| E01 — File đúng 5MB                     | §7.3 ≤ 5MB                                                                                 | ✅       |
| E02 — Narrative thiếu data              | §7.3 skip sections                                                                         | ✅       |
| E03 — No pre_dispute                    | §7.2 skip merge + §7.3                                                                     | ✅       |
| E04 — Re-generate PDF                   | §7.3 replace old                                                                           | ✅       |
| E05 — Save draft nhiều lần              | §7.3 PUT overwrite                                                                         | ✅       |
| E06 — Deadline 2 ngày                   | §7.3 >= 48h passed                                                                         | ✅       |
| E07 — orders/updated no dispute         | §7.3 no-op cho draft                                                                       | ✅       |
| **ERROR**                               |                                                                                            |          |
| R01 — File > 5MB                        | §7.1 client validate                                                                       | ✅       |
| R02 — File sai format                   | §7.1 MIME check                                                                            | ✅       |
| R03 — Submit fail + retry               | §7.1 + §7.4 step 8                                                                         | ✅       |
| R04 — Submit lần 2                      | §7.1 409 + ReadOnlyEvidence                                                                | ✅       |
| R05 — Wrong shop                        | §7.1 403/404                                                                               | ✅       |
| R06 — Checklist chưa đủ                 | §7.1 Submit disabled                                                                       | ✅       |
| R07 — PDF fail                          | §7.1 toast error                                                                           | ✅       |

**27/27 TC IDs covered.** Không có gap.
