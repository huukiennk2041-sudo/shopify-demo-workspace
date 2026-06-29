# Dispute Risk Scoring Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sp-subagent-driven-development (recommended) or sp-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây scoring engine tính dispute risk từ 20 signals Shopify + matrix 3x4 → alert level, lưu 3 bảng DB, hiển thị badge + popover trên Fraud Orders table.

**Architecture:** Module mới `dispute-risk-scoring` song song với IP scoring hiện có. Evaluator pattern cho 4 nhóm signals. Hook vào order webhooks (create/updated/fulfilled/RISK_CHANGED). Frontend batch API + Polaris Badge/Popover.

**Tech Stack:** NestJS 11, TypeORM (MySQL), Redis (cache + lock), Shopify GraphQL API, React 18, Polaris v12, RTK Query

---

### Task 1: Foundation — Enums, Interfaces, Constants

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/enums/blockify-level.enum.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/enums/shopify-risk-level.enum.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/enums/alert-level.enum.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/enums/index.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/signal.interface.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/signal.constants.ts`

- [ ] **Step 1: Tạo enum BlockifyLevel**

```typescript
// blockify-level.enum.ts
export enum BlockifyLevel {
  THAP = 'THAP',
  TRUNG_BINH = 'TRUNG_BINH',
  CAO = 'CAO',
  RAT_CAO = 'RAT_CAO',
}
```

- [ ] **Step 2: Tạo enum ShopifyRiskLevel**

```typescript
// shopify-risk-level.enum.ts
export enum ShopifyRiskLevel {
  HIGH = 'HIGH',
  MEDIUM = 'MEDIUM',
  LOW = 'LOW',
}
```

- [ ] **Step 3: Tạo enum AlertLevel**

```typescript
// alert-level.enum.ts
export enum AlertLevel {
  NO_ALERT = 'NO_ALERT',
  IN_APP = 'IN_APP',
  EMAIL_IN_APP = 'EMAIL_IN_APP',
  URGENT = 'URGENT',
}
```

- [ ] **Step 4: Tạo barrel export cho enums**

```typescript
// enums/index.ts
export { BlockifyLevel } from './blockify-level.enum';
export { ShopifyRiskLevel } from './shopify-risk-level.enum';
export { AlertLevel } from './alert-level.enum';
```

- [ ] **Step 5: Tạo signal interfaces**

```typescript
// signals/signal.interface.ts
export type SignalGroup = 'PAYMENT' | 'CUSTOMER' | 'ORDER' | 'ADDRESS';

export interface ITriggeredSignal {
  signalId: number;
  signalName: string;
  signalGroup: SignalGroup;
  points: number;
  detail?: string;
}

export interface ISignalEvaluator {
  evaluate(input: ISignalInput): ITriggeredSignal[];
}

export interface ISignalInput {
  transactions: ITransactionInput[];
  customer: ICustomerInput | null;
  orderCreatedAt: string;
  totalPrice: number;
  shopAov: number | null;
  lineItems: { quantity: number }[];
  shippingLineTitle: string | null;
  billingAddress: IAddressInput | null;
  shippingAddress: IAddressInput | null;
}

export interface ITransactionInput {
  status: string;
  errorCode: string | null;
  paymentDetails: {
    avsResultCode: string | null;
    cvvResultCode: string | null;
    wallet: string | null;
    bin: string | null;
  } | null;
}

export interface ICustomerInput {
  createdAt: string;
  numberOfOrders: number;
  verifiedEmail: boolean;
  hasDisputes: boolean;
}

export interface IAddressInput {
  firstName: string | null;
  lastName: string | null;
  address1: string | null;
  city: string | null;
  provinceCode: string | null;
  countryCodeV2: string | null;
  zip: string | null;
}
```

- [ ] **Step 6: Tạo signal constants — bảng 20 signals theo BA numbering**

```typescript
// signals/signal.constants.ts
import { SignalGroup } from './signal.interface';

export interface SignalDefinition {
  id: number;
  name: string;
  group: SignalGroup;
  points: number;
}

export const SIGNALS: Record<number, SignalDefinition> = {
  1:  { id: 1,  name: 'transaction_failure',           group: 'PAYMENT',  points: 20 },
  2:  { id: 2,  name: 'error_card_testing',            group: 'PAYMENT',  points: 30 },
  3:  { id: 3,  name: 'error_fraud_suspected',         group: 'PAYMENT',  points: 30 },
  4:  { id: 4,  name: 'error_pick_up_card',            group: 'PAYMENT',  points: 30 },
  5:  { id: 5,  name: 'error_incorrect_cvc',           group: 'PAYMENT',  points: 20 },
  6:  { id: 6,  name: 'error_3ds_failed',              group: 'PAYMENT',  points: 20 },
  7:  { id: 7,  name: 'avs_mismatch',                  group: 'PAYMENT',  points: 20 },
  8:  { id: 8,  name: 'cvv_mismatch',                  group: 'PAYMENT',  points: 20 },
  9:  { id: 9,  name: 'no_digital_wallet',             group: 'PAYMENT',  points: 10 },
  10: { id: 10, name: 'billing_shipping_country_diff',  group: 'ADDRESS',  points: 20 },
  11: { id: 11, name: 'billing_shipping_address_diff',  group: 'ADDRESS',  points: 10 },
  12: { id: 12, name: 'billing_shipping_name_diff',     group: 'ADDRESS',  points: 10 },
  13: { id: 13, name: 'guest_checkout',                 group: 'CUSTOMER', points: 10 },
  14: { id: 14, name: 'first_order',                    group: 'CUSTOMER', points: 10 },
  15: { id: 15, name: 'new_account',                    group: 'CUSTOMER', points: 20 },
  16: { id: 16, name: 'unverified_email',               group: 'CUSTOMER', points: 10 },
  17: { id: 17, name: 'high_order_value',               group: 'ORDER',    points: 20 },
  18: { id: 18, name: 'high_quantity',                   group: 'ORDER',    points: 10 },
  19: { id: 19, name: 'express_shipping',                group: 'ORDER',    points: 10 },
  20: { id: 20, name: 'past_disputes',                   group: 'CUSTOMER', points: 30 },
};

// Failure group: signals #1-6 — chỉ tính mức cao nhất
export const FAILURE_GROUP_IDS = [1, 2, 3, 4, 5, 6];

// Failure bonus signal ID (not in standard 1-20 range)
export const FAILURE_DIVERSE_BONUS_ID = 0;
export const FAILURE_DIVERSE_BONUS_POINTS = 10;
export const FAILURE_DIVERSE_THRESHOLD = 3;

// High-risk error codes → signal #2, #3, #4
export const HIGH_RISK_ERROR_CODES: Record<string, number> = {
  CARD_TESTING: 2,
  FRAUD_SUSPECTED: 3,
  PICK_UP_CARD: 4,
};

// Medium-risk error codes → signal #5, #6
export const MEDIUM_RISK_ERROR_CODES: Record<string, number> = {
  INCORRECT_CVC: 5,
  AUTHENTICATION_FAILED: 6,
};

// Express shipping keywords
export const EXPRESS_SHIPPING_KEYWORDS = ['express', 'overnight', 'priority', 'rush', 'expedited'];

// AOV thresholds
export const AOV_MIN_ORDERS = 10;
export const AOV_MULTIPLIER = 3;

// Quantity threshold per line item
export const HIGH_QUANTITY_THRESHOLD = 5;
```

- [ ] **Step 7: Verify build compiles**

Run: `cd blockify-fraud/backend && npx tsc --noEmit --pretty 2>&1 | head -20`
Expected: No errors from the new files

---

### Task 2: Entities + Migration

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/dispute-risk-score.entity.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/dispute-triggered-signal.entity.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/dispute-shopify-risk-fact.entity.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/index.ts`

- [ ] **Step 1: Tạo entity DisputeRiskScore**

