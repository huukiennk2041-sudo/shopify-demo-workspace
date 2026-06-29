# Dispute Dashboard & Analytics Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sp-subagent-driven-development (recommended) or sp-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng trang Dashboard quản lý dispute (danh sách, lọc, phân trang, chi tiết) và phần analytics (win rate, chart, amounts) cho Blockify Fraud app.

**Architecture:** Backend thêm 3 endpoints mới vào `DisputeController` + 3 methods mới vào `DisputeService`. Frontend tạo page mới tại `src/pages/dispute-protection/` với dashboard (summary cards + IndexTable + analytics section) và detail page. Tái sử dụng pattern từ fraud-orders (IndexTable + IndexFilters) và Block-checkout (MetricCard). Chart dùng Polaris Viz.

**Tech Stack:** NestJS 11 / TypeORM (backend), React 18 / Shopify Polaris v12 / Polaris Viz / RTK Query / Redux Toolkit (frontend)

---

### Task 1: Backend — Thêm enums, interfaces, DTOs cho dashboard

**Files:**
- Modify: `backend/src/modules/dispute/types/dispute.constant.ts`
- Modify: `backend/src/modules/dispute/types/dispute.interface.ts`
- Modify: `backend/src/modules/dispute/dto/dispute.dto.ts`

- [ ] **Step 1: Thêm enums mới vào `dispute.constant.ts`**

Thêm vào cuối file (sau `ALLOWED_EVIDENCE_MIME_TYPES`):

```typescript
export enum DisputeEvidenceStatusEnum {
  NOT_STARTED = 'NOT_STARTED',
  DRAFT = 'DRAFT',
  SUBMITTED = 'SUBMITTED',
}

export enum DisputeTimelineEventTypeEnum {
  CREATED = 'CREATED',
  STATUS_CHANGED = 'STATUS_CHANGED',
  EVIDENCE_SUBMITTED = 'EVIDENCE_SUBMITTED',
  FINALIZED = 'FINALIZED',
}

export const FREE_DISPUTE_LIMIT = 1;
```

- [ ] **Step 2: Thêm interfaces mới vào `dispute.interface.ts`**

Thêm vào cuối file:

```typescript
export interface IGetDisputesQuery {
  identifierId: string;
  page?: number;
  limit?: number;
  sortBy?: 'createdAt' | 'amount' | 'evidenceDueBy';
  sortOrder?: 'ASC' | 'DESC';
  status?: string;
  type?: string;
  reason?: string;
  dateFrom?: string;
  dateTo?: string;
}

export interface IDisputeListItem {
  id: number;
  orderId: string;
  orderName: string;
  type: string;
  reason: string;
  status: string;
  gateway: string;
  amount: string;
  currency: string;
  evidenceDueBy: string | null;
  initiatedAt: string;
  createdAt: string;
  isUrgent: boolean;
}

export interface IDisputeSummary {
  total: number;
  needsResponse: number;
  underReview: number;
  won: number;
  lost: number;
}

export interface IGetDisputesResponse {
  data: IDisputeListItem[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
  summary: IDisputeSummary;
}

export interface ITimelineEvent {
  type: string;
  date: string;
  detail: string;
}

export interface IDisputeDetailResponse {
  dispute: IDisputeListItem & {
    shopifyDisputeId: string;
    evidenceSentOn: string | null;
    finalizedOn: string | null;
  };
  evidenceStatus: string;
  timeline: ITimelineEvent[];
}

export interface IDisputeAnalyticsQuery {
  identifierId: string;
  dateFrom?: string;
  dateTo?: string;
}

export interface IDisputeAnalyticsResponse {
  winRate: number;
  winRateByReason: Record<string, number>;
  monthlyDisputes: { month: string; count: number }[];
  protectedAmount: string;
  lostAmount: string;
}
```

- [ ] **Step 3: Thêm DTOs mới vào `dispute.dto.ts`**

Thêm vào cuối file:

```typescript
import { IsOptional, IsNumberString, IsEnum, IsDateString } from 'class-validator';
import { Type } from 'class-transformer';

export class GetDisputesQueryDto extends DisputeShopQueryDto {
  @ApiPropertyOptional()
  @IsOptional()
  @Type(() => Number)
  page?: number;

  @ApiPropertyOptional()
  @IsOptional()
  @Type(() => Number)
  limit?: number;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  sortBy?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  sortOrder?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  status?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  type?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  reason?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  dateFrom?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  dateTo?: string;
}

export class GetDisputeAnalyticsQueryDto extends DisputeShopQueryDto {
  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  dateFrom?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  dateTo?: string;
}
```

- [ ] **Step 4: Verify build passes**

Run: `cd backend && npm run build`
Expected: PASS — no compilation errors

---

### Task 2: Backend — Service method `getDisputes()` (list + summary)

**Files:**
- Modify: `backend/src/modules/dispute/dispute.service.ts`
- Create: `backend/src/modules/dispute/__tests__/dispute-dashboard.service.spec.ts`

- [ ] **Step 1: Viết test cho `getDisputes`**

```typescript
// backend/src/modules/dispute/__tests__/dispute-dashboard.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { DisputeService } from '../dispute.service';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { DisputeEvidence } from '../entities/dispute-evidence.entity';
import { ShopDisputeSetting } from '../entities/shop-dispute-setting.entity';
import { ShopGatewayCredential } from '../entities/shop-gateway-credential.entity';
import { UserSetting } from 'src/share/entities/user-setting.entity';
import { DisputeStatusEnum, DISPUTE_URGENT_DAYS } from '../types/dispute.constant';

describe('DisputeService — Dashboard', () => {
  let service: DisputeService;
  let recordRepo: any;

  const mockQueryBuilder = {
    where: jest.fn().mockReturnThis(),
    andWhere: jest.fn().mockReturnThis(),
    orderBy: jest.fn().mockReturnThis(),
    addOrderBy: jest.fn().mockReturnThis(),
    skip: jest.fn().mockReturnThis(),
    take: jest.fn().mockReturnThis(),
    getManyAndCount: jest.fn(),
    select: jest.fn().mockReturnThis(),
    addSelect: jest.fn().mockReturnThis(),
    groupBy: jest.fn().mockReturnThis(),
    getRawMany: jest.fn(),
    getRawOne: jest.fn(),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        DisputeService,
        {
          provide: getRepositoryToken(DisputeRecord),
          useValue: {
            createQueryBuilder: jest.fn().mockReturnValue(mockQueryBuilder),
            findOne: jest.fn(),
          },
        },
        {
          provide: getRepositoryToken(DisputeEvidence),
          useValue: { findOne: jest.fn() },
        },
        {
          provide: getRepositoryToken(ShopDisputeSetting),
          useValue: { findOne: jest.fn() },
        },
        {
          provide: getRepositoryToken(ShopGatewayCredential),
          useValue: { find: jest.fn() },
        },
        {
          provide: getRepositoryToken(UserSetting),
          useValue: { findOne: jest.fn() },
        },
        { provide: 'ShopifyApiService', useValue: {} },
        { provide: 'CustomCacheService', useValue: {} },
      ],
    }).compile();

    service = module.get<DisputeService>(DisputeService);
    recordRepo = module.get(getRepositoryToken(DisputeRecord));
  });

  describe('getDisputes', () => {
    it('should return paginated disputes with summary', async () => {
      const mockRecords = [
        {
          id: 1, orderId: '123', orderName: '#1001', type: 'CHARGEBACK',
          reason: 'FRAUDULENT', status: 'NEEDS_RESPONSE', gateway: 'SHOPIFY',
          amount: '50.00', currency: 'USD', evidenceDueBy: null,
          initiatedAt: new Date(), createdAt: new Date(),
        },
      ];

      mockQueryBuilder.getManyAndCount.mockResolvedValue([mockRecords, 1]);
      mockQueryBuilder.getRawMany.mockResolvedValue([
        { status: 'NEEDS_RESPONSE', count: '1' },
      ]);

      const result = await service.getDisputes({
        identifierId: 'shop1.myshopify.com',
        page: 1,
        limit: 25,
      });

      expect(result.data).toHaveLength(1);
      expect(result.pagination.total).toBe(1);
      expect(result.summary.needsResponse).toBe(1);
    });

    it('should apply status filter', async () => {
      mockQueryBuilder.getManyAndCount.mockResolvedValue([[], 0]);
      mockQueryBuilder.getRawMany.mockResolvedValue([]);

      await service.getDisputes({
        identifierId: 'shop1.myshopify.com',
        status: DisputeStatusEnum.WON,
      });

      expect(mockQueryBuilder.andWhere).toHaveBeenCalled();
    });
  });
});
```

