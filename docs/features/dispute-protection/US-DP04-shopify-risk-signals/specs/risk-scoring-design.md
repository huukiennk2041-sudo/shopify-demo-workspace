# Design Spec — US-DP04: Dispute Risk Scoring Engine

> **Story:** [US-DP04-shopify-risk-signals](../US-DP04-shopify-risk-signals.md)
> **Test Cases:** [TC-DP04-shopify-risk-signals](../TC-DP04-shopify-risk-signals.md) — 31 cases (17H / 10E / 4R)
> **BA Reference:** `4. RISK-SCORING.md` — Alert Decision Logic (Phần 1-3)
> **Approach:** Module mới song song (Approach A) — tách biệt hoàn toàn với IP risk scoring hiện có
> **Scope:** Bước 1 (ASSESS) only — Matrix → alert level sơ bộ. Bước 2 (REFINE: 4 filters → action cuối) thuộc US-DP05.

---

## 1. Tổng quan kiến trúc

### 1.1 Ba scores song song trên mỗi đơn hàng

| Score | Nguồn | Mô tả |
|---|---|---|
| **Blockify IP Risk** | IP/VPN scoring engine hiện có (`src/share/risk-scoring/`) | Multiplicative model: base score × modifiers. Lưu `highestRiskScore` (0-1) trên Orders entity. **Không đổi.** |
| **Shopify Risk** | `order.risk.assessments[].riskLevel` — black-box từ Shopify | Shopify tự tính bằng ML cross-shop. Blockify chỉ ĐỌC kết quả (HIGH/MEDIUM/LOW). |
| **Dispute Risk** | 20 signals tự tính từ raw data Shopify | Additive model: mỗi signal triggered cộng điểm → sum → level → combine matrix → alert level. |

Ba scores hoạt động ĐỘC LẬP, không cộng dồn, không ảnh hưởng lẫn nhau. Shopify Risk + Dispute Risk combine qua MATRIX 3×4 → ra alert level. IP Risk giữ nguyên flow riêng.

### 1.2 Webhooks trigger scoring

| Webhook | Hành động |
|---|---|
| `orders/create` | Full scoring lần đầu: query GraphQL → 20 signals → matrix → save |
| `orders/updated` | Re-score: order data có thể thay đổi (address, payment, customer) |
| `orders/fulfilled` | Re-score: fulfillment có thể thay đổi shipping info |
| `ORDERS_RISK_ASSESSMENT_CHANGED` (mới) | Re-query `order.risk` → cập nhật shopifyRiskLevel → re-run matrix |

### 1.3 Flow tổng thể

```
orders/create ──────────┐
orders/updated ─────────┤
orders/fulfilled ───────┤──→ DisputeRiskScoringService.scoreOrder()
RISK_ASSESSMENT_CHANGED ┘      ├── 1. Query GraphQL (risk + transactions + customer + address)
                               ├── 2. Build signal input
                               ├── 3. Evaluate 20 signals → triggered list
                               ├── 4. Sum → score (cap 100) → blockify level
                               ├── 5. Extract shopify riskLevel
                               ├── 6. Matrix lookup → alert level
                               ├── 7. CANCEL override check
                               └── 8. Save to DB (transaction: upsert score + replace children)
```

### 1.4 DP04 vs DP05 scope boundary

```
DP04 (this story):
  ├── Bước 1: ASSESS — 2 inputs → Matrix → alert level sơ bộ
  ├── Save to DB: score, level, alertLevel, triggeredSignals, shopifyRiskFacts
  ├── Frontend: badge + popover on Fraud Orders table
  └── Output: alertLevel field ready for DP05 to consume

DP05 (future story):
  ├── Bước 2: REFINE — 4 filters → action cuối
  │   ├── Filter 1: Order Status (cancel/dispute → SKIP)
  │   ├── Filter 2: Dedup/Cooldown (24h → SKIP)
  │   ├── Filter 3: Customer Context (blocklist → BOOST, VIP → SOFTEN)
  │   └── Filter 4: Notification Prefs (merchant settings per level)
  ├── Email/SMS/In-app notifications
  └── Email templates (generic, no signal details per BA doc)
```