```typescript
// entities/dispute-risk-score.entity.ts
import {
  Entity, PrimaryGeneratedColumn, Column, OneToMany, Index, Unique,
} from 'typeorm';
import { DisputeTriggeredSignal } from './dispute-triggered-signal.entity';
import { DisputeShopifyRiskFact } from './dispute-shopify-risk-fact.entity';

@Entity('dispute_risk_score')
@Unique(['orderId', 'shopId'])
@Index(['shopId', 'alertLevel'])
@Index(['shopId', 'disputeRiskLevel'])
export class DisputeRiskScore {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @Column({ type: 'bigint' })
  orderId: number;

  @Column({ type: 'int' })
  shopId: number;

  @Column({ type: 'varchar', length: 10, nullable: true })
  shopifyRiskLevel: string | null;

  @Column({ type: 'varchar', length: 20, nullable: true })
  shopifyRiskRecommendation: string | null;

  @Column({ type: 'smallint', default: 0 })
  disputeRiskScore: number;

  @Column({ type: 'varchar', length: 15, default: 'THAP' })
  disputeRiskLevel: string;

  @Column({ type: 'varchar', length: 15, default: 'NO_ALERT' })
  alertLevel: string;

  @Column({ type: 'int', unsigned: true })
  scoredAt: number;

  @Column({ type: 'int', unsigned: true, nullable: true })
  lastRescoredAt: number | null;

  @OneToMany(() => DisputeTriggeredSignal, (signal) => signal.score, { cascade: true })
  triggeredSignals: DisputeTriggeredSignal[];

  @OneToMany(() => DisputeShopifyRiskFact, (fact) => fact.score, { cascade: true })
  shopifyRiskFacts: DisputeShopifyRiskFact[];
}
```

- [ ] **Step 2: Tạo entity DisputeTriggeredSignal**

```typescript
// entities/dispute-triggered-signal.entity.ts
import {
  Entity, PrimaryGeneratedColumn, Column, ManyToOne, JoinColumn, Index,
} from 'typeorm';
import { DisputeRiskScore } from './dispute-risk-score.entity';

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

  @Column({ type: 'smallint' })
  signalId: number;

  @Column({ type: 'varchar', length: 40 })
  signalName: string;

  @Column({ type: 'varchar', length: 10 })
  signalGroup: string;

  @Column({ type: 'smallint' })
  points: number;

  @Column({ type: 'varchar', length: 255, nullable: true })
  detail: string | null;
}
```

- [ ] **Step 3: Tạo entity DisputeShopifyRiskFact**

```typescript
// entities/dispute-shopify-risk-fact.entity.ts
import {
  Entity, PrimaryGeneratedColumn, Column, ManyToOne, JoinColumn,
} from 'typeorm';
import { DisputeRiskScore } from './dispute-risk-score.entity';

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
  description: string;

  @Column({ type: 'varchar', length: 10 })
  sentiment: string;
}
```

- [ ] **Step 4: Tạo barrel export**

```typescript
// entities/index.ts
export { DisputeRiskScore } from './dispute-risk-score.entity';
export { DisputeTriggeredSignal } from './dispute-triggered-signal.entity';
export { DisputeShopifyRiskFact } from './dispute-shopify-risk-fact.entity';
```

- [ ] **Step 5: Generate migration**

Run: `cd blockify-fraud/backend && npm run build && npm run migration:generate -- -n CreateDisputeRiskScoreTables`
Expected: Migration file generated in `src/migrations/` with CREATE TABLE statements for 3 tables

- [ ] **Step 6: Review migration SQL — verify indexes, constraints, CASCADE**

Mở migration file vừa tạo, kiểm tra:
- 3 bảng `dispute_risk_score`, `dispute_triggered_signal`, `dispute_shopify_risk_fact`
- UNIQUE constraint `(orderId, shopId)` trên `dispute_risk_score`
- INDEX `(shopId, alertLevel)` và `(shopId, disputeRiskLevel)` trên `dispute_risk_score`
- INDEX `(shopId, signalId)` trên `dispute_triggered_signal`
- FK `scoreId` với `ON DELETE CASCADE` trên 2 bảng con
- Column types khớp entity definitions

- [ ] **Step 7: Run migration trên dev**

Run: `cd blockify-fraud/backend && npm run migration:run`
Expected: Migration applied successfully

---

### Task 3: PaymentSignalsEvaluator + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/payment-signals.evaluator.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/payment-signals.evaluator.spec.ts`

- [ ] **Step 1: Viết test cases cho PaymentSignalsEvaluator**

```typescript
// payment-signals.evaluator.spec.ts
import { PaymentSignalsEvaluator } from './payment-signals.evaluator';
import { ISignalInput } from './signal.interface';

const BASE_INPUT: ISignalInput = {
  transactions: [],
  customer: null,
  orderCreatedAt: '2026-06-01T00:00:00Z',
  totalPrice: 100,
  shopAov: null,
  lineItems: [],
  shippingLineTitle: null,
  billingAddress: null,
  shippingAddress: null,
};

describe('PaymentSignalsEvaluator', () => {
  const evaluator = new PaymentSignalsEvaluator();

  it('should return empty when no transactions', () => {
    const result = evaluator.evaluate(BASE_INPUT);
    expect(result).toEqual([]);
  });

  it('should return empty when no FAILURE transactions', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'SUCCESS', errorCode: null, paymentDetails: { avsResultCode: 'Y', cvvResultCode: 'M', wallet: 'APPLE_PAY', bin: null } },
    ]};
    const result = evaluator.evaluate(input);
    // wallet = APPLE_PAY → no #9. AVS = Y → no #7. CVV = M → no #8.
    expect(result).toEqual([]);
  });

  // TC-H13: Failure group — highest only
  it('should take highest failure signal only, not stack', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'FAILURE', errorCode: 'CARD_TESTING', paymentDetails: null },
      { status: 'FAILURE', errorCode: 'INCORRECT_CVC', paymentDetails: null },
      { status: 'SUCCESS', errorCode: null, paymentDetails: null },
    ]};
    const result = evaluator.evaluate(input);
    const failureSignals = result.filter(s => s.signalId >= 1 && s.signalId <= 6);
    expect(failureSignals).toHaveLength(1);
    expect(failureSignals[0].signalId).toBe(2); // CARD_TESTING = #2, +30
    expect(failureSignals[0].points).toBe(30);
  });

  // TC-H14: Bonus >= 3 error types
  it('should add bonus when >= 3 unique error types', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'FAILURE', errorCode: 'CARD_TESTING', paymentDetails: null },
      { status: 'FAILURE', errorCode: 'INCORRECT_CVC', paymentDetails: null },
      { status: 'FAILURE', errorCode: 'CARD_DECLINED', paymentDetails: null },
      { status: 'SUCCESS', errorCode: null, paymentDetails: null },
    ]};
    const result = evaluator.evaluate(input);
    const bonus = result.find(s => s.signalId === 0);
    expect(bonus).toBeDefined();
    expect(bonus!.points).toBe(10);
  });

  it('should NOT add bonus when < 3 unique error types', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'FAILURE', errorCode: 'CARD_TESTING', paymentDetails: null },
      { status: 'FAILURE', errorCode: 'INCORRECT_CVC', paymentDetails: null },
    ]};
    const result = evaluator.evaluate(input);
    const bonus = result.find(s => s.signalId === 0);
    expect(bonus).toBeUndefined();
  });

  // TC-H10: AVS=N + CVV=N
  it('should trigger AVS and CVV mismatch signals', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'SUCCESS', errorCode: null, paymentDetails: { avsResultCode: 'N', cvvResultCode: 'N', wallet: 'APPLE_PAY', bin: null } },
    ]};
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 7)).toBeDefined(); // AVS
    expect(result.find(s => s.signalId === 8)).toBeDefined(); // CVV
  });

  // TC-H12: Digital wallet → no signal #9
  it('should NOT trigger no_digital_wallet when wallet present', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'SUCCESS', errorCode: null, paymentDetails: { avsResultCode: 'Y', cvvResultCode: 'M', wallet: 'APPLE_PAY', bin: null } },
    ]};
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 9)).toBeUndefined();
  });

  // TC-H15: wallet=null → signal #9
  it('should trigger no_digital_wallet when wallet is null', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'SUCCESS', errorCode: null, paymentDetails: { avsResultCode: 'Y', cvvResultCode: 'M', wallet: null, bin: null } },
    ]};
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 9)).toBeDefined();
    expect(result.find(s => s.signalId === 9)!.points).toBe(10);
  });

  // TC-E09: PayPal — no paymentDetails
  it('should skip card signals when paymentDetails is null', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'SUCCESS', errorCode: null, paymentDetails: null },
    ]};
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 7)).toBeUndefined();
    expect(result.find(s => s.signalId === 8)).toBeUndefined();
    expect(result.find(s => s.signalId === 9)).toBeUndefined();
  });

  // Generic failure (no high/medium error code)
  it('should use generic failure #1 when error code is low-risk', () => {
    const input = { ...BASE_INPUT, transactions: [
      { status: 'FAILURE', errorCode: 'INSUFFICIENT_FUNDS', paymentDetails: null },
    ]};
    const result = evaluator.evaluate(input);
    const failureSignal = result.find(s => s.signalId >= 1 && s.signalId <= 6);
    expect(failureSignal).toBeDefined();
    expect(failureSignal!.signalId).toBe(1); // generic
    expect(failureSignal!.points).toBe(20);
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="payment-signals.evaluator.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL — module not found

- [ ] **Step 3: Implement PaymentSignalsEvaluator**

```typescript
// payment-signals.evaluator.ts
import { ISignalEvaluator, ISignalInput, ITriggeredSignal } from './signal.interface';
import {
  SIGNALS, HIGH_RISK_ERROR_CODES, MEDIUM_RISK_ERROR_CODES,
  FAILURE_DIVERSE_BONUS_ID, FAILURE_DIVERSE_BONUS_POINTS, FAILURE_DIVERSE_THRESHOLD,
} from './signal.constants';