- [ ] **Step 2: Chạy test để xác nhận FAIL**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.service" --no-coverage`
Expected: FAIL — `getDisputes` is not a function

- [ ] **Step 3: Implement `getDisputes` trong `dispute.service.ts`**

Thêm method vào class `DisputeService`:

```typescript
async getDisputes(query: IGetDisputesQuery): Promise<IGetDisputesResponse> {
  const {
    identifierId,
    page = 1,
    limit = 25,
    sortBy = 'createdAt',
    sortOrder = 'DESC',
    status,
    type,
    reason,
    dateFrom,
    dateTo,
  } = query;

  // Summary — tính trên toàn bộ shop, không bị filter ảnh hưởng
  const summaryRaw = await this.recordRepo
    .createQueryBuilder('d')
    .select('d.status', 'status')
    .addSelect('COUNT(*)', 'count')
    .where('d.identifierId = :identifierId', { identifierId })
    .groupBy('d.status')
    .getRawMany();

  const summary: IDisputeSummary = {
    total: 0,
    needsResponse: 0,
    underReview: 0,
    won: 0,
    lost: 0,
  };
  for (const row of summaryRaw) {
    const count = parseInt(row.count, 10);
    summary.total += count;
    if (row.status === DisputeStatusEnum.NEEDS_RESPONSE) summary.needsResponse = count;
    if (row.status === DisputeStatusEnum.UNDER_REVIEW) summary.underReview = count;
    if (row.status === DisputeStatusEnum.WON) summary.won = count;
    if (row.status === DisputeStatusEnum.LOST) summary.lost = count;
  }

  // List — áp dụng filters
  const qb = this.recordRepo
    .createQueryBuilder('d')
    .where('d.identifierId = :identifierId', { identifierId });

  if (status) qb.andWhere('d.status = :status', { status });
  if (type) qb.andWhere('d.type = :type', { type });
  if (reason) qb.andWhere('d.reason = :reason', { reason });
  if (dateFrom) qb.andWhere('d.initiatedAt >= :dateFrom', { dateFrom });
  if (dateTo) qb.andWhere('d.initiatedAt <= :dateTo', { dateTo });

  // Default sort: NEEDS_RESPONSE lên đầu, rồi theo sortBy
  qb.orderBy(
    `CASE WHEN d.status = '${DisputeStatusEnum.NEEDS_RESPONSE}' THEN 0 ELSE 1 END`,
    'ASC',
  );
  qb.addOrderBy(`d.${sortBy}`, sortOrder as 'ASC' | 'DESC');

  const skip = (page - 1) * limit;
  qb.skip(skip).take(limit);

  const [records, total] = await qb.getManyAndCount();

  const now = new Date();
  const urgentThreshold = new Date(now);
  urgentThreshold.setDate(urgentThreshold.getDate() + DISPUTE_URGENT_DAYS);

  const data: IDisputeListItem[] = records.map((r) => ({
    id: r.id,
    orderId: r.orderId,
    orderName: r.orderName,
    type: r.type,
    reason: r.reason,
    status: r.status,
    gateway: r.gateway,
    amount: r.amount,
    currency: r.currency,
    evidenceDueBy: r.evidenceDueBy ? r.evidenceDueBy.toString() : null,
    initiatedAt: r.initiatedAt?.toISOString(),
    createdAt: r.createdAt?.toISOString(),
    isUrgent:
      r.status === DisputeStatusEnum.NEEDS_RESPONSE &&
      r.evidenceDueBy != null &&
      new Date(r.evidenceDueBy) <= urgentThreshold,
  }));

  return {
    data,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
    summary,
  };
}
```

Thêm import ở đầu file:
```typescript
import {
  IGetDisputesQuery,
  IGetDisputesResponse,
  IDisputeSummary,
  IDisputeListItem,
} from './types/dispute.interface';
```

- [ ] **Step 4: Chạy test để xác nhận PASS**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.service" --no-coverage`
Expected: PASS

- [ ] **Step 5: Verify toàn bộ test vẫn pass**

Run: `cd backend && npm run test -- --no-coverage`
Expected: All tests PASS

---

### Task 3: Backend — Service method `getDisputeDetail()` (detail + timeline)

**Files:**
- Modify: `backend/src/modules/dispute/dispute.service.ts`
- Modify: `backend/src/modules/dispute/__tests__/dispute-dashboard.service.spec.ts`

- [ ] **Step 1: Viết test cho `getDisputeDetail`**

Thêm vào file test:

```typescript
describe('getDisputeDetail', () => {
  it('should return dispute detail with timeline and evidence status', async () => {
    const mockDispute = {
      id: 1, providerDisputeId: 'dispute_123', orderId: '123',
      orderName: '#1001', type: 'CHARGEBACK', reason: 'FRAUDULENT',
      status: 'NEEDS_RESPONSE', gateway: 'SHOPIFY', amount: '50.00',
      currency: 'USD', evidenceDueBy: new Date('2026-06-20'),
      evidenceSentOn: null, finalizedOn: null,
      initiatedAt: new Date('2026-06-01'), createdAt: new Date(),
    };

    recordRepo.findOne.mockResolvedValue(mockDispute);

    const evidenceRepo = module.get(getRepositoryToken(DisputeEvidence));
    evidenceRepo.findOne.mockResolvedValue(null); // NOT_STARTED

    const result = await service.getDisputeDetail('shop1.myshopify.com', 1);

    expect(result.dispute.id).toBe(1);
    expect(result.evidenceStatus).toBe('NOT_STARTED');
    expect(result.timeline).toHaveLength(1); // only CREATED event
    expect(result.timeline[0].type).toBe('CREATED');
  });

  it('should throw NotFoundException for non-existent dispute', async () => {
    recordRepo.findOne.mockResolvedValue(null);

    await expect(
      service.getDisputeDetail('shop1.myshopify.com', 999),
    ).rejects.toThrow('Not Found');
  });

  it('should throw NotFoundException for cross-shop access (R04)', async () => {
    recordRepo.findOne.mockResolvedValue(null); // filtered by identifierId

    await expect(
      service.getDisputeDetail('other-shop.myshopify.com', 1),
    ).rejects.toThrow('Not Found');
  });
});
```

- [ ] **Step 2: Chạy test để xác nhận FAIL**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.service" --no-coverage`
Expected: FAIL — `getDisputeDetail` is not a function

- [ ] **Step 3: Implement `getDisputeDetail` trong `dispute.service.ts`**

Thêm method vào class `DisputeService`. Cần inject `DisputeEvidence` repo — kiểm tra constructor đã có `@InjectRepository(DisputeEvidence)` chưa. Nếu chưa, thêm:

```typescript
constructor(
  // ... existing injections
  @InjectRepository(DisputeEvidence)
  private readonly evidenceRepo: Repository<DisputeEvidence>,
) {}
```

Method:

```typescript
async getDisputeDetail(
  identifierId: string,
  id: number,
): Promise<IDisputeDetailResponse> {
  const dispute = await this.recordRepo.findOne({
    where: { id, identifierId },
  });

  if (!dispute) {
    throw new NotFoundException('Dispute not found');
  }

  // Evidence status derive từ dispute_evidence
  let evidenceStatus = DisputeEvidenceStatusEnum.NOT_STARTED;
  const evidence = await this.evidenceRepo.findOne({
    where: { disputeId: id },
    select: ['id', 'isSubmitted', 'submittedAt'],
  });
  if (evidence) {
    evidenceStatus = evidence.isSubmitted
      ? DisputeEvidenceStatusEnum.SUBMITTED
      : DisputeEvidenceStatusEnum.DRAFT;
  }

  // Build timeline từ dispute fields
  const now = new Date();
  const urgentThreshold = new Date(now);
  urgentThreshold.setDate(urgentThreshold.getDate() + DISPUTE_URGENT_DAYS);

  const timeline: ITimelineEvent[] = [];

  if (dispute.initiatedAt) {
    timeline.push({
      type: DisputeTimelineEventTypeEnum.CREATED,
      date: dispute.initiatedAt.toISOString(),
      detail: `Dispute created — ${dispute.type} (${dispute.reason})`,
    });
  }

  if (dispute.evidenceSentOn) {
    timeline.push({
      type: DisputeTimelineEventTypeEnum.EVIDENCE_SUBMITTED,
      date: new Date(dispute.evidenceSentOn).toISOString(),
      detail: 'Evidence submitted to gateway',
    });
  }

  if (dispute.finalizedOn) {
    timeline.push({
      type: DisputeTimelineEventTypeEnum.FINALIZED,
      date: new Date(dispute.finalizedOn).toISOString(),
      detail: `Dispute finalized — ${dispute.status}`,
    });
  }

  timeline.sort((a, b) => new Date(a.date).getTime() - new Date(b.date).getTime());

  return {
    dispute: {
      id: dispute.id,
      shopifyDisputeId: dispute.providerDisputeId,
      orderId: dispute.orderId,
      orderName: dispute.orderName,
      type: dispute.type,
      reason: dispute.reason,
      status: dispute.status,
      gateway: dispute.gateway,
      amount: dispute.amount,
      currency: dispute.currency,
      evidenceDueBy: dispute.evidenceDueBy?.toString() || null,
      evidenceSentOn: dispute.evidenceSentOn?.toString() || null,
      finalizedOn: dispute.finalizedOn?.toString() || null,
      initiatedAt: dispute.initiatedAt?.toISOString(),
      createdAt: dispute.createdAt?.toISOString(),
      isUrgent:
        dispute.status === DisputeStatusEnum.NEEDS_RESPONSE &&
        dispute.evidenceDueBy != null &&
        new Date(dispute.evidenceDueBy) <= urgentThreshold,
    },
    evidenceStatus,
    timeline,
  };
}
```

Thêm imports:

```typescript
import { NotFoundException } from '@nestjs/common';
import { DisputeEvidence } from './entities/dispute-evidence.entity';
import {
  DisputeEvidenceStatusEnum,
  DisputeTimelineEventTypeEnum,
} from './types/dispute.constant';
import {
  IDisputeDetailResponse,
  ITimelineEvent,
} from './types/dispute.interface';
```

- [ ] **Step 4: Chạy test để xác nhận PASS**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.service" --no-coverage`
Expected: PASS

---

### Task 4: Backend — Service method `getDisputeAnalytics()` (stats 90 ngày)

**Files:**
- Modify: `backend/src/modules/dispute/dispute.service.ts`
- Modify: `backend/src/modules/dispute/__tests__/dispute-dashboard.service.spec.ts`

- [ ] **Step 1: Viết test cho `getDisputeAnalytics`**

Thêm vào file test:

```typescript
describe('getDisputeAnalytics', () => {
  it('should return win rate and amounts for 90 days', async () => {
    // Query 1: finalized stats
    mockQueryBuilder.getRawMany
      .mockResolvedValueOnce([
        { status: 'WON', count: '3', totalAmount: '150.00' },
        { status: 'LOST', count: '2', totalAmount: '100.00' },
      ])
      // Query 2: by reason
      .mockResolvedValueOnce([
        { reason: 'FRAUDULENT', status: 'WON', count: '2' },
        { reason: 'FRAUDULENT', status: 'LOST', count: '1' },
        { reason: 'PRODUCT_NOT_RECEIVED', status: 'WON', count: '1' },
        { reason: 'PRODUCT_NOT_RECEIVED', status: 'LOST', count: '1' },
      ])
      // Query 3: monthly
      .mockResolvedValueOnce([
        { month: '2026-04', count: '2' },
        { month: '2026-05', count: '3' },
      ]);

    const result = await service.getDisputeAnalytics({
      identifierId: 'shop1.myshopify.com',
    });

    expect(result.winRate).toBe(60); // 3/(3+2)*100
    expect(result.protectedAmount).toBe('150.00');
    expect(result.lostAmount).toBe('100.00');
    expect(result.winRateByReason['FRAUDULENT']).toBe(67); // 2/(2+1)*100
    expect(result.monthlyDisputes).toHaveLength(2);
  });

  it('should return 0 win rate when no finalized disputes (E04)', async () => {
    mockQueryBuilder.getRawMany
      .mockResolvedValueOnce([]) // no finalized
      .mockResolvedValueOnce([]) // no by reason
      .mockResolvedValueOnce([]); // no monthly

    const result = await service.getDisputeAnalytics({
      identifierId: 'shop1.myshopify.com',
    });

    expect(result.winRate).toBe(0);
    expect(result.protectedAmount).toBe('0.00');
    expect(result.lostAmount).toBe('0.00');
  });
});
```

- [ ] **Step 2: Chạy test để xác nhận FAIL**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.service" --no-coverage`
Expected: FAIL — `getDisputeAnalytics` is not a function

- [ ] **Step 3: Implement `getDisputeAnalytics` trong `dispute.service.ts`**

```typescript
async getDisputeAnalytics(
  query: IDisputeAnalyticsQuery,
): Promise<IDisputeAnalyticsResponse> {
  const { identifierId } = query;

  const dateTo = query.dateTo ? new Date(query.dateTo) : new Date();
  const dateFrom = query.dateFrom
    ? new Date(query.dateFrom)
    : new Date(dateTo.getTime() - 90 * 24 * 60 * 60 * 1000);

  // Query 1: finalized stats — COUNT + SUM(amount) GROUP BY status
  const finalizedStats = await this.recordRepo
    .createQueryBuilder('d')
    .select('d.status', 'status')
    .addSelect('COUNT(*)', 'count')
    .addSelect('COALESCE(SUM(d.amount), 0)', 'totalAmount')
    .where('d.identifierId = :identifierId', { identifierId })
    .andWhere('d.status IN (:...statuses)', {
      statuses: [DisputeStatusEnum.WON, DisputeStatusEnum.LOST],
    })
    .andWhere('d.finalizedOn BETWEEN :dateFrom AND :dateTo', {
      dateFrom: dateFrom.toISOString().slice(0, 10),
      dateTo: dateTo.toISOString().slice(0, 10),
    })
    .groupBy('d.status')
    .getRawMany();

  let wonCount = 0;
  let lostCount = 0;
  let protectedAmount = '0.00';
  let lostAmount = '0.00';

  for (const row of finalizedStats) {
    if (row.status === DisputeStatusEnum.WON) {
      wonCount = parseInt(row.count, 10);
      protectedAmount = parseFloat(row.totalAmount).toFixed(2);
    }
    if (row.status === DisputeStatusEnum.LOST) {
      lostCount = parseInt(row.count, 10);
      lostAmount = parseFloat(row.totalAmount).toFixed(2);
    }
  }

  const totalFinalized = wonCount + lostCount;
  const winRate = totalFinalized > 0 ? Math.round((wonCount / totalFinalized) * 100) : 0;

  // Query 2: by reason — COUNT GROUP BY reason + status
  const byReasonRaw = await this.recordRepo
    .createQueryBuilder('d')
    .select('d.reason', 'reason')
    .addSelect('d.status', 'status')
    .addSelect('COUNT(*)', 'count')
    .where('d.identifierId = :identifierId', { identifierId })
    .andWhere('d.status IN (:...statuses)', {
      statuses: [DisputeStatusEnum.WON, DisputeStatusEnum.LOST],
    })
    .andWhere('d.finalizedOn BETWEEN :dateFrom AND :dateTo', {
      dateFrom: dateFrom.toISOString().slice(0, 10),
      dateTo: dateTo.toISOString().slice(0, 10),
    })
    .groupBy('d.reason')
    .addGroupBy('d.status')
    .getRawMany();

  const reasonMap: Record<string, { won: number; lost: number }> = {};
  for (const row of byReasonRaw) {
    if (!reasonMap[row.reason]) reasonMap[row.reason] = { won: 0, lost: 0 };
    if (row.status === DisputeStatusEnum.WON) {
      reasonMap[row.reason].won = parseInt(row.count, 10);
    } else {
      reasonMap[row.reason].lost = parseInt(row.count, 10);
    }
  }

  const winRateByReason: Record<string, number> = {};
  for (const [reason, counts] of Object.entries(reasonMap)) {
    const total = counts.won + counts.lost;
    winRateByReason[reason] = total > 0 ? Math.round((counts.won / total) * 100) : 0;
  }

  // Query 3: monthly count — GROUP BY month
  const monthlyRaw = await this.recordRepo
    .createQueryBuilder('d')
    .select("DATE_FORMAT(d.initiatedAt, '%Y-%m')", 'month')
    .addSelect('COUNT(*)', 'count')
    .where('d.identifierId = :identifierId', { identifierId })
    .andWhere('d.initiatedAt BETWEEN :dateFrom AND :dateTo', {
      dateFrom: dateFrom.toISOString().slice(0, 10),
      dateTo: dateTo.toISOString().slice(0, 10),
    })
    .groupBy('month')
    .orderBy('month', 'ASC')
    .getRawMany();

  const monthlyDisputes = monthlyRaw.map((row) => ({
    month: row.month,
    count: parseInt(row.count, 10),
  }));

  return {
    winRate,
    winRateByReason,
    monthlyDisputes,
    protectedAmount,
    lostAmount,
  };
}
```

