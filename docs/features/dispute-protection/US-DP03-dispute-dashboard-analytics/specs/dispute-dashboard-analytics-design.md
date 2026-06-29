# Dispute Dashboard & Analytics — Design Spec

> **Story:** [US-DP03-dispute-dashboard-analytics](../US-DP03-dispute-dashboard-analytics.md)
> **Test Cases:** [TC-DP03-dispute-dashboard-analytics](../TC-DP03-dispute-dashboard-analytics.md)
> **Status:** APPROVED
> **Approach:** Dashboard all-in-one scroll + detail sub-route, tách settings sang route riêng

---

## 1. Tổng quan

Tất cả merchant đều truy cập được trang Dispute Protection — dashboard tổng quan: summary cards (counts theo status), bảng dispute phân trang/sắp xếp/lọc, và section analytics (win rate, chart, amounts) giới hạn 90 ngày. Click dispute mở trang chi tiết (order info, evidence status, timeline). Merchant Free plan bị giới hạn quản lý tối đa 1 dispute — khi đạt limit, hiển thị upgrade banner. Premium+ không giới hạn.

**Constraint chính:** Build trên nền DP01 (dispute records, settings, RTK Query) và DP02 (evidence form — link target). Thêm 3 API endpoints mới + frontend page. Hạn chế sửa files cũ.

---

## 2. Routes

| Route | Page | Mô tả |
|-------|------|--------|
| `/dispute-protection` | `DisputeDashboardPage` | Dashboard chính: summary + bảng + analytics |
| `/dispute-protection/:id` | `DisputeDetailPage` | Chi tiết dispute + evidence status + timeline |
| `/dispute-protection/settings` | `DisputeSettingsPage` | DP01 — toggle on/off + sync (đã có) |

Navigation menu: mục riêng "Dispute Protection" ngay sau "Fraud Orders", link đến `/dispute-protection`.

---