---

## 2. Data Layer

### 2.1 Bảng `dispute_risk_score` — 1:1 với order

```typescript
@Entity('dispute_risk_score')
@Unique(['orderId', 'shopId'])
@Index(['shopId', 'alertLevel'])
@Index(['shopId', 'disputeRiskLevel'])
export class DisputeRiskScore {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @Column({ type: 'bigint', comment: 'FK to orders.id' })
  orderId: number;

  @Column({ type: 'int', comment: 'FK to shop (identifierId)' })
  shopId: number;

  // Shopify input (Source 1)
  @Column({ type: 'varchar', length: 10, nullable: true })
  shopifyRiskLevel: string | null;           // HIGH / MEDIUM / LOW

  @Column({ type: 'varchar', length: 20, nullable: true })
  shopifyRiskRecommendation: string | null;  // ACCEPT / INVESTIGATE / CANCEL / NONE

  // Blockify output (Source 2)
  @Column({ type: 'smallint', default: 0 })
  disputeRiskScore: number;                  // 0-100

  @Column({ type: 'varchar', length: 15, default: 'THAP' })
  disputeRiskLevel: string;                  // THAP / TRUNG_BINH / CAO / RAT_CAO

  // Matrix output (Bước 1)
  @Column({ type: 'varchar', length: 15, default: 'NO_ALERT' })
  alertLevel: string;                        // NO_ALERT / IN_APP / EMAIL_IN_APP / URGENT

  @Column({ type: 'int', unsigned: true })
  scoredAt: number;                          // unix timestamp — lần score đầu

  @Column({ type: 'int', unsigned: true, nullable: true })
  lastRescoredAt: number | null;             // lần re-score gần nhất

  // Relations
  @OneToMany(() => DisputeTriggeredSignal, (signal) => signal.score, { cascade: true })
  triggeredSignals: DisputeTriggeredSignal[];

  @OneToMany(() => DisputeShopifyRiskFact, (fact) => fact.score, { cascade: true })
  shopifyRiskFacts: DisputeShopifyRiskFact[];
}
```

### 2.2 Bảng `dispute_triggered_signal` — N signals per order

```typescript
@Entity('dispute_triggered_signal')
@Index(['shopId', 'signalId'])
export class DisputeTriggeredSignal {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @ManyToOne(() => DisputeRiskScore, (score) => score.triggeredSignals, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'scoreId' })
  score: DisputeRiskScore;

  @Column({ type: 'bigint' })
  scoreId: number;

  @Column({ type: 'int' })
  shopId: number;

  @Column({ type: 'bigint' })
  orderId: number;

  @Column({ type: 'smallint', comment: 'Signal number per BA: 1-21' })
  signalId: number;

  @Column({ type: 'varchar', length: 40 })
  signalName: string;                        // 'avs_mismatch', 'guest_checkout', etc.

  @Column({ type: 'varchar', length: 10 })
  signalGroup: string;                       // PAYMENT / CUSTOMER / ORDER / ADDRESS

  @Column({ type: 'smallint' })
  points: number;                            // +10, +20, +30

  @Column({ type: 'varchar', length: 255, nullable: true })
  detail: string | null;                     // 'avsResultCode=N', 'errorCode=CARD_TESTING'
}
```

### 2.3 Bảng `dispute_shopify_risk_fact` — N facts per order

```typescript
@Entity('dispute_shopify_risk_fact')
export class DisputeShopifyRiskFact {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @ManyToOne(() => DisputeRiskScore, (score) => score.shopifyRiskFacts, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'scoreId' })
  score: DisputeRiskScore;

  @Column({ type: 'bigint' })
  scoreId: number;

  @Column({ type: 'int' })
  shopId: number;

  @Column({ type: 'bigint' })
  orderId: number;

  @Column({ type: 'text' })
  description: string;                       // "The billing address doesn't match shipping"

  @Column({ type: 'varchar', length: 10 })
  sentiment: string;                         // NEGATIVE / POSITIVE / NEUTRAL
}
```