Thêm import:
```typescript
import {
  IDisputeAnalyticsQuery,
  IDisputeAnalyticsResponse,
} from './types/dispute.interface';
```

- [ ] **Step 4: Chạy test để xác nhận PASS**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.service" --no-coverage`
Expected: PASS

- [ ] **Step 5: Verify toàn bộ test vẫn pass**

Run: `cd backend && npm run test -- --no-coverage`
Expected: All tests PASS

---

### Task 5: Backend — Controller endpoints (3 routes mới)

**Files:**
- Modify: `backend/src/modules/dispute/dispute.controller.ts`
- Create: `backend/src/modules/dispute/__tests__/dispute-dashboard.controller.spec.ts`

- [ ] **Step 1: Viết test cho 3 controller endpoints**

```typescript
// backend/src/modules/dispute/__tests__/dispute-dashboard.controller.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { DisputeController } from '../dispute.controller';
import { DisputeService } from '../dispute.service';
import { EvidenceService } from '../evidence/evidence.service';
import { EvidencePdfService } from '../evidence/evidence-pdf.service';
import { NotFoundException } from '@nestjs/common';

describe('DisputeController — Dashboard', () => {
  let controller: DisputeController;
  let disputeService: any;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      controllers: [DisputeController],
      providers: [
        {
          provide: DisputeService,
          useValue: {
            getDisputes: jest.fn(),
            getDisputeDetail: jest.fn(),
            getDisputeAnalytics: jest.fn(),
          },
        },
        { provide: EvidenceService, useValue: {} },
        { provide: EvidencePdfService, useValue: {} },
      ],
    }).compile();

    controller = module.get<DisputeController>(DisputeController);
    disputeService = module.get(DisputeService);
  });

  describe('GET /disputes', () => {
    it('should return dispute list with summary', async () => {
      const mockResponse = {
        data: [],
        pagination: { page: 1, limit: 25, total: 0, totalPages: 0 },
        summary: { total: 0, needsResponse: 0, underReview: 0, won: 0, lost: 0 },
      };
      disputeService.getDisputes.mockResolvedValue(mockResponse);

      const result = await controller.getDisputeList({
        identifierId: 'shop1.myshopify.com',
      });
      expect(result).toEqual(mockResponse);
    });
  });

  describe('GET /disputes/:id', () => {
    it('should return dispute detail', async () => {
      const mockDetail = {
        dispute: { id: 1, orderName: '#1001' },
        evidenceStatus: 'NOT_STARTED',
        timeline: [],
      };
      disputeService.getDisputeDetail.mockResolvedValue(mockDetail);

      const result = await controller.getDisputeDetail(
        { identifierId: 'shop1.myshopify.com' },
        1,
      );
      expect(result).toEqual(mockDetail);
    });

    it('should throw 404 for non-existent dispute', async () => {
      disputeService.getDisputeDetail.mockRejectedValue(
        new NotFoundException('Dispute not found'),
      );

      await expect(
        controller.getDisputeDetail(
          { identifierId: 'shop1.myshopify.com' },
          999,
        ),
      ).rejects.toThrow(NotFoundException);
    });
  });

  describe('GET /disputes/analytics', () => {
    it('should return analytics data', async () => {
      const mockAnalytics = {
        winRate: 60,
        winRateByReason: { FRAUDULENT: 67 },
        monthlyDisputes: [{ month: '2026-05', count: 3 }],
        protectedAmount: '150.00',
        lostAmount: '100.00',
      };
      disputeService.getDisputeAnalytics.mockResolvedValue(mockAnalytics);

      const result = await controller.getDisputeAnalytics({
        identifierId: 'shop1.myshopify.com',
      });
      expect(result.winRate).toBe(60);
    });
  });
});
```

- [ ] **Step 2: Chạy test để xác nhận FAIL**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.controller" --no-coverage`
Expected: FAIL — methods not defined on controller

- [ ] **Step 3: Thêm 3 endpoints vào `dispute.controller.ts`**

Thêm trước các evidence routes (trước `@Get(':id/evidence')`). Import DTOs mới:

```typescript
import { GetDisputesQueryDto, GetDisputeAnalyticsQueryDto } from './dto/dispute.dto';
```

Routes mới:

```typescript
@Get()
@ApiOperation({ summary: 'List disputes with pagination, filters, and summary stats' })
async getDisputeList(@Query() query: GetDisputesQueryDto) {
  return this.disputeService.getDisputes(query);
}

@Get('analytics')
@ApiOperation({ summary: 'Get dispute analytics — win rate, amounts, monthly chart' })
async getDisputeAnalytics(@Query() query: GetDisputeAnalyticsQueryDto) {
  return this.disputeService.getDisputeAnalytics(query);
}

@Get(':id')
@ApiOperation({ summary: 'Get dispute detail with timeline and evidence status' })
async getDisputeDetail(
  @Query() query: DisputeShopQueryDto,
  @Param('id') id: number,
) {
  return this.disputeService.getDisputeDetail(query.identifierId, id);
}
```

**QUAN TRỌNG:** Route `analytics` PHẢI đặt TRƯỚC route `:id` để NestJS không parse "analytics" thành id param.

- [ ] **Step 4: Chạy test để xác nhận PASS**

Run: `cd backend && npx jest --testPathPattern="dispute-dashboard.controller" --no-coverage`
Expected: PASS

- [ ] **Step 5: Build và verify toàn bộ**

Run: `cd backend && npm run build && npm run test -- --no-coverage`
Expected: Build PASS, All tests PASS

---

### Task 6: Frontend — RTK Query endpoints + cache tags

**Files:**
- Modify: `frontend/src/redux/query/tagTypes.ts`
- Modify: `frontend/src/redux/query/index.ts`

- [ ] **Step 1: Thêm cache tags mới vào `tagTypes.ts`**

Thêm 2 tags mới:

```typescript
DISPUTES: 'DISPUTES',
DISPUTE_ANALYTICS: 'DISPUTE_ANALYTICS',
```

- [ ] **Step 2: Thêm 3 RTK Query endpoints vào `index.ts`**

Thêm vào phần `// DISPUTE PROTECTION` endpoints:

```typescript
getDisputeList: builder.query({
  query: (params) => ({ url: 'disputes', method: 'GET', params }),
  providesTags: [TAGS.DISPUTES],
}),

getDisputeDetail: builder.query({
  query: ({ id, ...params }) => ({ url: `disputes/${id}`, method: 'GET', params }),
  providesTags: (result, error, { id }) => [{ type: TAGS.DISPUTES, id }],
}),

getDisputeAnalytics: builder.query({
  query: (params) => ({ url: 'disputes/analytics', method: 'GET', params }),
  providesTags: [TAGS.DISPUTE_ANALYTICS],
}),
```

- [ ] **Step 3: Export hooks mới**

Thêm vào phần export destructured hooks:

```typescript
useGetDisputeListQuery,
useGetDisputeDetailQuery,
useGetDisputeAnalyticsQuery,
```

- [ ] **Step 4: Cập nhật `syncDisputes` mutation invalidate thêm tags mới**

Trong `syncDisputes` mutation, thêm invalidatesTags:

```typescript
invalidatesTags: [TAGS.DISPUTE_SETTINGS, TAGS.DISPUTE_UNSEEN, TAGS.DISPUTES, TAGS.DISPUTE_ANALYTICS],
```

- [ ] **Step 5: Verify build**

Run: `cd frontend && npm run build`
Expected: PASS

---

### Task 7: Frontend — DisputeSummaryCards component

**Files:**
- Create: `frontend/src/pages/dispute-protection/components/DisputeSummaryCards.tsx`

- [ ] **Step 1: Tạo component**

```tsx
import { Card, InlineGrid, BlockStack, Text, Badge, BadgeProps } from '@shopify/polaris';

interface DisputeSummary {
  total: number;
  needsResponse: number;
  underReview: number;
  won: number;
  lost: number;
}

interface Props {
  summary: DisputeSummary;
}

const STAT_CARDS: {
  key: keyof Omit<DisputeSummary, 'total'>;
  label: string;
  tone: BadgeProps['tone'];
}[] = [
  { key: 'needsResponse', label: 'Needs Response', tone: 'critical' },
  { key: 'underReview', label: 'Under Review', tone: 'warning' },
  { key: 'won', label: 'Won', tone: 'success' },
  { key: 'lost', label: 'Lost', tone: undefined },
];

export function DisputeSummaryCards({ summary }: Props) {
  return (
    <InlineGrid columns={{ xs: 2, md: 4 }} gap="400">
      {STAT_CARDS.map(({ key, label, tone }) => (
        <Card key={key}>
          <BlockStack gap="200">
            <Text as="p" variant="bodySm" tone="subdued">
              {label}
            </Text>
            <Text as="p" variant="heading2xl">
              {summary[key]}
            </Text>
            {tone && <Badge tone={tone}>{label}</Badge>}
          </BlockStack>
        </Card>
      ))}
    </InlineGrid>
  );
}
```

- [ ] **Step 2: Verify build**

Run: `cd frontend && npx tsc --noEmit`
Expected: PASS — no type errors

---

### Task 8: Frontend — DisputeTable component

**Files:**
- Create: `frontend/src/pages/dispute-protection/components/DisputeTable.tsx`

- [ ] **Step 1: Tạo component với IndexTable + IndexFilters + pagination**

