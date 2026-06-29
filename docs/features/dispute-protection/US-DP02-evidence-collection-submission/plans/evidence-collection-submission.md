# Evidence Collection & Submission Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sp-subagent-driven-development (recommended) or sp-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng hệ thống thu thập bằng chứng tự động từ order webhooks, form evidence cho merchant review/edit, PDF generation, và submit evidence lên Shopify API.

**Architecture:** Proactive collection từ `orders/*` webhooks vào `pre_dispute_evidence`, reactive merge vào `dispute_evidence_drafts` khi dispute tạo. Form Polaris dynamic theo dispute reason. PDF generation bằng Handlebars + html-pdf-node. Submit sync qua `disputeEvidenceUpdate` mutation.

**Tech Stack:** NestJS 11, TypeORM 0.3 (MySQL), RabbitMQ, Handlebars, html-pdf-node, React 18, Redux Toolkit (RTK Query), Shopify Polaris v12, styled-components

---

## File Map

### Backend — Tạo mới

| File | Trách nhiệm |
|------|-------------|
| `backend/src/modules/dispute/entities/pre-dispute-evidence.entity.ts` | TypeORM entity `pre_dispute_evidence` |
| `backend/src/modules/dispute/entities/dispute-evidence-draft.entity.ts` | TypeORM entity `dispute_evidence_drafts` |
| `backend/src/modules/dispute/evidence/evidence.service.ts` | CRUD draft, orchestrate submit |
| `backend/src/modules/dispute/evidence/evidence-collector.service.ts` | Proactive + reactive collection |
| `backend/src/modules/dispute/evidence/evidence-narrative.service.ts` | Narrative template generation |
| `backend/src/modules/dispute/evidence/evidence-pdf.service.ts` | HTML→PDF + Shopify Files upload |
| `backend/src/modules/dispute/evidence/evidence-checklist.service.ts` | Checklist validation |
| `backend/src/modules/dispute/dto/evidence.dto.ts` | DTOs cho evidence endpoints |
| `backend/src/modules/dispute/templates/pdf/evidence-report.hbs` | PDF Handlebars template |
| `backend/src/modules/dispute/templates/pdf/partials/cover.hbs` | PDF cover page partial |
| `backend/src/modules/dispute/templates/pdf/partials/fulfillment.hbs` | PDF fulfillment section |
| `backend/src/modules/dispute/templates/pdf/partials/narrative.hbs` | PDF narrative section |
| `backend/src/modules/dispute/templates/narrative/base.hbs` | Narrative text template |
| `backend/src/worker/rmq/processors/order-evidence.processor.ts` | RMQ consumer cho orders/* webhooks |

### Backend — Sửa đổi

| File | Thay đổi |
|------|----------|
| `backend/src/modules/dispute/dispute.module.ts` | Import entities + evidence services mới |
| `backend/src/modules/dispute/dispute.controller.ts` | Thêm 7 evidence endpoints |
| `backend/src/modules/dispute/types/dispute.constant.ts` | Thêm order webhook topics, queue constants, evidence file fields enum |
| `backend/src/modules/dispute/dispute.service.ts` | Thêm `orders/*` webhook topics vào `registerDisputeWebhooks()` |
| `backend/src/worker/rmq/processors/dispute.processor.ts` | Gọi `EvidenceCollectorService.onDisputeCreated()` sau khi tạo dispute record |
| `backend/package.json` | Thêm `html-pdf-node`, `handlebars` dependencies |

### Frontend — Tạo mới

| File | Trách nhiệm |
|------|-------------|
| `frontend/src/features/dispute-evidence/api/dispute-evidence.api.ts` | RTK Query endpoints |
| `frontend/src/features/dispute-evidence/api/index.ts` | Barrel export |
| `frontend/src/features/dispute-evidence/model/types.ts` | TypeScript types |
| `frontend/src/features/dispute-evidence/model/dispute-evidence.slice.ts` | Redux slice cho UI state |
| `frontend/src/features/dispute-evidence/model/index.ts` | Barrel export |
| `frontend/src/features/dispute-evidence/lib/constants.ts` | File fields config, reason→sections |
| `frontend/src/features/dispute-evidence/lib/utils.ts` | Field mapping helpers |
| `frontend/src/features/dispute-evidence/lib/hooks/useEvidenceForm.ts` | Form state + save draft |
| `frontend/src/features/dispute-evidence/lib/hooks/useFileUpload.ts` | Upload + validation |
| `frontend/src/features/dispute-evidence/lib/hooks/useChecklist.ts` | Checklist derivation |
| `frontend/src/features/dispute-evidence/lib/hooks/index.ts` | Barrel export |
| `frontend/src/features/dispute-evidence/ui/DisputeEvidencePage.tsx` | Main page component |
| `frontend/src/features/dispute-evidence/ui/components/AutoFilledFields.tsx` | Auto-filled fields card |
| `frontend/src/features/dispute-evidence/ui/components/FulfillmentCard.tsx` | Fulfillment evidence card |
| `frontend/src/features/dispute-evidence/ui/components/FileUploadField.tsx` | Single file upload |
| `frontend/src/features/dispute-evidence/ui/components/AdditionalEvidenceCard.tsx` | Additional file uploads card |
| `frontend/src/features/dispute-evidence/ui/components/NarrativeEditor.tsx` | Narrative text + regenerate |
| `frontend/src/features/dispute-evidence/ui/components/EvidenceChecklist.tsx` | Checklist + PDF preview |
| `frontend/src/features/dispute-evidence/ui/components/SubmitEvidenceBar.tsx` | Sticky bottom bar |
| `frontend/src/features/dispute-evidence/ui/components/ReadOnlyEvidence.tsx` | Post-submit read-only view |
| `frontend/src/features/dispute-evidence/ui/components/index.ts` | Barrel export |
| `frontend/src/features/dispute-evidence/ui/styles/DisputeEvidence.styled.ts` | Styled components |
| `frontend/src/features/dispute-evidence/ui/index.ts` | Barrel export |
| `frontend/src/features/dispute-evidence/index.ts` | Feature barrel export |

### Frontend — Sửa đổi

| File | Thay đổi |
|------|----------|
| `frontend/src/redux/query/tagTypes.ts` | Thêm `DISPUTE_EVIDENCE` tag |
| `frontend/src/redux/store.ts` | Thêm disputeEvidence reducer |
| `frontend/src/routes/index.tsx` | Thêm route `/dispute-protection/:id` |
| `frontend/src/constants/path.ts` | Thêm `DISPUTE_PROTECTION_DETAIL` path |

---

### Task 1: DB Entities + Module Registration

**Files:**
- Create: `backend/src/modules/dispute/entities/pre-dispute-evidence.entity.ts`
- Create: `backend/src/modules/dispute/entities/dispute-evidence-draft.entity.ts`
- Modify: `backend/src/modules/dispute/dispute.module.ts`

- [ ] **Step 1: Tạo entity `PreDisputeEvidence`**

```typescript
// backend/src/modules/dispute/entities/pre-dispute-evidence.entity.ts
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  UpdateDateColumn,
  Index,
} from 'typeorm';

@Entity('pre_dispute_evidence')
@Index('uniq_pre_dispute_shop_order', ['identifierId', 'shopifyOrderId'], { unique: true })
export class PreDisputeEvidence {
  @PrimaryGeneratedColumn({ type: 'bigint' })
  id: number;

  @Column({ name: 'identifier_id', type: 'varchar', length: 255 })
  identifierId: string;

  @Column({ name: 'shopify_order_id', type: 'varchar', length: 255 })
  shopifyOrderId: string;

  @Column({ name: 'order_name', type: 'varchar', length: 50, nullable: true })
  orderName: string;

  @Column({ name: 'customer_email', type: 'varchar', length: 255, nullable: true })
  customerEmail: string;

  @Column({ name: 'customer_first_name', type: 'varchar', length: 255, nullable: true })
  customerFirstName: string;

  @Column({ name: 'customer_last_name', type: 'varchar', length: 255, nullable: true })
  customerLastName: string;

  @Column({ name: 'customer_purchase_ip', type: 'varchar', length: 45, nullable: true })
  customerPurchaseIp: string;

  @Column({ name: 'billing_address', type: 'json', nullable: true })
  billingAddress: Record<string, string>;

  @Column({ name: 'shipping_address', type: 'json', nullable: true })
  shippingAddress: Record<string, string>;

  @Column({ name: 'product_description', type: 'text', nullable: true })
  productDescription: string;

  @Column({ name: 'fulfillment_data', type: 'json', nullable: true })
  fulfillmentData: Array<{
    trackingNumber: string;
    trackingUrl: string;
    carrier: string;
    shippingDate: string;
    status: string;
  }>;

  @Column({ name: 'transaction_data', type: 'json', nullable: true })
  transactionData: Record<string, any>;

  @Column({ name: 'collected_fields', type: 'json', nullable: true })
  collectedFields: string[];

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updated_at' })
  updatedAt: Date;
}
```

- [ ] **Step 2: Tạo entity `DisputeEvidenceDraft`**

```typescript
// backend/src/modules/dispute/entities/dispute-evidence-draft.entity.ts
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  UpdateDateColumn,
  Index,
  JoinColumn,
  OneToOne,
} from 'typeorm';
import { DisputeRecord } from './dispute-record.entity';

@Entity('dispute_evidence_drafts')
@Index('idx_evidence_identifier_order', ['identifierId', 'shopifyOrderId'])
export class DisputeEvidenceDraft {
  @PrimaryGeneratedColumn({ type: 'bigint' })
  id: number;

  @Column({ name: 'identifier_id', type: 'varchar', length: 255 })
  identifierId: string;

  @OneToOne(() => DisputeRecord)
  @JoinColumn({ name: 'dispute_id' })
  dispute: DisputeRecord;

  @Column({ name: 'dispute_id', type: 'bigint', unique: true })
  disputeId: number;

  @Column({ name: 'shopify_order_id', type: 'varchar', length: 255 })
  shopifyOrderId: string;

  // --- Text evidence: auto-fill ---
  @Column({ name: 'customer_email_address', type: 'varchar', length: 255, nullable: true })
  customerEmailAddress: string;

  @Column({ name: 'customer_first_name', type: 'varchar', length: 255, nullable: true })
  customerFirstName: string;

  @Column({ name: 'customer_last_name', type: 'varchar', length: 255, nullable: true })
  customerLastName: string;

  @Column({ name: 'customer_purchase_ip', type: 'varchar', length: 45, nullable: true })
  customerPurchaseIp: string;

  @Column({ name: 'billing_address_first_name', type: 'varchar', length: 255, nullable: true })
  billingAddressFirstName: string;

  @Column({ name: 'billing_address_last_name', type: 'varchar', length: 255, nullable: true })
  billingAddressLastName: string;

  @Column({ name: 'billing_address_address1', type: 'varchar', length: 255, nullable: true })
  billingAddressAddress1: string;

  @Column({ name: 'billing_address_address2', type: 'varchar', length: 255, nullable: true })
  billingAddressAddress2: string;

  @Column({ name: 'billing_address_city', type: 'varchar', length: 255, nullable: true })
  billingAddressCity: string;

  @Column({ name: 'billing_address_province', type: 'varchar', length: 255, nullable: true })
  billingAddressProvince: string;

  @Column({ name: 'billing_address_province_code', type: 'varchar', length: 10, nullable: true })
  billingAddressProvinceCode: string;

  @Column({ name: 'billing_address_country', type: 'varchar', length: 255, nullable: true })
  billingAddressCountry: string;

  @Column({ name: 'billing_address_country_code', type: 'varchar', length: 10, nullable: true })
  billingAddressCountryCode: string;

  @Column({ name: 'billing_address_zip', type: 'varchar', length: 20, nullable: true })
  billingAddressZip: string;

  @Column({ name: 'shipping_address_first_name', type: 'varchar', length: 255, nullable: true })
  shippingAddressFirstName: string;

  @Column({ name: 'shipping_address_last_name', type: 'varchar', length: 255, nullable: true })
  shippingAddressLastName: string;

  @Column({ name: 'shipping_address_address1', type: 'varchar', length: 255, nullable: true })
  shippingAddressAddress1: string;

  @Column({ name: 'shipping_address_address2', type: 'varchar', length: 255, nullable: true })
  shippingAddressAddress2: string;

  @Column({ name: 'shipping_address_city', type: 'varchar', length: 255, nullable: true })
  shippingAddressCity: string;

  @Column({ name: 'shipping_address_province', type: 'varchar', length: 255, nullable: true })
  shippingAddressProvince: string;

  @Column({ name: 'shipping_address_province_code', type: 'varchar', length: 10, nullable: true })
  shippingAddressProvinceCode: string;

  @Column({ name: 'shipping_address_country', type: 'varchar', length: 255, nullable: true })
  shippingAddressCountry: string;

  @Column({ name: 'shipping_address_country_code', type: 'varchar', length: 10, nullable: true })
  shippingAddressCountryCode: string;

  @Column({ name: 'shipping_address_zip', type: 'varchar', length: 20, nullable: true })
  shippingAddressZip: string;

  @Column({ name: 'product_description', type: 'text', nullable: true })
  productDescription: string;

  // --- Text evidence: merchant-editable ---
  @Column({ name: 'uncategorized_text', type: 'text', nullable: true })
  uncategorizedText: string;

  @Column({ name: 'access_activity_log', type: 'text', nullable: true })
  accessActivityLog: string;

  @Column({ name: 'cancellation_policy_disclosure', type: 'text', nullable: true })
  cancellationPolicyDisclosure: string;

  @Column({ name: 'cancellation_rebuttal', type: 'text', nullable: true })
  cancellationRebuttal: string;

  @Column({ name: 'refund_policy_disclosure', type: 'text', nullable: true })
  refundPolicyDisclosure: string;

  @Column({ name: 'refund_refusal_explanation', type: 'text', nullable: true })
  refundRefusalExplanation: string;

  // --- File fields (Shopify Files URLs) ---
  @Column({ name: 'shipping_documentation_file_url', type: 'varchar', length: 500, nullable: true })
  shippingDocumentationFileUrl: string;

  @Column({ name: 'customer_communication_file_url', type: 'varchar', length: 500, nullable: true })
  customerCommunicationFileUrl: string;

  @Column({ name: 'refund_policy_file_url', type: 'varchar', length: 500, nullable: true })
  refundPolicyFileUrl: string;

  @Column({ name: 'cancellation_policy_file_url', type: 'varchar', length: 500, nullable: true })
  cancellationPolicyFileUrl: string;

  @Column({ name: 'service_documentation_file_url', type: 'varchar', length: 500, nullable: true })
  serviceDocumentationFileUrl: string;

  @Column({ name: 'uncategorized_file_url', type: 'varchar', length: 500, nullable: true })
  uncategorizedFileUrl: string;

  // --- PDF ---
  @Column({ name: 'generated_pdf_url', type: 'varchar', length: 500, nullable: true })
  generatedPdfUrl: string;

  @Column({ name: 'pdf_generated_at', type: 'datetime', nullable: true })
  pdfGeneratedAt: Date;

  // --- Meta ---
  @Column({ name: 'auto_filled_fields', type: 'json', nullable: true })
  autoFilledFields: string[];

  @Column({ name: 'merchant_edited_fields', type: 'json', nullable: true })
  merchantEditedFields: string[];

  @Column({ name: 'is_submitted', type: 'boolean', default: false })
  isSubmitted: boolean;

  @Column({ name: 'submitted_at', type: 'datetime', nullable: true })
  submittedAt: Date;

  @Column({ name: 'last_saved_at', type: 'datetime', nullable: true })
  lastSavedAt: Date;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updated_at' })
  updatedAt: Date;
}
```

- [ ] **Step 3: Cập nhật `dispute.module.ts` — import entities mới**

Modify: `backend/src/modules/dispute/dispute.module.ts`

Thêm `PreDisputeEvidence` và `DisputeEvidenceDraft` vào `TypeOrmModule.forFeature()`. Thêm evidence services vào providers + exports. (Services sẽ được tạo ở các task sau, tạm comment hoặc thêm sau khi tạo xong.)

```typescript
// Thêm vào imports
import { PreDisputeEvidence } from './entities/pre-dispute-evidence.entity';
import { DisputeEvidenceDraft } from './entities/dispute-evidence-draft.entity';

@Module({
  imports: [
    TypeOrmModule.forFeature([
      ShopDisputeSetting,
      DisputeRecord,
      UserSetting,
      PreDisputeEvidence,      // MỚI
      DisputeEvidenceDraft,    // MỚI
    ]),
    ApiModule,
  ],
  controllers: [DisputeController],
  providers: [
    DisputeService,
    DisputeNotificationService,
    // Evidence services — sẽ thêm ở Task 3-10
  ],
  exports: [
    DisputeService,
    DisputeNotificationService,
  ],
})
export class DisputeModule {}
```

- [ ] **Step 4: Chạy app để verify TypeORM sync entities**

Run: `cd blockify-fraud/backend && npm run start:dev`
Expected: App khởi động thành công, TypeORM tạo 2 bảng mới `pre_dispute_evidence` + `dispute_evidence_drafts` (nếu synchronize=true) hoặc cần migration.

---

### Task 2: Constants + DTOs

**Files:**
- Modify: `backend/src/modules/dispute/types/dispute.constant.ts`
- Create: `backend/src/modules/dispute/dto/evidence.dto.ts`

- [ ] **Step 1: Thêm constants cho order evidence queue và file fields**

Modify: `backend/src/modules/dispute/types/dispute.constant.ts`

```typescript
// Thêm vào cuối file

// --- Order Evidence Queue (proactive collection) ---
export const ORDER_EVIDENCE_QUEUE = 'order_evidence_queue';
export const ORDER_EVIDENCE_DLX = 'order_evidence_dlx';
export const ORDER_EVIDENCE_DLQ = 'order_evidence_dlq';
export const ORDER_EVIDENCE_RETRY_QUEUES = [
  'order_evidence_retry_1m',
  'order_evidence_retry_5m',
  'order_evidence_retry_15m',
];
export const ORDER_EVIDENCE_PATTERN = {
  PROCESS_WEBHOOK: 'order_evidence.process_webhook',
};

// --- Order webhook topics ---
export const ORDER_WEBHOOK_TOPICS = {
  ORDERS_CREATE: 'orders/create',
  ORDERS_FULFILLED: 'orders/fulfilled',
  ORDERS_UPDATED: 'orders/updated',
};

// --- Evidence file fields ---
export const EVIDENCE_FILE_FIELDS = [
  'shipping_documentation_file',
  'customer_communication_file',
  'refund_policy_file',
  'cancellation_policy_file',
  'service_documentation_file',
  'uncategorized_file',
] as const;

export type EvidenceFileField = (typeof EVIDENCE_FILE_FIELDS)[number];

// Map file field name → draft entity column name (append _url)
export const FILE_FIELD_TO_COLUMN: Record<EvidenceFileField, string> = {
  shipping_documentation_file: 'shippingDocumentationFileUrl',
  customer_communication_file: 'customerCommunicationFileUrl',
  refund_policy_file: 'refundPolicyFileUrl',
  cancellation_policy_file: 'cancellationPolicyFileUrl',
  service_documentation_file: 'serviceDocumentationFileUrl',
  uncategorized_file: 'uncategorizedFileUrl',
};

// Map file field → Shopify mutation input field name
export const FILE_FIELD_TO_SHOPIFY: Record<EvidenceFileField, string> = {
  shipping_documentation_file: 'shippingDocumentationFile',
  customer_communication_file: 'customerCommunicationFile',
  refund_policy_file: 'refundPolicyFile',
  cancellation_policy_file: 'cancellationPolicyFile',
  service_documentation_file: 'serviceDocumentationFile',
  uncategorized_file: 'uncategorizedFile',
};

export const MAX_EVIDENCE_FILE_SIZE = 5 * 1024 * 1024; // 5MB
export const ALLOWED_EVIDENCE_MIME_TYPES = [
  'application/pdf',
  'image/png',
  'image/jpeg',
];

export interface IOrderEvidenceWebhookPayload {
  identifierId: string;
  topic: string;
  payload: any;
  retryCount: number;
}
```

- [ ] **Step 2: Tạo DTOs cho evidence endpoints**

```typescript
// backend/src/modules/dispute/dto/evidence.dto.ts
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsString, IsOptional, IsNotEmpty, IsIn } from 'class-validator';
import { EVIDENCE_FILE_FIELDS, EvidenceFileField } from '../types/dispute.constant';

// --- Query DTO (dùng chung cho tất cả evidence endpoints) ---
export class EvidenceQueryDto {
  @ApiProperty()
  @IsString()
  @IsNotEmpty()
  identifierId: string;
}

// --- Save Draft DTO ---
export class SaveEvidenceDraftDto {
  @ApiPropertyOptional() @IsOptional() @IsString() customerEmailAddress?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() customerFirstName?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() customerLastName?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() customerPurchaseIp?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressFirstName?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressLastName?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressAddress1?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressAddress2?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressCity?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressProvince?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressProvinceCode?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressCountry?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressCountryCode?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() billingAddressZip?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressFirstName?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressLastName?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressAddress1?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressAddress2?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressCity?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressProvince?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressProvinceCode?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressCountry?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressCountryCode?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() shippingAddressZip?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() productDescription?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() uncategorizedText?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() accessActivityLog?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() cancellationPolicyDisclosure?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() cancellationRebuttal?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() refundPolicyDisclosure?: string;
  @ApiPropertyOptional() @IsOptional() @IsString() refundRefusalExplanation?: string;
}

// --- Upload file query param ---
export class UploadEvidenceFileQueryDto {
  @ApiProperty({ enum: EVIDENCE_FILE_FIELDS })
  @IsString()
  @IsIn(EVIDENCE_FILE_FIELDS)
  fieldName: EvidenceFileField;
}

// --- Response DTOs ---
export class ChecklistItem {
  key: string;
  label: string;
  passed: boolean;
}

export class EvidenceDraftResponse {
  id: number;
  disputeId: number;
  disputeReason: string;
  disputeStatus: string;
  evidenceDueBy: string;
  orderName: string;
  // Text fields
  customerEmailAddress: string | null;
  customerFirstName: string | null;
  customerLastName: string | null;
  customerPurchaseIp: string | null;
  billingAddress: Record<string, string> | null;
  shippingAddress: Record<string, string> | null;
  productDescription: string | null;
  uncategorizedText: string | null;
  accessActivityLog: string | null;
  cancellationPolicyDisclosure: string | null;
  cancellationRebuttal: string | null;
  refundPolicyDisclosure: string | null;
  refundRefusalExplanation: string | null;
  // File URLs
  shippingDocumentationFileUrl: string | null;
  customerCommunicationFileUrl: string | null;
  refundPolicyFileUrl: string | null;
  cancellationPolicyFileUrl: string | null;
  serviceDocumentationFileUrl: string | null;
  uncategorizedFileUrl: string | null;
  // PDF
  generatedPdfUrl: string | null;
  pdfGeneratedAt: string | null;
  // Meta
  autoFilledFields: string[];
  merchantEditedFields: string[];
  isSubmitted: boolean;
  submittedAt: string | null;
  lastSavedAt: string | null;
  // Checklist
  checklist: ChecklistItem[];
  // Fulfillment (from pre_dispute_evidence, for display)
  fulfillmentData: Array<{
    trackingNumber: string;
    trackingUrl: string;
    carrier: string;
    shippingDate: string;
    status: string;
  }> | null;
}
```

- [ ] **Step 3: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS — không có type errors

---

### Task 3: EvidenceCollectorService — Proactive Collection

**Files:**
- Create: `backend/src/modules/dispute/evidence/evidence-collector.service.ts`

- [ ] **Step 1: Tạo service với 3 proactive methods + helper**

```typescript
// backend/src/modules/dispute/evidence/evidence-collector.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { PreDisputeEvidence } from '../entities/pre-dispute-evidence.entity';
import { DisputeEvidenceDraft } from '../entities/dispute-evidence-draft.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { DisputeStatusEnum } from '../types/dispute.constant';

@Injectable()
export class EvidenceCollectorService {
  private readonly logger = new Logger(EvidenceCollectorService.name);

  constructor(
    @InjectRepository(PreDisputeEvidence)
    private readonly preEvidenceRepo: Repository<PreDisputeEvidence>,
    @InjectRepository(DisputeEvidenceDraft)
    private readonly draftRepo: Repository<DisputeEvidenceDraft>,
    @InjectRepository(DisputeRecord)
    private readonly disputeRepo: Repository<DisputeRecord>,
  ) {}

  /**
   * orders/create → upsert pre_dispute_evidence với customer, address, product data
   */
  async collectFromOrderCreated(identifierId: string, payload: any): Promise<void> {
    const orderId = String(payload.admin_graphql_api_id || payload.id);
    const orderName = payload.name || '';

    const collectedFields: string[] = [];
    const data: Partial<PreDisputeEvidence> = {
      identifierId,
      shopifyOrderId: orderId,
      orderName,
    };

    // Customer
    if (payload.email) {
      data.customerEmail = payload.email;
      collectedFields.push('customer_email');
    }
    if (payload.customer) {
      data.customerFirstName = payload.customer.first_name || null;
      data.customerLastName = payload.customer.last_name || null;
      collectedFields.push('customer_first_name', 'customer_last_name');
    }
    if (payload.browser_ip) {
      data.customerPurchaseIp = payload.browser_ip;
      collectedFields.push('customer_purchase_ip');
    }

    // Billing address
    if (payload.billing_address) {
      data.billingAddress = this.extractAddress(payload.billing_address);
      collectedFields.push('billing_address');
    }

    // Shipping address
    if (payload.shipping_address) {
      data.shippingAddress = this.extractAddress(payload.shipping_address);
      collectedFields.push('shipping_address');
    }

    // Product description
    if (payload.line_items?.length) {
      data.productDescription = this.buildProductDescription(payload.line_items);
      collectedFields.push('product_description');
    }

    // Transaction data (AVS/CVV from payment_details)
    if (payload.payment_details || payload.payment_gateway_names) {
      data.transactionData = {
        avsResultCode: payload.payment_details?.avs_result_code || null,
        cvvResultCode: payload.payment_details?.cvv_result_code || null,
        paymentGateway: payload.payment_gateway_names?.[0] || null,
      };
      collectedFields.push('transaction_data');
    }

    data.collectedFields = collectedFields;

    // Upsert by (identifierId, shopifyOrderId)
    const existing = await this.preEvidenceRepo.findOne({
      where: { identifierId, shopifyOrderId: orderId },
    });

    if (existing) {
      await this.preEvidenceRepo.update(existing.id, data);
    } else {
      await this.preEvidenceRepo.save(this.preEvidenceRepo.create(data));
    }

    this.logger.log(`Collected order data for ${orderName} (${identifierId})`);
  }

  /**
   * orders/fulfilled → append fulfillment data vào pre_dispute_evidence
   */
  async collectFromOrderFulfilled(identifierId: string, payload: any): Promise<void> {
    const orderId = String(payload.admin_graphql_api_id || payload.id);

    const existing = await this.preEvidenceRepo.findOne({
      where: { identifierId, shopifyOrderId: orderId },
    });

    if (!existing) {
      // Order chưa có pre_dispute_evidence → tạo mới với chỉ fulfillment data
      await this.collectFromOrderCreated(identifierId, payload);
    }

    // Extract fulfillment data
    const fulfillments = (payload.fulfillments || []).map((f: any) => ({
      trackingNumber: f.tracking_number || null,
      trackingUrl: f.tracking_url || null,
      carrier: f.tracking_company || null,
      shippingDate: f.created_at || null,
      status: f.shipment_status || f.status || null,
    }));

    if (fulfillments.length === 0) return;

    const current = existing?.fulfillmentData || [];
    // Merge: replace existing by tracking number, append new
    const merged = [...current];
    for (const newF of fulfillments) {
      const idx = merged.findIndex((e) => e.trackingNumber === newF.trackingNumber);
      if (idx >= 0) {
        merged[idx] = newF;
      } else {
        merged.push(newF);
      }
    }

    await this.preEvidenceRepo.update(
      { identifierId, shopifyOrderId: orderId },
      {
        fulfillmentData: merged,
        collectedFields: [...new Set([...(existing?.collectedFields || []), 'fulfillment_data'])],
      },
    );

    // Nếu order có dispute NEEDS_RESPONSE → cập nhật draft
    await this.updateDraftIfDisputeExists(identifierId, orderId, { fulfillmentData: merged });

    this.logger.log(`Collected fulfillment for order ${orderId} (${identifierId})`);
  }

  /**
   * orders/updated → re-collect customer/address, update fulfillment nếu có
   */
  async collectFromOrderUpdated(identifierId: string, payload: any): Promise<void> {
    const orderId = String(payload.admin_graphql_api_id || payload.id);

    const existing = await this.preEvidenceRepo.findOne({
      where: { identifierId, shopifyOrderId: orderId },
    });

    if (!existing) {
      // Chưa có record → tạo mới bằng collectFromOrderCreated
      await this.collectFromOrderCreated(identifierId, payload);
      return;
    }

    // Re-collect changeable fields
    const updates: Partial<PreDisputeEvidence> = {};
    if (payload.email) updates.customerEmail = payload.email;
    if (payload.shipping_address) updates.shippingAddress = this.extractAddress(payload.shipping_address);
    if (payload.billing_address) updates.billingAddress = this.extractAddress(payload.billing_address);

    // Re-collect fulfillment if present
    if (payload.fulfillments?.length) {
      const fulfillments = payload.fulfillments.map((f: any) => ({
        trackingNumber: f.tracking_number || null,
        trackingUrl: f.tracking_url || null,
        carrier: f.tracking_company || null,
        shippingDate: f.created_at || null,
        status: f.shipment_status || f.status || null,
      }));
      const current = existing.fulfillmentData || [];
      const merged = [...current];
      for (const newF of fulfillments) {
        const idx = merged.findIndex((e) => e.trackingNumber === newF.trackingNumber);
        if (idx >= 0) merged[idx] = newF;
        else merged.push(newF);
      }
      updates.fulfillmentData = merged;
    }

    if (Object.keys(updates).length > 0) {
      await this.preEvidenceRepo.update(existing.id, updates);
    }

    // Nếu order có dispute NEEDS_RESPONSE → propagate updates
    await this.updateDraftIfDisputeExists(identifierId, orderId, updates);

    this.logger.log(`Updated order evidence for ${orderId} (${identifierId})`);
  }

  // --- Private helpers ---

  private async updateDraftIfDisputeExists(
    identifierId: string,
    shopifyOrderId: string,
    updates: Partial<any>,
  ): Promise<void> {
    const dispute = await this.disputeRepo.findOne({
      where: {
        identifierId,
        orderId: shopifyOrderId,
        status: DisputeStatusEnum.NEEDS_RESPONSE,
      },
    });

    if (!dispute) return; // E07: no-op nếu không có dispute

    const draft = await this.draftRepo.findOne({
      where: { disputeId: dispute.id },
    });

    if (!draft || draft.isSubmitted) return;

    // Map pre_dispute fields → draft fields (chỉ update nếu draft chưa bị merchant edit)
    const draftUpdates: Partial<DisputeEvidenceDraft> = {};
    const editedFields = draft.merchantEditedFields || [];

    if (updates.customerEmail && !editedFields.includes('customerEmailAddress')) {
      draftUpdates.customerEmailAddress = updates.customerEmail;
    }
    if (updates.shippingAddress && !editedFields.includes('shippingAddress')) {
      this.mapAddressToDraft(updates.shippingAddress, 'shippingAddress', draftUpdates);
    }
    if (updates.billingAddress && !editedFields.includes('billingAddress')) {
      this.mapAddressToDraft(updates.billingAddress, 'billingAddress', draftUpdates);
    }
    // fulfillmentData không map trực tiếp vào draft columns — chỉ dùng cho display/narrative

    if (Object.keys(draftUpdates).length > 0) {
      await this.draftRepo.update(draft.id, draftUpdates);
    }
  }

  private extractAddress(addr: any): Record<string, string> {
    return {
      firstName: addr.first_name || '',
      lastName: addr.last_name || '',
      address1: addr.address1 || '',
      address2: addr.address2 || '',
      city: addr.city || '',
      province: addr.province || '',
      provinceCode: addr.province_code || '',
      country: addr.country || '',
      countryCode: addr.country_code || '',
      zip: addr.zip || '',
    };
  }

  private buildProductDescription(lineItems: any[]): string {
    return lineItems
      .map((item: any) => {
        const qty = item.quantity || 1;
        const title = item.title || 'Unknown product';
        const variant = item.variant_title ? ` (${item.variant_title})` : '';
        return `${qty}x ${title}${variant}`;
      })
      .join('; ');
  }

  private mapAddressToDraft(
    address: Record<string, string>,
    prefix: 'billingAddress' | 'shippingAddress',
    target: Partial<DisputeEvidenceDraft>,
  ): void {
    const map: Record<string, string> = {
      firstName: `${prefix}FirstName`,
      lastName: `${prefix}LastName`,
      address1: `${prefix}Address1`,
      address2: `${prefix}Address2`,
      city: `${prefix}City`,
      province: `${prefix}Province`,
      provinceCode: `${prefix}ProvinceCode`,
      country: `${prefix}Country`,
      countryCode: `${prefix}CountryCode`,
      zip: `${prefix}Zip`,
    };
    for (const [key, col] of Object.entries(map)) {
      if (address[key] !== undefined) {
        (target as any)[col] = address[key];
      }
    }
  }
}
```

- [ ] **Step 2: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 4: Order Evidence RabbitMQ Processor + Webhook Registration

**Files:**
- Create: `backend/src/worker/rmq/processors/order-evidence.processor.ts`
- Modify: `backend/src/modules/dispute/dispute.service.ts`

- [ ] **Step 1: Tạo RMQ processor cho orders/* webhooks**

Theo cùng pattern với `dispute.processor.ts` — retry 1m/5m/15m, DLQ after 3 retries.

```typescript
// backend/src/worker/rmq/processors/order-evidence.processor.ts
import { Controller, Logger } from '@nestjs/common';
import { Ctx, EventPattern, Payload, RmqContext } from '@nestjs/microservices';
import { EvidenceCollectorService } from '../../../modules/dispute/evidence/evidence-collector.service';
import {
  ORDER_EVIDENCE_PATTERN,
  ORDER_EVIDENCE_RETRY_QUEUES,
  ORDER_EVIDENCE_DLQ,
  ORDER_WEBHOOK_TOPICS,
  IOrderEvidenceWebhookPayload,
} from '../../../modules/dispute/types/dispute.constant';