### 2.4 Re-score logic

Khi re-score (orders/updated, fulfilled, RISK_CHANGED):

```typescript
await dataSource.transaction(async (manager) => {
  // 1. Delete children cũ
  await manager.delete(DisputeTriggeredSignal, { scoreId: existingScore.id });
  await manager.delete(DisputeShopifyRiskFact, { scoreId: existingScore.id });

  // 2. Update parent + cascade insert children mới
  existingScore.disputeRiskScore = newScore;
  existingScore.disputeRiskLevel = newLevel;
  existingScore.alertLevel = newAlertLevel;
  existingScore.lastRescoredAt = nowUnix;
  existingScore.triggeredSignals = newSignals;
  existingScore.shopifyRiskFacts = newFacts;
  await manager.save(DisputeRiskScore, existingScore);
});
```

---

## 3. Scoring Engine

### 3.1 Module structure

```
src/modules/dispute/risk-scoring/
├── dispute-risk-scoring.module.ts
├── dispute-risk-scoring.service.ts      # Orchestrator
├── signals/
│   ├── signal.interface.ts              # ISignalInput, ITriggeredSignal, ISignalEvaluator
│   ├── signal-registry.ts              # Danh sách 20 signals + evaluators
│   ├── payment-signals.evaluator.ts    # #1-9
│   ├── customer-signals.evaluator.ts   # #13-16, #20
│   ├── order-signals.evaluator.ts      # #17-19
│   └── address-signals.evaluator.ts    # #10-12
├── matrix/
│   └── alert-matrix.ts                 # MATRIX 3×4 + CANCEL override
├── enums/
│   ├── blockify-level.enum.ts          # THAP, TRUNG_BINH, CAO, RAT_CAO
│   ├── shopify-risk-level.enum.ts      # HIGH, MEDIUM, LOW
│   └── alert-level.enum.ts            # NO_ALERT, IN_APP, EMAIL_IN_APP, URGENT
└── dto/
    └── dispute-risk-score.dto.ts
```

### 3.2 Signal input interface

```typescript
interface ISignalInput {
  // Transactions
  transactions: {
    status: string;
    errorCode: string | null;
    paymentDetails: {
      avsResultCode: string | null;
      cvvResultCode: string | null;
      wallet: string | null;
      bin: string | null;
    } | null;
  }[];

  // Customer
  customer: {
    createdAt: string;
    numberOfOrders: number;
    verifiedEmail: boolean;
    hasDisputes: boolean;         // pre-queried from DisputeRecord or customer.orders[].disputes
  } | null;                       // null = guest checkout

  // Order
  orderCreatedAt: string;
  totalPrice: number;
  shopAov: number | null;         // null = chưa tính được → skip signal #17
  lineItems: { quantity: number }[];
  shippingLineTitle: string | null;

  // Address
  billingAddress: IAddress | null;
  shippingAddress: IAddress | null;
}

interface IAddress {
  firstName: string | null;
  lastName: string | null;
  address1: string | null;
  city: string | null;
  provinceCode: string | null;
  countryCodeV2: string | null;
  zip: string | null;
}
```

### 3.3 Signal evaluator pattern

```typescript
interface ISignalEvaluator {
  evaluate(input: ISignalInput): ITriggeredSignal[];
}

interface ITriggeredSignal {
  signalId: number;
  signalName: string;
  signalGroup: 'PAYMENT' | 'CUSTOMER' | 'ORDER' | 'ADDRESS';
  points: number;
  detail?: string;
}
```

### 3.4 Signal Registry

```typescript
class SignalRegistry {
  private evaluators: ISignalEvaluator[] = [
    new PaymentSignalsEvaluator(),   // #1-9
    new AddressSignalsEvaluator(),   // #10-12
    new CustomerSignalsEvaluator(),  // #13-16, #20
    new OrderSignalsEvaluator(),     // #17-19
  ];

  evaluate(input: ISignalInput): ITriggeredSignal[] {
    return this.evaluators.flatMap(e => e.evaluate(input));
  }
}
```

