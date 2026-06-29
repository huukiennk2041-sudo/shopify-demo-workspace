# Design Spec — US-DP05: REFINE 4 Filters + Risk Alert Notification

> **Story:** [US-DP05-risk-alert-notification](../US-DP05-risk-alert-notification.md)
> **Test Cases:** [TC-DP05-risk-alert-notification](../TC-DP05-risk-alert-notification.md) — 24 cases (10H / 11E / 3R)
> **Prerequisite:** US-DP04 (ASSESS — matrix 3×4 → alertLevel sơ bộ)
> **Approach:** Monolith Service — 1 service `DisputeRiskAlertService` chứa 4 filters + 2 outputs (in-app + email)
> **Scope:** Bước 2 (REFINE) only — 4 filters → finalAlertLevel → notification. KHÔNG thay đổi DP04 scoring data.

---

## 1. Tổng quan kiến trúc

### 1.1 Vị trí trong pipeline

```
Webhook (orders/create, updated, fulfilled, RISK_CHANGED)
  │
  ▼
DP04: DisputeRiskScoringService.scoreOrder()
  ├── Query GraphQL → 20 signals → matrix → save dispute_risk_score
  ├── Output: alertLevel (NO_ALERT / IN_APP / EMAIL_IN_APP / URGENT)
  │
  ▼ (ngay sau save, trong cùng try block)
DP05: DisputeRiskAlertService.processAlert()
  ├── Filter 1: Order Status → SKIP nếu cancel/dispute
  ├── Filter 2: Cooldown 24h → SKIP nếu đã notify < 24h
  ├── Filter 3: Customer Context → BOOST hoặc SOFTEN
  ├── Check: finalAlertLevel == NO_ALERT → return
  ├── Filter 4: Notification Prefs → quyết định gửi email hay không
  ├── Insert dispute_risk_notification record (in-app)
  └── Send email (nếu đủ điều kiện)
```

### 1.2 Hook point

Trong `DisputeRiskScoringService.scoreOrder()`, sau line 133 (logger.log), trước finally block:

```typescript
// Line ~133 (sau save thành công)
this.logger.log(`Scored order ${orderId}: score=${score}, level=${blockifyLevel}, alert=${alertLevel}`);

// DP05 hook — REFINE
try {
  await this.alertService.processAlert({
    orderId, shopId, identifierId, alertLevel,
    customerEmail: orderData.customer?.email ?? null,
    numberOfOrders: orderData.customer?.numberOfOrders ?? 0,
    orderName: orderData.name ?? `#${orderId}`,
    amount: orderData.totalPriceSet?.shopMoney?.amount ?? '0',
    currency: orderData.totalPriceSet?.shopMoney?.currencyCode ?? 'USD',
  });
} catch (alertError) {
  this.logger.warn(`Risk alert failed for order ${orderId}: ${alertError.message}`);
}
```

Exception trong processAlert() bị catch riêng → scoring data intact (AC9, TC: H10, R01).

### 1.3 Nguyên tắc

- REFINE **KHÔNG thay đổi** `dispute_risk_score` — DP04 data bất biến (AC12, TC: E11)
- `finalAlertLevel` chỉ tồn tại trong `dispute_risk_notification`
- 4 filters chạy tuần tự, short-circuit khi SKIP (AC5)
- In-app và email là 2 kênh độc lập (PO Q5)
- Cooldown 24h tuyệt đối — không gửi lại dù level thay đổi (PO Q6, AC2)

---

## 2. Data Layer

### 2.1 Entity mới: `DisputeRiskNotification`

Bảng `dispute_risk_notification` — lưu mỗi notification đã gửi (in-app). Dùng cho:
- Hiển thị notification trên frontend
- Cooldown check (Filter 2)
- Audit trail

```typescript
// entities/dispute-risk-notification.entity.ts
@Entity('dispute_risk_notification')
@Index(['shopId', 'orderId'])
@Index(['shopId', 'createdAt'])
export class DisputeRiskNotification {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @Column({ type: 'bigint' })
  orderId: number;

  @Column({ type: 'int' })
  shopId: number;

  @Column({ type: 'varchar', length: 255 })
  identifierId: string;

  @Column({ type: 'varchar', length: 15 })
  originalAlertLevel: string;     // alertLevel gốc từ DP04 matrix

  @Column({ type: 'varchar', length: 15 })
  finalAlertLevel: string;        // sau BOOST/SOFTEN