const RETRY_DELAYS = [60_000, 300_000, 900_000];
const MAX_RETRIES = 3;

@Controller()
export class OrderEvidenceProcessor {
  private readonly logger = new Logger(OrderEvidenceProcessor.name);

  constructor(
    private readonly evidenceCollector: EvidenceCollectorService,
  ) {}

  @EventPattern(ORDER_EVIDENCE_PATTERN.PROCESS_WEBHOOK)
  async handleOrderWebhook(
    @Payload() data: IOrderEvidenceWebhookPayload,
    @Ctx() context: RmqContext,
  ): Promise<void> {
    const channel = context.getChannelRef();
    const originalMsg = context.getMessage();

    try {
      const { identifierId, topic, payload } = data;

      switch (topic) {
        case ORDER_WEBHOOK_TOPICS.ORDERS_CREATE:
          await this.evidenceCollector.collectFromOrderCreated(identifierId, payload);
          break;
        case ORDER_WEBHOOK_TOPICS.ORDERS_FULFILLED:
          await this.evidenceCollector.collectFromOrderFulfilled(identifierId, payload);
          break;
        case ORDER_WEBHOOK_TOPICS.ORDERS_UPDATED:
          await this.evidenceCollector.collectFromOrderUpdated(identifierId, payload);
          break;
        default:
          this.logger.warn(`Unknown order topic: ${topic}`);
      }

      channel.ack(originalMsg);
    } catch (error) {
      this.logger.error(
        `Error processing order webhook: ${error.message}`,
        error.stack,
      );

      const retryCount = data.retryCount || 0;
      if (retryCount < MAX_RETRIES) {
        // Publish to retry queue
        const retryQueue = ORDER_EVIDENCE_RETRY_QUEUES[retryCount];
        channel.sendToQueue(
          retryQueue,
          Buffer.from(
            JSON.stringify({ ...data, retryCount: retryCount + 1 }),
          ),
          { expiration: String(RETRY_DELAYS[retryCount]) },
        );
        channel.ack(originalMsg);
      } else {
        // Send to DLQ
        channel.sendToQueue(
          ORDER_EVIDENCE_DLQ,
          Buffer.from(JSON.stringify(data)),
        );
        channel.ack(originalMsg);
        this.logger.error(
          `Order evidence webhook exhausted retries, sent to DLQ: ${data.topic} for ${data.identifierId}`,
        );
      }
    }
  }
}
```

- [ ] **Step 2: Cập nhật webhook registration — thêm orders/* topics**

Modify: `backend/src/modules/dispute/dispute.service.ts` — method `registerDisputeWebhooks()`

Tìm method `registerDisputeWebhooks()` và thêm 3 order topics vào danh sách webhook subscription. Method hiện tại đăng ký `disputes/create` + `disputes/update`. Thêm:

```typescript
// Trong registerDisputeWebhooks(), thêm vào mảng topics:
const topics = [
  'disputes/create',
  'disputes/update',
  'orders/create',       // MỚI - proactive evidence collection
  'orders/fulfilled',    // MỚI - fulfillment data collection
  'orders/updated',      // MỚI - ongoing updates
];