```tsx
import { useState, useCallback, useMemo } from 'react';
import {
  Card,
  IndexTable,
  IndexFilters,
  useSetIndexFiltersMode,
  Pagination,
  Badge,
  Text,
  BlockStack,
  ChoiceList,
  type IndexFiltersProps,
  type TabProps,
} from '@shopify/polaris';
import { useNavigate } from 'react-router-dom';
import { PATH } from '@/constants/path';
import _debounce from 'lodash-es/debounce';

interface DisputeListItem {
  id: number;
  orderId: string;
  orderName: string;
  type: string;
  reason: string;
  status: string;
  gateway: string;
  amount: string;
  currency: string;
  evidenceDueBy: string | null;
  initiatedAt: string;
  createdAt: string;
  isUrgent: boolean;
}

interface PaginationInfo {
  page: number;
  limit: number;
  total: number;
  totalPages: number;
}

interface Props {
  data: DisputeListItem[];
  pagination: PaginationInfo;
  isLoading: boolean;
  onPageChange: (page: number) => void;
  onSortChange: (sortBy: string, sortOrder: string) => void;
  onFilterChange: (filters: Record<string, string | undefined>) => void;
  onSearchChange: (search: string) => void;
}

const STATUS_OPTIONS = [
  { label: 'Needs Response', value: 'NEEDS_RESPONSE' },
  { label: 'Under Review', value: 'UNDER_REVIEW' },
  { label: 'Won', value: 'WON' },
  { label: 'Lost', value: 'LOST' },
];

const TYPE_OPTIONS = [
  { label: 'Chargeback', value: 'CHARGEBACK' },
  { label: 'Inquiry', value: 'INQUIRY' },
];

const GATEWAY_OPTIONS = [
  { label: 'Shopify', value: 'SHOPIFY' },
  { label: 'PayPal', value: 'PAYPAL' },
  { label: 'Stripe', value: 'STRIPE' },
];

const STATUS_TONE_MAP: Record<string, 'critical' | 'warning' | 'success' | undefined> = {
  NEEDS_RESPONSE: 'critical',
  UNDER_REVIEW: 'warning',
  WON: 'success',
  LOST: undefined,
};

function getDeadlineText(evidenceDueBy: string | null, status: string): string | null {
  if (status !== 'NEEDS_RESPONSE' || !evidenceDueBy) return null;
  const dueDate = new Date(evidenceDueBy);
  const now = new Date();
  const diffDays = Math.ceil((dueDate.getTime() - now.getTime()) / (1000 * 60 * 60 * 24));
  if (diffDays <= 0) return 'Expired';
  return `${diffDays} day${diffDays !== 1 ? 's' : ''} left`;
}

export function DisputeTable({
  data,
  pagination,
  isLoading,
  onPageChange,
  onSortChange,
  onFilterChange,
  onSearchChange,
}: Props) {
  const navigate = useNavigate();
  const { mode, setMode } = useSetIndexFiltersMode();
  const [queryValue, setQueryValue] = useState('');
  const [statusFilter, setStatusFilter] = useState<string[]>([]);
  const [typeFilter, setTypeFilter] = useState<string[]>([]);
  const [gatewayFilter, setGatewayFilter] = useState<string[]>([]);

  const debouncedSearch = useMemo(
    () => _debounce((value: string) => onSearchChange(value), 300),
    [onSearchChange],
  );

  const handleQueryChange = useCallback(
    (value: string) => {
      setQueryValue(value);
      debouncedSearch(value);
    },
    [debouncedSearch],
  );

  const handleQueryClear = useCallback(() => {
    setQueryValue('');
    onSearchChange('');
  }, [onSearchChange]);

  const handleStatusChange = useCallback(
    (value: string[]) => {
      setStatusFilter(value);
      onFilterChange({ status: value[0] });
    },
    [onFilterChange],
  );

  const handleTypeChange = useCallback(
    (value: string[]) => {
      setTypeFilter(value);
      onFilterChange({ type: value[0] });
    },
    [onFilterChange],
  );

  const handleGatewayChange = useCallback(
    (value: string[]) => {
      setGatewayFilter(value);
      onFilterChange({ gateway: value[0] });
    },
    [onFilterChange],
  );

  const handleFiltersClearAll = useCallback(() => {
    setStatusFilter([]);
    setTypeFilter([]);
    setGatewayFilter([]);
    onFilterChange({ status: undefined, type: undefined, gateway: undefined });
  }, [onFilterChange]);

  const filters: IndexFiltersProps['filters'] = [
    {
      key: 'status',
      label: 'Status',
      filter: (
        <ChoiceList
          title="Status"
          titleHidden
          choices={STATUS_OPTIONS}
          selected={statusFilter}
          onChange={handleStatusChange}
        />
      ),
      shortcut: true,
    },
    {
      key: 'type',
      label: 'Type',
      filter: (
        <ChoiceList
          title="Type"
          titleHidden
          choices={TYPE_OPTIONS}
          selected={typeFilter}
          onChange={handleTypeChange}
        />
      ),
      shortcut: true,
    },
    {
      key: 'gateway',
      label: 'Gateway',
      filter: (
        <ChoiceList
          title="Gateway"
          titleHidden
          choices={GATEWAY_OPTIONS}
          selected={gatewayFilter}
          onChange={handleGatewayChange}
        />
      ),
      shortcut: true,
    },
  ];

  const appliedFilters: IndexFiltersProps['appliedFilters'] = [];
  if (statusFilter.length > 0) {
    appliedFilters.push({
      key: 'status',
      label: `Status: ${statusFilter.join(', ')}`,
      onRemove: () => handleStatusChange([]),
    });
  }
  if (typeFilter.length > 0) {
    appliedFilters.push({
      key: 'type',
      label: `Type: ${typeFilter.join(', ')}`,
      onRemove: () => handleTypeChange([]),
    });
  }
  if (gatewayFilter.length > 0) {
    appliedFilters.push({
      key: 'gateway',
      label: `Gateway: ${gatewayFilter.join(', ')}`,
      onRemove: () => handleGatewayChange([]),
    });
  }

  const handleRowClick = useCallback(
    (id: number) => {
      navigate(`${PATH.DISPUTE_PROTECTION.pathname}/${id}`);
    },
    [navigate],
  );

  const rowMarkup = data.map((dispute, index) => {
    const deadlineText = getDeadlineText(dispute.evidenceDueBy, dispute.status);
    const deadlineDays = dispute.evidenceDueBy
      ? Math.ceil(
          (new Date(dispute.evidenceDueBy).getTime() - Date.now()) /
            (1000 * 60 * 60 * 24),
        )
      : null;

    return (
      <IndexTable.Row
        id={String(dispute.id)}
        key={dispute.id}
        position={index}
        onClick={() => handleRowClick(dispute.id)}
      >
        <IndexTable.Cell>
          <Text as="span" fontWeight="semibold">
            {dispute.orderName || `#${dispute.orderId}`}
          </Text>
        </IndexTable.Cell>
        <IndexTable.Cell>
          <Badge tone={dispute.type === 'CHARGEBACK' ? 'critical' : 'warning'}>
            {dispute.type}
          </Badge>
        </IndexTable.Cell>
        <IndexTable.Cell>{dispute.reason}</IndexTable.Cell>
        <IndexTable.Cell>
          <Badge>{dispute.gateway}</Badge>
        </IndexTable.Cell>
        <IndexTable.Cell>
          {dispute.amount} {dispute.currency}
        </IndexTable.Cell>
        <IndexTable.Cell>
          <Badge tone={STATUS_TONE_MAP[dispute.status]}>
            {dispute.status.replace(/_/g, ' ')}
          </Badge>
        </IndexTable.Cell>
        <IndexTable.Cell>
          {deadlineText ? (
            <Badge tone={deadlineDays != null && deadlineDays <= 3 ? 'critical' : 'warning'}>
              {deadlineText}
            </Badge>
          ) : (
            '-'
          )}
        </IndexTable.Cell>
      </IndexTable.Row>
    );
  });

  return (
    <Card padding="0">
      <IndexFilters
        queryValue={queryValue}
        queryPlaceholder="Search by order number..."
        onQueryChange={handleQueryChange}
        onQueryClear={handleQueryClear}
        filters={filters}
        appliedFilters={appliedFilters}
        onClearAll={handleFiltersClearAll}
        mode={mode}
        setMode={setMode}
        tabs={[]}
        selected={0}
        canCreateNewView={false}
      />
      <IndexTable
        resourceName={{ singular: 'dispute', plural: 'disputes' }}
        itemCount={data.length}
        headings={[
          { title: 'Order' },
          { title: 'Type' },
          { title: 'Reason' },
          { title: 'Gateway' },
          { title: 'Amount' },
          { title: 'Status' },
          { title: 'Deadline' },
        ]}
        selectable={false}
        loading={isLoading}
      >
        {rowMarkup}
      </IndexTable>
      {pagination.totalPages > 1 && (
        <div style={{ display: 'flex', justifyContent: 'center', padding: '16px' }}>
          <Pagination
            hasPrevious={pagination.page > 1}
            hasNext={pagination.page < pagination.totalPages}
            onPrevious={() => onPageChange(pagination.page - 1)}
            onNext={() => onPageChange(pagination.page + 1)}
          />
        </div>
      )}
    </Card>
  );
}
```

- [ ] **Step 2: Verify build**

Run: `cd frontend && npx tsc --noEmit`
Expected: PASS

---

### Task 9: Frontend — DisputeAnalyticsSection component

**Files:**
- Create: `frontend/src/pages/dispute-protection/components/DisputeAnalyticsSection.tsx`

- [ ] **Step 1: Tạo component với metric cards + bar chart**

```tsx
import { Card, InlineGrid, BlockStack, Text, DataTable } from '@shopify/polaris';
import { BarChart, PolarisVizProvider } from '@shopify/polaris-viz';

interface AnalyticsData {
  winRate: number;
  winRateByReason: Record<string, number>;
  monthlyDisputes: { month: string; count: number }[];
  protectedAmount: string;
  lostAmount: string;
}

interface Props {
  data: AnalyticsData;
}

export function DisputeAnalyticsSection({ data }: Props) {
  const metricCards = [
    { label: 'Win Rate', value: `${data.winRate}%` },
    { label: 'Protected Amount', value: `$${data.protectedAmount}` },
    { label: 'Lost Amount', value: `$${data.lostAmount}` },
  ];

  const chartData = [
    {
      name: 'Disputes',
      data: data.monthlyDisputes.map((m) => ({
        key: m.month,
        value: m.count,
      })),
    },
  ];

  const reasonRows = Object.entries(data.winRateByReason).map(
    ([reason, winRate]) => [reason, `${winRate}%`],
  );

  return (
    <BlockStack gap="400">
      <Text as="h2" variant="headingMd">
        Analytics
      </Text>

      <InlineGrid columns={{ xs: 1, md: 3 }} gap="400">
        {metricCards.map(({ label, value }) => (
          <Card key={label}>
            <BlockStack gap="200">
              <Text as="p" variant="bodySm" tone="subdued">
                {label}
              </Text>
              <Text as="p" variant="heading2xl">
                {value}
              </Text>
            </BlockStack>
          </Card>
        ))}
      </InlineGrid>

      {data.monthlyDisputes.length > 0 && (
        <Card>
          <BlockStack gap="300">
            <Text as="h3" variant="headingSm">
              Disputes Over Time
            </Text>
            <PolarisVizProvider>
              <div style={{ height: 300 }}>
                <BarChart theme="Light" data={chartData} />
              </div>
            </PolarisVizProvider>
          </BlockStack>
        </Card>
      )}

      {reasonRows.length > 0 && (
        <Card>
          <BlockStack gap="300">
            <Text as="h3" variant="headingSm">
              Win Rate by Reason
            </Text>
            <DataTable
              columnContentTypes={['text', 'numeric']}
              headings={['Reason', 'Win Rate']}
              rows={reasonRows}
            />
          </BlockStack>
        </Card>
      )}
    </BlockStack>
  );
}
```

- [ ] **Step 2: Verify build**

Run: `cd frontend && npx tsc --noEmit`
Expected: PASS

---

### Task 10: Frontend — DisputeEmptyState + DisputeUpgradeBanner components

**Files:**
- Create: `frontend/src/pages/dispute-protection/components/DisputeEmptyState.tsx`
- Create: `frontend/src/pages/dispute-protection/components/DisputeUpgradeBanner.tsx`

- [ ] **Step 1: Tạo DisputeEmptyState**

```tsx
import { EmptyState } from '@shopify/polaris';