### 3.5 Bảng 20 signal (BA numbering)

| # | Signal Name | Group | Condition | Điểm |
|---|-------------|-------|-----------|------|
| 1 | `transaction_failure` | PAYMENT | Có transaction status=FAILURE | +20 |
| 2 | `error_card_testing` | PAYMENT | errorCode=CARD_TESTING | +30 |
| 3 | `error_fraud_suspected` | PAYMENT | errorCode=FRAUD_SUSPECTED | +30 |
| 4 | `error_pick_up_card` | PAYMENT | errorCode=PICK_UP_CARD | +30 |
| 5 | `error_incorrect_cvc` | PAYMENT | errorCode=INCORRECT_CVC | +20 |
| 6 | `error_3ds_failed` | PAYMENT | errorCode=AUTHENTICATION_FAILED | +20 |
| 7 | `avs_mismatch` | PAYMENT | avsResultCode='N' | +20 |
| 8 | `cvv_mismatch` | PAYMENT | cvvResultCode='N' | +20 |
| 9 | `no_digital_wallet` | PAYMENT | wallet=null (manual card) | +10 |
| 10 | `billing_shipping_country_diff` | ADDRESS | countryCodeV2 mismatch | +20 |
| 11 | `billing_shipping_address_diff` | ADDRESS | city/province/zip mismatch | +10 |
| 12 | `billing_shipping_name_diff` | ADDRESS | firstName+lastName mismatch | +10 |
| 13 | `guest_checkout` | CUSTOMER | customer=null | +10 |
| 14 | `first_order` | CUSTOMER | numberOfOrders ≤ 1 | +10 |
| 15 | `new_account` | CUSTOMER | createdAt < 1 ngày so với order | +20 |
| 16 | `unverified_email` | CUSTOMER | verifiedEmail=false | +10 |
| 17 | `high_order_value` | ORDER | totalPrice > 3× AOV | +20 |
| 18 | `high_quantity` | ORDER | quantity > threshold (>5 cùng lineItem) | +10 |
| 19 | `express_shipping` | ORDER | shippingLine chứa express/overnight/priority | +10 |
| 20 | `past_disputes` | CUSTOMER | Customer từng có dispute trên shop | +30 |
| ~~21~~ | ~~`bin_country_diff`~~ | ~~ADDRESS~~ | ~~BIN lookup — deferred per PO~~ | ~~+20~~ |

### 3.6 Failure group rule (#1-6)

Signals #1-6 thuộc **failure group** — chỉ tính signal có điểm CAO NHẤT, không cộng dồn:

```typescript
// PaymentSignalsEvaluator — failure group logic
const failures = transactions.filter(t => t.status === 'FAILURE');
if (failures.length === 0) return []; // no failure signals

const errorCodes = failures.map(f => f.errorCode).filter(Boolean);
const uniqueErrorTypes = new Set(errorCodes);

// Tìm mức cao nhất trong error codes
const HIGH_RISK_CODES = ['CARD_TESTING', 'FRAUD_SUSPECTED', 'PICK_UP_CARD']; // +30
const MEDIUM_RISK_CODES = ['INCORRECT_CVC', 'AUTHENTICATION_FAILED'];         // +20
// Còn lại (INSUFFICIENT_FUNDS, EXPIRED_CARD, etc.)                           // → generic #1 +20

let failureSignal: ITriggeredSignal;
if (errorCodes.some(c => HIGH_RISK_CODES.includes(c))) {
  // Lấy signal cụ thể (#2, #3, hoặc #4) — signal đầu tiên match
  failureSignal = mapHighRiskCodeToSignal(errorCodes);  // +30
} else if (errorCodes.some(c => MEDIUM_RISK_CODES.includes(c))) {
  failureSignal = mapMediumRiskCodeToSignal(errorCodes); // +20
} else {
  // Generic failure, no specific high/medium code
  failureSignal = { signalId: 1, signalName: 'transaction_failure', group: 'PAYMENT', points: 20 };
}
signals.push(failureSignal);

// Bonus: >= 3 unique error types → +10
if (uniqueErrorTypes.size >= 3) {
  signals.push({
    signalId: 0, signalName: 'failure_diverse_bonus',
    group: 'PAYMENT', points: 10,
    detail: `${uniqueErrorTypes.size} unique error types`,
  });
}
```