export class PaymentSignalsEvaluator implements ISignalEvaluator {
  evaluate(input: ISignalInput): ITriggeredSignal[] {
    const signals: ITriggeredSignal[] = [];

    if (!input.transactions.length) return signals;

    // --- Failure group (#1-6): highest only ---
    this.evaluateFailureGroup(input, signals);

    // --- Independent card signals (#7-9) ---
    this.evaluateCardSignals(input, signals);

    return signals;
  }

  private evaluateFailureGroup(input: ISignalInput, signals: ITriggeredSignal[]): void {
    const failures = input.transactions.filter((t) => t.status === 'FAILURE');
    if (failures.length === 0) return;

    const errorCodes = failures.map((f) => f.errorCode).filter(Boolean) as string[];
    const uniqueErrorTypes = new Set(errorCodes);

    // Find highest-scoring signal in failure group
    const highRiskCode = errorCodes.find((c) => c in HIGH_RISK_ERROR_CODES);
    const mediumRiskCode = errorCodes.find((c) => c in MEDIUM_RISK_ERROR_CODES);

    if (highRiskCode) {
      const signalId = HIGH_RISK_ERROR_CODES[highRiskCode];
      const def = SIGNALS[signalId];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `errorCode=${highRiskCode}`,
      });
    } else if (mediumRiskCode) {
      const signalId = MEDIUM_RISK_ERROR_CODES[mediumRiskCode];
      const def = SIGNALS[signalId];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `errorCode=${mediumRiskCode}`,
      });
    } else {
      // Generic failure #1
      const def = SIGNALS[1];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `${failures.length} failed transactions`,
      });
    }

    // Bonus: >= 3 unique error types
    if (uniqueErrorTypes.size >= FAILURE_DIVERSE_THRESHOLD) {
      signals.push({
        signalId: FAILURE_DIVERSE_BONUS_ID,
        signalName: 'failure_diverse_bonus',
        signalGroup: 'PAYMENT',
        points: FAILURE_DIVERSE_BONUS_POINTS,
        detail: `${uniqueErrorTypes.size} unique error types`,
      });
    }
  }

  private evaluateCardSignals(input: ISignalInput, signals: ITriggeredSignal[]): void {
    // Lấy paymentDetails từ transaction đầu tiên có card data
    const cardTransaction = input.transactions.find((t) => t.paymentDetails !== null);
    if (!cardTransaction?.paymentDetails) return;

    const { avsResultCode, cvvResultCode, wallet } = cardTransaction.paymentDetails;

    // #7: AVS mismatch
    if (avsResultCode === 'N') {
      const def = SIGNALS[7];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `avsResultCode=${avsResultCode}`,
      });
    }

    // #8: CVV mismatch
    if (cvvResultCode === 'N') {
      const def = SIGNALS[8];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `cvvResultCode=${cvvResultCode}`,
      });
    }

    // #9: No digital wallet (manual card entry)
    if (wallet === null || wallet === undefined) {
      const def = SIGNALS[9];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points,
      });
    }
  }
}
```

- [ ] **Step 4: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="payment-signals.evaluator.spec" --no-coverage`
Expected: All tests PASS

---

### Task 4: AddressSignalsEvaluator + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/address-signals.evaluator.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/address-signals.evaluator.spec.ts`

- [ ] **Step 1: Viết test cases**

```typescript
// address-signals.evaluator.spec.ts
import { AddressSignalsEvaluator } from './address-signals.evaluator';
import { ISignalInput } from './signal.interface';

const BASE_INPUT: ISignalInput = {
  transactions: [], customer: null,
  orderCreatedAt: '2026-06-01T00:00:00Z', totalPrice: 100, shopAov: null,
  lineItems: [], shippingLineTitle: null,
  billingAddress: null, shippingAddress: null,
};

const makeAddress = (overrides = {}) => ({
  firstName: 'John', lastName: 'Doe', address1: '123 Main St',
  city: 'New York', provinceCode: 'NY', countryCodeV2: 'US', zip: '10001',
  ...overrides,
});

describe('AddressSignalsEvaluator', () => {
  const evaluator = new AddressSignalsEvaluator();

  it('should return empty when no addresses', () => {
    expect(evaluator.evaluate(BASE_INPUT)).toEqual([]);
  });

  // TC-E10: billing = shipping → no signals
  it('should return empty when addresses match', () => {
    const input = { ...BASE_INPUT, billingAddress: makeAddress(), shippingAddress: makeAddress() };
    expect(evaluator.evaluate(input)).toEqual([]);
  });

  // #10: country mismatch
  it('should trigger country diff signal', () => {
    const input = {
      ...BASE_INPUT,
      billingAddress: makeAddress({ countryCodeV2: 'US' }),
      shippingAddress: makeAddress({ countryCodeV2: 'NG' }),
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 10)).toBeDefined();
    expect(result.find(s => s.signalId === 10)!.points).toBe(20);
  });

  // #11: address mismatch (city differs)
  it('should trigger address diff signal when city differs', () => {
    const input = {
      ...BASE_INPUT,
      billingAddress: makeAddress({ city: 'New York' }),
      shippingAddress: makeAddress({ city: 'Los Angeles' }),
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 11)).toBeDefined();
  });

  // #12: name mismatch
  it('should trigger name diff signal', () => {
    const input = {
      ...BASE_INPUT,
      billingAddress: makeAddress({ firstName: 'John' }),
      shippingAddress: makeAddress({ firstName: 'Jane' }),
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 12)).toBeDefined();
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="address-signals.evaluator.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL

- [ ] **Step 3: Implement AddressSignalsEvaluator**

```typescript
// address-signals.evaluator.ts
import { ISignalEvaluator, ISignalInput, ITriggeredSignal } from './signal.interface';
import { SIGNALS } from './signal.constants';