  @Column({ type: 'varchar', length: 10 })
  severity: string;               // critical / warning / info

  @Column({ type: 'varchar', length: 255 })
  title: string;                  // "High Risk Order — #1234"

  @Column({ type: 'text' })
  message: string;                // "Dispute risk score 75/100 — 5 signals triggered"

  @Column({ type: 'varchar', length: 255 })
  actionUrl: string;              // "/fraud-orders"

  @Column({ type: 'boolean', default: false })
  read: boolean;

  @Column({ type: 'boolean', default: false })
  emailSent: boolean;

  @Column({ type: 'varchar', length: 255, nullable: true })
  filtersApplied: string | null;  // "BOOST:blocklist" hoặc "SOFTEN:vip" hoặc null

  @Column({ type: 'int', unsigned: true })
  createdAt: number;              // unix timestamp
}
```

### 2.2 Migration cho `ShopDisputeSetting` — thêm 2 fields

```typescript
@Column({ type: 'boolean', default: true })
emailAlertEnabled: boolean;

@Column({ type: 'varchar', length: 15, default: 'EMAIL_IN_APP' })
emailAlertMinLevel: string;      // IN_APP | EMAIL_IN_APP | URGENT
```

Defaults: email ON, minLevel = EMAIL_IN_APP (AC4, AC10).

### 2.3 Không thay đổi

- `dispute_risk_score` — DP04 data bất biến
- `setting_rule` — chỉ query, không modify
- `dispute_records` — chỉ query check tồn tại

---

## 3. Service Logic

### 3.1 `DisputeRiskAlertService`

Đặt trong `DisputeRiskScoringModule` (cùng module với scoring — tightly coupled lifecycle).

#### Input interface:

```typescript
interface IProcessAlertInput {
  orderId: number;
  shopId: number;
  identifierId: string;
  alertLevel: string;           // từ DP04: NO_ALERT | IN_APP | EMAIL_IN_APP | URGENT
  customerEmail: string | null;
  numberOfOrders: number;
  orderName: string;
  amount: string;
  currency: string;
}
```

#### Dependencies inject:

```typescript
@InjectRepository(DisputeRiskNotification) notificationRepo
@InjectRepository(ShopDisputeSetting) settingRepo
@InjectRepository(DisputeRecord) disputeRecordRepo
@InjectRepository(Orders) ordersRepo
@InjectRepository(SettingRule) ruleRepo
AwsApiService awsApiService
@InjectRepository(UserSetting) userSettingRepo  // cho shop email
```

### 3.2 Alert level ordering

```typescript
const ALERT_ORDER: Record<string, number> = {
  NO_ALERT: 0,
  IN_APP: 1,
  EMAIL_IN_APP: 2,
  URGENT: 3,
};

function boostLevel(level: string): string {
  const order = ALERT_ORDER[level] ?? 0;
  const boosted = Math.min(order + 1, 3);
  return Object.keys(ALERT_ORDER).find(k => ALERT_ORDER[k] === boosted)!;
}