### 3.7 Score → Level mapping

```typescript
function mapScoreToLevel(score: number): BlockifyLevel {
  if (score >= 60) return BlockifyLevel.RAT_CAO;
  if (score >= 40) return BlockifyLevel.CAO;
  if (score >= 20) return BlockifyLevel.TRUNG_BINH;
  return BlockifyLevel.THAP;
}
```

### 3.8 Alert Matrix (Bước 1 — ASSESS)

```typescript
const ALERT_MATRIX: Record<ShopifyRiskLevel, Record<BlockifyLevel, AlertLevel>> = {
  HIGH:   { THAP: AlertLevel.EMAIL_IN_APP, TRUNG_BINH: AlertLevel.EMAIL_IN_APP, CAO: AlertLevel.URGENT,       RAT_CAO: AlertLevel.URGENT },
  MEDIUM: { THAP: AlertLevel.IN_APP,       TRUNG_BINH: AlertLevel.IN_APP,       CAO: AlertLevel.EMAIL_IN_APP, RAT_CAO: AlertLevel.EMAIL_IN_APP },
  LOW:    { THAP: AlertLevel.NO_ALERT,     TRUNG_BINH: AlertLevel.NO_ALERT,     CAO: AlertLevel.IN_APP,       RAT_CAO: AlertLevel.EMAIL_IN_APP },
};

function resolveAlertLevel(
  shopifyRiskLevel: ShopifyRiskLevel,
  blockifyLevel: BlockifyLevel,
  recommendation: string | null,
): AlertLevel {
  // Override: CANCEL → force URGENT
  if (recommendation === 'CANCEL') return AlertLevel.URGENT;
  return ALERT_MATRIX[shopifyRiskLevel][blockifyLevel];
}
```

### 3.9 Shopify riskLevel extraction

```typescript
function extractShopifyRiskLevel(risk: OrderRisk | null): ShopifyRiskLevel {
  const level = risk?.assessments?.[0]?.riskLevel;
  if (level === 'HIGH') return ShopifyRiskLevel.HIGH;
  if (level === 'MEDIUM') return ShopifyRiskLevel.MEDIUM;
  // NONE, PENDING, LOW, null → all treated as LOW
  return ShopifyRiskLevel.LOW;
}
```

### 3.10 Orchestrator flow

```typescript
// DisputeRiskScoringService
async scoreOrder(orderId: number, shopId: number, accessToken: string): Promise<void> {
  // Distributed lock — prevent concurrent re-score
  const lockKey = `BLOCKIFY_${shopId}_DISPUTE_SCORE_${orderId}`;
  const lock = await this.redisLockService.acquire(lockKey, 30_000);
  if (!lock) return; // another scoring in progress, skip

  try {
    // 1. Query GraphQL — 1 combined query
    const orderData = await this.queryOrderRiskData(shopId, accessToken, orderId);
    if (!orderData) { /* log warning, return */ return; }

    // 2. Get AOV (cached)
    const shopAov = await this.getShopAov(shopId);

    // 3. Check past disputes (from DisputeRecord if available)
    const hasDisputes = await this.checkCustomerDisputes(shopId, orderData.customer?.id);

    // 4. Build signal input
    const input = this.buildSignalInput(orderData, shopAov, hasDisputes);

    // 5. Evaluate signals
    const triggered = this.signalRegistry.evaluate(input);

    // 6. Calculate score + level
    const score = Math.min(triggered.reduce((sum, s) => sum + s.points, 0), 100);
    const blockifyLevel = mapScoreToLevel(score);

    // 7. Extract Shopify risk
    const shopifyRiskLevel = extractShopifyRiskLevel(orderData.risk);
    const recommendation = orderData.risk?.recommendation ?? 'NONE';

    // 8. Matrix → alert level
    const alertLevel = resolveAlertLevel(shopifyRiskLevel, blockifyLevel, recommendation);

    // 9. Extract Shopify facts
    const facts = (orderData.risk?.assessments?.[0]?.facts ?? []).map(f => ({
      description: f.description,
      sentiment: f.sentiment,
      shopId, orderId,
    }));

    // 10. Save (transaction: upsert parent + replace children)
    await this.saveScore(orderId, shopId, {
      shopifyRiskLevel, shopifyRiskRecommendation: recommendation,
      disputeRiskScore: score, disputeRiskLevel: blockifyLevel,
      alertLevel,
      triggeredSignals: triggered.map(s => ({ ...s, shopId, orderId })),
      shopifyRiskFacts: facts,
    });
  } finally {
    await this.redisLockService.release(lockKey);
  }
}
```