export class AddressSignalsEvaluator implements ISignalEvaluator {
  evaluate(input: ISignalInput): ITriggeredSignal[] {
    const signals: ITriggeredSignal[] = [];
    const { billingAddress, shippingAddress } = input;

    if (!billingAddress || !shippingAddress) return signals;

    // #10: Country mismatch
    if (billingAddress.countryCodeV2 && shippingAddress.countryCodeV2
        && billingAddress.countryCodeV2 !== shippingAddress.countryCodeV2) {
      const def = SIGNALS[10];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points,
        detail: `billing=${billingAddress.countryCodeV2}, shipping=${shippingAddress.countryCodeV2}`,
      });
    }

    // #11: Address mismatch (city, province, or zip differs)
    const addressDiff = this.hasAddressDiff(billingAddress, shippingAddress);
    if (addressDiff) {
      const def = SIGNALS[11];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: addressDiff,
      });
    }

    // #12: Name mismatch
    const billingName = this.normalizeName(billingAddress.firstName, billingAddress.lastName);
    const shippingName = this.normalizeName(shippingAddress.firstName, shippingAddress.lastName);
    if (billingName && shippingName && billingName !== shippingName) {
      const def = SIGNALS[12];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points,
        detail: `billing="${billingName}", shipping="${shippingName}"`,
      });
    }

    return signals;
  }

  private hasAddressDiff(billing: NonNullable<ISignalInput['billingAddress']>, shipping: NonNullable<ISignalInput['shippingAddress']>): string | null {
    const diffs: string[] = [];
    if (billing.city?.toLowerCase() !== shipping.city?.toLowerCase()) diffs.push('city');
    if (billing.provinceCode !== shipping.provinceCode) diffs.push('province');
    if (billing.zip?.replace(/\s/g, '') !== shipping.zip?.replace(/\s/g, '')) diffs.push('zip');
    return diffs.length > 0 ? diffs.join(',') : null;
  }

  private normalizeName(first: string | null, last: string | null): string | null {
    const name = [first, last].filter(Boolean).join(' ').trim().toLowerCase();
    return name || null;
  }
}
```

- [ ] **Step 4: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="address-signals.evaluator.spec" --no-coverage`
Expected: All tests PASS

---

### Task 5: CustomerSignalsEvaluator + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/customer-signals.evaluator.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/customer-signals.evaluator.spec.ts`

- [ ] **Step 1: Viết test cases**

```typescript
// customer-signals.evaluator.spec.ts
import { CustomerSignalsEvaluator } from './customer-signals.evaluator';
import { ISignalInput } from './signal.interface';

const BASE_INPUT: ISignalInput = {
  transactions: [],
  customer: { createdAt: '2026-01-01T00:00:00Z', numberOfOrders: 10, verifiedEmail: true, hasDisputes: false },
  orderCreatedAt: '2026-06-01T00:00:00Z', totalPrice: 100, shopAov: null,
  lineItems: [], shippingLineTitle: null, billingAddress: null, shippingAddress: null,
};

describe('CustomerSignalsEvaluator', () => {
  const evaluator = new CustomerSignalsEvaluator();

  // TC-E01: Guest checkout
  it('should trigger guest_checkout when customer is null', () => {
    const input = { ...BASE_INPUT, customer: null };
    const result = evaluator.evaluate(input);
    expect(result).toHaveLength(1);
    expect(result[0].signalId).toBe(13);
    expect(result[0].points).toBe(10);
  });

  it('should return empty for safe customer', () => {
    expect(evaluator.evaluate(BASE_INPUT)).toEqual([]);
  });

  // TC-H11: first order + unverified email
  it('should trigger first_order and unverified_email', () => {
    const input = {
      ...BASE_INPUT,
      customer: { createdAt: '2026-01-01T00:00:00Z', numberOfOrders: 1, verifiedEmail: false, hasDisputes: false },
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 14)).toBeDefined(); // first_order
    expect(result.find(s => s.signalId === 16)).toBeDefined(); // unverified_email
  });

  // #15: new account (< 1 day)
  it('should trigger new_account when created same day as order', () => {
    const input = {
      ...BASE_INPUT,
      orderCreatedAt: '2026-06-01T10:00:00Z',
      customer: { createdAt: '2026-06-01T08:00:00Z', numberOfOrders: 1, verifiedEmail: true, hasDisputes: false },
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 15)).toBeDefined();
  });

  it('should NOT trigger new_account when account is old', () => {
    const input = {
      ...BASE_INPUT,
      orderCreatedAt: '2026-06-01T10:00:00Z',
      customer: { createdAt: '2026-01-01T08:00:00Z', numberOfOrders: 5, verifiedEmail: true, hasDisputes: false },
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 15)).toBeUndefined();
  });

  // #20: past disputes
  it('should trigger past_disputes when customer has disputes', () => {
    const input = {
      ...BASE_INPUT,
      customer: { createdAt: '2026-01-01T00:00:00Z', numberOfOrders: 5, verifiedEmail: true, hasDisputes: true },
    };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 20)).toBeDefined();
    expect(result.find(s => s.signalId === 20)!.points).toBe(30);
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="customer-signals.evaluator.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL

- [ ] **Step 3: Implement CustomerSignalsEvaluator**

```typescript
// customer-signals.evaluator.ts
import { ISignalEvaluator, ISignalInput, ITriggeredSignal } from './signal.interface';
import { SIGNALS } from './signal.constants';

const ONE_DAY_MS = 24 * 60 * 60 * 1000;

export class CustomerSignalsEvaluator implements ISignalEvaluator {
  evaluate(input: ISignalInput): ITriggeredSignal[] {
    const signals: ITriggeredSignal[] = [];

    // #13: Guest checkout
    if (input.customer === null) {
      const def = SIGNALS[13];
      signals.push({ signalId: def.id, signalName: def.name, signalGroup: def.group, points: def.points });
      return signals; // no other customer signals possible
    }

    const { customer } = input;

    // #14: First order
    if (customer.numberOfOrders <= 1) {
      const def = SIGNALS[14];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `numberOfOrders=${customer.numberOfOrders}`,
      });
    }

    // #15: New account (< 1 day before order)
    const accountAge = new Date(input.orderCreatedAt).getTime() - new Date(customer.createdAt).getTime();
    if (accountAge >= 0 && accountAge < ONE_DAY_MS) {
      const def = SIGNALS[15];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `accountAge=${Math.round(accountAge / 3600000)}h`,
      });
    }

    // #16: Unverified email
    if (!customer.verifiedEmail) {
      const def = SIGNALS[16];
      signals.push({ signalId: def.id, signalName: def.name, signalGroup: def.group, points: def.points });
    }

    // #20: Past disputes
    if (customer.hasDisputes) {
      const def = SIGNALS[20];
      signals.push({ signalId: def.id, signalName: def.name, signalGroup: def.group, points: def.points });
    }

    return signals;
  }
}
```

- [ ] **Step 4: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="customer-signals.evaluator.spec" --no-coverage`
Expected: All tests PASS

---

### Task 6: OrderSignalsEvaluator + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/order-signals.evaluator.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/order-signals.evaluator.spec.ts`

- [ ] **Step 1: Viết test cases**

```typescript
// order-signals.evaluator.spec.ts
import { OrderSignalsEvaluator } from './order-signals.evaluator';
import { ISignalInput } from './signal.interface';

const BASE_INPUT: ISignalInput = {
  transactions: [], customer: null,
  orderCreatedAt: '2026-06-01T00:00:00Z', totalPrice: 50, shopAov: 50,
  lineItems: [{ quantity: 1 }], shippingLineTitle: 'Standard Shipping',
  billingAddress: null, shippingAddress: null,
};

describe('OrderSignalsEvaluator', () => {
  const evaluator = new OrderSignalsEvaluator();

  it('should return empty for normal order', () => {
    expect(evaluator.evaluate(BASE_INPUT)).toEqual([]);
  });

  // #17: high order value (> 3x AOV)
  it('should trigger high_order_value when > 3x AOV', () => {
    const input = { ...BASE_INPUT, totalPrice: 200, shopAov: 50 }; // 200 > 150 (3*50)
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 17)).toBeDefined();
  });

  it('should skip high_order_value when shopAov is null', () => {
    const input = { ...BASE_INPUT, totalPrice: 200, shopAov: null };
    expect(evaluator.evaluate(input).find(s => s.signalId === 17)).toBeUndefined();
  });

  // #18: high quantity
  it('should trigger high_quantity when lineItem > 5', () => {
    const input = { ...BASE_INPUT, lineItems: [{ quantity: 6 }] };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 18)).toBeDefined();
  });

  // #19: express shipping
  it('should trigger express_shipping for express title', () => {
    const input = { ...BASE_INPUT, shippingLineTitle: 'Express Overnight Delivery' };
    const result = evaluator.evaluate(input);
    expect(result.find(s => s.signalId === 19)).toBeDefined();
  });

  it('should NOT trigger express_shipping for standard', () => {
    const input = { ...BASE_INPUT, shippingLineTitle: 'Standard Shipping' };
    expect(evaluator.evaluate(input).find(s => s.signalId === 19)).toBeUndefined();
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="order-signals.evaluator.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL

- [ ] **Step 3: Implement OrderSignalsEvaluator**

```typescript
// order-signals.evaluator.ts
import { ISignalEvaluator, ISignalInput, ITriggeredSignal } from './signal.interface';
import { SIGNALS, AOV_MULTIPLIER, HIGH_QUANTITY_THRESHOLD, EXPRESS_SHIPPING_KEYWORDS } from './signal.constants';