function softenLevel(level: string): string {
  const order = ALERT_ORDER[level] ?? 0;
  const softened = Math.max(order - 1, 0);
  return Object.keys(ALERT_ORDER).find(k => ALERT_ORDER[k] === softened)!;
}
```

### 3.3 processAlert() — pseudocode

```typescript
async processAlert(input: IProcessAlertInput): Promise<void> {
  const { orderId, shopId, identifierId, alertLevel } = input;

  // --- Early exit: NO_ALERT từ DP04 → không cần chạy filters ---
  if (alertLevel === 'NO_ALERT') return;

  // --- Filter 1: Order Status (AC1, TC: E01, E02) ---
  const order = await this.ordersRepo.findOne({ where: { id: orderId, shopId }, select: ['cancelledAt'] });
  if (order?.cancelledAt) {
    this.logger.debug(`Order ${orderId} cancelled — SKIP`);
    return;
  }
  const hasDispute = await this.disputeRecordRepo.count({ where: { orderId, identifierId } });
  if (hasDispute > 0) {
    this.logger.debug(`Order ${orderId} has dispute record — SKIP`);
    return;
  }

  // --- Filter 2: Cooldown 24h tuyệt đối (AC2, TC: E03, E04) ---
  const cooldownThreshold = Math.floor(Date.now() / 1000) - 86400; // 24h ago
  const recentNotification = await this.notificationRepo.findOne({
    where: { orderId, shopId },
    order: { createdAt: 'DESC' },
  });
  if (recentNotification && recentNotification.createdAt > cooldownThreshold) {
    this.logger.debug(`Order ${orderId} notified ${Date.now()/1000 - recentNotification.createdAt}s ago — SKIP (24h cooldown)`);
    return;
  }

  // --- Filter 3: Customer Context (AC3, TC: H05, H06, E05, E06, E07) ---
  let finalAlertLevel = alertLevel;
  let filtersApplied: string | null = null;

  // 3a: Blocklist BOOST (ưu tiên trước SOFTEN)
  if (input.customerEmail) {
    const blocklisted = await this.ruleRepo.count({
      where: {
        identifierId,
        criteria: 'email',
        priority: 'blacklist',
        ipAddress: input.customerEmail, // field dùng chung cho email
        isActive: true,
      },
    });
    if (blocklisted > 0) {
      finalAlertLevel = boostLevel(finalAlertLevel);
      filtersApplied = 'BOOST:blocklist';
    }
  }

  // 3b: VIP SOFTEN (chỉ nếu không bị BOOST)
  if (!filtersApplied && input.numberOfOrders >= 10) {
    finalAlertLevel = softenLevel(finalAlertLevel);
    filtersApplied = 'SOFTEN:vip';
  }

  // --- Check: finalAlertLevel == NO_ALERT → không gửi gì (TC: E06) ---
  if (finalAlertLevel === 'NO_ALERT') {
    this.logger.debug(`Order ${orderId} finalAlert=NO_ALERT after SOFTEN — no notification`);
    return;
  }

  // --- Filter 4: Notification Preferences (AC4, TC: E08, E09) ---
  const settings = await this.settingRepo.findOne({ where: { identifierId } });
  const emailEnabled = settings?.emailAlertEnabled ?? true;
  const minLevel = settings?.emailAlertMinLevel ?? 'EMAIL_IN_APP';
  const shouldSendEmail = emailEnabled && (ALERT_ORDER[finalAlertLevel] >= ALERT_ORDER[minLevel]);

  // --- Tạo in-app notification (AC6) ---
  const severity = this.mapSeverity(finalAlertLevel);
  const recommendation = this.getRecommendation(finalAlertLevel);
  const notification = this.notificationRepo.create({
    orderId, shopId, identifierId,
    originalAlertLevel: alertLevel,
    finalAlertLevel,
    severity,
    title: `${this.getLevelLabel(finalAlertLevel)} — ${input.orderName}`,
    message: `Dispute risk alert — ${recommendation}`,
    actionUrl: '/fraud-orders',
    read: false,
    emailSent: false,
    filtersApplied,
    createdAt: Math.floor(Date.now() / 1000),
  });
  const saved = await this.notificationRepo.save(notification);

  // --- Gửi email nếu đủ điều kiện (AC7, TC: H08, R02) ---
  if (shouldSendEmail) {
    try {
      await this.sendRiskAlertEmail(input, finalAlertLevel, recommendation, identifierId);
      await this.notificationRepo.update(saved.id, { emailSent: true });
    } catch (emailError) {
      this.logger.warn(`Email alert failed for order ${orderId}: ${emailError.message}`);
      // In-app đã tạo — email fail không rollback
    }
  }

  this.logger.log(`Alert processed: order=${orderId}, original=${alertLevel}, final=${finalAlertLevel}, email=${shouldSendEmail}, filter=${filtersApplied ?? 'none'}`);
}
```

### 3.4 Helper methods

```typescript
private mapSeverity(level: string): string {
  switch (level) {
    case 'URGENT': return 'critical';
    case 'EMAIL_IN_APP': return 'warning';
    case 'IN_APP': return 'info';
    default: return 'info';
  }
}

private getLevelLabel(level: string): string {
  switch (level) {
    case 'URGENT': return 'URGENT Order';
    case 'EMAIL_IN_APP': return 'High Risk Order';
    case 'IN_APP': return 'Medium Risk Order';
    default: return 'Risk Order';
  }
}