// Mỗi topic gọi webhookSubscriptionCreate mutation (pattern giống hiện có)
for (const topic of topics) {
  await this.shopifyGraphQLApiService.runQuery(/* ... */);
}
```

- [ ] **Step 3: Cập nhật Shopify webhook handler để route orders/* tới order_evidence_queue**

Tìm `shopify.controller.ts` hoặc `shopify.service.ts` nơi `handleShopifyWebhook()` route topics → queues. Thêm cases mới:

```typescript
case ORDER_WEBHOOK_TOPICS.ORDERS_CREATE:
case ORDER_WEBHOOK_TOPICS.ORDERS_FULFILLED:
case ORDER_WEBHOOK_TOPICS.ORDERS_UPDATED:
  this.orderEvidenceClient.emit(ORDER_EVIDENCE_PATTERN.PROCESS_WEBHOOK, {
    identifierId: shop,
    topic,
    payload: request.body,
    retryCount: 0,
  });
  break;
```

- [ ] **Step 4: Verify compilation + RMQ connection**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 5: EvidenceCollectorService — Reactive Merge on Dispute Created

**Files:**
- Modify: `backend/src/modules/dispute/evidence/evidence-collector.service.ts`
- Modify: `backend/src/worker/rmq/processors/dispute.processor.ts`

- [ ] **Step 1: Thêm method `onDisputeCreated()` vào EvidenceCollectorService**

Thêm vào `evidence-collector.service.ts`:

```typescript
/**
 * disputes/create → merge pre_dispute_evidence + Shopify API → tạo draft
 * Gọi từ dispute.processor.ts sau khi tạo dispute record
 */