## 3. Enums mới (thêm vào `dispute.constant.ts`)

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
```

Các enum đã có từ DP01: `DisputeTypeEnum` (CHARGEBACK, INQUIRY), `DisputeStatusEnum` (NEEDS_RESPONSE, UNDER_REVIEW, WON, LOST, ACCEPTED, CHARGE_REFUNDED).

---

## 4. Backend API Endpoints

### 4.1 `GET /disputes` — List + Summary

**Query params:**

```typescript
interface IGetDisputesQuery {
  identifierId: string;
  page?: number;           // default 1
  limit?: number;          // default 25
  sortBy?: 'createdAt' | 'amount' | 'evidenceDueBy';  // default 'createdAt'
  sortOrder?: 'ASC' | 'DESC';                          // default 'DESC'
  status?: DisputeStatusEnum;
  type?: DisputeTypeEnum;
  reason?: string;
  dateFrom?: string;       // ISO date
  dateTo?: string;         // ISO date
}
```

**Response:**

```typescript
interface IGetDisputesResponse {
  data: IDisputeListItem[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
  summary: IDisputeSummary;
}

interface IDisputeListItem {
  id: number;
  orderId: string;
  orderName: string;
  type: DisputeTypeEnum;
  reason: string;
  status: DisputeStatusEnum;
  amount: string;
  currency: string;
  evidenceDueBy: string | null;
  createdAt: string;
  isUrgent: boolean;       // computed: NEEDS_RESPONSE && evidenceDueBy ≤ 3 ngày
}

interface IDisputeSummary {
  total: number;
  needsResponse: number;
  underReview: number;
  won: number;
  lost: number;
}
```

**Logic:**
- Summary tính trên toàn bộ shop (không bị filter ảnh hưởng) → merchant luôn thấy tổng quan đúng
- Default sort: NEEDS_RESPONSE lên đầu (CASE WHEN), rồi theo `sortBy`
- `isUrgent` computed ở backend: `status === NEEDS_RESPONSE && evidenceDueBy != null && ≤ 3 ngày`

### 4.2 `GET /disputes/:id` — Detail + Timeline

**Response:**

```typescript
interface IDisputeDetailResponse {
  dispute: {
    id: number;
    shopifyDisputeId: string;
    orderId: string;
    orderName: string;
    type: DisputeTypeEnum;
    reason: string;
    status: DisputeStatusEnum;
    amount: string;
    currency: string;
    evidenceDueBy: string | null;
    evidenceSentOn: string | null;
    finalizedOn: string | null;
    initiatedAt: string;
    isUrgent: boolean;
  };
  evidenceStatus: DisputeEvidenceStatusEnum;
  timeline: ITimelineEvent[];
}

interface ITimelineEvent {
  type: DisputeTimelineEventTypeEnum;
  date: string;
  detail: string;
}
```

**Logic:**
- Filter theo `identifierId` → dispute thuộc shop khác trả 404 (chống cross-shop enumeration — R04)
- Evidence status derive từ `dispute_evidence_drafts` (DP02): không có draft → NOT_STARTED, có draft chưa submit → DRAFT, đã submit → SUBMITTED
- Timeline build từ dispute fields: `initiatedAt` (CREATED), `evidenceSentOn` (EVIDENCE_SUBMITTED), `finalizedOn` (FINALIZED). Sort theo date ASC.

### 4.3 `GET /disputes/analytics` — Stats 90 ngày

**Query params:**

```typescript
interface IDisputeAnalyticsQuery {
  identifierId: string;
  dateFrom?: string;    // default: 90 ngày trước
  dateTo?: string;      // default: hôm nay
}
```

**Response:**

```typescript
interface IDisputeAnalyticsResponse {
  winRate: number;                                    // % tổng (WON / (WON + LOST))
  winRateByReason: Record<string, number>;            // { FRAUDULENT: 60, ... }
  monthlyDisputes: { month: string; count: number }[];  // chart data
  protectedAmount: string;                            // tổng WON amount
  lostAmount: string;                                 // tổng LOST amount
}
```

**Logic:**
- 3 queries nhỏ: finalized stats (GROUP BY status), by reason (GROUP BY reason + status), monthly count (GROUP BY month)
- Win rate = WON / (WON + LOST) * 100. Nếu không có finalized → winRate = 0 (E04)
- Indexes hiện có (`idx_dispute_shop`) đủ cho 90 ngày data (thường < 100 records/shop)

---

## 5. Backend Service Methods

Thêm 3 methods vào `dispute.service.ts`:

### 5.1 `getDisputes(query)`

```
Query summary: COUNT GROUP BY status WHERE identifierId = ? (không filter)
    ↓
Query list: apply filters + default sort (NEEDS_RESPONSE first) + pagination
    ↓
Compute isUrgent per item
    ↓
Return { data, pagination, summary }
```

### 5.2 `getDisputeDetail(identifierId, id)`

```
findOne dispute WHERE id = ? AND identifierId = ?
    ├── null → throw NotFoundException (R02, R04)
    └── found ↓
Query dispute_evidence_drafts WHERE disputeRecordId = ?
    ├── null → NOT_STARTED
    ├── submittedAt null → DRAFT
    └── submittedAt set → SUBMITTED
Build timeline từ dispute fields (initiatedAt, evidenceSentOn, finalizedOn)
Sort timeline ASC by date
Return { dispute, evidenceStatus, timeline }
```

### 5.3 `getDisputeAnalytics(query)`

```
dateFrom = query.dateFrom || 90 ngày trước
dateTo = query.dateTo || hôm nay
    ↓
Query 1: COUNT + SUM(amount) GROUP BY status WHERE status IN (WON, LOST) AND finalizedOn BETWEEN range
Query 2: COUNT GROUP BY reason + status WHERE status IN (WON, LOST) AND finalizedOn BETWEEN range
Query 3: COUNT GROUP BY DATE_FORMAT(initiatedAt, '%Y-%m') WHERE initiatedAt BETWEEN range
    ↓
Compute winRate, winRateByReason, protectedAmount, lostAmount
Return analytics
```

---

## 6. Frontend Components

### 6.1 File structure

```
frontend/src/pages/dispute-protection/
├── index.tsx                          # DisputeDashboardPage
├── [id].tsx                           # DisputeDetailPage
├── components/
│   ├── DisputeSummaryCards.tsx         # 5 stat cards (AC1)
│   ├── DisputeTable.tsx               # IndexTable + IndexFilters (AC2, AC3, AC4)
│   ├── DisputeAnalyticsSection.tsx    # Charts + win rate (AC7)
│   ├── DisputeEmptyState.tsx          # Empty state (AC8)
│   ├── DisputeDetailInfo.tsx          # Dispute + order info card (AC5)
│   ├── DisputeEvidenceCard.tsx        # Evidence status + button (AC6)
│   ├── DisputeTimeline.tsx            # Timeline events (AC5)
│   └── DisputeUpgradeBanner.tsx       # Free plan limit banner (AC9)
```

### 6.2 Dashboard page layout (`/dispute-protection`)

```
┌──────────────────────────────────────────────────────────┐
│  Page: Dispute Protection                                │
│                                                          │
│  ┌─ Upgrade Banner (Free plan + đạt limit) ─────────────┐│
│  │  "Bạn đã đạt giới hạn 1 dispute cho Free plan.      ││
│  │   Nâng cấp Premium để quản lý không giới hạn." (AC9) ││
│  └──────────────────────────────────────────────────────┘│
│                                                          │
│  ┌─ Summary Cards (AC1) ───────────────────────────────┐│
│  │  Total | NEEDS_RESPONSE | UNDER_REVIEW | WON | LOST  ││
│  └──────────────────────────────────────────────────────┘│
│                                                          │
│  ┌─ Dispute Table (AC2, AC3, AC4) ─────────────────────┐│
│  │  IndexFilters: status, type, reason, date range      ││
│  │  IndexTable: order, amount, type, reason, status,    ││
│  │              deadline, created_at                     ││
│  │  Pagination + sorting                                ││
│  │  NEEDS_RESPONSE → Badge critical, ≤3 ngày → Urgent  ││
│  │  Click row → /dispute-protection/:id                 ││
│  └──────────────────────────────────────────────────────┘│
│                                                          │
│  ┌─ Analytics Section (AC7) ───────────────────────────┐│
│  │  Win Rate tổng | Win Rate by Reason                  ││
│  │  LineChart: disputes/tháng (90 ngày)                 ││
│  │  Protected amount (WON) | Lost amount (LOST)         ││
│  └──────────────────────────────────────────────────────┘│
│                                                          │
│  ┌─ Empty State (AC8) — thay thế nếu 0 records ───────┐│
│  │  "No disputes yet!" + tips + link Fraud Orders       ││
│  └──────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────┘
```

### 6.3 Detail page layout (`/dispute-protection/:id`)

```
┌──────────────────────────────────────────────────────────┐
│  ← Back to Disputes                                      │
│  Page: Dispute #ORDER_NAME                               │
│                                                          │
│  ┌─ Dispute Info Card (AC5) ───────────────────────────┐│
│  │  Order: #1234 | Amount: $50.00 USD                   ││
│  │  Type: CHARGEBACK | Reason: FRAUDULENT               ││
│  │  Status: NEEDS_RESPONSE | Deadline: 2026-06-10       ││
│  └──────────────────────────────────────────────────────┘│
│                                                          │
│  ┌─ Evidence Status Card (AC5, AC6) ───────────────────┐│
│  │  Status: NOT_STARTED / DRAFT / SUBMITTED             ││
│  │  [Prepare Evidence] — chỉ hiện khi NEEDS_RESPONSE   ││
│  └──────────────────────────────────────────────────────┘│
│                                                          │
│  ┌─ Timeline Card (AC5) ──────────────────────────────┐│
│  │  • 2026-06-01 — Dispute created (CHARGEBACK)        ││
│  │  • 2026-06-03 — Evidence submitted                   ││
│  │  • 2026-06-05 — Finalized — WON                     ││
│  └──────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────┘
```

### 6.4 Data flow

```
DisputeDashboardPage
  ├── useGetDisputeSettings()     ← DP01 (check enabled)
  │   └── enabled ↓
  ├── useGetDisputes(filters)     ← 1 call cho summary + table
  │   ├── response.summary → <DisputeSummaryCards />
  │   ├── response.data.length === 0 → <DisputeEmptyState />
  │   ├── response.data → <DisputeTable />
  │   └── plan === FREE && summary.total > FREE_DISPUTE_LIMIT → <DisputeUpgradeBanner /> (AC9)
  └── useGetDisputeAnalytics()    ← 1 call cho analytics
      └── response → <DisputeAnalyticsSection />

DisputeDetailPage
  ├── useGetDisputeDetail(id)
  │   ├── error/not found → "Dispute not found" + link back (R02)
  │   ├── dispute → <DisputeDetailInfo />
  │   ├── evidenceStatus → <DisputeEvidenceCard />
  │   └── timeline → <DisputeTimeline />
  └── Loading/Error states handled by RTK Query
```

### 6.5 RTK Query endpoints mới

```typescript
// Thêm vào dispute API slice (cùng file với DP01 endpoints)

getDisputes: builder.query<IGetDisputesResponse, IGetDisputesQuery>({
  query: (params) => ({ url: 'disputes', method: 'GET', params }),
  providesTags: [{ type: 'DISPUTES' }],
}),

getDisputeDetail: builder.query<IDisputeDetailResponse, { identifierId: string; id: number }>({
  query: ({ id, ...params }) => ({ url: `disputes/${id}`, method: 'GET', params }),
  providesTags: (result, error, { id }) => [{ type: 'DISPUTES', id }],
}),

getDisputeAnalytics: builder.query<IDisputeAnalyticsResponse, IDisputeAnalyticsQuery>({
  query: (params) => ({ url: 'disputes/analytics', method: 'GET', params }),
  providesTags: [{ type: 'DISPUTE_ANALYTICS' }],
}),
```

**Cache tags mới:** `DISPUTES`, `DISPUTE_ANALYTICS` — thêm vào `tagTypes.ts`. DP01 `syncDisputes` mutation invalidate cả 2 tags.

### 6.6 Polaris components mapping

| Component | Polaris | Chi tiết |
|-----------|---------|----------|
| DisputeSummaryCards | `Card` + `InlineGrid` + `Text` | 5 cards, mỗi card 1 stat |
| DisputeTable | `IndexTable` + `IndexFilters` | Columns, sortable, pagination |
| Badge NEEDS_RESPONSE | `Badge tone="critical"` | Đỏ |
| Badge Urgent | `Badge tone="warning"` | Vàng, ≤3 ngày |
| Analytics charts | `@shopify/polaris-viz` `LineChart` + `BarChart` | 90 ngày data |
| DisputeUpgradeBanner | `Banner tone="warning"` + `Button` | Hiện khi Free plan đạt limit 1 dispute |
| DisputeTimeline | `BlockStack` + custom timeline items | Date + detail text |
| DisputeEmptyState | `EmptyState` (Polaris built-in) | Image + message + link |

---

## 7. Error Handling

| Tình huống | Backend | Frontend |
|-----------|---------|----------|
| Free plan đạt limit (R01) | Không cần API guard — FE check plan + summary.total | `DisputeUpgradeBanner` hiện khi total > FREE_DISPUTE_LIMIT (1) |
| Dispute not found (R02) | `NotFoundException` → 404 | Hiển thị "Dispute not found" + link back |
| API lỗi (R03) | 500 Internal Server Error | RTK Query `isError` → error banner + "Retry" button |
| Cross-shop access (R04) | `findOne({ id, identifierId })` → null → 404 | Cùng UX với R02 — "Dispute not found" |

---

## 8. Thay đổi Files

### Files MỚI tạo

| File | Mô tả |
|------|--------|
| `frontend/src/pages/dispute-protection/index.tsx` | Dashboard page |
| `frontend/src/pages/dispute-protection/[id].tsx` | Detail page |
| `frontend/src/pages/dispute-protection/components/DisputeSummaryCards.tsx` | Summary stats |
| `frontend/src/pages/dispute-protection/components/DisputeTable.tsx` | Table + filters |
| `frontend/src/pages/dispute-protection/components/DisputeAnalyticsSection.tsx` | Charts |
| `frontend/src/pages/dispute-protection/components/DisputeEmptyState.tsx` | Empty state |
| `frontend/src/pages/dispute-protection/components/DisputeDetailInfo.tsx` | Dispute info card |
| `frontend/src/pages/dispute-protection/components/DisputeEvidenceCard.tsx` | Evidence status + CTA |
| `frontend/src/pages/dispute-protection/components/DisputeTimeline.tsx` | Timeline |
| `frontend/src/pages/dispute-protection/components/DisputeUpgradeBanner.tsx` | Free plan limit banner |
| `backend/src/modules/dispute/__tests__/dispute-dashboard.service.spec.ts` | Unit tests cho 3 methods |
| `backend/src/modules/dispute/__tests__/dispute-dashboard.controller.spec.ts` | Controller tests |

### Files SỬA (tối thiểu)

| File | Thay đổi |
|------|----------|
| `backend/src/modules/dispute/dispute.controller.ts` | +3 endpoints (GET /disputes, GET /disputes/:id, GET /disputes/analytics) |
| `backend/src/modules/dispute/dispute.service.ts` | +3 methods (getDisputes, getDisputeDetail, getDisputeAnalytics) |
| `backend/src/modules/dispute/types/dispute.constant.ts` | +2 enums (DisputeEvidenceStatusEnum, DisputeTimelineEventTypeEnum) |
| `backend/src/modules/dispute/types/dispute.interface.ts` | +interfaces (IGetDisputesQuery/Response, IDisputeDetailResponse, IDisputeAnalyticsResponse, etc.) |
| `frontend/src/routes/index.tsx` | +2 routes (/dispute-protection, /dispute-protection/:id) |
| `frontend/src/redux/query/index.ts` | +3 RTK Query endpoints + 2 tags |
| `frontend/src/redux/query/tagTypes.ts` | +DISPUTES, +DISPUTE_ANALYTICS |
| `frontend/src/constants/path.ts` | +route constants |
| Nav component (FE) | Cập nhật link từ /dispute-protection/settings → /dispute-protection |

---

## 9. TC Coverage Cross-Check

| TC ID | Design Section | Coverage |
|-------|---------------|----------|
| **H01** — Dashboard load tổng quan | §4.1, §6.2 | `GET /disputes` trả summary + DisputeSummaryCards render 5 stats |
| **H02** — Bảng phân trang + sắp xếp | §4.1, §6.2 | IndexTable + pagination params + sortBy/sortOrder |
| **H03** — Lọc theo status/type/reason/date | §4.1, §6.2 | IndexFilters + query params filter |
| **H04** — Highlight NEEDS_RESPONSE + Urgent | §4.1, §6.2 | Default sort NEEDS_RESPONSE first + isUrgent computed + Badge critical/warning |
| **H05** — Chi tiết dispute + timeline | §4.2, §6.3 | `GET /disputes/:id` trả dispute + timeline + DisputeDetailInfo + DisputeTimeline |
| **H06** — Navigate đến evidence form | §4.2, §6.3 | DisputeEvidenceCard "Prepare Evidence" button → DP02 route (chỉ khi NEEDS_RESPONSE) |
| **H07** — Analytics 90 ngày | §4.3, §6.2 | `GET /disputes/analytics` + DisputeAnalyticsSection (LineChart, BarChart, amounts) |
| **H08** — Empty state | §6.2 | data.length === 0 → DisputeEmptyState (message + tips + link) |
| **H09** — Free plan truy cập với 1 dispute | §6.4 | Free plan + total ≤ FREE_DISPUTE_LIMIT → dashboard bình thường, không upgrade banner |
| **E01** — Đúng mốc 3 ngày deadline | §4.1 | isUrgent: `diffDays(evidenceDueBy, now) <= 3` — đúng 3 ngày = urgent, 4 ngày = không |
| **E02** — 50+ records phân trang | §4.1 | pagination params (page, limit, total, totalPages) + IndexTable pagination |
| **E03** — Filter không kết quả | §6.2 | DisputeTable render empty state khi data = [] nhưng summary vẫn hiện |
| **E04** — Tất cả WON hoặc LOST | §5.3 | winRate = WON / (WON+LOST) — nếu LOST = 0 → 100%, nếu WON = 0 → 0%. Không chia 0 vì guard check (WON+LOST) > 0 |
| **E05** — INQUIRY không có evidenceDueBy | §4.1, §6.2 | evidenceDueBy null → cột deadline hiện "-", isUrgent = false, không badge Urgent |
| **R01** — Free plan đạt limit → upgrade banner | §6.4, §7 | Free plan + summary.total > FREE_DISPUTE_LIMIT (1) → DisputeUpgradeBanner hiện warning + upgrade button |
| **R02** — Dispute không tồn tại | §5.2, §7 | NotFoundException → 404 → FE hiện "Dispute not found" + link back |
| **R03** — API lỗi | §7 | RTK Query isError → error banner + "Retry" button |
| **R04** — Cross-shop access | §5.2, §7 | findOne({ id, identifierId }) → null → 404 (cùng UX R02) |

**Coverage: 18/18 TC IDs covered. Không có gap.**

---

## 10. Quyết định kiến trúc (Decision Log)

| # | Quyết định | Lý do |
|---|-----------|-------|
| D1 | Dashboard all-in-one scroll (Approach B) | Merchant thấy tổng quan ngay, không cần chuyển tab. Follow FraudOrders pattern |
| D2 | Tách `/dispute-protection/settings` (DP01) vs `/dispute-protection` (DP03 dashboard) | Settings dùng 1 lần, dashboard dùng hàng ngày |
| D3 | Summary tính toàn bộ shop, không bị filter ảnh hưởng | Merchant luôn thấy tổng quan đúng dù đang filter |
| D4 | Default sort NEEDS_RESPONSE lên đầu | AC4: dispute cần xử lý hiện đầu tiên |
| D5 | isUrgent computed ở backend | FE chỉ cần render badge, không cần tính toán date |
| D6 | Timeline derive từ existing fields, không cần bảng events riêng | MVP đủ dùng. Mở rộng sau nếu cần history chi tiết |
| D7 | Cross-shop access → 404 (không 403) | Tránh enumeration attack — R04 |
| D8 | Free plan limit 1 dispute, check ở FE (banner only) | Tất cả user truy cập được, Free chỉ hiện upgrade banner khi vượt limit. Backend không block — dispute vẫn tạo từ webhook |
| D9 | 2 enums mới (DisputeEvidenceStatusEnum, DisputeTimelineEventTypeEnum) | Dễ maintain, type-safe, thay vì string literal |
| D10 | Analytics 3 queries nhỏ, không cache | < 100 records/shop trong 90 ngày, performance OK |