export function DisputeEmptyState() {
  return (
    <EmptyState
      heading="No disputes yet!"
      image="https://cdn.shopify.com/s/files/1/0262/4071/2726/files/emptystate-files.png"
    >
      <p>
        When disputes are filed against your orders from Shopify, PayPal, or Stripe,
        they will appear here.
      </p>
    </EmptyState>
  );
}
```

- [ ] **Step 2: Tạo DisputeUpgradeBanner**

```tsx
import { Banner, Button } from '@shopify/polaris';

interface Props {
  onUpgrade: () => void;
}

export function DisputeUpgradeBanner({ onUpgrade }: Props) {
  return (
    <Banner
      title="Free plan dispute limit reached"
      tone="warning"
      action={{ content: 'Upgrade to Premium', onAction: onUpgrade }}
    >
      <p>
        Your Free plan allows managing 1 dispute. Upgrade to Premium for
        unlimited dispute management.
      </p>
    </Banner>
  );
}
```

- [ ] **Step 3: Verify build**

Run: `cd frontend && npx tsc --noEmit`
Expected: PASS

---

### Task 11: Frontend — DisputeDetailPage (detail + timeline + evidence card)

**Files:**
- Create: `frontend/src/pages/dispute-protection/[id].tsx`

- [ ] **Step 1: Tạo detail page**

```tsx
import { useParams, useNavigate } from 'react-router-dom';
import {
  Page,
  Card,
  BlockStack,
  InlineStack,
  Text,
  Badge,
  Button,
  Banner,
  SkeletonBodyText,
} from '@shopify/polaris';
import { PATH } from '@/constants/path';
import { apiCaller } from '@/redux/query';