async onDisputeCreated(identifierId: string, disputeRecord: DisputeRecord): Promise<void> {
  // Đã có draft? (idempotency)
  const existingDraft = await this.draftRepo.findOne({
    where: { disputeId: disputeRecord.id },
  });
  if (existingDraft) {
    this.logger.log(`Draft already exists for dispute ${disputeRecord.id}, skipping`);
    return;
  }

  // 1. Lookup pre_dispute_evidence
  const preEvidence = await this.preEvidenceRepo.findOne({
    where: { identifierId, shopifyOrderId: disputeRecord.orderId },
  });

  // 2. Tạo draft mới
  const draft = this.draftRepo.create({
    identifierId,
    disputeId: disputeRecord.id,
    shopifyOrderId: disputeRecord.orderId,
  });

  const autoFilledFields: string[] = [];

  // 3. Merge pre_dispute_evidence nếu có
  if (preEvidence) {
    if (preEvidence.customerEmail) {
      draft.customerEmailAddress = preEvidence.customerEmail;
      autoFilledFields.push('customerEmailAddress');
    }
    if (preEvidence.customerFirstName) {
      draft.customerFirstName = preEvidence.customerFirstName;
      autoFilledFields.push('customerFirstName');
    }
    if (preEvidence.customerLastName) {
      draft.customerLastName = preEvidence.customerLastName;
      autoFilledFields.push('customerLastName');
    }
    if (preEvidence.customerPurchaseIp) {
      draft.customerPurchaseIp = preEvidence.customerPurchaseIp;
      autoFilledFields.push('customerPurchaseIp');
    }
    if (preEvidence.billingAddress) {
      this.mapAddressToDraft(preEvidence.billingAddress, 'billingAddress', draft);
      autoFilledFields.push('billingAddress');
    }
    if (preEvidence.shippingAddress) {
      this.mapAddressToDraft(preEvidence.shippingAddress, 'shippingAddress', draft);
      autoFilledFields.push('shippingAddress');
    }
    if (preEvidence.productDescription) {
      draft.productDescription = preEvidence.productDescription;
      autoFilledFields.push('productDescription');
    }
  }

  // 4. TODO Task 8: Generate narrative template sau khi EvidenceNarrativeService ready
  // draft.uncategorizedText = await this.narrativeService.generate(draft, disputeRecord, preEvidence);

  draft.autoFilledFields = autoFilledFields;
  draft.merchantEditedFields = [];

  await this.draftRepo.save(draft);
  this.logger.log(`Created evidence draft for dispute ${disputeRecord.id}`);
}
```

- [ ] **Step 2: Cập nhật dispute.processor.ts — gọi onDisputeCreated sau khi tạo dispute record**

Modify: `backend/src/worker/rmq/processors/dispute.processor.ts`

Trong handler cho `disputes/create`, sau khi `disputeService` tạo/update dispute record, thêm:

```typescript
// Sau dòng tạo dispute record thành công
if (topic === DISPUTE_WEBHOOK_TOPICS.DISPUTES_CREATE) {
  // ... existing code tạo dispute record ...

  // MỚI: Tạo evidence draft
  try {
    await this.evidenceCollector.onDisputeCreated(identifierId, disputeRecord);
  } catch (err) {
    this.logger.error(`Failed to create evidence draft: ${err.message}`, err.stack);
    // Không throw — dispute record đã tạo thành công, evidence draft có thể retry
  }
}
```

Inject `EvidenceCollectorService` vào constructor của `DisputeProcessor`.

- [ ] **Step 3: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 6: EvidenceService — CRUD Draft

**Files:**
- Create: `backend/src/modules/dispute/evidence/evidence.service.ts`

- [ ] **Step 1: Tạo EvidenceService với getDraft + saveDraft**

```typescript
// backend/src/modules/dispute/evidence/evidence.service.ts
import { Injectable, Logger, NotFoundException, BadRequestException, ConflictException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { DisputeEvidenceDraft } from '../entities/dispute-evidence-draft.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { PreDisputeEvidence } from '../entities/pre-dispute-evidence.entity';
import { SaveEvidenceDraftDto, EvidenceDraftResponse, ChecklistItem } from '../dto/evidence.dto';
import { DisputeStatusEnum } from '../types/dispute.constant';

@Injectable()
export class EvidenceService {
  private readonly logger = new Logger(EvidenceService.name);

  constructor(
    @InjectRepository(DisputeEvidenceDraft)
    private readonly draftRepo: Repository<DisputeEvidenceDraft>,
    @InjectRepository(DisputeRecord)
    private readonly disputeRepo: Repository<DisputeRecord>,
    @InjectRepository(PreDisputeEvidence)
    private readonly preEvidenceRepo: Repository<PreDisputeEvidence>,
  ) {}

  /**
   * GET /disputes/:id/evidence
   * Trả draft + checklist + fulfillment data (for display)
   */
  async getDraft(identifierId: string, disputeId: number): Promise<EvidenceDraftResponse> {
    const dispute = await this.disputeRepo.findOne({
      where: { id: disputeId, identifierId },
    });
    if (!dispute) {
      throw new NotFoundException('Dispute not found');
    }

    const draft = await this.draftRepo.findOne({
      where: { disputeId: dispute.id },
    });
    if (!draft) {
      throw new NotFoundException('Evidence draft not found. Draft is created automatically when dispute is received.');
    }

    // Lấy fulfillment data từ pre_dispute_evidence (cho display, không lưu trong draft)
    const preEvidence = await this.preEvidenceRepo.findOne({
      where: { identifierId, shopifyOrderId: dispute.orderId },
    });

    // Build checklist (sẽ dùng EvidenceChecklistService ở Task 10)
    const checklist: ChecklistItem[] = [];

    return this.buildResponse(draft, dispute, preEvidence, checklist);
  }

  /**
   * PUT /disputes/:id/evidence
   * Save draft — partial update text fields
   */
  async saveDraft(
    identifierId: string,
    disputeId: number,
    dto: SaveEvidenceDraftDto,
  ): Promise<EvidenceDraftResponse> {
    const dispute = await this.disputeRepo.findOne({
      where: { id: disputeId, identifierId },
    });
    if (!dispute) throw new NotFoundException('Dispute not found');

    const draft = await this.draftRepo.findOne({
      where: { disputeId: dispute.id },
    });
    if (!draft) throw new NotFoundException('Evidence draft not found');
    if (draft.isSubmitted) throw new ConflictException('Evidence already submitted');

    // Track merchant-edited fields
    const editedFields = new Set(draft.merchantEditedFields || []);
    const updates: Partial<DisputeEvidenceDraft> = {};

    for (const [key, value] of Object.entries(dto)) {
      if (value !== undefined) {
        (updates as any)[key] = value;
        editedFields.add(key);
      }
    }

    updates.merchantEditedFields = [...editedFields];
    updates.lastSavedAt = new Date();

    await this.draftRepo.update(draft.id, updates);

    return this.getDraft(identifierId, disputeId);
  }

  /**
   * POST /disputes/:id/evidence/upload-file
   * Update file URL in draft after Shopify Files upload (done by controller/pipe)
   */
  async updateFileUrl(
    identifierId: string,
    disputeId: number,
    columnName: string,
    fileUrl: string,
  ): Promise<void> {
    const dispute = await this.disputeRepo.findOne({
      where: { id: disputeId, identifierId },
    });
    if (!dispute) throw new NotFoundException('Dispute not found');

    const draft = await this.draftRepo.findOne({
      where: { disputeId: dispute.id },
    });
    if (!draft) throw new NotFoundException('Evidence draft not found');
    if (draft.isSubmitted) throw new ConflictException('Evidence already submitted');

    await this.draftRepo.update(draft.id, {
      [columnName]: fileUrl,
      lastSavedAt: new Date(),
    });
  }

  /**
   * DELETE /disputes/:id/evidence/file/:fieldName
   * Reset file URL to null
   */
  async deleteFile(
    identifierId: string,
    disputeId: number,
    columnName: string,
  ): Promise<void> {
    const dispute = await this.disputeRepo.findOne({
      where: { id: disputeId, identifierId },
    });
    if (!dispute) throw new NotFoundException('Dispute not found');

    const draft = await this.draftRepo.findOne({
      where: { disputeId: dispute.id },
    });
    if (!draft) throw new NotFoundException('Evidence draft not found');
    if (draft.isSubmitted) throw new ConflictException('Evidence already submitted');

    await this.draftRepo.update(draft.id, {
      [columnName]: null,
      lastSavedAt: new Date(),
    });
  }

  // --- Response builder ---
  private buildResponse(
    draft: DisputeEvidenceDraft,
    dispute: DisputeRecord,
    preEvidence: PreDisputeEvidence | null,
    checklist: ChecklistItem[],
  ): EvidenceDraftResponse {
    return {
      id: draft.id,
      disputeId: draft.disputeId,
      disputeReason: dispute.reason,
      disputeStatus: dispute.status,
      evidenceDueBy: dispute.evidenceDueBy?.toISOString() || null,
      orderName: dispute.orderName || '',
      customerEmailAddress: draft.customerEmailAddress,
      customerFirstName: draft.customerFirstName,
      customerLastName: draft.customerLastName,
      customerPurchaseIp: draft.customerPurchaseIp,
      billingAddress: {
        firstName: draft.billingAddressFirstName || '',
        lastName: draft.billingAddressLastName || '',
        address1: draft.billingAddressAddress1 || '',
        address2: draft.billingAddressAddress2 || '',
        city: draft.billingAddressCity || '',
        province: draft.billingAddressProvince || '',
        provinceCode: draft.billingAddressProvinceCode || '',
        country: draft.billingAddressCountry || '',
        countryCode: draft.billingAddressCountryCode || '',
        zip: draft.billingAddressZip || '',
      },
      shippingAddress: {
        firstName: draft.shippingAddressFirstName || '',
        lastName: draft.shippingAddressLastName || '',
        address1: draft.shippingAddressAddress1 || '',
        address2: draft.shippingAddressAddress2 || '',
        city: draft.shippingAddressCity || '',
        province: draft.shippingAddressProvince || '',
        provinceCode: draft.shippingAddressProvinceCode || '',
        country: draft.shippingAddressCountry || '',
        countryCode: draft.shippingAddressCountryCode || '',
        zip: draft.shippingAddressZip || '',
      },
      productDescription: draft.productDescription,
      uncategorizedText: draft.uncategorizedText,
      accessActivityLog: draft.accessActivityLog,
      cancellationPolicyDisclosure: draft.cancellationPolicyDisclosure,
      cancellationRebuttal: draft.cancellationRebuttal,
      refundPolicyDisclosure: draft.refundPolicyDisclosure,
      refundRefusalExplanation: draft.refundRefusalExplanation,
      shippingDocumentationFileUrl: draft.shippingDocumentationFileUrl,
      customerCommunicationFileUrl: draft.customerCommunicationFileUrl,
      refundPolicyFileUrl: draft.refundPolicyFileUrl,
      cancellationPolicyFileUrl: draft.cancellationPolicyFileUrl,
      serviceDocumentationFileUrl: draft.serviceDocumentationFileUrl,
      uncategorizedFileUrl: draft.uncategorizedFileUrl,
      generatedPdfUrl: draft.generatedPdfUrl,
      pdfGeneratedAt: draft.pdfGeneratedAt?.toISOString() || null,
      autoFilledFields: draft.autoFilledFields || [],
      merchantEditedFields: draft.merchantEditedFields || [],
      isSubmitted: draft.isSubmitted,
      submittedAt: draft.submittedAt?.toISOString() || null,
      lastSavedAt: draft.lastSavedAt?.toISOString() || null,
      checklist,
      fulfillmentData: preEvidence?.fulfillmentData || null,
    };
  }
}
```

- [ ] **Step 2: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 7: Shopify Files Upload Service + File Upload Endpoint

**Files:**
- Modify: `backend/src/modules/dispute/evidence/evidence.service.ts`

- [ ] **Step 1: Thêm Shopify Files upload methods vào EvidenceService**

Thêm vào `evidence.service.ts`. Dùng 3-step flow: `stagedUploadsCreate` → HTTP upload → `fileCreate`.

```typescript
// Thêm dependency injection trong constructor:
// private readonly shopifyGraphQLApiService: ShopifyGraphQLApiService,

/**
 * Upload file lên Shopify Files API qua 3 bước:
 * 1. stagedUploadsCreate → nhận staged URL
 * 2. HTTP POST file → staged URL
 * 3. fileCreate → nhận permanent URL
 */
async uploadFileToShopify(
  identifierId: string,
  file: Express.Multer.File,
): Promise<string> {
  const accessToken = await this.getAccessToken(identifierId);

  // Step 1: Create staged upload
  const stagedUploadQuery = `
    mutation stagedUploadsCreate($input: [StagedUploadInput!]!) {
      stagedUploadsCreate(input: $input) {
        stagedTargets {
          url
          resourceUrl
          parameters { name value }
        }
        userErrors { field message }
      }
    }
  `;

  const stagedResult = await this.shopifyGraphQLApiService.runQuery(
    identifierId,
    accessToken,
    stagedUploadQuery,
    {
      input: [{
        resource: 'FILE',
        filename: file.originalname,
        mimeType: file.mimetype,
        fileSize: String(file.size),
        httpMethod: 'POST',
      }],
    },
  );

  const target = stagedResult.stagedUploadsCreate.stagedTargets[0];
  if (!target) {
    throw new BadRequestException('Failed to create staged upload');
  }

  // Step 2: Upload file to staged URL
  const formData = new FormData();
  for (const param of target.parameters) {
    formData.append(param.name, param.value);
  }
  formData.append('file', new Blob([file.buffer]), file.originalname);

  const uploadResponse = await fetch(target.url, {
    method: 'POST',
    body: formData,
  });

  if (!uploadResponse.ok) {
    throw new BadRequestException(`File upload failed: ${uploadResponse.statusText}`);
  }

  // Step 3: Create file record
  const fileCreateQuery = `
    mutation fileCreate($files: [FileCreateInput!]!) {
      fileCreate(files: $files) {
        files { url: fileStatus, alt }
        userErrors { field message }
      }
    }
  `;

  const fileResult = await this.shopifyGraphQLApiService.runQuery(
    identifierId,
    accessToken,
    fileCreateQuery,
    {
      files: [{
        originalSource: target.resourceUrl,
        contentType: file.mimetype === 'application/pdf' ? 'FILE' : 'IMAGE',
      }],
    },
  );

  // resourceUrl là permanent Shopify file URL
  return target.resourceUrl;
}

private async getAccessToken(identifierId: string): Promise<string> {
  // Reuse pattern từ dispute.service.ts — lấy từ UserSetting + cache
  // Import CustomCacheService hoặc delegate sang DisputeService.getAccessToken()
  // Implementation phụ thuộc vào cách project đã setup
  return ''; // TODO: wire vào existing getAccessToken method
}
```

**Note cho implementer:** Method `getAccessToken` cần wire vào cùng pattern mà `dispute.service.ts` dùng — lấy từ `UserSetting` entity + cache bằng `CustomCacheService`. Có thể inject `DisputeService` hoặc extract shared helper.

- [ ] **Step 2: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 8: EvidenceNarrativeService

**Files:**
- Create: `backend/src/modules/dispute/evidence/evidence-narrative.service.ts`
- Create: `backend/src/modules/dispute/templates/narrative/base.hbs`

- [ ] **Step 1: Tạo Handlebars narrative template**

```handlebars
{{! backend/src/modules/dispute/templates/narrative/base.hbs }}

IDENTITY VERIFICATION
The customer {{customerFirstName}} {{customerLastName}} ({{customerEmail}}) placed order {{orderName}} on {{orderDate}} from IP address {{customerPurchaseIp}}.
{{#if avsMatch}}AVS verification: billing address matched.{{/if}}
{{#if cvvMatch}}CVV verification: confirmed.{{/if}}

{{#if fulfillments.length}}
FULFILLMENT & DELIVERY
{{#each fulfillments}}
Shipment via {{this.carrier}}, tracking number {{this.trackingNumber}}.
Tracking URL: {{this.trackingUrl}}
Shipped on {{this.shippingDate}}. Current status: {{this.status}}.
{{/each}}
{{/if}}

PRODUCT DETAILS
{{productDescription}}

{{#if hasCustomerCommunication}}
CUSTOMER COMMUNICATION
Customer communication evidence has been provided as attachment.
{{/if}}

{{#if cancellationPolicyDisclosure}}
CANCELLATION POLICY
{{cancellationPolicyDisclosure}}
{{/if}}

{{#if refundPolicyDisclosure}}
REFUND POLICY
{{refundPolicyDisclosure}}
{{/if}}

CONCLUSION
Based on the evidence provided — including order details, customer verification, and fulfillment records — this order was legitimately placed and fulfilled. We respectfully request that this dispute be resolved in our favor.
```

- [ ] **Step 2: Tạo EvidenceNarrativeService**

```typescript
// backend/src/modules/dispute/evidence/evidence-narrative.service.ts
import { Injectable, Logger } from '@nestjs/common';
import * as Handlebars from 'handlebars';
import * as fs from 'fs';
import * as path from 'path';
import { DisputeEvidenceDraft } from '../entities/dispute-evidence-draft.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { PreDisputeEvidence } from '../entities/pre-dispute-evidence.entity';

@Injectable()
export class EvidenceNarrativeService {
  private readonly logger = new Logger(EvidenceNarrativeService.name);
  private template: Handlebars.TemplateDelegate;

  constructor() {
    const templatePath = path.join(__dirname, '..', 'templates', 'narrative', 'base.hbs');
    const templateSource = fs.readFileSync(templatePath, 'utf-8');
    this.template = Handlebars.compile(templateSource);
  }

  generate(
    draft: DisputeEvidenceDraft,
    dispute: DisputeRecord,
    preEvidence: PreDisputeEvidence | null,
  ): string {
    const context = {
      customerFirstName: draft.customerFirstName || 'N/A',
      customerLastName: draft.customerLastName || '',
      customerEmail: draft.customerEmailAddress || 'N/A',
      customerPurchaseIp: draft.customerPurchaseIp || 'N/A',
      orderName: dispute.orderName || 'N/A',
      orderDate: dispute.initiatedAt?.toISOString().split('T')[0] || 'N/A',
      productDescription: draft.productDescription || 'N/A',
      fulfillments: preEvidence?.fulfillmentData || [],
      avsMatch: preEvidence?.transactionData?.avsResultCode === 'Y',
      cvvMatch: preEvidence?.transactionData?.cvvResultCode === 'M',
      hasCustomerCommunication: !!draft.customerCommunicationFileUrl,
      cancellationPolicyDisclosure: draft.cancellationPolicyDisclosure || null,
      refundPolicyDisclosure: draft.refundPolicyDisclosure || null,
    };

    try {
      const narrative = this.template(context);
      // Clean up: remove empty lines from missing sections, trim
      return narrative.replace(/\n{3,}/g, '\n\n').trim();
    } catch (error) {
      this.logger.error(`Narrative generation failed: ${error.message}`);
      return 'Unable to auto-generate narrative. Please write your evidence summary manually.';
    }
  }
}
```

- [ ] **Step 3: Wire narrative generation vào EvidenceCollectorService.onDisputeCreated()**

Modify: `evidence-collector.service.ts` — inject `EvidenceNarrativeService`, uncomment narrative generation:

```typescript
// Trong constructor thêm:
private readonly narrativeService: EvidenceNarrativeService,

// Trong onDisputeCreated(), thay comment TODO bằng:
draft.uncategorizedText = this.narrativeService.generate(draft, disputeRecord, preEvidence);
autoFilledFields.push('uncategorizedText');
```

- [ ] **Step 4: Thêm re-generate narrative endpoint vào EvidenceService**

```typescript
// Trong evidence.service.ts thêm method:
async regenerateNarrative(identifierId: string, disputeId: number): Promise<string> {
  const dispute = await this.disputeRepo.findOne({ where: { id: disputeId, identifierId } });
  if (!dispute) throw new NotFoundException('Dispute not found');

  const draft = await this.draftRepo.findOne({ where: { disputeId: dispute.id } });
  if (!draft) throw new NotFoundException('Evidence draft not found');
  if (draft.isSubmitted) throw new ConflictException('Evidence already submitted');

  const preEvidence = await this.preEvidenceRepo.findOne({
    where: { identifierId, shopifyOrderId: dispute.orderId },
  });

  const narrative = this.narrativeService.generate(draft, dispute, preEvidence);
  await this.draftRepo.update(draft.id, { uncategorizedText: narrative, lastSavedAt: new Date() });

  return narrative;
}
```

Inject `EvidenceNarrativeService` trong constructor.

- [ ] **Step 5: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 9: EvidencePdfService

**Files:**
- Create: `backend/src/modules/dispute/evidence/evidence-pdf.service.ts`
- Create: `backend/src/modules/dispute/templates/pdf/evidence-report.hbs`

- [ ] **Step 1: Cài dependency**

Run: `cd blockify-fraud/backend && npm install html-pdf-node handlebars`

- [ ] **Step 2: Tạo PDF Handlebars template**

```handlebars
{{! backend/src/modules/dispute/templates/pdf/evidence-report.hbs }}
<!DOCTYPE html>
<html>
<head>
<style>
  body { font-family: Arial, sans-serif; font-size: 12px; color: #333; margin: 40px; }
  .cover { text-align: center; margin-bottom: 40px; border-bottom: 2px solid #333; padding-bottom: 20px; }
  .cover h1 { font-size: 24px; margin-bottom: 8px; }
  .cover .meta { font-size: 14px; color: #666; }
  .section { margin-bottom: 24px; }
  .section h2 { font-size: 16px; border-bottom: 1px solid #ccc; padding-bottom: 4px; margin-bottom: 12px; }
  .field { margin-bottom: 8px; }
  .field .label { font-weight: bold; display: inline-block; width: 200px; }
  .field .value { display: inline; }
  .narrative { white-space: pre-wrap; background: #f8f8f8; padding: 16px; border-radius: 4px; }
  .timeline { border-left: 3px solid #007bff; padding-left: 16px; }
  .timeline-item { margin-bottom: 12px; }
  .timeline-item .date { font-weight: bold; color: #007bff; }
  .image-embed { max-width: 100%; max-height: 400px; margin: 8px 0; }
  .footer { text-align: center; font-size: 10px; color: #999; margin-top: 40px; border-top: 1px solid #ccc; padding-top: 8px; }
</style>
</head>
<body>

<!-- COVER PAGE -->
<div class="cover">
  <h1>Dispute Evidence Report</h1>
  <div class="meta">
    <p>Order: {{orderName}} | Dispute Type: {{disputeType}} | Reason: {{disputeReason}}</p>
    <p>Amount: {{disputeAmount}} {{disputeCurrency}} | Due By: {{evidenceDueBy}}</p>
    <p>Generated: {{generatedAt}}</p>
  </div>
</div>

<!-- CUSTOMER & ORDER INFO -->
<div class="section">
  <h2>Customer & Order Information</h2>
  <div class="field"><span class="label">Customer Email:</span> <span class="value">{{customerEmail}}</span></div>
  <div class="field"><span class="label">Customer Name:</span> <span class="value">{{customerFirstName}} {{customerLastName}}</span></div>
  <div class="field"><span class="label">Purchase IP:</span> <span class="value">{{customerPurchaseIp}}</span></div>
  {{#if billingAddress}}
  <div class="field"><span class="label">Billing Address:</span> <span class="value">{{billingAddress}}</span></div>
  {{/if}}
  {{#if shippingAddress}}
  <div class="field"><span class="label">Shipping Address:</span> <span class="value">{{shippingAddress}}</span></div>
  {{/if}}
</div>

<!-- PRODUCT DETAILS -->
<div class="section">
  <h2>Product Details</h2>
  <p>{{productDescription}}</p>
</div>

<!-- FULFILLMENT TIMELINE -->
{{#if fulfillments.length}}
<div class="section">
  <h2>Fulfillment Timeline</h2>
  <div class="timeline">
    {{#each fulfillments}}
    <div class="timeline-item">
      <div class="date">{{this.shippingDate}}</div>
      <div>Carrier: {{this.carrier}} | Tracking: {{this.trackingNumber}}</div>
      <div>URL: {{this.trackingUrl}}</div>
      <div>Status: {{this.status}}</div>
    </div>
    {{/each}}
  </div>
</div>
{{/if}}

<!-- FILE UPLOADS -->
{{#if fileUploads.length}}
<div class="section">
  <h2>Supporting Documents</h2>
  {{#each fileUploads}}
  <div class="field">
    <span class="label">{{this.label}}:</span>
    {{#if this.isImage}}
    <br/><img class="image-embed" src="{{this.dataUri}}" alt="{{this.label}}"/>
    {{else}}
    <span class="value">See attached PDF: {{this.filename}}</span>
    {{/if}}
  </div>
  {{/each}}
</div>
{{/if}}

<!-- NARRATIVE -->
{{#if narrative}}
<div class="section">
  <h2>Evidence Narrative</h2>
  <div class="narrative">{{narrative}}</div>
</div>
{{/if}}

<div class="footer">
  Generated by Blockify Fraud Protection | {{generatedAt}}
</div>

</body>
</html>
```

- [ ] **Step 3: Tạo EvidencePdfService**

```typescript
// backend/src/modules/dispute/evidence/evidence-pdf.service.ts
import { Injectable, Logger, BadRequestException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import * as Handlebars from 'handlebars';
import * as htmlPdfNode from 'html-pdf-node';
import * as fs from 'fs';
import * as path from 'path';
import { DisputeEvidenceDraft } from '../entities/dispute-evidence-draft.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { PreDisputeEvidence } from '../entities/pre-dispute-evidence.entity';
import { EvidenceService } from './evidence.service';

@Injectable()
export class EvidencePdfService {
  private readonly logger = new Logger(EvidencePdfService.name);
  private pdfTemplate: Handlebars.TemplateDelegate;

  constructor(
    @InjectRepository(DisputeEvidenceDraft)
    private readonly draftRepo: Repository<DisputeEvidenceDraft>,
    @InjectRepository(DisputeRecord)
    private readonly disputeRepo: Repository<DisputeRecord>,
    @InjectRepository(PreDisputeEvidence)
    private readonly preEvidenceRepo: Repository<PreDisputeEvidence>,
    private readonly evidenceService: EvidenceService,
  ) {
    const templatePath = path.join(__dirname, '..', 'templates', 'pdf', 'evidence-report.hbs');
    const templateSource = fs.readFileSync(templatePath, 'utf-8');
    this.pdfTemplate = Handlebars.compile(templateSource);
  }

  /**
   * Generate PDF từ draft hiện tại, upload lên Shopify Files, lưu URL vào draft
   */
  async generateAndUpload(identifierId: string, disputeId: number): Promise<string> {
    const dispute = await this.disputeRepo.findOne({ where: { id: disputeId, identifierId } });
    if (!dispute) throw new BadRequestException('Dispute not found');

    const draft = await this.draftRepo.findOne({ where: { disputeId: dispute.id } });
    if (!draft) throw new BadRequestException('Evidence draft not found');

    const preEvidence = await this.preEvidenceRepo.findOne({
      where: { identifierId, shopifyOrderId: dispute.orderId },
    });

    // Build file uploads list with embedded images
    const fileUploads = await this.buildFileUploadsList(draft);

    // Format addresses as single string
    const billingAddr = this.formatAddress(draft, 'billingAddress');
    const shippingAddr = this.formatAddress(draft, 'shippingAddress');

    // Render HTML
    const html = this.pdfTemplate({
      orderName: dispute.orderName,
      disputeType: dispute.type,
      disputeReason: dispute.reason,
      disputeAmount: dispute.amount,
      disputeCurrency: dispute.currency,
      evidenceDueBy: dispute.evidenceDueBy?.toISOString().split('T')[0] || 'N/A',
      generatedAt: new Date().toISOString().split('T')[0],
      customerEmail: draft.customerEmailAddress || 'N/A',
      customerFirstName: draft.customerFirstName || '',
      customerLastName: draft.customerLastName || '',
      customerPurchaseIp: draft.customerPurchaseIp || 'N/A',
      billingAddress: billingAddr,
      shippingAddress: shippingAddr,
      productDescription: draft.productDescription || 'N/A',
      fulfillments: preEvidence?.fulfillmentData || [],
      fileUploads,
      narrative: draft.uncategorizedText || null,
    });

    // Generate PDF
    const pdfBuffer = await htmlPdfNode.generatePdf(
      { content: html },
      { format: 'A4', margin: { top: '20mm', bottom: '20mm', left: '15mm', right: '15mm' } },
    );

    // Upload to Shopify Files
    const pdfFile = {
      buffer: pdfBuffer,
      originalname: `evidence-${dispute.orderName}-${Date.now()}.pdf`,
      mimetype: 'application/pdf',
      size: pdfBuffer.length,
    } as Express.Multer.File;

    const pdfUrl = await this.evidenceService.uploadFileToShopify(identifierId, pdfFile);

    // Save URL to draft
    await this.draftRepo.update(draft.id, {
      generatedPdfUrl: pdfUrl,
      pdfGeneratedAt: new Date(),
    });

    return pdfUrl;
  }

  private async buildFileUploadsList(draft: DisputeEvidenceDraft) {
    const fields = [
      { url: draft.shippingDocumentationFileUrl, label: 'Shipping Documentation' },
      { url: draft.customerCommunicationFileUrl, label: 'Customer Communication' },
      { url: draft.refundPolicyFileUrl, label: 'Refund Policy' },
      { url: draft.cancellationPolicyFileUrl, label: 'Cancellation Policy' },
      { url: draft.serviceDocumentationFileUrl, label: 'Service Documentation' },
      { url: draft.uncategorizedFileUrl, label: 'Additional Evidence' },
    ];

    const uploads = [];
    for (const field of fields) {
      if (!field.url) continue;
      const isImage = /\.(png|jpg|jpeg)$/i.test(field.url);
      if (isImage) {
        try {
          const response = await fetch(field.url);
          const buffer = Buffer.from(await response.arrayBuffer());
          const base64 = buffer.toString('base64');
          const mimeType = field.url.endsWith('.png') ? 'image/png' : 'image/jpeg';
          uploads.push({
            label: field.label,
            isImage: true,
            dataUri: `data:${mimeType};base64,${base64}`,
          });
        } catch {
          uploads.push({ label: field.label, isImage: false, filename: field.url });
        }
      } else {
        uploads.push({ label: field.label, isImage: false, filename: field.url.split('/').pop() });
      }
    }
    return uploads;
  }

  private formatAddress(draft: DisputeEvidenceDraft, prefix: 'billingAddress' | 'shippingAddress'): string {
    const parts = [
      (draft as any)[`${prefix}Address1`],
      (draft as any)[`${prefix}Address2`],
      (draft as any)[`${prefix}City`],
      (draft as any)[`${prefix}Province`],
      (draft as any)[`${prefix}Zip`],
      (draft as any)[`${prefix}Country`],
    ].filter(Boolean);
    return parts.join(', ') || '';
  }
}
```

- [ ] **Step 4: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 10: EvidenceChecklistService + Submit Flow

**Files:**
- Create: `backend/src/modules/dispute/evidence/evidence-checklist.service.ts`
- Modify: `backend/src/modules/dispute/evidence/evidence.service.ts`

- [ ] **Step 1: Tạo EvidenceChecklistService**

```typescript
// backend/src/modules/dispute/evidence/evidence-checklist.service.ts
import { Injectable } from '@nestjs/common';
import { DisputeEvidenceDraft } from '../entities/dispute-evidence-draft.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { ChecklistItem } from '../dto/evidence.dto';

@Injectable()
export class EvidenceChecklistService {
  /**
   * Derive checklist items từ draft + dispute state
   * Returns array of { key, label, passed }
   */
  getChecklist(draft: DisputeEvidenceDraft, dispute: DisputeRecord): ChecklistItem[] {
    const items: ChecklistItem[] = [];

    // 1. Required text fields filled
    const requiredTextFilled = !!(
      draft.customerEmailAddress &&
      draft.customerFirstName &&
      draft.productDescription
    );
    items.push({
      key: 'required_fields',
      label: 'Required fields filled (customer email, name, product description)',
      passed: requiredTextFilled,
    });

    // 2. Narrative reviewed
    items.push({
      key: 'narrative_reviewed',
      label: 'Narrative / uncategorized text provided',
      passed: !!draft.uncategorizedText?.trim(),
    });

    // 3. Reason-specific checks
    if (dispute.reason === 'PRODUCT_NOT_RECEIVED') {
      items.push({
        key: 'shipping_docs',
        label: 'Shipping documentation or tracking info provided',
        passed: !!draft.shippingDocumentationFileUrl,
      });
    }

    // 4. Deadline check (warning, not blocking)
    const now = new Date();
    const dueBy = dispute.evidenceDueBy;
    const hoursRemaining = dueBy ? (dueBy.getTime() - now.getTime()) / (1000 * 60 * 60) : 0;
    items.push({
      key: 'deadline_ok',
      label: 'Deadline >= 2 days remaining',
      passed: hoursRemaining >= 48,
    });

    // 5. PDF generated
    items.push({
      key: 'pdf_generated',
      label: 'PDF evidence report generated',
      passed: !!draft.generatedPdfUrl,
    });

    return items;
  }

  /**
   * Validate checklist — trả null nếu pass, hoặc array items chưa đạt
   * Deadline warning không block submit — chỉ required_fields + narrative block
   */
  validate(draft: DisputeEvidenceDraft, dispute: DisputeRecord): ChecklistItem[] | null {
    const checklist = this.getChecklist(draft, dispute);
    const blockingKeys = ['required_fields', 'narrative_reviewed'];
    const failed = checklist.filter(
      (item) => !item.passed && blockingKeys.includes(item.key),
    );
    return failed.length > 0 ? failed : null;
  }
}
```

- [ ] **Step 2: Thêm submit method vào EvidenceService**

Thêm vào `evidence.service.ts`:

```typescript
// Inject thêm:
// private readonly checklistService: EvidenceChecklistService,
// private readonly shopifyGraphQLApiService: ShopifyGraphQLApiService,

/**
 * POST /disputes/:id/evidence/submit
 * Validate checklist → build Shopify input → call mutation → mark submitted
 */
async submit(identifierId: string, disputeId: number): Promise<{ success: boolean; submittedAt: string }> {
  const dispute = await this.disputeRepo.findOne({ where: { id: disputeId, identifierId } });
  if (!dispute) throw new NotFoundException('Dispute not found');
  if (dispute.status !== DisputeStatusEnum.NEEDS_RESPONSE) {
    throw new BadRequestException(`Dispute status is ${dispute.status}, cannot submit evidence`);
  }

  const draft = await this.draftRepo.findOne({ where: { disputeId: dispute.id } });
  if (!draft) throw new NotFoundException('Evidence draft not found');
  if (draft.isSubmitted) throw new ConflictException('Evidence already submitted');

  // Validate checklist
  const failedItems = this.checklistService.validate(draft, dispute);
  if (failedItems) {
    throw new BadRequestException({
      message: 'Checklist validation failed',
      failedItems,
    });
  }

  // Build Shopify mutation input
  const input = this.buildShopifyInput(draft);

  // Call disputeEvidenceUpdate mutation
  const accessToken = await this.getAccessToken(identifierId);
  const mutation = `
    mutation disputeEvidenceUpdate($input: ShopifyPaymentsDisputeEvidenceUpdateInput!) {
      disputeEvidenceUpdate(input: $input) {
        disputeEvidence { id }
        userErrors { field message }
      }
    }
  `;

  try {
    const result = await this.shopifyGraphQLApiService.runQuery(
      identifierId,
      accessToken,
      mutation,
      { input: { id: dispute.shopifyGid, ...input } },
    );

    const userErrors = result.disputeEvidenceUpdate?.userErrors || [];
    if (userErrors.length > 0) {
      throw new BadRequestException({
        message: 'Shopify rejected evidence submission',
        errors: userErrors,
      });
    }
  } catch (error) {
    if (error instanceof BadRequestException) throw error;
    this.logger.error(`Submit evidence failed: ${error.message}`, error.stack);
    throw new BadRequestException('Failed to submit evidence to Shopify. Please try again.');
  }

  // Mark as submitted
  const submittedAt = new Date();
  await this.draftRepo.update(draft.id, { isSubmitted: true, submittedAt });
  await this.disputeRepo.update(dispute.id, { evidenceSentOn: submittedAt });

  return { success: true, submittedAt: submittedAt.toISOString() };
}

private buildShopifyInput(draft: DisputeEvidenceDraft): Record<string, any> {
  const input: Record<string, any> = {};

  // Text fields — snake_case column → camelCase Shopify field
  if (draft.customerEmailAddress) input.customerEmailAddress = draft.customerEmailAddress;
  if (draft.customerFirstName) input.customerFirstName = draft.customerFirstName;
  if (draft.customerLastName) input.customerLastName = draft.customerLastName;
  if (draft.customerPurchaseIp) input.customerPurchaseIp = draft.customerPurchaseIp;
  if (draft.productDescription) input.productDescription = draft.productDescription;
  if (draft.uncategorizedText) input.uncategorizedText = draft.uncategorizedText;
  if (draft.accessActivityLog) input.accessActivityLog = draft.accessActivityLog;
  if (draft.cancellationPolicyDisclosure) input.cancellationPolicyDisclosure = draft.cancellationPolicyDisclosure;
  if (draft.cancellationRebuttal) input.cancellationRebuttal = draft.cancellationRebuttal;
  if (draft.refundPolicyDisclosure) input.refundPolicyDisclosure = draft.refundPolicyDisclosure;
  if (draft.refundRefusalExplanation) input.refundRefusalExplanation = draft.refundRefusalExplanation;

  // Billing address
  if (draft.billingAddressAddress1) {
    input.billingAddress = {
      firstName: draft.billingAddressFirstName || '',
      lastName: draft.billingAddressLastName || '',
      address1: draft.billingAddressAddress1 || '',
      address2: draft.billingAddressAddress2 || '',
      city: draft.billingAddressCity || '',
      province: draft.billingAddressProvince || '',
      provinceCode: draft.billingAddressProvinceCode || '',
      country: draft.billingAddressCountry || '',
      countryCode: draft.billingAddressCountryCode || '',
      zip: draft.billingAddressZip || '',
    };
  }

  // Shipping address
  if (draft.shippingAddressAddress1) {
    input.shippingAddress = {
      firstName: draft.shippingAddressFirstName || '',
      lastName: draft.shippingAddressLastName || '',
      address1: draft.shippingAddressAddress1 || '',
      address2: draft.shippingAddressAddress2 || '',
      city: draft.shippingAddressCity || '',
      province: draft.shippingAddressProvince || '',
      provinceCode: draft.shippingAddressProvinceCode || '',
      country: draft.shippingAddressCountry || '',
      countryCode: draft.shippingAddressCountryCode || '',
      zip: draft.shippingAddressZip || '',
    };
  }

  // File fields — assign PDF to uncategorizedFile, keep individual uploads
  if (draft.shippingDocumentationFileUrl) input.shippingDocumentationFile = { url: draft.shippingDocumentationFileUrl };
  if (draft.customerCommunicationFileUrl) input.customerCommunicationFile = { url: draft.customerCommunicationFileUrl };
  if (draft.refundPolicyFileUrl) input.refundPolicyFile = { url: draft.refundPolicyFileUrl };
  if (draft.cancellationPolicyFileUrl) input.cancellationPolicyFile = { url: draft.cancellationPolicyFileUrl };
  if (draft.serviceDocumentationFileUrl) input.serviceDocumentationFile = { url: draft.serviceDocumentationFileUrl };

  // PDF → uncategorizedFile (nếu merchant chưa upload file riêng cho uncategorized)
  if (draft.generatedPdfUrl) {
    if (!draft.uncategorizedFileUrl) {
      input.uncategorizedFile = { url: draft.generatedPdfUrl };
    } else {
      input.uncategorizedFile = { url: draft.uncategorizedFileUrl };
    }
  } else if (draft.uncategorizedFileUrl) {
    input.uncategorizedFile = { url: draft.uncategorizedFileUrl };
  }

  return input;
}
```

- [ ] **Step 3: Wire checklist vào getDraft response**

Trong `evidence.service.ts` method `getDraft()`, thay `const checklist: ChecklistItem[] = [];` bằng:

```typescript
const checklist = this.checklistService.getChecklist(draft, dispute);
```

Inject `EvidenceChecklistService` trong constructor.

- [ ] **Step 4: Verify compilation**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS

---

### Task 11: Controller Endpoints + Module Wiring

**Files:**
- Modify: `backend/src/modules/dispute/dispute.controller.ts`
- Modify: `backend/src/modules/dispute/dispute.module.ts`

- [ ] **Step 1: Thêm 7 evidence endpoints vào DisputeController**

```typescript
// Thêm vào dispute.controller.ts — sau các endpoints hiện có

import { FileInterceptor } from '@nestjs/platform-express';
import {
  EvidenceQueryDto,
  SaveEvidenceDraftDto,
  UploadEvidenceFileQueryDto,
} from './dto/evidence.dto';
import { EvidenceService } from './evidence/evidence.service';
import { EvidencePdfService } from './evidence/evidence-pdf.service';
import {
  FILE_FIELD_TO_COLUMN,
  MAX_EVIDENCE_FILE_SIZE,
  ALLOWED_EVIDENCE_MIME_TYPES,
  EVIDENCE_FILE_FIELDS,
} from './types/dispute.constant';

// Inject vào constructor:
// private readonly evidenceService: EvidenceService,
// private readonly pdfService: EvidencePdfService,

@Get('disputes/:id/evidence')
@UseGuards(HeaderAuthGuard)
async getEvidenceDraft(
  @Query() query: EvidenceQueryDto,
  @Param('id') id: number,
) {
  const data = await this.evidenceService.getDraft(query.identifierId, id);
  return { data };
}

@Put('disputes/:id/evidence')
@UseGuards(HeaderAuthGuard)
async saveEvidenceDraft(
  @Query() query: EvidenceQueryDto,
  @Param('id') id: number,
  @Body() body: SaveEvidenceDraftDto,
) {
  const data = await this.evidenceService.saveDraft(query.identifierId, id, body);
  return { data };
}

@Post('disputes/:id/evidence/upload-file')
@UseGuards(HeaderAuthGuard)
@UseInterceptors(FileInterceptor('file'))
@ApiConsumes('multipart/form-data')
async uploadEvidenceFile(
  @Query() query: EvidenceQueryDto,
  @Query() fileQuery: UploadEvidenceFileQueryDto,
  @Param('id') id: number,
  @UploadedFile() file: Express.Multer.File,
) {
  // Validate file size
  if (file.size > MAX_EVIDENCE_FILE_SIZE) {
    throw new BadRequestException('File size exceeds 5MB limit');
  }
  // Validate MIME type
  if (!ALLOWED_EVIDENCE_MIME_TYPES.includes(file.mimetype)) {
    throw new BadRequestException('Only PDF, PNG, and JPG files are accepted');
  }

  const columnName = FILE_FIELD_TO_COLUMN[fileQuery.fieldName];
  const fileUrl = await this.evidenceService.uploadFileToShopify(query.identifierId, file);
  await this.evidenceService.updateFileUrl(query.identifierId, id, columnName, fileUrl);

  return { data: { url: fileUrl, fieldName: fileQuery.fieldName } };
}

@Delete('disputes/:id/evidence/file/:fieldName')
@UseGuards(HeaderAuthGuard)
async deleteEvidenceFile(
  @Query() query: EvidenceQueryDto,
  @Param('id') id: number,
  @Param('fieldName') fieldName: string,
) {
  if (!EVIDENCE_FILE_FIELDS.includes(fieldName as any)) {
    throw new BadRequestException(`Invalid field name: ${fieldName}`);
  }
  const columnName = FILE_FIELD_TO_COLUMN[fieldName as keyof typeof FILE_FIELD_TO_COLUMN];
  await this.evidenceService.deleteFile(query.identifierId, id, columnName);
  return { data: { fieldName } };
}

@Post('disputes/:id/evidence/generate-narrative')
@UseGuards(HeaderAuthGuard)
async generateNarrative(
  @Query() query: EvidenceQueryDto,
  @Param('id') id: number,
) {
  const uncategorizedText = await this.evidenceService.regenerateNarrative(query.identifierId, id);
  return { data: { uncategorizedText } };
}

@Post('disputes/:id/evidence/generate-pdf')
@UseGuards(HeaderAuthGuard)
async generatePdf(
  @Query() query: EvidenceQueryDto,
  @Param('id') id: number,
) {
  const pdfUrl = await this.pdfService.generateAndUpload(query.identifierId, id);
  return { data: { pdfUrl } };
}

@Post('disputes/:id/evidence/submit')
@UseGuards(HeaderAuthGuard)
async submitEvidence(
  @Query() query: EvidenceQueryDto,
  @Param('id') id: number,
) {
  const data = await this.evidenceService.submit(query.identifierId, id);
  return { data };
}
```

- [ ] **Step 2: Cập nhật dispute.module.ts — wire tất cả services**

```typescript
// dispute.module.ts — final version
import { EvidenceService } from './evidence/evidence.service';
import { EvidenceCollectorService } from './evidence/evidence-collector.service';
import { EvidenceNarrativeService } from './evidence/evidence-narrative.service';
import { EvidencePdfService } from './evidence/evidence-pdf.service';
import { EvidenceChecklistService } from './evidence/evidence-checklist.service';

@Module({
  imports: [
    TypeOrmModule.forFeature([
      ShopDisputeSetting,
      DisputeRecord,
      UserSetting,
      PreDisputeEvidence,
      DisputeEvidenceDraft,
    ]),
    ApiModule,
  ],
  controllers: [DisputeController],
  providers: [
    DisputeService,
    DisputeNotificationService,
    EvidenceService,
    EvidenceCollectorService,
    EvidenceNarrativeService,
    EvidencePdfService,
    EvidenceChecklistService,
  ],
  exports: [
    DisputeService,
    DisputeNotificationService,
    EvidenceCollectorService,
  ],
})
export class DisputeModule {}
```

- [ ] **Step 3: Chạy backend verify toàn bộ**

Run: `cd blockify-fraud/backend && npx tsc --noEmit`
Expected: PASS — không có type errors

Run: `cd blockify-fraud/backend && npm run start:dev`
Expected: App khởi động, mọi endpoints reachable

---

### Task 12: Frontend — Types, RTK Query, Routing

**Files:**
- Create: `frontend/src/features/dispute-evidence/model/types.ts`
- Create: `frontend/src/features/dispute-evidence/api/dispute-evidence.api.ts`
- Create: `frontend/src/features/dispute-evidence/api/index.ts`
- Create: `frontend/src/features/dispute-evidence/model/index.ts`
- Modify: `frontend/src/redux/query/tagTypes.ts`
- Modify: `frontend/src/routes/index.tsx`

- [ ] **Step 1: Tạo TypeScript types**

```typescript
// frontend/src/features/dispute-evidence/model/types.ts

export interface FulfillmentData {
  trackingNumber: string | null;
  trackingUrl: string | null;
  carrier: string | null;
  shippingDate: string | null;
  status: string | null;
}

export interface ChecklistItem {
  key: string;
  label: string;
  passed: boolean;
}

export interface EvidenceDraft {
  id: number;
  disputeId: number;
  disputeReason: string;
  disputeStatus: string;
  evidenceDueBy: string | null;
  orderName: string;
  // Text fields
  customerEmailAddress: string | null;
  customerFirstName: string | null;
  customerLastName: string | null;
  customerPurchaseIp: string | null;
  billingAddress: Record<string, string> | null;
  shippingAddress: Record<string, string> | null;
  productDescription: string | null;
  uncategorizedText: string | null;
  accessActivityLog: string | null;
  cancellationPolicyDisclosure: string | null;
  cancellationRebuttal: string | null;
  refundPolicyDisclosure: string | null;
  refundRefusalExplanation: string | null;
  // File URLs
  shippingDocumentationFileUrl: string | null;
  customerCommunicationFileUrl: string | null;
  refundPolicyFileUrl: string | null;
  cancellationPolicyFileUrl: string | null;
  serviceDocumentationFileUrl: string | null;
  uncategorizedFileUrl: string | null;
  // PDF
  generatedPdfUrl: string | null;
  pdfGeneratedAt: string | null;
  // Meta
  autoFilledFields: string[];
  merchantEditedFields: string[];
  isSubmitted: boolean;
  submittedAt: string | null;
  lastSavedAt: string | null;
  // Checklist
  checklist: ChecklistItem[];
  // Fulfillment
  fulfillmentData: FulfillmentData[] | null;
}

export interface EvidenceDraftResponse {
  data: EvidenceDraft;
}

export interface FileUploadResponse {
  data: { url: string; fieldName: string };
}

export interface NarrativeResponse {
  data: { uncategorizedText: string };
}

export interface PdfResponse {
  data: { pdfUrl: string };
}

export interface SubmitResponse {
  data: { success: boolean; submittedAt: string };
}

export type EvidenceFileField =
  | 'shipping_documentation_file'
  | 'customer_communication_file'
  | 'refund_policy_file'
  | 'cancellation_policy_file'
  | 'service_documentation_file'
  | 'uncategorized_file';
```

- [ ] **Step 2: Thêm DISPUTE_EVIDENCE vào tagTypes**

Modify: `frontend/src/redux/query/tagTypes.ts` — thêm `'DISPUTE_EVIDENCE'` vào enum và array.

- [ ] **Step 3: Tạo RTK Query endpoints**

```typescript
// frontend/src/features/dispute-evidence/api/dispute-evidence.api.ts
import { apiCaller, apiRequestParams } from '@/redux/query';
import { TAGS } from '@/redux/query/tagTypes';
import type {
  EvidenceDraftResponse,
  FileUploadResponse,
  NarrativeResponse,
  PdfResponse,
  SubmitResponse,
  EvidenceFileField,
  EvidenceDraft,
} from '../model/types';

export const disputeEvidenceApi = apiCaller.injectEndpoints({
  endpoints: (builder) => ({
    getEvidenceDraft: builder.query<EvidenceDraft, { disputeId: number }>({
      query: ({ disputeId }) => ({
        url: `disputes/${disputeId}/evidence`,
        method: 'GET',
        params: apiRequestParams,
      }),
      transformResponse: (res: EvidenceDraftResponse) => res.data,
      providesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),

    saveEvidenceDraft: builder.mutation<
      EvidenceDraft,
      { disputeId: number; body: Partial<EvidenceDraft> }
    >({
      query: ({ disputeId, body }) => ({
        url: `disputes/${disputeId}/evidence`,
        method: 'PUT',
        params: apiRequestParams,
        body,
      }),
      transformResponse: (res: EvidenceDraftResponse) => res.data,
      invalidatesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),

    uploadEvidenceFile: builder.mutation<
      FileUploadResponse['data'],
      { disputeId: number; fieldName: EvidenceFileField; file: File }
    >({
      query: ({ disputeId, fieldName, file }) => {
        const formData = new FormData();
        formData.append('file', file);
        return {
          url: `disputes/${disputeId}/evidence/upload-file`,
          method: 'POST',
          params: { ...apiRequestParams, fieldName },
          body: formData,
        };
      },
      transformResponse: (res: FileUploadResponse) => res.data,
      invalidatesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),

    deleteEvidenceFile: builder.mutation<
      void,
      { disputeId: number; fieldName: EvidenceFileField }
    >({
      query: ({ disputeId, fieldName }) => ({
        url: `disputes/${disputeId}/evidence/file/${fieldName}`,
        method: 'DELETE',
        params: apiRequestParams,
      }),
      invalidatesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),

    generateNarrative: builder.mutation<string, { disputeId: number }>({
      query: ({ disputeId }) => ({
        url: `disputes/${disputeId}/evidence/generate-narrative`,
        method: 'POST',
        params: apiRequestParams,
      }),
      transformResponse: (res: NarrativeResponse) => res.data.uncategorizedText,
      invalidatesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),

    generatePdf: builder.mutation<string, { disputeId: number }>({
      query: ({ disputeId }) => ({
        url: `disputes/${disputeId}/evidence/generate-pdf`,
        method: 'POST',
        params: apiRequestParams,
      }),
      transformResponse: (res: PdfResponse) => res.data.pdfUrl,
      invalidatesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),

    submitEvidence: builder.mutation<SubmitResponse['data'], { disputeId: number }>({
      query: ({ disputeId }) => ({
        url: `disputes/${disputeId}/evidence/submit`,
        method: 'POST',
        params: apiRequestParams,
      }),
      transformResponse: (res: SubmitResponse) => res.data,
      invalidatesTags: (_, __, { disputeId }) => [
        { type: TAGS.DISPUTE_EVIDENCE, id: disputeId },
      ],
    }),
  }),
});

export const {
  useGetEvidenceDraftQuery,
  useSaveEvidenceDraftMutation,
  useUploadEvidenceFileMutation,
  useDeleteEvidenceFileMutation,
  useGenerateNarrativeMutation,
  useGeneratePdfMutation,
  useSubmitEvidenceMutation,
} = disputeEvidenceApi;
```

- [ ] **Step 4: Tạo barrel exports**

```typescript
// frontend/src/features/dispute-evidence/api/index.ts
export * from './dispute-evidence.api';

// frontend/src/features/dispute-evidence/model/index.ts
export * from './types';
```

- [ ] **Step 5: Thêm route cho dispute detail page**

Modify: `frontend/src/routes/index.tsx`

```typescript
// Thêm lazy import
const DisputeEvidencePage = lazy(() =>
  import('@/features/dispute-evidence/ui/DisputeEvidencePage'),
);

// Thêm route sau dispute-protection route
{
  path: `${PATH.DISPUTE_PROTECTION.pathname}/:id`,
  element: <DisputeEvidencePage />,
  fallback: <LoadingFallback />,
}
```

- [ ] **Step 6: Verify frontend compilation**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit`
Expected: PASS (DisputeEvidencePage chưa tạo → tạm skip hoặc tạo placeholder)

---

### Task 13: Frontend — Evidence Form Page + Core Components

**Files:**
- Create: `frontend/src/features/dispute-evidence/lib/constants.ts`
- Create: `frontend/src/features/dispute-evidence/lib/hooks/useEvidenceForm.ts`
- Create: `frontend/src/features/dispute-evidence/lib/hooks/useFileUpload.ts`
- Create: `frontend/src/features/dispute-evidence/lib/hooks/useChecklist.ts`
- Create: `frontend/src/features/dispute-evidence/lib/hooks/index.ts`
- Create: `frontend/src/features/dispute-evidence/ui/DisputeEvidencePage.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/AutoFilledFields.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/FulfillmentCard.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/FileUploadField.tsx`

- [ ] **Step 1: Tạo constants — file fields config + reason→sections mapping**

```typescript
// frontend/src/features/dispute-evidence/lib/constants.ts
import type { EvidenceFileField } from '../model/types';

export const FILE_FIELD_CONFIG: Array<{
  fieldName: EvidenceFileField;
  label: string;
  description: string;
}> = [
  {
    fieldName: 'shipping_documentation_file',
    label: 'Shipping Documentation',
    description: 'Proof of delivery, tracking screenshots, signed delivery confirmation',
  },
  {
    fieldName: 'customer_communication_file',
    label: 'Customer Communication',
    description: 'Email or chat transcripts with the customer',
  },
  {
    fieldName: 'refund_policy_file',
    label: 'Refund Policy',
    description: 'Your store refund policy document',
  },
  {
    fieldName: 'cancellation_policy_file',
    label: 'Cancellation Policy',
    description: 'Your store cancellation policy document',
  },
  {
    fieldName: 'service_documentation_file',
    label: 'Service Documentation',
    description: 'Delivery confirmation, access logs, or service records',
  },
  {
    fieldName: 'uncategorized_file',
    label: 'Other Evidence',
    description: 'Any additional evidence not covered above',
  },
];

export const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB
export const ALLOWED_MIME_TYPES = ['application/pdf', 'image/png', 'image/jpeg'];

// Sections hiển thị ưu tiên theo dispute reason
export const REASON_SECTION_ORDER: Record<string, string[]> = {
  PRODUCT_NOT_RECEIVED: ['fulfillment', 'customer', 'additional', 'narrative', 'review'],
  FRAUDULENT: ['customer', 'fulfillment', 'additional', 'narrative', 'review'],
  DUPLICATE: ['customer', 'fulfillment', 'additional', 'narrative', 'review'],
  SUBSCRIPTION_CANCELED: ['additional', 'customer', 'fulfillment', 'narrative', 'review'],
};

export const DEFAULT_SECTION_ORDER = ['customer', 'fulfillment', 'additional', 'narrative', 'review'];
```

- [ ] **Step 2: Tạo custom hooks**

```typescript
// frontend/src/features/dispute-evidence/lib/hooks/useEvidenceForm.ts
import { useCallback, useRef } from 'react';
import { useSaveEvidenceDraftMutation } from '../../api/dispute-evidence.api';
import type { EvidenceDraft } from '../../model/types';

export function useEvidenceForm(disputeId: number) {
  const [saveDraft, { isLoading: isSaving }] = useSaveEvidenceDraftMutation();
  const debounceTimer = useRef<ReturnType<typeof setTimeout>>();

  const save = useCallback(
    async (fields: Partial<EvidenceDraft>) => {
      return saveDraft({ disputeId, body: fields }).unwrap();
    },
    [disputeId, saveDraft],
  );

  const debouncedSave = useCallback(
    (fields: Partial<EvidenceDraft>) => {
      if (debounceTimer.current) clearTimeout(debounceTimer.current);
      debounceTimer.current = setTimeout(() => save(fields), 1000);
    },
    [save],
  );

  return { save, debouncedSave, isSaving };
}
```

```typescript
// frontend/src/features/dispute-evidence/lib/hooks/useFileUpload.ts
import { useCallback } from 'react';
import {
  useUploadEvidenceFileMutation,
  useDeleteEvidenceFileMutation,
} from '../../api/dispute-evidence.api';
import type { EvidenceFileField } from '../../model/types';
import { MAX_FILE_SIZE, ALLOWED_MIME_TYPES } from '../constants';

export function useFileUpload(disputeId: number) {
  const [uploadFile, { isLoading: isUploading }] = useUploadEvidenceFileMutation();
  const [deleteFile, { isLoading: isDeleting }] = useDeleteEvidenceFileMutation();

  const validateFile = useCallback((file: File): string | null => {
    if (file.size > MAX_FILE_SIZE) return 'File size exceeds 5MB limit';
    if (!ALLOWED_MIME_TYPES.includes(file.type)) return 'Only PDF, PNG, and JPG files are accepted';
    return null;
  }, []);

  const upload = useCallback(
    async (fieldName: EvidenceFileField, file: File) => {
      const error = validateFile(file);
      if (error) throw new Error(error);
      return uploadFile({ disputeId, fieldName, file }).unwrap();
    },
    [disputeId, uploadFile, validateFile],
  );

  const remove = useCallback(
    async (fieldName: EvidenceFileField) => {
      return deleteFile({ disputeId, fieldName }).unwrap();
    },
    [disputeId, deleteFile],
  );

  return { upload, remove, validateFile, isUploading, isDeleting };
}
```

```typescript
// frontend/src/features/dispute-evidence/lib/hooks/useChecklist.ts
import { useMemo } from 'react';
import type { ChecklistItem } from '../../model/types';

export function useChecklist(checklist: ChecklistItem[]) {
  const allPassed = useMemo(
    () => checklist.every((item) => item.passed),
    [checklist],
  );

  const blockingFailed = useMemo(
    () =>
      checklist.filter(
        (item) =>
          !item.passed &&
          ['required_fields', 'narrative_reviewed'].includes(item.key),
      ),
    [checklist],
  );

  const canSubmit = blockingFailed.length === 0;

  return { allPassed, blockingFailed, canSubmit };
}
```

```typescript
// frontend/src/features/dispute-evidence/lib/hooks/index.ts
export { useEvidenceForm } from './useEvidenceForm';
export { useFileUpload } from './useFileUpload';
export { useChecklist } from './useChecklist';
```

- [ ] **Step 3: Tạo DisputeEvidencePage (main page)**

```tsx
// frontend/src/features/dispute-evidence/ui/DisputeEvidencePage.tsx
import React, { memo, useCallback } from 'react';
import { useParams } from 'react-router-dom';
import {
  Page,
  BlockStack,
  Banner,
  SkeletonPage,
  SkeletonBodyText,
} from '@shopify/polaris';
import { useGetEvidenceDraftQuery } from '../api/dispute-evidence.api';
import { useEvidenceForm, useFileUpload, useChecklist } from '../lib/hooks';
import { REASON_SECTION_ORDER, DEFAULT_SECTION_ORDER } from '../lib/constants';
import { AutoFilledFields } from './components/AutoFilledFields';
import { FulfillmentCard } from './components/FulfillmentCard';
import { AdditionalEvidenceCard } from './components/AdditionalEvidenceCard';
import { NarrativeEditor } from './components/NarrativeEditor';
import { EvidenceChecklist } from './components/EvidenceChecklist';
import { SubmitEvidenceBar } from './components/SubmitEvidenceBar';
import { ReadOnlyEvidence } from './components/ReadOnlyEvidence';

function DisputeEvidencePage() {
  const { id } = useParams<{ id: string }>();
  const disputeId = Number(id);

  const { data: draft, isLoading, error } = useGetEvidenceDraftQuery({ disputeId });
  const form = useEvidenceForm(disputeId);
  const fileUpload = useFileUpload(disputeId);
  const checklist = useChecklist(draft?.checklist || []);

  if (isLoading) {
    return (
      <SkeletonPage title="Evidence">
        <SkeletonBodyText lines={10} />
      </SkeletonPage>
    );
  }

  if (error || !draft) {
    return (
      <Page title="Evidence">
        <Banner tone="critical" title="Dispute not found">
          <p>This dispute does not exist or you do not have access.</p>
        </Banner>
      </Page>
    );
  }

  if (draft.isSubmitted) {
    return <ReadOnlyEvidence draft={draft} />;
  }

  // Dynamic section order by reason
  const sectionOrder =
    REASON_SECTION_ORDER[draft.disputeReason] || DEFAULT_SECTION_ORDER;

  // Calculate days remaining
  const daysRemaining = draft.evidenceDueBy
    ? Math.ceil(
        (new Date(draft.evidenceDueBy).getTime() - Date.now()) / (1000 * 60 * 60 * 24),
      )
    : null;

  const sectionComponents: Record<string, React.ReactNode> = {
    customer: <AutoFilledFields key="customer" draft={draft} onSave={form.debouncedSave} />,
    fulfillment: <FulfillmentCard key="fulfillment" draft={draft} fileUpload={fileUpload} />,
    additional: <AdditionalEvidenceCard key="additional" draft={draft} fileUpload={fileUpload} />,
    narrative: <NarrativeEditor key="narrative" draft={draft} disputeId={disputeId} />,
    review: <EvidenceChecklist key="review" draft={draft} disputeId={disputeId} checklist={draft.checklist} />,
  };

  return (
    <Page
      title={`Evidence for Order ${draft.orderName}`}
      backAction={{ url: '/dispute-protection' }}
    >
      <BlockStack gap="400">
        {daysRemaining !== null && (
          <Banner
            tone={daysRemaining <= 2 ? 'critical' : daysRemaining <= 5 ? 'warning' : 'info'}
            title={`Respond by ${new Date(draft.evidenceDueBy!).toLocaleDateString()} (${daysRemaining} days left)`}
          />
        )}

        {sectionOrder.map((section) => sectionComponents[section])}

        <SubmitEvidenceBar
          disputeId={disputeId}
          canSubmit={checklist.canSubmit}
          isSaving={form.isSaving}
          onSave={() => form.save({})}
        />
      </BlockStack>
    </Page>
  );
}

export default memo(DisputeEvidencePage);
```

- [ ] **Step 4: Tạo AutoFilledFields component**

```tsx
// frontend/src/features/dispute-evidence/ui/components/AutoFilledFields.tsx
import React, { memo, useCallback, useState } from 'react';
import { Card, BlockStack, TextField, Text, Badge, FormLayout } from '@shopify/polaris';
import type { EvidenceDraft } from '../../model/types';

interface Props {
  draft: EvidenceDraft;
  onSave: (fields: Partial<EvidenceDraft>) => void;
}

export const AutoFilledFields = memo(function AutoFilledFields({ draft, onSave }: Props) {
  const isAutoFilled = (field: string) => draft.autoFilledFields.includes(field);

  const handleChange = useCallback(
    (field: string) => (value: string) => {
      onSave({ [field]: value } as Partial<EvidenceDraft>);
    },
    [onSave],
  );

  return (
    <Card>
      <BlockStack gap="400">
        <BlockStack gap="100">
          <Text as="h2" variant="headingMd">
            Customer & Order Info
          </Text>
          {draft.autoFilledFields.length > 0 && (
            <Badge tone="info">Auto-filled from order data</Badge>
          )}
        </BlockStack>

        <FormLayout>
          <FormLayout.Group>
            <TextField
              label="Customer Email"
              value={draft.customerEmailAddress || ''}
              onChange={handleChange('customerEmailAddress')}
              autoComplete="off"
            />
            <TextField
              label="Purchase IP"
              value={draft.customerPurchaseIp || ''}
              onChange={handleChange('customerPurchaseIp')}
              autoComplete="off"
            />
          </FormLayout.Group>
          <FormLayout.Group>
            <TextField
              label="First Name"
              value={draft.customerFirstName || ''}
              onChange={handleChange('customerFirstName')}
              autoComplete="off"
            />
            <TextField
              label="Last Name"
              value={draft.customerLastName || ''}
              onChange={handleChange('customerLastName')}
              autoComplete="off"
            />
          </FormLayout.Group>
          <TextField
            label="Product Description"
            value={draft.productDescription || ''}
            onChange={handleChange('productDescription')}
            multiline={3}
            autoComplete="off"
          />
        </FormLayout>
      </BlockStack>
    </Card>
  );
});
```

- [ ] **Step 5: Tạo FulfillmentCard component**

```tsx
// frontend/src/features/dispute-evidence/ui/components/FulfillmentCard.tsx
import React, { memo } from 'react';
import { Card, BlockStack, Text, Badge, DataTable } from '@shopify/polaris';
import type { EvidenceDraft } from '../../model/types';
import { FileUploadField } from './FileUploadField';

interface Props {
  draft: EvidenceDraft;
  fileUpload: ReturnType<typeof import('../../lib/hooks/useFileUpload').useFileUpload>;
}

export const FulfillmentCard = memo(function FulfillmentCard({ draft, fileUpload }: Props) {
  const fulfillments = draft.fulfillmentData || [];

  return (
    <Card>
      <BlockStack gap="400">
        <BlockStack gap="100">
          <Text as="h2" variant="headingMd">Fulfillment</Text>
          {fulfillments.length > 0 && <Badge tone="info">Auto-filled</Badge>}
        </BlockStack>

        {fulfillments.length > 0 ? (
          <DataTable
            columnContentTypes={['text', 'text', 'text', 'text', 'text']}
            headings={['Tracking #', 'Tracking URL', 'Carrier', 'Ship Date', 'Status']}
            rows={fulfillments.map((f) => [
              f.trackingNumber || '—',
              f.trackingUrl || '—',
              f.carrier || '—',
              f.shippingDate ? new Date(f.shippingDate).toLocaleDateString() : '—',
              f.status || '—',
            ])}
          />
        ) : (
          <Text as="p" tone="subdued">No fulfillment data available yet.</Text>
        )}

        <FileUploadField
          fieldName="shipping_documentation_file"
          label="Shipping Documentation"
          description="Proof of delivery, tracking screenshots"
          currentUrl={draft.shippingDocumentationFileUrl}
          fileUpload={fileUpload}
        />
      </BlockStack>
    </Card>
  );
});
```

- [ ] **Step 6: Tạo FileUploadField component**

```tsx
// frontend/src/features/dispute-evidence/ui/components/FileUploadField.tsx
import React, { memo, useCallback, useState } from 'react';
import { BlockStack, DropZone, Text, InlineStack, Button, Thumbnail, Banner } from '@shopify/polaris';
import { NoteIcon, XIcon } from '@shopify/polaris-icons';
import type { EvidenceFileField } from '../../model/types';

interface Props {
  fieldName: EvidenceFileField;
  label: string;
  description: string;
  currentUrl: string | null;
  fileUpload: {
    upload: (fieldName: EvidenceFileField, file: File) => Promise<any>;
    remove: (fieldName: EvidenceFileField) => Promise<any>;
    validateFile: (file: File) => string | null;
    isUploading: boolean;
    isDeleting: boolean;
  };
}

export const FileUploadField = memo(function FileUploadField({
  fieldName,
  label,
  description,
  currentUrl,
  fileUpload,
}: Props) {
  const [error, setError] = useState<string | null>(null);

  const handleDrop = useCallback(
    async (_dropFiles: File[], acceptedFiles: File[]) => {
      setError(null);
      const file = acceptedFiles[0];
      if (!file) return;

      const validationError = fileUpload.validateFile(file);
      if (validationError) {
        setError(validationError);
        return;
      }

      try {
        await fileUpload.upload(fieldName, file);
      } catch (err: any) {
        setError(err.message || 'Upload failed');
      }
    },
    [fieldName, fileUpload],
  );

  const handleRemove = useCallback(async () => {
    setError(null);
    try {
      await fileUpload.remove(fieldName);
    } catch (err: any) {
      setError(err.message || 'Delete failed');
    }
  }, [fieldName, fileUpload]);

  return (
    <BlockStack gap="200">
      <Text as="p" variant="bodyMd" fontWeight="semibold">{label}</Text>
      <Text as="p" variant="bodySm" tone="subdued">{description}</Text>

      {error && <Banner tone="critical" onDismiss={() => setError(null)}>{error}</Banner>}

      {currentUrl ? (
        <InlineStack gap="200" blockAlign="center">
          <Thumbnail size="small" source={NoteIcon} alt={label} />
          <Text as="span" variant="bodySm" truncate>{currentUrl.split('/').pop()}</Text>
          <Button
            variant="tertiary"
            icon={XIcon}
            onClick={handleRemove}
            loading={fileUpload.isDeleting}
            accessibilityLabel="Remove file"
          />
        </InlineStack>
      ) : (
        <DropZone
          allowMultiple={false}
          accept=".pdf,.png,.jpg,.jpeg"
          type="file"
          onDrop={handleDrop}
          disabled={fileUpload.isUploading}
        >
          <DropZone.FileUpload actionTitle="Upload file" actionHint="PDF, PNG, JPG up to 5MB" />
        </DropZone>
      )}
    </BlockStack>
  );
});
```

- [ ] **Step 7: Verify frontend compiles**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit`
Expected: PASS

---

### Task 14: Frontend — Remaining Components (Narrative, Checklist, Submit, ReadOnly)

**Files:**
- Create: `frontend/src/features/dispute-evidence/ui/components/AdditionalEvidenceCard.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/NarrativeEditor.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/EvidenceChecklist.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/SubmitEvidenceBar.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/ReadOnlyEvidence.tsx`
- Create: `frontend/src/features/dispute-evidence/ui/components/index.ts`
- Create: `frontend/src/features/dispute-evidence/index.ts`

- [ ] **Step 1: Tạo AdditionalEvidenceCard**

```tsx
// frontend/src/features/dispute-evidence/ui/components/AdditionalEvidenceCard.tsx
import React, { memo } from 'react';
import { Card, BlockStack, Text } from '@shopify/polaris';
import type { EvidenceDraft } from '../../model/types';
import { FILE_FIELD_CONFIG } from '../../lib/constants';
import { FileUploadField } from './FileUploadField';

interface Props {
  draft: EvidenceDraft;
  fileUpload: ReturnType<typeof import('../../lib/hooks/useFileUpload').useFileUpload>;
}

// Map field name → draft URL property
const FIELD_URL_MAP: Record<string, keyof EvidenceDraft> = {
  customer_communication_file: 'customerCommunicationFileUrl',
  refund_policy_file: 'refundPolicyFileUrl',
  cancellation_policy_file: 'cancellationPolicyFileUrl',
  service_documentation_file: 'serviceDocumentationFileUrl',
  uncategorized_file: 'uncategorizedFileUrl',
};

export const AdditionalEvidenceCard = memo(function AdditionalEvidenceCard({ draft, fileUpload }: Props) {
  // Exclude shipping_documentation_file — shown in FulfillmentCard
  const fields = FILE_FIELD_CONFIG.filter((f) => f.fieldName !== 'shipping_documentation_file');

  return (
    <Card>
      <BlockStack gap="400">
        <Text as="h2" variant="headingMd">Additional Evidence</Text>
        {fields.map((field) => (
          <FileUploadField
            key={field.fieldName}
            fieldName={field.fieldName}
            label={field.label}
            description={field.description}
            currentUrl={(draft[FIELD_URL_MAP[field.fieldName]] as string) || null}
            fileUpload={fileUpload}
          />
        ))}
      </BlockStack>
    </Card>
  );
});
```

- [ ] **Step 2: Tạo NarrativeEditor**

```tsx
// frontend/src/features/dispute-evidence/ui/components/NarrativeEditor.tsx
import React, { memo, useCallback, useState } from 'react';
import { Card, BlockStack, TextField, Text, Button, InlineStack } from '@shopify/polaris';
import { useGenerateNarrativeMutation } from '../../api/dispute-evidence.api';
import { useEvidenceForm } from '../../lib/hooks';
import type { EvidenceDraft } from '../../model/types';

interface Props {
  draft: EvidenceDraft;
  disputeId: number;
}

export const NarrativeEditor = memo(function NarrativeEditor({ draft, disputeId }: Props) {
  const form = useEvidenceForm(disputeId);
  const [regenerate, { isLoading: isRegenerating }] = useGenerateNarrativeMutation();
  const [localValue, setLocalValue] = useState(draft.uncategorizedText || '');

  const handleChange = useCallback(
    (value: string) => {
      setLocalValue(value);
      form.debouncedSave({ uncategorizedText: value });
    },
    [form],
  );

  const handleRegenerate = useCallback(async () => {
    try {
      const newText = await regenerate({ disputeId }).unwrap();
      setLocalValue(newText);
    } catch {
      // Error handled by RTK Query
    }
  }, [disputeId, regenerate]);

  return (
    <Card>
      <BlockStack gap="400">
        <InlineStack align="space-between" blockAlign="center">
          <Text as="h2" variant="headingMd">Evidence Narrative</Text>
          <Button onClick={handleRegenerate} loading={isRegenerating} variant="plain">
            Regenerate
          </Button>
        </InlineStack>

        <Text as="p" variant="bodySm" tone="subdued">
          Auto-generated summary in English. Edit as needed before submitting.
        </Text>

        <TextField
          label="Narrative"
          labelHidden
          value={localValue}
          onChange={handleChange}
          multiline={12}
          autoComplete="off"
        />
      </BlockStack>
    </Card>
  );
});
```

- [ ] **Step 3: Tạo EvidenceChecklist**

```tsx
// frontend/src/features/dispute-evidence/ui/components/EvidenceChecklist.tsx
import React, { memo, useCallback } from 'react';
import { Card, BlockStack, Text, InlineStack, Icon, Button } from '@shopify/polaris';
import { CheckIcon, XSmallIcon } from '@shopify/polaris-icons';
import { useGeneratePdfMutation } from '../../api/dispute-evidence.api';
import type { ChecklistItem, EvidenceDraft } from '../../model/types';

interface Props {
  draft: EvidenceDraft;
  disputeId: number;
  checklist: ChecklistItem[];
}

export const EvidenceChecklist = memo(function EvidenceChecklist({ draft, disputeId, checklist }: Props) {
  const [generatePdf, { isLoading: isGenerating }] = useGeneratePdfMutation();

  const handleGeneratePdf = useCallback(async () => {
    try {
      await generatePdf({ disputeId }).unwrap();
    } catch {
      // Error handled by RTK Query
    }
  }, [disputeId, generatePdf]);

  return (
    <Card>
      <BlockStack gap="400">
        <Text as="h2" variant="headingMd">Review & Submit</Text>

        <BlockStack gap="200">
          {checklist.map((item) => (
            <InlineStack key={item.key} gap="200" blockAlign="center">
              <Icon
                source={item.passed ? CheckIcon : XSmallIcon}
                tone={item.passed ? 'success' : 'critical'}
              />
              <Text as="span" variant="bodyMd" tone={item.passed ? undefined : 'critical'}>
                {item.label}
              </Text>
            </InlineStack>
          ))}
        </BlockStack>

        <InlineStack gap="200">
          <Button onClick={handleGeneratePdf} loading={isGenerating}>
            Generate PDF
          </Button>
          {draft.generatedPdfUrl && (
            <Button url={draft.generatedPdfUrl} external>
              Preview PDF
            </Button>
          )}
        </InlineStack>
      </BlockStack>
    </Card>
  );
});
```

- [ ] **Step 4: Tạo SubmitEvidenceBar**

```tsx
// frontend/src/features/dispute-evidence/ui/components/SubmitEvidenceBar.tsx
import React, { memo, useCallback, useState } from 'react';
import { InlineStack, Button, Modal, Text } from '@shopify/polaris';
import { useSubmitEvidenceMutation } from '../../api/dispute-evidence.api';
import { useAppDispatch } from '@/redux/store';
import { toastSlice } from '@/redux/slice';

interface Props {
  disputeId: number;
  canSubmit: boolean;
  isSaving: boolean;
  onSave: () => void;
}

export const SubmitEvidenceBar = memo(function SubmitEvidenceBar({
  disputeId,
  canSubmit,
  isSaving,
  onSave,
}: Props) {
  const dispatch = useAppDispatch();
  const [submitEvidence, { isLoading: isSubmitting }] = useSubmitEvidenceMutation();
  const [confirmOpen, setConfirmOpen] = useState(false);

  const handleSubmit = useCallback(async () => {
    setConfirmOpen(false);
    try {
      await submitEvidence({ disputeId }).unwrap();
      dispatch(
        toastSlice.actions.handleToast({
          content: 'Evidence submitted successfully',
          isOpen: true,
        }),
      );
    } catch (err: any) {
      dispatch(
        toastSlice.actions.handleToast({
          content: err?.data?.message || 'Failed to submit evidence. Please try again.',
          isOpen: true,
          error: true,
        }),
      );
    }
  }, [disputeId, submitEvidence, dispatch]);

  return (
    <>
      <div style={{ position: 'sticky', bottom: 0, background: 'var(--p-color-bg-surface)', padding: '16px 0', borderTop: '1px solid var(--p-color-border)' }}>
        <InlineStack align="end" gap="200">
          <Button onClick={onSave} loading={isSaving}>
            Save Draft
          </Button>
          <Button
            variant="primary"
            onClick={() => setConfirmOpen(true)}
            disabled={!canSubmit}
            loading={isSubmitting}
          >
            Submit Evidence
          </Button>
        </InlineStack>
      </div>

      <Modal
        open={confirmOpen}
        onClose={() => setConfirmOpen(false)}
        title="Submit Evidence"
        primaryAction={{ content: 'Submit', onAction: handleSubmit, destructive: true }}
        secondaryActions={[{ content: 'Cancel', onAction: () => setConfirmOpen(false) }]}
      >
        <Modal.Section>
          <Text as="p">
            Evidence can only be submitted once. After submission, you cannot edit or resubmit. Are you sure?
          </Text>
        </Modal.Section>
      </Modal>
    </>
  );
});
```

- [ ] **Step 5: Tạo ReadOnlyEvidence**

```tsx
// frontend/src/features/dispute-evidence/ui/components/ReadOnlyEvidence.tsx
import React, { memo } from 'react';
import { Page, Card, BlockStack, Text, Badge, InlineStack, Banner } from '@shopify/polaris';
import type { EvidenceDraft } from '../../model/types';

interface Props {
  draft: EvidenceDraft;
}

export const ReadOnlyEvidence = memo(function ReadOnlyEvidence({ draft }: Props) {
  return (
    <Page
      title={`Evidence for Order ${draft.orderName}`}
      backAction={{ url: '/dispute-protection' }}
    >
      <BlockStack gap="400">
        <Banner tone="success" title="Evidence submitted">
          <p>Submitted on {draft.submittedAt ? new Date(draft.submittedAt).toLocaleString() : 'N/A'}. This evidence is now read-only.</p>
        </Banner>

        <Card>
          <BlockStack gap="300">
            <Text as="h2" variant="headingMd">Customer Info</Text>
            <ReadOnlyField label="Email" value={draft.customerEmailAddress} />
            <ReadOnlyField label="Name" value={`${draft.customerFirstName || ''} ${draft.customerLastName || ''}`.trim()} />
            <ReadOnlyField label="Purchase IP" value={draft.customerPurchaseIp} />
            <ReadOnlyField label="Product" value={draft.productDescription} />
          </BlockStack>
        </Card>

        {draft.uncategorizedText && (
          <Card>
            <BlockStack gap="300">
              <Text as="h2" variant="headingMd">Narrative</Text>
              <Text as="p" variant="bodyMd">{draft.uncategorizedText}</Text>
            </BlockStack>
          </Card>
        )}

        {draft.generatedPdfUrl && (
          <Card>
            <BlockStack gap="300">
              <Text as="h2" variant="headingMd">Evidence PDF</Text>
              <a href={draft.generatedPdfUrl} target="_blank" rel="noopener noreferrer">
                View submitted PDF
              </a>
            </BlockStack>
          </Card>
        )}
      </BlockStack>
    </Page>
  );
});

function ReadOnlyField({ label, value }: { label: string; value: string | null }) {
  return (
    <InlineStack gap="200">
      <Text as="span" variant="bodyMd" fontWeight="semibold">{label}:</Text>
      <Text as="span" variant="bodyMd">{value || '—'}</Text>
    </InlineStack>
  );
}
```

- [ ] **Step 6: Tạo barrel exports**

```typescript
// frontend/src/features/dispute-evidence/ui/components/index.ts
export { AutoFilledFields } from './AutoFilledFields';
export { FulfillmentCard } from './FulfillmentCard';
export { FileUploadField } from './FileUploadField';
export { AdditionalEvidenceCard } from './AdditionalEvidenceCard';
export { NarrativeEditor } from './NarrativeEditor';
export { EvidenceChecklist } from './EvidenceChecklist';
export { SubmitEvidenceBar } from './SubmitEvidenceBar';
export { ReadOnlyEvidence } from './ReadOnlyEvidence';

// frontend/src/features/dispute-evidence/ui/index.ts
export { default as DisputeEvidencePage } from './DisputeEvidencePage';

// frontend/src/features/dispute-evidence/index.ts
export * from './api';
export * from './model';
export * from './ui';
```

- [ ] **Step 7: Verify full frontend compilation**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit`
Expected: PASS

---

## Self-Review Notes

**Spec coverage check:**
- §1 DB Schema → Task 1 (entities) ✅
- §2 Backend Architecture → Tasks 3-11 (services, processor, controller, module) ✅
- §3 API Endpoints → Task 11 (7 endpoints) ✅
- §4 Collection Pipeline → Tasks 3 (proactive), 4 (RMQ), 5 (reactive merge) ✅
- §5 PDF + Narrative → Tasks 8 (narrative), 9 (PDF) ✅
- §6 Frontend → Tasks 12 (types, API, routing), 13-14 (components) ✅
- §7 Error Handling → Distributed across Tasks 6-14 (validation, error responses, UI error states) ✅

**Type consistency:** `EvidenceDraft`, `ChecklistItem`, `EvidenceFileField` — same names in backend DTOs, frontend types, and RTK Query hooks. `DisputeEvidenceDraft` entity columns map to `SaveEvidenceDraftDto` fields.

**Placeholder scan:** `getAccessToken()` in Task 7 has a TODO — implementer needs to wire into existing `UserSetting` + cache pattern from `dispute.service.ts`. Clearly documented.

**Fulfillment `tracking_url`:** Included in `PreDisputeEvidence.fulfillmentData` JSON, narrative template, PDF template, and `FulfillmentCard` DataTable. ✅