### 3.11 AOV calculation

```typescript
async getShopAov(shopId: number): Promise<number | null> {
  const cacheKey = `BLOCKIFY_${shopId}_AOV`;
  const cached = await this.customCacheService.get(cacheKey);
  if (cached !== null) return cached;

  // Query 100 recent orders' totalPrice
  const orders = await this.ordersRepo.find({
    where: { shopId },
    select: ['totalPrice'],
    order: { createdAt: 'DESC' },
    take: 100,
  });

  if (orders.length < 10) return null; // too few orders → skip signal #17

  const aov = orders.reduce((sum, o) => sum + Number(o.totalPrice), 0) / orders.length;
  await this.customCacheService.set(cacheKey, aov, 86400); // TTL 24h
  return aov;
}
```

---

## 4. Webhook Integration

### 4.1 Hook vào existing order flow

```
OrderProcessor.handleUpsertOrder()        ← orders/create (existing)
  └── after insertShopifyOrder()
      └── disputeRiskScoringService.scoreOrder()   ← NEW

OrderProcessor (orders/updated handler)   ← orders/updated (existing)
  └── disputeRiskScoringService.scoreOrder()       ← NEW

OrderProcessor (orders/fulfilled handler) ← orders/fulfilled (existing)
  └── disputeRiskScoringService.scoreOrder()       ← NEW
```

### 4.2 Đăng ký webhook `ORDERS_RISK_ASSESSMENT_CHANGED`

Thêm vào `registerDisputeWebhooks()` trong `DisputeService`:

```typescript
const DISPUTE_WEBHOOK_TOPICS = [
  'disputes/create',
  'disputes/update',
  'orders/create',
  'orders/fulfilled',
  'orders/updated',
  'orders/risk_assessment_changed',  // NEW — DP04
];
```

### 4.3 Handler mới cho RISK_CHANGED

```typescript
// Thêm handler trong OrderProcessor hoặc tạo processor riêng
@EventPattern('orders/risk_assessment_changed')
async handleRiskAssessmentChanged(data: any, context: RmqContext) {
  const { shop, orderId } = extractWebhookData(data);

  // Tìm order trong DB
  const order = await this.ordersRepo.findOne({ where: { id: orderId, shopId } });
  if (!order) {
    this.logger.warn(`RISK_CHANGED: order ${orderId} not found for shop ${shop}`);
    ackMessage(context);
    return;
  }

  // Re-score
  const accessToken = await this.getAccessToken(shop);
  await this.disputeRiskScoringService.scoreOrder(orderId, shopId, accessToken);
  ackMessage(context);
}
```

### 4.4 GraphQL query — 1 combined query