export default function DisputeDetailPage() {
  const { id } = useParams<{ id: string }>();
  const navigate = useNavigate();
  const identifierId = (window as any).__BLOCKIFY_SHOP_DOMAIN__ || '';

  const { data, isLoading, isError } = apiCaller.useGetDisputeDetailQuery(
    { id: Number(id), identifierId },
    { skip: !id || !identifierId },
  );

  if (isLoading) {
    return (
      <Page
        title="Dispute Detail"
        backAction={{ content: 'Disputes', onAction: () => navigate(PATH.DISPUTE_PROTECTION.pathname) }}
      >
        <Card>
          <SkeletonBodyText lines={8} />
        </Card>
      </Page>
    );
  }

  if (isError || !data) {
    return (
      <Page
        title="Dispute Detail"
        backAction={{ content: 'Disputes', onAction: () => navigate(PATH.DISPUTE_PROTECTION.pathname) }}
      >
        <Banner tone="critical">
          <p>Dispute not found. It may have been removed or you do not have access.</p>
        </Banner>
        <br />
        <Button onClick={() => navigate(PATH.DISPUTE_PROTECTION.pathname)}>
          Back to Disputes
        </Button>
      </Page>
    );
  }

  const { dispute, evidenceStatus, timeline } = data;
  const isUrgent = dispute.isUrgent;
  const isNeedsResponse = dispute.status === 'NEEDS_RESPONSE';

  return (
    <Page
      title={`Dispute ${dispute.orderName || `#${dispute.orderId}`}`}
      backAction={{ content: 'Disputes', onAction: () => navigate(PATH.DISPUTE_PROTECTION.pathname) }}
    >
      <BlockStack gap="400">
        {isUrgent && (
          <Banner tone="critical">
            <p>
              This dispute requires a response by {dispute.evidenceDueBy}.
              Submit your evidence before the deadline.
            </p>
          </Banner>
        )}

        {/* Dispute Info Card */}
        <Card>
          <BlockStack gap="300">
            <Text as="h2" variant="headingMd">
              Dispute Information
            </Text>
            <InlineStack gap="800" wrap>
              <BlockStack gap="100">
                <Text as="p" variant="bodySm" tone="subdued">Order</Text>
                <Text as="p" fontWeight="semibold">{dispute.orderName || `#${dispute.orderId}`}</Text>
              </BlockStack>
              <BlockStack gap="100">
                <Text as="p" variant="bodySm" tone="subdued">Amount</Text>
                <Text as="p" fontWeight="semibold">{dispute.amount} {dispute.currency}</Text>
              </BlockStack>
              <BlockStack gap="100">
                <Text as="p" variant="bodySm" tone="subdued">Type</Text>
                <Badge tone={dispute.type === 'CHARGEBACK' ? 'critical' : 'warning'}>
                  {dispute.type}
                </Badge>
              </BlockStack>
              <BlockStack gap="100">
                <Text as="p" variant="bodySm" tone="subdued">Reason</Text>
                <Text as="p">{dispute.reason}</Text>
              </BlockStack>
              <BlockStack gap="100">
                <Text as="p" variant="bodySm" tone="subdued">Gateway</Text>
                <Badge>{dispute.gateway}</Badge>
              </BlockStack>
              <BlockStack gap="100">
                <Text as="p" variant="bodySm" tone="subdued">Status</Text>
                <Badge
                  tone={
                    dispute.status === 'NEEDS_RESPONSE'
                      ? 'critical'
                      : dispute.status === 'WON'
                      ? 'success'
                      : dispute.status === 'UNDER_REVIEW'
                      ? 'warning'
                      : undefined
                  }
                >
                  {dispute.status.replace(/_/g, ' ')}
                </Badge>
              </BlockStack>
            </InlineStack>
            {dispute.evidenceDueBy && (
              <Text as="p" tone="subdued">
                Deadline: {dispute.evidenceDueBy}
              </Text>
            )}
          </BlockStack>
        </Card>

        {/* Evidence Status Card */}
        <Card>
          <BlockStack gap="300">
            <Text as="h2" variant="headingMd">
              Evidence
            </Text>
            <InlineStack gap="400" align="space-between" blockAlign="center">
              <Badge
                tone={
                  evidenceStatus === 'SUBMITTED'
                    ? 'success'
                    : evidenceStatus === 'DRAFT'
                    ? 'warning'
                    : undefined
                }
              >
                {evidenceStatus.replace(/_/g, ' ')}
              </Badge>
              {isNeedsResponse && (
                <Button
                  variant="primary"
                  onClick={() =>
                    navigate(`${PATH.DISPUTE_PROTECTION.pathname}/${dispute.id}/evidence`)
                  }
                >
                  Prepare Evidence
                </Button>
              )}
            </InlineStack>
          </BlockStack>
        </Card>

        {/* Timeline Card */}
        <Card>
          <BlockStack gap="300">
            <Text as="h2" variant="headingMd">
              Timeline
            </Text>
            {timeline.length === 0 ? (
              <Text as="p" tone="subdued">
                No events recorded yet.
              </Text>
            ) : (
              <BlockStack gap="200">
                {timeline.map((event, index) => (
                  <InlineStack key={index} gap="300" blockAlign="start">
                    <Text as="span" variant="bodySm" tone="subdued">
                      {new Date(event.date).toLocaleDateString()}
                    </Text>
                    <Text as="span">{event.detail}</Text>
                  </InlineStack>
                ))}
              </BlockStack>
            )}
          </BlockStack>
        </Card>
      </BlockStack>
    </Page>
  );
}
```

- [ ] **Step 2: Verify build**

Run: `cd frontend && npx tsc --noEmit`
Expected: PASS

---

### Task 12: Frontend — Dashboard page (tổng hợp tất cả components)

**Files:**
- Modify: `frontend/src/pages/dispute-protection/index.tsx`

- [ ] **Step 1: Rewrite dashboard page với summary cards + table + analytics**

Đọc file hiện tại trước, rồi rewrite. File hiện tại chỉ có toggle + sync button. Giữ logic hiện tại (settings query, toggle, sync) và thêm dispute list + analytics:

```tsx
import { useState, useCallback, useEffect } from 'react';
import { Page, BlockStack, Button, Banner, SkeletonBodyText, Card } from '@shopify/polaris';
import { apiCaller } from '@/redux/query';
import { DisputeSummaryCards } from './components/DisputeSummaryCards';
import { DisputeTable } from './components/DisputeTable';
import { DisputeAnalyticsSection } from './components/DisputeAnalyticsSection';
import { DisputeEmptyState } from './components/DisputeEmptyState';
import { DisputeUpgradeBanner } from './components/DisputeUpgradeBanner';
import { useNavigate } from 'react-router-dom';
import { PATH } from '@/constants/path';

const FREE_DISPUTE_LIMIT = 1;

export default function DisputeProtection() {
  const navigate = useNavigate();
  const identifierId = (window as any).__BLOCKIFY_SHOP_DOMAIN__ || '';

  // DP01 — settings
  const { data: settings } = apiCaller.useGetDisputeSettingsQuery(
    { identifierId },
    { skip: !identifierId },
  );

  // Mark seen on mount
  const [markSeen] = apiCaller.useMarkDisputesSeenMutation();
  useEffect(() => {
    if (identifierId) markSeen({ identifierId });
  }, [identifierId, markSeen]);

  // Sync
  const [syncDisputes, { isLoading: isSyncing }] = apiCaller.useSyncDisputesMutation();

  // Dispute list state
  const [page, setPage] = useState(1);
  const [sortBy, setSortBy] = useState('createdAt');
  const [sortOrder, setSortOrder] = useState('DESC');
  const [filters, setFilters] = useState<Record<string, string | undefined>>({});
  const [search, setSearch] = useState('');

  const disputeListQuery = {
    identifierId,
    page,
    limit: 25,
    sortBy,
    sortOrder,
    ...filters,
    ...(search ? { search } : {}),
  };

  const {
    data: disputeListData,
    isLoading: isListLoading,
    isError: isListError,
  } = apiCaller.useGetDisputeListQuery(disputeListQuery, {
    skip: !identifierId || !settings?.enabled,
  });

  // Analytics
  const {
    data: analyticsData,
    isLoading: isAnalyticsLoading,
  } = apiCaller.useGetDisputeAnalyticsQuery(
    { identifierId },
    { skip: !identifierId || !settings?.enabled },
  );

  const handlePageChange = useCallback((newPage: number) => setPage(newPage), []);
  const handleSortChange = useCallback((newSortBy: string, newSortOrder: string) => {
    setSortBy(newSortBy);
    setSortOrder(newSortOrder);
    setPage(1);
  }, []);
  const handleFilterChange = useCallback((newFilters: Record<string, string | undefined>) => {
    setFilters((prev) => ({ ...prev, ...newFilters }));
    setPage(1);
  }, []);
  const handleSearchChange = useCallback((value: string) => {
    setSearch(value);
    setPage(1);
  }, []);

  const handleSync = useCallback(() => {
    syncDisputes({ identifierId });
  }, [syncDisputes, identifierId]);

  const handleUpgrade = useCallback(() => {
    navigate(PATH.BILLING?.pathname || '/billing');
  }, [navigate]);

  // Plan check (Free plan limit)
  const isFree = settings?.plan === 'FREE';
  const showUpgradeBanner =
    isFree &&
    disputeListData &&
    disputeListData.summary.total > FREE_DISPUTE_LIMIT;

  if (!settings?.enabled) {
    return (
      <Page title="Dispute Protection">
        <Banner tone="info">
          <p>
            Dispute Protection is not enabled. Go to Settings to enable it.
          </p>
        </Banner>
      </Page>
    );
  }

  const isEmpty = disputeListData && disputeListData.summary.total === 0;

  return (
    <Page
      title="Dispute Protection"
      secondaryActions={[
        {
          content: 'Sync Disputes',
          loading: isSyncing,
          onAction: handleSync,
        },
      ]}
    >
      <BlockStack gap="400">
        {showUpgradeBanner && <DisputeUpgradeBanner onUpgrade={handleUpgrade} />}

        {isListError && (
          <Banner tone="critical" action={{ content: 'Retry', onAction: handleSync }}>
            <p>Unable to load disputes. Please try again later.</p>
          </Banner>
        )}

        {isListLoading ? (
          <Card>
            <SkeletonBodyText lines={8} />
          </Card>
        ) : isEmpty ? (
          <DisputeEmptyState />
        ) : (
          disputeListData && (
            <>
              <DisputeSummaryCards summary={disputeListData.summary} />

              <DisputeTable
                data={disputeListData.data}
                pagination={disputeListData.pagination}
                isLoading={isListLoading}
                onPageChange={handlePageChange}
                onSortChange={handleSortChange}
                onFilterChange={handleFilterChange}
                onSearchChange={handleSearchChange}
              />

              {isAnalyticsLoading ? (
                <Card>
                  <SkeletonBodyText lines={6} />
                </Card>
              ) : (
                analyticsData && (
                  <DisputeAnalyticsSection data={analyticsData} />
                )
              )}
            </>
          )
        )}
      </BlockStack>
    </Page>
  );
}
```

- [ ] **Step 2: Verify build**

Run: `cd frontend && npx tsc --noEmit`
Expected: PASS

---

### Task 13: Frontend — Route update cho detail page

**Files:**
- Modify: `frontend/src/routes/index.tsx`

- [ ] **Step 1: Thêm lazy import cho DisputeDetailPage**

Thêm vào phần lazy imports:

```typescript
const DisputeDetailPage = lazy(() => import('@/pages/dispute-protection/[id]'));
```

- [ ] **Step 2: Thêm route cho detail page**

Thêm route mới. Lưu ý thứ tự routes — detail route (`:id`) phải đặt SAU evidence route (`:id/evidence`) nếu có, và evidence route cần fix param name. Tìm route hiện tại `${PATH.DISPUTE_PROTECTION.pathname}/:id` và thêm route detail:

```typescript
// Detail page (DP03)
{ path: `${PATH.DISPUTE_PROTECTION.pathname}/detail/:id`, element: <DisputeDetailPage /> },
```

Hoặc nếu muốn giữ pattern `/dispute-protection/:id` cho detail page, cần tách evidence ra sub-path `/dispute-protection/:id/evidence`. Kiểm tra route hiện tại:

- Nếu `:id` route hiện tại map đến `DisputeEvidencePage` → đổi evidence route thành `/:id/evidence`
- Route mới `/:id` → `DisputeDetailPage`

Cập nhật:
```typescript
{ path: `${PATH.DISPUTE_PROTECTION.pathname}/:id/evidence`, element: <DisputeEvidencePage /> },
{ path: `${PATH.DISPUTE_PROTECTION.pathname}/:id`, element: <DisputeDetailPage /> },
{ path: PATH.DISPUTE_PROTECTION.pathname, element: <DisputeProtection /> },
```

- [ ] **Step 3: Verify build**

Run: `cd frontend && npm run build`
Expected: PASS

- [ ] **Step 4: Verify toàn bộ frontend build pass**

Run: `cd frontend && npm run build`
Expected: PASS — no compilation errors

---

### Task 14: Integration verification — Backend + Frontend

**Files:** Không tạo/sửa file — chỉ verify

- [ ] **Step 1: Backend — chạy toàn bộ tests**

Run: `cd backend && npm run test -- --no-coverage`
Expected: All tests PASS

- [ ] **Step 2: Backend — build production**

Run: `cd backend && npm run build`
Expected: PASS

- [ ] **Step 3: Frontend — build production**

Run: `cd frontend && npm run build`
Expected: PASS

- [ ] **Step 4: Verify lint (nếu có)**

Run: `cd backend && npm run lint`
Run: `cd frontend && npm run lint`
Expected: PASS hoặc warnings only (no errors)