export class OrderSignalsEvaluator implements ISignalEvaluator {
  evaluate(input: ISignalInput): ITriggeredSignal[] {
    const signals: ITriggeredSignal[] = [];

    // #17: High order value (> 3x AOV)
    if (input.shopAov !== null && input.totalPrice > input.shopAov * AOV_MULTIPLIER) {
      const def = SIGNALS[17];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `totalPrice=${input.totalPrice}, aov=${input.shopAov}`,
      });
    }

    // #18: High quantity (> threshold in any line item)
    const hasHighQuantity = input.lineItems.some((li) => li.quantity > HIGH_QUANTITY_THRESHOLD);
    if (hasHighQuantity) {
      const maxQty = Math.max(...input.lineItems.map((li) => li.quantity));
      const def = SIGNALS[18];
      signals.push({
        signalId: def.id, signalName: def.name, signalGroup: def.group,
        points: def.points, detail: `maxQuantity=${maxQty}`,
      });
    }

    // #19: Express shipping
    if (input.shippingLineTitle) {
      const title = input.shippingLineTitle.toLowerCase();
      const isExpress = EXPRESS_SHIPPING_KEYWORDS.some((kw) => title.includes(kw));
      if (isExpress) {
        const def = SIGNALS[19];
        signals.push({
          signalId: def.id, signalName: def.name, signalGroup: def.group,
          points: def.points, detail: `shippingLine="${input.shippingLineTitle}"`,
        });
      }
    }

    return signals;
  }
}
```

- [ ] **Step 4: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="order-signals.evaluator.spec" --no-coverage`
Expected: All tests PASS

---

### Task 7: SignalRegistry + mapScoreToLevel + Alert Matrix + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/signals/signal-registry.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/matrix/alert-matrix.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/matrix/alert-matrix.spec.ts`

- [ ] **Step 1: Viết test cho mapScoreToLevel + resolveAlertLevel**

```typescript
// alert-matrix.spec.ts
import { mapScoreToLevel, resolveAlertLevel, extractShopifyRiskLevel } from './alert-matrix';
import { BlockifyLevel, ShopifyRiskLevel, AlertLevel } from '../enums';

describe('mapScoreToLevel', () => {
  // TC-E02, E03, E04
  it.each([
    [0, BlockifyLevel.THAP], [19, BlockifyLevel.THAP],
    [20, BlockifyLevel.TRUNG_BINH], [39, BlockifyLevel.TRUNG_BINH],
    [40, BlockifyLevel.CAO], [59, BlockifyLevel.CAO],
    [60, BlockifyLevel.RAT_CAO], [100, BlockifyLevel.RAT_CAO],
  ])('score=%d → %s', (score, expected) => {
    expect(mapScoreToLevel(score)).toBe(expected);
  });
});

describe('resolveAlertLevel', () => {
  // TC-H02: HIGH × RAT_CAO → URGENT
  it('HIGH × RAT_CAO → URGENT', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.HIGH, BlockifyLevel.RAT_CAO, null)).toBe(AlertLevel.URGENT);
  });
  // TC-H03: LOW × THAP → NO_ALERT
  it('LOW × THAP → NO_ALERT', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.LOW, BlockifyLevel.THAP, null)).toBe(AlertLevel.NO_ALERT);
  });
  // TC-H04: HIGH × THAP → EMAIL_IN_APP
  it('HIGH × THAP → EMAIL_IN_APP', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.HIGH, BlockifyLevel.THAP, null)).toBe(AlertLevel.EMAIL_IN_APP);
  });
  // TC-H05: LOW × RAT_CAO → EMAIL_IN_APP
  it('LOW × RAT_CAO → EMAIL_IN_APP', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.LOW, BlockifyLevel.RAT_CAO, null)).toBe(AlertLevel.EMAIL_IN_APP);
  });
  // TC-H06: MEDIUM × CAO → EMAIL_IN_APP
  it('MEDIUM × CAO → EMAIL_IN_APP', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.MEDIUM, BlockifyLevel.CAO, null)).toBe(AlertLevel.EMAIL_IN_APP);
  });
  // TC-H07: CANCEL override → URGENT
  it('CANCEL override → URGENT regardless of scores', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.LOW, BlockifyLevel.THAP, 'CANCEL')).toBe(AlertLevel.URGENT);
  });
  // All 12 matrix cells
  it('MEDIUM × THAP → IN_APP', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.MEDIUM, BlockifyLevel.THAP, null)).toBe(AlertLevel.IN_APP);
  });
  it('LOW × CAO → IN_APP', () => {
    expect(resolveAlertLevel(ShopifyRiskLevel.LOW, BlockifyLevel.CAO, null)).toBe(AlertLevel.IN_APP);
  });
});

describe('extractShopifyRiskLevel', () => {
  // TC-H08: NONE/PENDING → LOW
  it('returns LOW for null risk', () => {
    expect(extractShopifyRiskLevel(null)).toBe(ShopifyRiskLevel.LOW);
  });
  it('returns LOW for NONE riskLevel', () => {
    expect(extractShopifyRiskLevel({ assessments: [{ riskLevel: 'NONE' }], recommendation: 'NONE' })).toBe(ShopifyRiskLevel.LOW);
  });
  it('returns LOW for PENDING riskLevel', () => {
    expect(extractShopifyRiskLevel({ assessments: [{ riskLevel: 'PENDING' }], recommendation: 'NONE' })).toBe(ShopifyRiskLevel.LOW);
  });
  it('returns HIGH for HIGH riskLevel', () => {
    expect(extractShopifyRiskLevel({ assessments: [{ riskLevel: 'HIGH' }], recommendation: 'CANCEL' })).toBe(ShopifyRiskLevel.HIGH);
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="alert-matrix.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL

- [ ] **Step 3: Implement alert-matrix.ts**

```typescript
// matrix/alert-matrix.ts
import { BlockifyLevel, ShopifyRiskLevel, AlertLevel } from '../enums';

export const ALERT_MATRIX: Record<ShopifyRiskLevel, Record<BlockifyLevel, AlertLevel>> = {
  [ShopifyRiskLevel.HIGH]: {
    [BlockifyLevel.THAP]: AlertLevel.EMAIL_IN_APP,
    [BlockifyLevel.TRUNG_BINH]: AlertLevel.EMAIL_IN_APP,
    [BlockifyLevel.CAO]: AlertLevel.URGENT,
    [BlockifyLevel.RAT_CAO]: AlertLevel.URGENT,
  },
  [ShopifyRiskLevel.MEDIUM]: {
    [BlockifyLevel.THAP]: AlertLevel.IN_APP,
    [BlockifyLevel.TRUNG_BINH]: AlertLevel.IN_APP,
    [BlockifyLevel.CAO]: AlertLevel.EMAIL_IN_APP,
    [BlockifyLevel.RAT_CAO]: AlertLevel.EMAIL_IN_APP,
  },
  [ShopifyRiskLevel.LOW]: {
    [BlockifyLevel.THAP]: AlertLevel.NO_ALERT,
    [BlockifyLevel.TRUNG_BINH]: AlertLevel.NO_ALERT,
    [BlockifyLevel.CAO]: AlertLevel.IN_APP,
    [BlockifyLevel.RAT_CAO]: AlertLevel.EMAIL_IN_APP,
  },
};

export function mapScoreToLevel(score: number): BlockifyLevel {
  if (score >= 60) return BlockifyLevel.RAT_CAO;
  if (score >= 40) return BlockifyLevel.CAO;
  if (score >= 20) return BlockifyLevel.TRUNG_BINH;
  return BlockifyLevel.THAP;
}

export function resolveAlertLevel(
  shopifyRiskLevel: ShopifyRiskLevel,
  blockifyLevel: BlockifyLevel,
  recommendation: string | null,
): AlertLevel {
  if (recommendation === 'CANCEL') return AlertLevel.URGENT;
  return ALERT_MATRIX[shopifyRiskLevel][blockifyLevel];
}