private getRecommendation(level: string): string {
  switch (level) {
    case 'URGENT':
      return 'Consider holding or canceling this order — if fulfilling, record packaging video and keep full tracking';
    case 'EMAIL_IN_APP':
      return 'Verify customer identity before fulfilling — check email, phone, and shipping address';
    case 'IN_APP':
      return 'Review the risk details in Blockify';
    default:
      return 'Review the risk details in Blockify';
  }
}
```

### 3.5 sendRiskAlertEmail()

```typescript
private async sendRiskAlertEmail(
  input: IProcessAlertInput,
  finalAlertLevel: string,
  recommendation: string,
  identifierId: string,
): Promise<void> {
  const shopInfo = await this.getShopInfo(identifierId);
  if (!shopInfo?.email) {
    this.logger.warn(`No email found for shop ${identifierId} — email alert skipped`);
    return;  // TC: R02
  }

  const appUrl = `https://${identifierId}/admin/apps/${process.env.SHOPIFY_APP_KEY}/fraud-orders`;
  const context = {
    businessName: shopInfo.businessName || identifierId,
    orderName: input.orderName,
    orderId: input.orderId,
    amount: input.amount,
    currency: input.currency,
    alertLevel: finalAlertLevel,
    levelLabel: this.getLevelLabel(finalAlertLevel),
    recommendation,
    appUrl,
    currentYear: new Date().getFullYear(),
  };

  const subjectPrefix = finalAlertLevel === 'URGENT' ? 'URGENT'
    : finalAlertLevel === 'EMAIL_IN_APP' ? 'HIGH RISK'
    : 'MEDIUM RISK';
  const subject = `Blockify: ${subjectPrefix} ${input.orderName} — Action Required`;

  const html = this.renderTemplate('dispute-risk-alert.mjml', context);

  await this.awsApiService.sendEmail({
    from: 'contact@omegatheme.com',
    name: 'Blockify',
    to: shopInfo.email,
    subject,
    htmlContent: html,
  });
}
```

`getShopInfo()` và `renderTemplate()` copy pattern từ `DisputeNotificationService`.

---

## 4. Email Template

### 4.1 `dispute-risk-alert.mjml`

Đặt tại `src/modules/dispute/templates/dispute-risk-alert.mjml`. Cấu trúc 3 phần theo AC7:

1. **Header**: Logo Blockify + alert level badge (màu theo severity) + order name + amount
2. **Body**: Gợi ý hành động chung (text từ `getRecommendation()`). **KHÔNG liệt kê signals** — tránh đối thủ biết logic.
3. **CTA**: Button "View Details in Blockify" → `appUrl`
4. **Footer**: "This is an automated alert from Blockify Dispute Protection" + unsubscribe note + copyright

### 4.2 Subject format

| finalAlertLevel | Subject |
|---|---|
| URGENT | `Blockify: URGENT Order #1234 — Action Required` |
| EMAIL_IN_APP | `Blockify: HIGH RISK Order #1234 — Action Required` |
| IN_APP | `Blockify: MEDIUM RISK Order #1234 — Action Required` |

Ngôn ngữ: tiếng Anh (PO Q4).

---

## 5. API Endpoints

### 5.1 Mở rộng GET/PUT `/disputes/settings`

Thêm 2 fields vào response và request body:

```typescript
// Response (GET)
{
  enabled: boolean,
  webhooksRegistered: boolean,
  // ... existing fields ...
  emailAlertEnabled: boolean,      // NEW
  emailAlertMinLevel: string,      // NEW
}

// Request body (PUT)
{
  enabled?: boolean,
  emailAlertEnabled?: boolean,     // NEW
  emailAlertMinLevel?: string,     // NEW — validate: IN_APP | EMAIL_IN_APP | URGENT
}
```

Validation: `emailAlertMinLevel` phải là 1 trong 3 giá trị hợp lệ (TC: R03).

### 5.2 API mới: GET `/disputes/risk-notifications`

```typescript
GET /disputes/risk-notifications?unreadOnly=true
Response: {
  notifications: DisputeRiskNotification[],
  unreadCount: number,
}
```

### 5.3 API mới: PUT `/disputes/risk-notifications/:id/read`

```typescript
PUT /disputes/risk-notifications/123/read
Response: { success: true }
```

Mark notification as read.

---

## 6. Frontend

### 6.1 Settings page — "Risk Alert Notifications" section

Thêm vào trang Settings dispute protection (đã có):

```
┌─────────────────────────────────────────────────────┐
│ Risk Alert Notifications                            │
│                                                     │
│ Email alerts     [Toggle: ON/OFF]                   │
│                                                     │
│ Minimum level    [Dropdown: EMAIL_IN_APP ▼]         │
│ for email        (chỉ hiện khi email ON)            │
│                  Options: IN_APP / EMAIL_IN_APP /   │
│                           URGENT                    │
│                                                     │
│ In-app notifications are always enabled for all     │
│ risk levels except NO_ALERT.                        │
└─────────────────────────────────────────────────────┘
```