```graphql
query OrderRiskData($id: ID!) {
  order(id: $id) {
    risk {
      recommendation
      assessments {
        riskLevel
        provider { name }
        facts { description sentiment }
      }
    }
    transactions(first: 20) {
      edges { node {
        kind status errorCode gateway createdAt
        paymentDetails {
          ... on CardPaymentDetails {
            avsResultCode cvvResultCode bin company wallet
          }
        }
      }}
    }
    customer {
      createdAt numberOfOrders verifiedEmail
      orders(first: 50) {
        edges { node { disputes { id status } } }
      }
    }
    billingAddress { firstName lastName address1 city provinceCode countryCodeV2 zip }
    shippingAddress { firstName lastName address1 city provinceCode countryCodeV2 zip }
    totalPriceSet { shopMoney { amount currencyCode } }
    lineItems(first: 50) { edges { node { quantity } } }
    shippingLine { title }
  }
}
```

---

## 5. Frontend

### 5.1 API endpoint mới

```
GET /order/dispute-risk?orderIds=123,456,789
Guard: HeaderAuthGuard
```

Response shape:

```typescript
interface DisputeRiskResponse {
  [orderId: string]: {
    shopifyRiskLevel: string | null;
    shopifyRiskRecommendation: string | null;
    disputeRiskScore: number;
    disputeRiskLevel: string;
    alertLevel: string;
    triggeredSignals: {
      signalId: number;
      signalName: string;
      signalGroup: string;
      points: number;
      detail: string | null;
    }[];
    shopifyRiskFacts: {
      description: string;
      sentiment: string;
    }[];
    scoredAt: number;
  } | null;  // null = chưa được score
}
```

Batch query theo orderIds — FraudOrdersTable load 1 page → 1 API call.

### 5.2 RTK Query endpoint

```typescript
// fraud-orders.api.ts
getDisputeRiskScores: builder.query<DisputeRiskResponse, { orderIds: number[] }>({
  query: ({ orderIds }) => ({
    url: '/order/dispute-risk',
    params: { orderIds: orderIds.join(',') },
  }),
  providesTags: ['DISPUTE_RISK'],
}),
```

### 5.3 Cột "Dispute Risk" trên FraudOrdersTableContent

Thêm cột thứ 9, sau "Order Type" (IP Risk), trước "Action":

```
Existing:  Order | Time | Score | Value | VPN | IP | Order Type | Action
Updated:   Order | Time | Score | Value | VPN | IP | Order Type | Dispute Risk | Action
```

### 5.4 DisputeRiskBadge component

```
features/fraud-orders/ui/components/DisputeRiskBadge/
├── DisputeRiskBadge.tsx
└── DisputeRiskPopover.tsx
```

Badge config:

| Level | Label | Polaris tone | Ý nghĩa |
|---|---|---|---|
| THAP | Low | success (xanh) | Rủi ro thấp |
| TRUNG_BINH | Medium | warning (vàng) | Nên xác minh |
| CAO | High | critical (cam*) | Chuẩn bị bằng chứng |
| RAT_CAO | Very High | critical (đỏ*) | Cân nhắc huỷ |

*Polaris Badge chỉ có `critical` tone. Phân biệt CAO vs RAT_CAO bằng label text.

Order chưa có score (null) → hiển thị "—", không mở popover.

### 5.5 DisputeRiskPopover component

Click badge → Polaris Popover với 2 sections:

**Section 1: Blockify Signals**
- Header: "Blockify Signals" + score/100
- List triggered signals: "{signalLabel} +{points}"
- Empty state: "Không có tín hiệu rủi ro"

**Section 2: Shopify Assessment**
- Header: "Shopify Assessment"
- List facts: Badge(sentiment) + description
- Empty state: "Không có đánh giá từ Shopify"

### 5.6 Data flow

```
FraudOrdersTableContent
  ├── useGetListOrderQuery() → orderIds[]                 (existing)
  ├── useGetDisputeRiskScoresQuery(orderIds)               (NEW)
  │     └── GET /order/dispute-risk?orderIds=...
  └── render rows
        ├── ... existing 7 columns ...
        ├── <DisputeRiskBadge score={disputeRiskMap[order.id]} />  (NEW)
        │     └── click → <DisputeRiskPopover />
        └── Action column
```