export interface IOrderRiskData {
  assessments: { riskLevel: string }[];
  recommendation: string;
}

export function extractShopifyRiskLevel(risk: IOrderRiskData | null): ShopifyRiskLevel {
  const level = risk?.assessments?.[0]?.riskLevel;
  if (level === 'HIGH') return ShopifyRiskLevel.HIGH;
  if (level === 'MEDIUM') return ShopifyRiskLevel.MEDIUM;
  return ShopifyRiskLevel.LOW;
}
```

- [ ] **Step 4: Implement SignalRegistry**

```typescript
// signals/signal-registry.ts
import { ISignalEvaluator, ISignalInput, ITriggeredSignal } from './signal.interface';
import { PaymentSignalsEvaluator } from './payment-signals.evaluator';
import { AddressSignalsEvaluator } from './address-signals.evaluator';
import { CustomerSignalsEvaluator } from './customer-signals.evaluator';
import { OrderSignalsEvaluator } from './order-signals.evaluator';

export class SignalRegistry {
  private evaluators: ISignalEvaluator[] = [
    new PaymentSignalsEvaluator(),
    new AddressSignalsEvaluator(),
    new CustomerSignalsEvaluator(),
    new OrderSignalsEvaluator(),
  ];

  evaluate(input: ISignalInput): ITriggeredSignal[] {
    return this.evaluators.flatMap((e) => e.evaluate(input));
  }
}
```

- [ ] **Step 5: Run all tests — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="alert-matrix.spec|payment-signals|address-signals|customer-signals|order-signals" --no-coverage`
Expected: All tests PASS

---

### Task 8: DisputeRiskScoringService + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-scoring.service.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-scoring.service.spec.ts`

- [ ] **Step 1: Viết test cases cho orchestrator logic**

Test chỉ cover logic build input → evaluate → score → level → matrix → save. Mock GraphQL, Redis lock, DB repos.

```typescript
// dispute-risk-scoring.service.spec.ts
import { Test } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { DisputeRiskScoringService } from './dispute-risk-scoring.service';
import { DisputeRiskScore, DisputeTriggeredSignal, DisputeShopifyRiskFact } from './entities';
import { AlertLevel, BlockifyLevel } from './enums';

describe('DisputeRiskScoringService', () => {
  let service: DisputeRiskScoringService;
  let mockScoreRepo: any;
  let mockSignalRepo: any;
  let mockFactRepo: any;
  let mockDataSource: any;
  let mockCacheService: any;
  let mockRedisLock: any;
  let mockGraphqlService: any;
  let mockOrdersRepo: any;
  let mockDisputeRecordRepo: any;

  beforeEach(async () => {
    mockScoreRepo = { findOne: jest.fn(), save: jest.fn(), create: jest.fn((d) => d) };
    mockSignalRepo = { delete: jest.fn() };
    mockFactRepo = { delete: jest.fn() };
    mockDataSource = {
      transaction: jest.fn((cb) => cb({
        delete: jest.fn(),
        save: jest.fn(),
      })),
    };
    mockCacheService = { get: jest.fn().mockResolvedValue(undefined), set: jest.fn() };
    mockRedisLock = { acquire: jest.fn().mockResolvedValue(true), release: jest.fn() };
    mockGraphqlService = { queryOrderRiskData: jest.fn() };
    mockOrdersRepo = { find: jest.fn().mockResolvedValue([]) };
    mockDisputeRecordRepo = { count: jest.fn().mockResolvedValue(0) };

    const module = await Test.createTestingModule({
      providers: [
        DisputeRiskScoringService,
        { provide: getRepositoryToken(DisputeRiskScore), useValue: mockScoreRepo },
        { provide: getRepositoryToken(DisputeTriggeredSignal), useValue: mockSignalRepo },
        { provide: getRepositoryToken(DisputeShopifyRiskFact), useValue: mockFactRepo },
        { provide: 'DATA_SOURCE', useValue: mockDataSource },
        { provide: 'CustomCacheService', useValue: mockCacheService },
        { provide: 'RedisLockService', useValue: mockRedisLock },
        { provide: 'ShopifyGraphQLService', useValue: mockGraphqlService },
        { provide: 'OrdersRepository', useValue: mockOrdersRepo },
        { provide: 'DisputeRecordRepository', useValue: mockDisputeRecordRepo },
      ],
    }).compile();

    service = module.get(DisputeRiskScoringService);
  });

  // TC-H01: Full flow
  it('should score order and save to DB', async () => {
    mockGraphqlService.queryOrderRiskData.mockResolvedValue({
      risk: { recommendation: 'ACCEPT', assessments: [{ riskLevel: 'LOW', facts: [] }] },
      transactions: [{ status: 'SUCCESS', errorCode: null, paymentDetails: { avsResultCode: 'Y', cvvResultCode: 'M', wallet: 'APPLE_PAY', bin: null } }],
      customer: { createdAt: '2026-01-01T00:00:00Z', numberOfOrders: 10, verifiedEmail: true },
      billingAddress: { firstName: 'John', lastName: 'Doe', countryCodeV2: 'US', city: 'NY', provinceCode: 'NY', zip: '10001', address1: '123' },
      shippingAddress: { firstName: 'John', lastName: 'Doe', countryCodeV2: 'US', city: 'NY', provinceCode: 'NY', zip: '10001', address1: '123' },
      totalPrice: 50, lineItems: [{ quantity: 1 }], shippingLine: { title: 'Standard' },
      createdAt: '2026-06-01T00:00:00Z',
    });

    await service.scoreOrder(1, 100, 'token');

    expect(mockDataSource.transaction).toHaveBeenCalled();
  });

  // TC-R02: Order not found in GraphQL → skip
  it('should skip scoring when GraphQL returns null', async () => {
    mockGraphqlService.queryOrderRiskData.mockResolvedValue(null);

    await service.scoreOrder(1, 100, 'token');

    expect(mockDataSource.transaction).not.toHaveBeenCalled();
  });

  // Concurrent lock
  it('should skip when lock not acquired', async () => {
    mockRedisLock.acquire.mockResolvedValue(false);

    await service.scoreOrder(1, 100, 'token');

    expect(mockGraphqlService.queryOrderRiskData).not.toHaveBeenCalled();
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="dispute-risk-scoring.service.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL

- [ ] **Step 3: Implement DisputeRiskScoringService**

Tạo file `dispute-risk-scoring.service.ts` theo spec section 3.10. Service inject: DataSource, Repository(DisputeRiskScore), Repository(Orders), Repository(DisputeRecord), CustomCacheService, RedisLockService, ShopifyGraphQLService. Implement `scoreOrder()`, `getShopAov()`, `checkCustomerDisputes()`, `buildSignalInput()`, `queryOrderRiskData()`, `saveScore()`.

Code quá dài để paste toàn bộ — implement theo đúng spec section 3.10 + 3.11 + 2.4 (re-score logic). Sử dụng `SignalRegistry`, `mapScoreToLevel`, `resolveAlertLevel`, `extractShopifyRiskLevel` từ Task 7.

- [ ] **Step 4: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="dispute-risk-scoring.service.spec" --no-coverage`
Expected: All tests PASS

- [ ] **Step 5: Verify build**

Run: `cd blockify-fraud/backend && npx tsc --noEmit --pretty 2>&1 | head -20`
Expected: No errors

---

### Task 9: Module + Webhook Registration + Order Processor Hooks

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-scoring.module.ts`
- Modify: `blockify-fraud/backend/src/modules/dispute/dispute.module.ts` — import DisputeRiskScoringModule
- Modify: `blockify-fraud/backend/src/modules/dispute/types/dispute.constant.ts` — thêm RISK_CHANGED topic
- Modify: `blockify-fraud/backend/src/modules/dispute/dispute.service.ts` — thêm topic vào registerDisputeWebhooks
- Modify: `blockify-fraud/backend/src/worker/rmq/processors/order.processor.ts` — hook scoreOrder vào handlers

- [ ] **Step 1: Tạo DisputeRiskScoringModule**

```typescript
// dispute-risk-scoring.module.ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { DisputeRiskScoringService } from './dispute-risk-scoring.service';
import { DisputeRiskScore, DisputeTriggeredSignal, DisputeShopifyRiskFact } from './entities';