Components: Polaris `Card`, `Toggle`, `Select`.

### 6.2 Fraud Orders page — notification banner

Thêm sau analytics section hiện có:

```
┌─────────────────────────────────────────────────────┐
│ ⚠ 3 unread risk alerts                    [View All]│
│                                                     │
│ 🔴 URGENT Order #1234 — 2 min ago          [Mark ✓]│
│    Consider holding or canceling this order         │
│                                                     │
│ 🟡 High Risk Order #1235 — 15 min ago      [Mark ✓]│
│    Verify customer identity before fulfilling       │
└─────────────────────────────────────────────────────┘
```

- Banner ẩn khi 0 unread notifications
- RTK Query endpoint `getDisputeRiskNotifications` + `markNotificationRead` mutation
- Badge count trên page header

---

## 7. TC Coverage Matrix

| TC ID | AC | Spec section | Covered |
|---|---|---|---|
| H01 | AC1-AC9 | 3.3 full flow | ✅ |
| H02 | AC5,AC7,AC8 | 3.3 + 3.4 mapSeverity | ✅ |
| H03 | AC4,AC5 | 3.3 Filter 4 + shouldSendEmail=false | ✅ |
| H04 | AC5 | 3.3 early exit NO_ALERT | ✅ |
| H05 | AC3a | 3.3 Filter 3a BOOST | ✅ |
| H06 | AC3b | 3.3 Filter 3b SOFTEN | ✅ |
| H07 | AC10 | 5.1 + 6.1 | ✅ |
| H08 | AC7 | 4.1 + 3.5 | ✅ |
| H09 | AC8 | 3.4 getRecommendation() | ✅ |
| H10 | AC9 | 1.2 hook try/catch | ✅ |
| E01 | AC1 | 3.3 Filter 1 cancelledAt | ✅ |
| E02 | AC1 | 3.3 Filter 1 disputeRecord | ✅ |
| E03 | AC2 | 3.3 Filter 2 cooldown active | ✅ |
| E04 | AC2 | 3.3 Filter 2 cooldown expired | ✅ |
| E05 | AC3 | 3.3 Filter 3 BOOST ưu tiên | ✅ |
| E06 | AC3b | 3.3 SOFTEN → NO_ALERT → return | ✅ |
| E07 | AC3a | 3.2 boostLevel() cap URGENT | ✅ |
| E08 | AC4 | 3.3 Filter 4 emailEnabled=false | ✅ |
| E09 | AC4 | 3.3 Filter 4 minLevel gate | ✅ |
| E10 | AC11 | 1.2 chỉ hook từ webhook | ✅ |
| E11 | AC12 | 1.3 + 3.3 không đổi dispute_risk_score | ✅ |
| R01 | AC9 | 1.2 hook try/catch | ✅ |
| R02 | AC7 | 3.5 shopInfo null check | ✅ |
| R03 | AC10 | 5.1 validation | ✅ |

**24/24 TC IDs covered.** Không có gap.

---

## 8. Files tạo mới / thay đổi

### Tạo mới:
| File | Mục đích |
|---|---|
| `risk-scoring/entities/dispute-risk-notification.entity.ts` | Entity bảng notification |
| `risk-scoring/dispute-risk-alert.service.ts` | Service REFINE 4 filters + notification |
| `risk-scoring/dispute-risk-alert.service.spec.ts` | Unit tests |
| `templates/dispute-risk-alert.mjml` | Email template |
| `risk-scoring/dto/dispute-notification-query.dto.ts` | DTO cho API query |
| Frontend: `DisputeRiskNotificationBanner/` | Banner component |
| Frontend: Settings section component | Toggle + Dropdown |

### Thay đổi:
| File | Thay đổi |
|---|---|
| `risk-scoring/dispute-risk-scoring.service.ts` | Inject AlertService, gọi processAlert() sau save |
| `risk-scoring/dispute-risk-scoring.module.ts` | Register entity + service + controller mới |
| `risk-scoring/dispute-risk.controller.ts` | Thêm GET notifications + PUT read endpoint |
| `entities/shop-dispute-setting.entity.ts` | Thêm 2 fields |
| `dispute.service.ts` | Extend getSettings/toggleSettings cho 2 fields mới |
| Frontend: `fraud-orders.api.ts` | Thêm RTK Query endpoints |
| Frontend: Settings page | Thêm section |
| Frontend: FraudOrdersPage | Thêm banner |