---

## 6. Error Handling

| Scenario | Xử lý |
|---|---|
| GraphQL query timeout/500 | Log warning, skip scoring. Order flow không bị block. Score = null → frontend "—" |
| GraphQL trả null cho risk/transactions/customer | Scoring vẫn chạy. Signals thiếu data → skip (0 điểm). shopifyRiskLevel = LOW (NONE→LOW) |
| RISK_CHANGED cho order không có trong DB | Log warning, ack webhook, không tạo orphan record |
| HMAC invalid trên RISK_CHANGED | WebhookAuthGuard reject 401 (existing) |
| Order chưa có score (pre-feature) | Frontend `DisputeRiskBadge` nhận null → hiện "—" |
| Concurrent re-score | RedisLockService: `BLOCKIFY_{shopId}_DISPUTE_SCORE_{orderId}` TTL 30s. Lock fail → skip |
| AOV chưa có data | < 10 orders → shopAov = null → signal #17 skip |
| DisputeRecord table chưa có data (DP01) | Signal #20 query returns empty → skip |

---

## 7. Performance

| Concern | Solution |
|---|---|
| GraphQL query per order | 1 combined query (~200ms). Chạy async trong RMQ worker |
| AOV calculation | Redis cache `BLOCKIFY_{shopId}_AOV` TTL 24h |
| Batch scoring | `p-limit(5)` — tối đa 5 orders concurrent per batch |
| DB writes | Transaction: delete old children + insert new. Bulk insert signals |
| Frontend batch | 1 API call per page (20-50 orderIds). Eager load relations |

---

## 8. TC Coverage Cross-Check

| TC | Design coverage |
|---|---|
| H01 | Section 3.10 orchestrator → full flow |
| H02 | Section 3.8 matrix HIGH×RAT_CAO → URGENT |
| H03 | Section 3.8 matrix LOW×THAP → NO_ALERT |
| H04 | Section 3.8 matrix HIGH×THAP → EMAIL_IN_APP |
| H05 | Section 3.8 matrix LOW×RAT_CAO → EMAIL_IN_APP |
| H06 | Section 3.8 matrix MEDIUM×CAO → EMAIL_IN_APP |
| H07 | Section 3.8 CANCEL override → URGENT |
| H08 | Section 3.9 NONE/PENDING → LOW |
| H09 | Section 4.3 RISK_CHANGED handler → re-score |
| H10 | Section 3.5 signal #7 AVS + #8 CVV |
| H11 | Section 3.5 signal #14 first_order + #16 unverified_email |
| H12 | Section 3.5 signal #9 wallet check (positive = no trigger) |
| H13 | Section 3.6 failure group: highest only |
| H14 | Section 3.6 bonus ≥3 types |
| H15 | Section 3.5 no transactions → payment signals skip |
| H16 | Section 5.4 DisputeRiskBadge + column |
| H17 | Section 5.5 DisputeRiskPopover 2 sections |
| E01 | Section 3.5 signal #13 guest_checkout, customer=null → skip #14-16,#20 |
| E02 | Section 3.7 score=19→THAP, 20→TRUNG_BINH |
| E03 | Section 3.7 score=39→TRUNG_BINH, 40→CAO |
| E04 | Section 3.7 score=59→CAO, 60→RAT_CAO |
| E05 | Section 3.10 step 6: sum=0 → THAP |
| E06 | Section 3.10 step 6: sum of multiple signals |
| E07 | Section 3.6 multiple transactions, failure group |
| E08 | Section 4.3 re-score, Section 2.4 update alertLevel |
| E09 | Section 3.2 paymentDetails=null → #7,#8,#9 skip |
| E10 | Section 3.5 #10,#11,#12 — address match → 0 |
| R01 | Section 5.4 null → "—" |
| R02 | Section 4.3 order not found → log + skip |
| R03 | Section 6 null data → skip signals, scoring completes |
| R04 | Section 6 HMAC invalid → 401 |

**31/31 TC IDs covered.**