@Module({
  imports: [
    TypeOrmModule.forFeature([DisputeRiskScore, DisputeTriggeredSignal, DisputeShopifyRiskFact]),
  ],
  providers: [DisputeRiskScoringService],
  exports: [DisputeRiskScoringService],
})
export class DisputeRiskScoringModule {}
```

- [ ] **Step 2: Import module vào DisputeModule**

Modify `dispute.module.ts`: thêm `DisputeRiskScoringModule` vào `imports` array và re-export.

- [ ] **Step 3: Thêm webhook topic ORDERS_RISK_ASSESSMENT_CHANGED**

Modify `dispute.constant.ts`:

```typescript
export const ORDER_WEBHOOK_TOPICS = {
  ORDERS_CREATE: 'orders/create',
  ORDERS_FULFILLED: 'orders/fulfilled',
  ORDERS_UPDATED: 'orders/updated',
  ORDERS_RISK_ASSESSMENT_CHANGED: 'orders/risk_assessment_changed', // NEW — DP04
};
```

- [ ] **Step 4: Thêm topic vào registerDisputeWebhooks trong DisputeService**

Modify `dispute.service.ts` — thêm `ORDER_WEBHOOK_TOPICS.ORDERS_RISK_ASSESSMENT_CHANGED` vào array topics trong method `registerDisputeWebhooks`.

- [ ] **Step 5: Hook scoreOrder vào OrderProcessor**

Modify `order.processor.ts`:
1. Inject `DisputeRiskScoringService` vào constructor
2. Sau `insertShopifyOrder()` trong `handleUpsertOrder`, gọi:
```typescript
try {
  await this.disputeRiskScoringService.scoreOrder(order.id, shopId, accessToken);
} catch (error) {
  this.logger.warn(`Dispute risk scoring failed for order ${order.id}: ${error.message}`);
}
```
3. Thêm tương tự cho handlers `orders/updated` và `orders/fulfilled`

- [ ] **Step 6: Thêm handler RISK_CHANGED vào OrderProcessor (hoặc DisputeProcessor)**

```typescript
@EventPattern('orders/risk_assessment_changed')
async handleRiskAssessmentChanged(@Payload() data: any, @Ctx() context: RmqContext) {
  // extract shop, orderId from webhook data
  // lookup order in DB
  // if not found → log warn, ack, return
  // scoreOrder(orderId, shopId, accessToken)
  // ack
}
```

- [ ] **Step 7: Verify build + existing tests pass**

Run: `cd blockify-fraud/backend && npm run build && npm run test 2>&1 | tail -10`
Expected: Build succeeds, no regression in existing tests

---

### Task 10: Backend API Endpoint

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk.controller.ts`
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dto/dispute-risk-query.dto.ts`

- [ ] **Step 1: Tạo DTO cho query params**

```typescript
// dto/dispute-risk-query.dto.ts
import { IsString } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class DisputeRiskQueryDto {
  @ApiProperty({ description: 'Comma-separated order IDs' })
  @IsString()
  orderIds: string;
}
```

- [ ] **Step 2: Tạo controller**

```typescript
// dispute-risk.controller.ts
import { Controller, Get, Query, UseGuards } from '@nestjs/common';
import { ApiTags, ApiOperation } from '@nestjs/swagger';
import { HeaderAuthGuard } from 'src/share/auth/guards/auth.guard';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository, In } from 'typeorm';
import { DisputeRiskScore } from './entities';
import { DisputeRiskQueryDto } from './dto/dispute-risk-query.dto';

@ApiTags('Dispute Risk')
@Controller('order')
@UseGuards(HeaderAuthGuard)
export class DisputeRiskController {
  constructor(
    @InjectRepository(DisputeRiskScore)
    private readonly scoreRepo: Repository<DisputeRiskScore>,
  ) {}

  @Get('dispute-risk')
  @ApiOperation({ summary: 'Batch lấy dispute risk scores cho danh sách orders' })
  async getDisputeRiskScores(
    @Query() query: DisputeRiskQueryDto,
    @Query('shop') shopId: number,
  ) {
    const orderIds = query.orderIds.split(',').map(Number).filter(Boolean);
    if (orderIds.length === 0) return {};

    const scores = await this.scoreRepo.find({
      where: { orderId: In(orderIds), shopId },
      relations: ['triggeredSignals', 'shopifyRiskFacts'],
    });

    const result: Record<string, any> = {};
    for (const id of orderIds) {
      const score = scores.find((s) => s.orderId === id);
      result[id] = score ? {
        shopifyRiskLevel: score.shopifyRiskLevel,
        shopifyRiskRecommendation: score.shopifyRiskRecommendation,
        disputeRiskScore: score.disputeRiskScore,
        disputeRiskLevel: score.disputeRiskLevel,
        alertLevel: score.alertLevel,
        triggeredSignals: score.triggeredSignals.map((s) => ({
          signalId: s.signalId, signalName: s.signalName,
          signalGroup: s.signalGroup, points: s.points, detail: s.detail,
        })),
        shopifyRiskFacts: score.shopifyRiskFacts.map((f) => ({
          description: f.description, sentiment: f.sentiment,
        })),
        scoredAt: score.scoredAt,
      } : null;
    }
    return result;
  }
}
```

- [ ] **Step 3: Register controller trong DisputeRiskScoringModule**

Thêm `DisputeRiskController` vào `controllers` array trong module.

- [ ] **Step 4: Verify build**

Run: `cd blockify-fraud/backend && npm run build`
Expected: Build succeeds

---

### Task 11: Frontend Types + RTK Query

**Files:**
- Create: `blockify-fraud/frontend/src/features/fraud-orders/model/dispute-risk.types.ts`
- Modify: `blockify-fraud/frontend/src/features/fraud-orders/api/fraud-orders.api.ts` — thêm endpoint

- [ ] **Step 1: Tạo types cho dispute risk response**

```typescript
// model/dispute-risk.types.ts
export interface DisputeRiskTriggeredSignal {
  signalId: number;
  signalName: string;
  signalGroup: string;
  points: number;
  detail: string | null;
}

export interface DisputeRiskFact {
  description: string;
  sentiment: string;
}

export interface DisputeRiskData {
  shopifyRiskLevel: string | null;
  shopifyRiskRecommendation: string | null;
  disputeRiskScore: number;
  disputeRiskLevel: string;
  alertLevel: string;
  triggeredSignals: DisputeRiskTriggeredSignal[];
  shopifyRiskFacts: DisputeRiskFact[];
  scoredAt: number;
}

export type DisputeRiskResponse = Record<string, DisputeRiskData | null>;
```

- [ ] **Step 2: Thêm RTK Query endpoint**

Modify `fraud-orders.api.ts` — thêm vào `endpoints`:

```typescript
getDisputeRiskScores: builder.query<DisputeRiskResponse, { orderIds: number[] }>({
  query: ({ orderIds }) => ({
    url: '/order/dispute-risk',
    params: { orderIds: orderIds.join(',') },
  }),
  providesTags: ['DISPUTE_RISK'],
}),
```

- [ ] **Step 3: Export hook + types từ barrel**

Modify `fraud-orders/index.ts` — thêm export cho `useGetDisputeRiskScoresQuery` và types.

- [ ] **Step 4: Verify build**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit 2>&1 | head -10`
Expected: No errors

---

### Task 12: DisputeRiskBadge + DisputeRiskPopover

**Files:**
- Create: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/DisputeRiskBadge/DisputeRiskBadge.tsx`
- Create: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/DisputeRiskBadge/DisputeRiskPopover.tsx`
- Create: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/DisputeRiskBadge/index.ts`
- Create: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/DisputeRiskBadge/dispute-risk-badge.constants.ts`

- [ ] **Step 1: Tạo constants cho badge config + signal labels**

```typescript
// dispute-risk-badge.constants.ts
import type { BadgeProps } from '@shopify/polaris';

export const LEVEL_CONFIG: Record<string, { label: string; tone: BadgeProps['tone'] }> = {
  THAP: { label: 'Low', tone: 'success' },
  TRUNG_BINH: { label: 'Medium', tone: 'warning' },
  CAO: { label: 'High', tone: 'critical' },
  RAT_CAO: { label: 'Very High', tone: 'critical' },
};

export const SENTIMENT_TONE: Record<string, BadgeProps['tone']> = {
  NEGATIVE: 'critical',
  POSITIVE: 'success',
  NEUTRAL: 'info',
};

export const SIGNAL_LABELS: Record<string, string> = {
  transaction_failure: 'Transaction thất bại',
  error_card_testing: 'Nghi thử thẻ (Card Testing)',
  error_fraud_suspected: 'Nghi gian lận',
  error_pick_up_card: 'Thẻ báo mất/cắp',
  error_incorrect_cvc: 'Sai CVV',
  error_3ds_failed: '3DS thất bại',
  avs_mismatch: 'AVS không khớp',
  cvv_mismatch: 'CVV không khớp',
  no_digital_wallet: 'Thẻ nhập tay (không ví)',
  billing_shipping_country_diff: 'Quốc gia billing ≠ shipping',
  billing_shipping_address_diff: 'Địa chỉ billing ≠ shipping',
  billing_shipping_name_diff: 'Tên billing ≠ shipping',
  guest_checkout: 'Khách không đăng nhập',
  first_order: 'Đơn hàng đầu tiên',
  new_account: 'Tài khoản mới tạo',
  unverified_email: 'Email chưa xác minh',
  high_order_value: 'Giá trị đơn cao bất thường',
  high_quantity: 'Số lượng lớn bất thường',
  express_shipping: 'Chọn giao hàng nhanh',
  past_disputes: 'Khách từng có dispute',
  failure_diverse_bonus: 'Nhiều loại lỗi thanh toán',
};
```

- [ ] **Step 2: Tạo DisputeRiskPopover**

```tsx
// DisputeRiskPopover.tsx
import { Box, Text, InlineStack, Badge, List, Divider } from '@shopify/polaris';
import type { DisputeRiskData } from '../../../model/dispute-risk.types';
import { LEVEL_CONFIG, SENTIMENT_TONE, SIGNAL_LABELS } from './dispute-risk-badge.constants';

interface Props {
  score: DisputeRiskData;
}

export function DisputeRiskPopover({ score }: Props) {
  const levelConfig = LEVEL_CONFIG[score.disputeRiskLevel] ?? LEVEL_CONFIG.THAP;

  return (
    <Box padding="300" minWidth="280px">
      <InlineStack align="space-between" blockAlign="center">
        <Text variant="headingSm" as="h3">Dispute Risk: {score.disputeRiskScore}/100</Text>
        <Badge tone={levelConfig.tone}>{levelConfig.label}</Badge>
      </InlineStack>

      <Box paddingBlockStart="300"><Divider /></Box>

      <Box paddingBlockStart="200">
        <Text variant="headingSm" as="h4">Blockify Signals</Text>
        {score.triggeredSignals.length > 0 ? (
          <List>
            {score.triggeredSignals.map((s) => (
              <List.Item key={s.signalId}>
                {SIGNAL_LABELS[s.signalName] ?? s.signalName}{' '}
                <Text as="span" tone="critical">+{s.points}</Text>
              </List.Item>
            ))}
          </List>
        ) : (
          <Text tone="subdued">Không có tín hiệu rủi ro</Text>
        )}
      </Box>

      <Box paddingBlockStart="200"><Divider /></Box>

      <Box paddingBlockStart="200">
        <Text variant="headingSm" as="h4">Shopify Assessment</Text>
        {score.shopifyRiskFacts.length > 0 ? (
          <List>
            {score.shopifyRiskFacts.map((f, i) => (
              <List.Item key={i}>
                <InlineStack gap="100" blockAlign="center">
                  <Badge tone={SENTIMENT_TONE[f.sentiment]} size="small">{f.sentiment}</Badge>
                  <Text as="span">{f.description}</Text>
                </InlineStack>
              </List.Item>
            ))}
          </List>
        ) : (
          <Text tone="subdued">Không có đánh giá từ Shopify</Text>
        )}
      </Box>
    </Box>
  );
}
```

- [ ] **Step 3: Tạo DisputeRiskBadge**

```tsx
// DisputeRiskBadge.tsx
import { useState, useCallback } from 'react';
import { Badge, Popover } from '@shopify/polaris';
import type { DisputeRiskData } from '../../../model/dispute-risk.types';
import { LEVEL_CONFIG } from './dispute-risk-badge.constants';
import { DisputeRiskPopover } from './DisputeRiskPopover';

interface Props {
  score: DisputeRiskData | null;
}

export function DisputeRiskBadge({ score }: Props) {
  const [popoverActive, setPopoverActive] = useState(false);
  const togglePopover = useCallback(() => setPopoverActive((v) => !v), []);

  if (!score) return <span>—</span>;

  const config = LEVEL_CONFIG[score.disputeRiskLevel] ?? LEVEL_CONFIG.THAP;

  const activator = (
    <div onClick={togglePopover} style={{ cursor: 'pointer' }}>
      <Badge tone={config.tone}>{config.label}</Badge>
    </div>
  );

  return (
    <Popover active={popoverActive} activator={activator} onClose={togglePopover} autofocusTarget="first-node">
      <Popover.Pane>
        <DisputeRiskPopover score={score} />
      </Popover.Pane>
    </Popover>
  );
}
```

- [ ] **Step 4: Barrel export**

```typescript
// index.ts
export { DisputeRiskBadge } from './DisputeRiskBadge';
export { DisputeRiskPopover } from './DisputeRiskPopover';
```

- [ ] **Step 5: Verify build**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit 2>&1 | head -10`
Expected: No errors

---

### Task 13: FraudOrdersTableContent Integration

**Files:**
- Modify: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/FraudOrdersTable/FraudOrdersTableContent.tsx`

- [ ] **Step 1: Import và query dispute risk data**

Thêm imports:

```tsx
import { useGetDisputeRiskScoresQuery } from '@/features/fraud-orders/api';
import { DisputeRiskBadge } from '../DisputeRiskBadge';
```

Trong component, sau `useGetListOrderQuery`, thêm:

```tsx
const orderIds = items.map((item) => item.id);
const { data: disputeRiskMap } = useGetDisputeRiskScoresQuery(
  { orderIds },
  { skip: orderIds.length === 0 },
);
```

- [ ] **Step 2: Thêm column heading "Dispute Risk"**

Trong `useMemo` tạo headings array, thêm sau "order_type" heading:

```tsx
{ title: t('fraud_orders:dispute_risk') },
```

- [ ] **Step 3: Thêm cell vào row render**

Trong map function tạo rows, thêm cell sau Order Type cell, trước Action cell:

```tsx
<IndexTable.Cell>
  <DisputeRiskBadge score={disputeRiskMap?.[item.id] ?? null} />
</IndexTable.Cell>
```

- [ ] **Step 4: Thêm i18n key**

Thêm translation key `dispute_risk` vào i18n namespace `fraud_orders` (check cấu trúc i18n hiện có).

- [ ] **Step 5: Verify build + visual check**

Run: `cd blockify-fraud/frontend && npm run build`
Expected: Build succeeds

Kiểm tra visual: mở dev server, navigate tới Fraud Orders page, confirm cột mới hiện "—" cho orders chưa có score.

---

### Task 14: Final Verification

- [ ] **Step 1: Run toàn bộ backend tests**

Run: `cd blockify-fraud/backend && npm run test`
Expected: All tests PASS, no regression

- [ ] **Step 2: Run backend lint + format**

Run: `cd blockify-fraud/backend && npm run isready`
Expected: format + lint + build all pass

- [ ] **Step 3: Run frontend build**

Run: `cd blockify-fraud/frontend && npm run build`
Expected: Build succeeds

- [ ] **Step 4: Verify migration**

Run: `cd blockify-fraud/backend && npm run migration:run`
Expected: Migration already applied hoặc applied successfully

- [ ] **Step 5: Manual smoke test — check full flow**

1. Tạo test order trên dev shop
2. Kiểm tra backend logs: scoring service chạy, lưu DB
3. Mở Fraud Orders page: cột Dispute Risk hiện badge
4. Click badge: popover hiện 2 sections
