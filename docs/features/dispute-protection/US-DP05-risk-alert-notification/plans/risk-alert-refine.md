# Risk Alert REFINE Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sp-subagent-driven-development (recommended) or sp-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng Bước 2 (REFINE) — 4 filters tuần tự lọc alert level từ DP04, gửi in-app notification + email cho merchant khi đơn hàng có rủi ro dispute.

**Architecture:** Service mới `DisputeRiskAlertService` trong `DisputeRiskScoringModule`. Hook vào `scoreOrder()` sau save. Entity mới `DisputeRiskNotification`. Mở rộng `ShopDisputeSetting` + settings API. Email template MJML. Frontend: settings section + notification banner.

**Tech Stack:** NestJS 11, TypeORM (MySQL), MJML + Handlebars (email), AWS SES (AwsApiService), React 18, Polaris v12, RTK Query

---

### Task 1: Entity DisputeRiskNotification + Migration

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/dispute-risk-notification.entity.ts`
- Modify: `blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/index.ts`

- [ ] **Step 1: Tạo entity DisputeRiskNotification**

```typescript
// entities/dispute-risk-notification.entity.ts
import { Entity, PrimaryGeneratedColumn, Column, Index } from 'typeorm';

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
  originalAlertLevel: string;

  @Column({ type: 'varchar', length: 15 })
  finalAlertLevel: string;

  @Column({ type: 'varchar', length: 10 })
  severity: string;

  @Column({ type: 'varchar', length: 255 })
  title: string;

  @Column({ type: 'text' })
  message: string;

  @Column({ type: 'varchar', length: 255 })
  actionUrl: string;

  @Column({ type: 'boolean', default: false })
  read: boolean;

  @Column({ type: 'boolean', default: false })
  emailSent: boolean;

  @Column({ type: 'varchar', length: 255, nullable: true })
  filtersApplied: string | null;

  @Column({ type: 'int', unsigned: true })
  createdAt: number;
}
```

- [ ] **Step 2: Thêm vào barrel export**

```typescript
// entities/index.ts — thêm dòng:
export { DisputeRiskNotification } from './dispute-risk-notification.entity';
```

- [ ] **Step 3: Thêm 2 fields vào ShopDisputeSetting**

Modify: `blockify-fraud/backend/src/modules/dispute/entities/shop-dispute-setting.entity.ts`

Thêm trước `@CreateDateColumn`:

```typescript
  @Column({ type: 'boolean', default: true })
  emailAlertEnabled: boolean;

  @Column({ type: 'varchar', length: 15, default: 'EMAIL_IN_APP' })
  emailAlertMinLevel: string;
```

- [ ] **Step 4: Generate migration**

Run: `cd blockify-fraud/backend && npm run build && npm run migration:generate -- -n AddDisputeRiskNotificationAndAlertSettings`
Expected: Migration file tạo thành công với CREATE TABLE `dispute_risk_notification` + ALTER TABLE `shop_dispute_settings` ADD 2 columns

- [ ] **Step 5: Review migration SQL**

Kiểm tra migration file:
- CREATE TABLE `dispute_risk_notification` với đúng columns + indexes
- ALTER TABLE `shop_dispute_settings` ADD `emailAlertEnabled` boolean DEFAULT true, ADD `emailAlertMinLevel` varchar(15) DEFAULT 'EMAIL_IN_APP'

- [ ] **Step 6: Verify build**

Run: `cd blockify-fraud/backend && npx tsc --noEmit --pretty 2>&1 | head -20`
Expected: No errors từ files mới

---

### Task 2: Alert Level Helpers + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/alert-level.helpers.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/alert-level.helpers.spec.ts`

- [ ] **Step 1: Viết tests cho boostLevel, softenLevel, mapSeverity, getLevelLabel, getRecommendation**

```typescript
// alert-level.helpers.spec.ts
import { ALERT_ORDER, boostLevel, softenLevel, mapSeverity, getLevelLabel, getRecommendation } from './alert-level.helpers';

describe('Alert Level Helpers', () => {
  describe('boostLevel', () => {
    it('IN_APP → EMAIL_IN_APP', () => expect(boostLevel('IN_APP')).toBe('EMAIL_IN_APP'));
    it('EMAIL_IN_APP → URGENT', () => expect(boostLevel('EMAIL_IN_APP')).toBe('URGENT'));
    it('URGENT → URGENT (cap)', () => expect(boostLevel('URGENT')).toBe('URGENT')); // TC: E07
    it('NO_ALERT → IN_APP', () => expect(boostLevel('NO_ALERT')).toBe('IN_APP'));
  });

  describe('softenLevel', () => {
    it('URGENT → EMAIL_IN_APP', () => expect(softenLevel('URGENT')).toBe('EMAIL_IN_APP'));
    it('EMAIL_IN_APP → IN_APP', () => expect(softenLevel('EMAIL_IN_APP')).toBe('IN_APP'));
    it('IN_APP → NO_ALERT', () => expect(softenLevel('IN_APP')).toBe('NO_ALERT')); // TC: E06
    it('NO_ALERT → NO_ALERT (floor)', () => expect(softenLevel('NO_ALERT')).toBe('NO_ALERT'));
  });

  describe('mapSeverity', () => {
    it('URGENT → critical', () => expect(mapSeverity('URGENT')).toBe('critical'));
    it('EMAIL_IN_APP → warning', () => expect(mapSeverity('EMAIL_IN_APP')).toBe('warning'));
    it('IN_APP → info', () => expect(mapSeverity('IN_APP')).toBe('info'));
  });

  describe('getLevelLabel', () => {
    it('URGENT → URGENT Order', () => expect(getLevelLabel('URGENT')).toBe('URGENT Order'));
    it('EMAIL_IN_APP → High Risk Order', () => expect(getLevelLabel('EMAIL_IN_APP')).toBe('High Risk Order'));
    it('IN_APP → Medium Risk Order', () => expect(getLevelLabel('IN_APP')).toBe('Medium Risk Order'));
  });

  describe('getRecommendation', () => {
    it('URGENT contains cancel', () => expect(getRecommendation('URGENT')).toContain('canceling'));
    it('EMAIL_IN_APP contains verify', () => expect(getRecommendation('EMAIL_IN_APP')).toContain('Verify'));
    it('IN_APP contains review', () => expect(getRecommendation('IN_APP')).toContain('Review'));
  });

  describe('ALERT_ORDER comparison', () => {
    it('URGENT > EMAIL_IN_APP', () => expect(ALERT_ORDER['URGENT']).toBeGreaterThan(ALERT_ORDER['EMAIL_IN_APP']));
    it('EMAIL_IN_APP > IN_APP', () => expect(ALERT_ORDER['EMAIL_IN_APP']).toBeGreaterThan(ALERT_ORDER['IN_APP']));
    it('IN_APP > NO_ALERT', () => expect(ALERT_ORDER['IN_APP']).toBeGreaterThan(ALERT_ORDER['NO_ALERT']));
  });
});
```

- [ ] **Step 2: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="alert-level.helpers.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL — module not found

- [ ] **Step 3: Implement helpers**

```typescript
// alert-level.helpers.ts
export const ALERT_ORDER: Record<string, number> = {
  NO_ALERT: 0,
  IN_APP: 1,
  EMAIL_IN_APP: 2,
  URGENT: 3,
};

const ORDER_TO_LEVEL = Object.fromEntries(Object.entries(ALERT_ORDER).map(([k, v]) => [v, k]));

export function boostLevel(level: string): string {
  const order = ALERT_ORDER[level] ?? 0;
  return ORDER_TO_LEVEL[Math.min(order + 1, 3)];
}

export function softenLevel(level: string): string {
  const order = ALERT_ORDER[level] ?? 0;
  return ORDER_TO_LEVEL[Math.max(order - 1, 0)];
}

export function mapSeverity(level: string): string {
  switch (level) {
    case 'URGENT': return 'critical';
    case 'EMAIL_IN_APP': return 'warning';
    case 'IN_APP': return 'info';
    default: return 'info';
  }
}

export function getLevelLabel(level: string): string {
  switch (level) {
    case 'URGENT': return 'URGENT Order';
    case 'EMAIL_IN_APP': return 'High Risk Order';
    case 'IN_APP': return 'Medium Risk Order';
    default: return 'Risk Order';
  }
}

export function getRecommendation(level: string): string {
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

- [ ] **Step 4: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="alert-level.helpers.spec" --no-coverage`
Expected: All tests PASS

---

### Task 3: DisputeRiskAlertService + Tests

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-alert.service.ts`
- Test: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-alert.service.spec.ts`

- [ ] **Step 1: Tạo interface IProcessAlertInput**

Thêm vào đầu file service (hoặc file riêng nếu muốn):

```typescript
export interface IProcessAlertInput {
  orderId: number;
  shopId: number;
  identifierId: string;
  alertLevel: string;
  customerEmail: string | null;
  numberOfOrders: number;
  orderName: string;
  amount: string;
  currency: string;
}
```

- [ ] **Step 2: Viết test cases cho processAlert()**

```typescript
// dispute-risk-alert.service.spec.ts
import { Test } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { DisputeRiskAlertService, IProcessAlertInput } from './dispute-risk-alert.service';
import { DisputeRiskNotification } from './entities/dispute-risk-notification.entity';
import { ShopDisputeSetting } from '../entities/shop-dispute-setting.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { Orders } from 'src/modules/order/entities/orders.entity';

const BASE_INPUT: IProcessAlertInput = {
  orderId: 100, shopId: 1, identifierId: 'test.myshopify.com',
  alertLevel: 'EMAIL_IN_APP', customerEmail: 'customer@test.com',
  numberOfOrders: 3, orderName: '#1001', amount: '99.99', currency: 'USD',
};

describe('DisputeRiskAlertService', () => {
  let service: DisputeRiskAlertService;
  let mockNotificationRepo: any;
  let mockSettingRepo: any;
  let mockDisputeRecordRepo: any;
  let mockOrdersRepo: any;
  let mockRuleRepo: any;
  let mockAwsApiService: any;
  let mockUserSettingRepo: any;

  beforeEach(async () => {
    mockNotificationRepo = {
      findOne: jest.fn().mockResolvedValue(null),
      create: jest.fn((d) => d),
      save: jest.fn((d) => ({ ...d, id: 1 })),
      update: jest.fn(),
    };
    mockSettingRepo = {
      findOne: jest.fn().mockResolvedValue({ emailAlertEnabled: true, emailAlertMinLevel: 'EMAIL_IN_APP' }),
    };
    mockDisputeRecordRepo = { count: jest.fn().mockResolvedValue(0) };
    mockOrdersRepo = { findOne: jest.fn().mockResolvedValue({ cancelledAt: null }) };
    mockRuleRepo = { count: jest.fn().mockResolvedValue(0) };
    mockAwsApiService = { sendEmail: jest.fn().mockResolvedValue({}) };
    mockUserSettingRepo = {
      findOne: jest.fn().mockResolvedValue({
        shopInfo: JSON.stringify({ email: 'owner@shop.com', name: 'Test Shop' }),
      }),
    };

    const module = await Test.createTestingModule({
      providers: [
        DisputeRiskAlertService,
        { provide: getRepositoryToken(DisputeRiskNotification), useValue: mockNotificationRepo },
        { provide: getRepositoryToken(ShopDisputeSetting), useValue: mockSettingRepo },
        { provide: getRepositoryToken(DisputeRecord), useValue: mockDisputeRecordRepo },
        { provide: getRepositoryToken(Orders), useValue: mockOrdersRepo },
        { provide: 'SettingRuleRepository', useValue: mockRuleRepo },
        { provide: 'AwsApiService', useValue: mockAwsApiService },
        { provide: 'UserSettingRepository', useValue: mockUserSettingRepo },
      ],
    }).compile();

    service = module.get(DisputeRiskAlertService);
  });

  // TC-H01: Full flow — EMAIL_IN_APP → in-app + email
  it('should create notification and send email for EMAIL_IN_APP', async () => {
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).toHaveBeenCalledWith(
      expect.objectContaining({ finalAlertLevel: 'EMAIL_IN_APP', emailSent: false }),
    );
    expect(mockAwsApiService.sendEmail).toHaveBeenCalled();
    expect(mockNotificationRepo.update).toHaveBeenCalledWith(1, { emailSent: true });
  });

  // TC-H03: IN_APP → in-app only, no email
  it('should create notification but NOT send email for IN_APP', async () => {
    await service.processAlert({ ...BASE_INPUT, alertLevel: 'IN_APP' });
    expect(mockNotificationRepo.save).toHaveBeenCalled();
    expect(mockAwsApiService.sendEmail).not.toHaveBeenCalled();
  });

  // TC-H04: NO_ALERT → nothing
  it('should do nothing for NO_ALERT', async () => {
    await service.processAlert({ ...BASE_INPUT, alertLevel: 'NO_ALERT' });
    expect(mockNotificationRepo.save).not.toHaveBeenCalled();
    expect(mockAwsApiService.sendEmail).not.toHaveBeenCalled();
  });

  // TC-E01: cancelled order → SKIP
  it('should SKIP when order is cancelled', async () => {
    mockOrdersRepo.findOne.mockResolvedValue({ cancelledAt: new Date() });
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).not.toHaveBeenCalled();
  });

  // TC-E02: existing dispute → SKIP
  it('should SKIP when order has dispute record', async () => {
    mockDisputeRecordRepo.count.mockResolvedValue(1);
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).not.toHaveBeenCalled();
  });

  // TC-E03: cooldown active → SKIP
  it('should SKIP when notification sent within 24h', async () => {
    mockNotificationRepo.findOne.mockResolvedValue({ createdAt: Math.floor(Date.now() / 1000) - 3600 }); // 1h ago
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).not.toHaveBeenCalled();
  });

  // TC-E04: cooldown expired → allow
  it('should allow when cooldown expired (>24h)', async () => {
    mockNotificationRepo.findOne.mockResolvedValue({ createdAt: Math.floor(Date.now() / 1000) - 90000 }); // 25h ago
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).toHaveBeenCalled();
  });

  // TC-H05: BOOST — blocklist email
  it('should BOOST alert level when customer in blocklist', async () => {
    mockRuleRepo.count.mockResolvedValue(1); // blocklisted
    await service.processAlert({ ...BASE_INPUT, alertLevel: 'IN_APP' });
    expect(mockNotificationRepo.save).toHaveBeenCalledWith(
      expect.objectContaining({ finalAlertLevel: 'EMAIL_IN_APP', filtersApplied: 'BOOST:blocklist' }),
    );
  });

  // TC-H06: SOFTEN — VIP customer
  it('should SOFTEN alert level for VIP customer', async () => {
    await service.processAlert({ ...BASE_INPUT, alertLevel: 'URGENT', numberOfOrders: 15 });
    expect(mockNotificationRepo.save).toHaveBeenCalledWith(
      expect.objectContaining({ finalAlertLevel: 'EMAIL_IN_APP', filtersApplied: 'SOFTEN:vip' }),
    );
  });

  // TC-E05: blocklist + VIP → BOOST wins
  it('should BOOST when customer is both blocklisted and VIP', async () => {
    mockRuleRepo.count.mockResolvedValue(1);
    await service.processAlert({ ...BASE_INPUT, alertLevel: 'IN_APP', numberOfOrders: 15 });
    expect(mockNotificationRepo.save).toHaveBeenCalledWith(
      expect.objectContaining({ finalAlertLevel: 'EMAIL_IN_APP', filtersApplied: 'BOOST:blocklist' }),
    );
  });

  // TC-E06: SOFTEN IN_APP → NO_ALERT → no notification
  it('should not notify when SOFTEN results in NO_ALERT', async () => {
    await service.processAlert({ ...BASE_INPUT, alertLevel: 'IN_APP', numberOfOrders: 15 });
    expect(mockNotificationRepo.save).not.toHaveBeenCalled();
  });

  // TC-E08: emailAlertEnabled=false → in-app only
  it('should skip email when emailAlertEnabled is false', async () => {
    mockSettingRepo.findOne.mockResolvedValue({ emailAlertEnabled: false, emailAlertMinLevel: 'EMAIL_IN_APP' });
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).toHaveBeenCalled();
    expect(mockAwsApiService.sendEmail).not.toHaveBeenCalled();
  });

  // TC-E09: minLevel=URGENT, alert=EMAIL_IN_APP → no email
  it('should skip email when alert below minLevel', async () => {
    mockSettingRepo.findOne.mockResolvedValue({ emailAlertEnabled: true, emailAlertMinLevel: 'URGENT' });
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).toHaveBeenCalled();
    expect(mockAwsApiService.sendEmail).not.toHaveBeenCalled();
  });

  // TC-R02: shop email null → email skip, in-app still created
  it('should skip email but create in-app when shop has no email', async () => {
    mockUserSettingRepo.findOne.mockResolvedValue({ shopInfo: JSON.stringify({}) });
    await service.processAlert(BASE_INPUT);
    expect(mockNotificationRepo.save).toHaveBeenCalled();
    expect(mockAwsApiService.sendEmail).not.toHaveBeenCalled();
  });

  // TC-E11: dispute_risk_score unchanged
  it('should not touch dispute_risk_score table', async () => {
    await service.processAlert(BASE_INPUT);
    // Verify no interaction with scoreRepo (not injected in this service)
    expect(mockNotificationRepo.save).toHaveBeenCalledWith(
      expect.objectContaining({ originalAlertLevel: 'EMAIL_IN_APP' }),
    );
  });
});
```

- [ ] **Step 3: Run test — xác nhận FAIL**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="dispute-risk-alert.service.spec" --no-coverage 2>&1 | tail -5`
Expected: FAIL — module not found

- [ ] **Step 4: Implement DisputeRiskAlertService**

```typescript
// dispute-risk-alert.service.ts
import { Injectable, Logger, Inject } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { DisputeRiskNotification } from './entities/dispute-risk-notification.entity';
import { ShopDisputeSetting } from '../entities/shop-dispute-setting.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { Orders } from 'src/modules/order/entities/orders.entity';
import { AwsApiService } from 'src/share/api/services/aws-api.service';
import { UserSetting } from 'src/modules/user/entities/user-setting.entity';
import { ALERT_ORDER, boostLevel, softenLevel, mapSeverity, getLevelLabel, getRecommendation } from './alert-level.helpers';
import * as fs from 'fs';
import * as path from 'path';
import * as mjml2html from 'mjml';
import * as Handlebars from 'handlebars';

export interface IProcessAlertInput {
  orderId: number;
  shopId: number;
  identifierId: string;
  alertLevel: string;
  customerEmail: string | null;
  numberOfOrders: number;
  orderName: string;
  amount: string;
  currency: string;
}

const COOLDOWN_SECONDS = 86400; // 24h

@Injectable()
export class DisputeRiskAlertService {
  private readonly logger = new Logger(DisputeRiskAlertService.name);
  private readonly templateDir = path.join(__dirname, '..', 'templates');

  constructor(
    @InjectRepository(DisputeRiskNotification)
    private readonly notificationRepo: Repository<DisputeRiskNotification>,
    @InjectRepository(ShopDisputeSetting)
    private readonly settingRepo: Repository<ShopDisputeSetting>,
    @InjectRepository(DisputeRecord)
    private readonly disputeRecordRepo: Repository<DisputeRecord>,
    @InjectRepository(Orders)
    private readonly ordersRepo: Repository<Orders>,
    @InjectRepository(UserSetting)
    private readonly userSettingRepo: Repository<UserSetting>,
    private readonly awsApiService: AwsApiService,
    @Inject('SettingRuleRepository')
    private readonly ruleRepo: Repository<any>,
  ) {}

  async processAlert(input: IProcessAlertInput): Promise<void> {
    const { orderId, shopId, identifierId, alertLevel } = input;

    if (alertLevel === 'NO_ALERT') return;

    // Filter 1: Order Status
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

    // Filter 2: Cooldown 24h
    const cooldownThreshold = Math.floor(Date.now() / 1000) - COOLDOWN_SECONDS;
    const recentNotification = await this.notificationRepo.findOne({
      where: { orderId, shopId },
      order: { createdAt: 'DESC' },
    });
    if (recentNotification && recentNotification.createdAt > cooldownThreshold) {
      this.logger.debug(`Order ${orderId} cooldown active — SKIP`);
      return;
    }

    // Filter 3: Customer Context
    let finalAlertLevel = alertLevel;
    let filtersApplied: string | null = null;

    if (input.customerEmail) {
      const blocklisted = await this.ruleRepo.count({
        where: { identifierId, criteria: 'email', priority: 'blacklist', ipAddress: input.customerEmail, isActive: true },
      });
      if (blocklisted > 0) {
        finalAlertLevel = boostLevel(finalAlertLevel);
        filtersApplied = 'BOOST:blocklist';
      }
    }

    if (!filtersApplied && input.numberOfOrders >= 10) {
      finalAlertLevel = softenLevel(finalAlertLevel);
      filtersApplied = 'SOFTEN:vip';
    }

    if (finalAlertLevel === 'NO_ALERT') {
      this.logger.debug(`Order ${orderId} finalAlert=NO_ALERT after SOFTEN — no notification`);
      return;
    }

    // Filter 4: Notification Preferences
    const settings = await this.settingRepo.findOne({ where: { identifierId } });
    const emailEnabled = settings?.emailAlertEnabled ?? true;
    const minLevel = settings?.emailAlertMinLevel ?? 'EMAIL_IN_APP';
    const shouldSendEmail = emailEnabled && (ALERT_ORDER[finalAlertLevel] >= ALERT_ORDER[minLevel]);

    // Create in-app notification
    const severity = mapSeverity(finalAlertLevel);
    const recommendation = getRecommendation(finalAlertLevel);
    const notification = this.notificationRepo.create({
      orderId, shopId, identifierId,
      originalAlertLevel: alertLevel,
      finalAlertLevel,
      severity,
      title: `${getLevelLabel(finalAlertLevel)} — ${input.orderName}`,
      message: `Dispute risk alert — ${recommendation}`,
      actionUrl: '/fraud-orders',
      read: false,
      emailSent: false,
      filtersApplied,
      createdAt: Math.floor(Date.now() / 1000),
    });
    const saved = await this.notificationRepo.save(notification);

    // Send email
    if (shouldSendEmail) {
      try {
        await this.sendRiskAlertEmail(input, finalAlertLevel, recommendation, identifierId);
        await this.notificationRepo.update(saved.id, { emailSent: true });
      } catch (emailError) {
        this.logger.warn(`Email alert failed for order ${orderId}: ${emailError.message}`);
      }
    }

    this.logger.log(`Alert: order=${orderId}, original=${alertLevel}, final=${finalAlertLevel}, email=${shouldSendEmail}, filter=${filtersApplied ?? 'none'}`);
  }

  private async sendRiskAlertEmail(
    input: IProcessAlertInput, finalAlertLevel: string, recommendation: string, identifierId: string,
  ): Promise<void> {
    const shopInfo = await this.getShopInfo(identifierId);
    if (!shopInfo?.email) {
      this.logger.warn(`No email found for shop ${identifierId} — email alert skipped`);
      return;
    }

    const appUrl = `https://${identifierId}/admin/apps/${process.env.SHOPIFY_APP_KEY}/fraud-orders`;
    const subjectPrefix = finalAlertLevel === 'URGENT' ? 'URGENT'
      : finalAlertLevel === 'EMAIL_IN_APP' ? 'HIGH RISK' : 'MEDIUM RISK';

    const context = {
      businessName: shopInfo.businessName || identifierId,
      orderName: input.orderName, orderId: input.orderId,
      amount: input.amount, currency: input.currency,
      alertLevel: finalAlertLevel, levelLabel: getLevelLabel(finalAlertLevel),
      recommendation, appUrl, currentYear: new Date().getFullYear(),
    };

    const html = this.renderTemplate('dispute-risk-alert.mjml', context);

    await this.awsApiService.sendEmail({
      from: 'contact@omegatheme.com',
      name: 'Blockify',
      to: shopInfo.email,
      subject: `Blockify: ${subjectPrefix} ${input.orderName} — Action Required`,
      htmlContent: html,
    });
  }

  private renderTemplate(templateName: string, context: any): string {
    const mjmlPath = path.join(this.templateDir, templateName);
    const mjmlContent = fs.readFileSync(mjmlPath, 'utf-8');
    const { html } = mjml2html(mjmlContent);
    const template = Handlebars.compile(html);
    return template(context);
  }

  private async getShopInfo(identifierId: string): Promise<{ email: string; businessName: string } | null> {
    const user = await this.userSettingRepo.findOne({ where: { identifierId } });
    if (!user) return null;
    let email: string | undefined;
    let businessName = '';
    if (user.shopInfo) {
      try {
        const data = JSON.parse(user.shopInfo);
        email = data.email || data.customer_email;
        businessName = data.name || data.shop_owner || '';
      } catch { /* ignore */ }
    }
    return email ? { email, businessName } : null;
  }
}
```

Lưu ý: Inject `SettingRuleRepository` sẽ cần được resolve trong module. Xem Task 5 cho chi tiết.

- [ ] **Step 5: Run test — xác nhận PASS**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="dispute-risk-alert.service.spec" --no-coverage`
Expected: All tests PASS

---

### Task 4: Email Template MJML

**Files:**
- Create: `blockify-fraud/backend/src/modules/dispute/templates/dispute-risk-alert.mjml`

- [ ] **Step 1: Tạo MJML template**

Tạo file `dispute-risk-alert.mjml` theo cấu trúc tương tự `dispute-chargeback-instant.mjml`:

```xml
<mjml>
  <mj-head>
    <mj-title>Blockify: Risk Alert</mj-title>
    <mj-font name="Roboto" href="https://fonts.googleapis.com/css?family=Roboto:300,500"></mj-font>
    <mj-attributes>
      <mj-all font-family="Roboto, Helvetica, sans-serif"></mj-all>
      <mj-text font-weight="300" font-size="16px" color="#333333" line-height="24px"></mj-text>
      <mj-section padding="0px"></mj-section>
    </mj-attributes>
  </mj-head>
  <mj-body>
    <!-- Header -->
    <mj-section background-color="{{#if (eq alertLevel 'URGENT')}}#C62828{{else}}#E65100{{/if}}" padding="20px 0">
      <mj-column width="100%">
        <mj-text align="center" color="#FFFFFF" font-size="22px" font-weight="500">
          {{levelLabel}}
        </mj-text>
      </mj-column>
    </mj-section>

    <!-- Logo -->
    <mj-section padding="20px 0 0 0">
      <mj-column width="50%">
        <mj-image href="https://apps.shopify.com/blockify" src="https://megamind-assets.s3.us-west-1.amazonaws.com/blockify/blockify_logo_with_name.png"></mj-image>
      </mj-column>
    </mj-section>

    <mj-section><mj-column width="100%"><mj-divider border-width="1px" border-color="#E0E0E0"></mj-divider></mj-column></mj-section>

    <!-- Greeting -->
    <mj-section padding="10px 20px">
      <mj-column width="100%">
        <mj-text>
          <p>Hello {{businessName}},</p>
          <p>A <strong>{{levelLabel}}</strong> has been detected in your store that may lead to a dispute or chargeback.</p>
        </mj-text>
      </mj-column>
    </mj-section>

    <!-- Order Info -->
    <mj-section padding="0 20px">
      <mj-column width="100%">
        <mj-table>
          <tr style="background-color:#FFF3E0; text-align:left;">
            <th style="padding:10px;">Field</th>
            <th style="padding:10px;">Details</th>
          </tr>
          <tr><td style="padding:8px;">Order</td><td style="padding:8px;">{{orderName}}</td></tr>
          <tr><td style="padding:8px;">Amount</td><td style="padding:8px;">{{amount}} {{currency}}</td></tr>
          <tr><td style="padding:8px;">Risk Level</td><td style="padding:8px;">{{levelLabel}}</td></tr>
        </mj-table>
      </mj-column>
    </mj-section>

    <!-- Recommendation -->
    <mj-section padding="10px 20px">
      <mj-column width="100%">
        <mj-text font-weight="500" font-size="17px">Recommended Action</mj-text>
        <mj-text>{{recommendation}}</mj-text>
      </mj-column>
    </mj-section>

    <!-- CTA -->
    <mj-section padding="10px 20px 30px 20px">
      <mj-column width="100%">
        <mj-button href="{{appUrl}}" background-color="#5C6AC4" border-radius="4px" font-size="16px" inner-padding="12px 30px">
          View Details in Blockify
        </mj-button>
      </mj-column>
    </mj-section>

    <!-- Footer -->
    <mj-section padding="10px 20px" background-color="#F5F5F5">
      <mj-column width="100%">
        <mj-text font-size="12px" color="#999999" align="center">
          This is an automated alert from Blockify Dispute Protection.<br/>
          You can manage alert preferences in Settings > Risk Alert Notifications.<br/>
          &copy; {{currentYear}} Blockify by Starter Kit
        </mj-text>
      </mj-column>
    </mj-section>
  </mj-body>
</mjml>
```

Lưu ý: Handlebars helper `eq` đã được register trong `DisputeNotificationService` constructor. Nếu `DisputeRiskAlertService` dùng riêng thì cũng cần register.

- [ ] **Step 2: Verify template renders**

Run: `cd blockify-fraud/backend && node -e "const mjml = require('mjml'); const fs = require('fs'); const r = mjml(fs.readFileSync('src/modules/dispute/templates/dispute-risk-alert.mjml','utf-8')); console.log(r.errors.length ? r.errors : 'OK')"`
Expected: OK (hoặc empty errors)

---

### Task 5: Module Registration + Hook vào scoreOrder()

**Files:**
- Modify: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-scoring.module.ts`
- Modify: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-scoring.service.ts`

- [ ] **Step 1: Cập nhật DisputeRiskScoringModule**

```typescript
// dispute-risk-scoring.module.ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { DisputeRiskScoringService } from './dispute-risk-scoring.service';
import { DisputeRiskAlertService } from './dispute-risk-alert.service';
import { DisputeRiskScore } from './entities/dispute-risk-score.entity';
import { DisputeTriggeredSignal } from './entities/dispute-triggered-signal.entity';
import { DisputeShopifyRiskFact } from './entities/dispute-shopify-risk-fact.entity';
import { DisputeRiskNotification } from './entities/dispute-risk-notification.entity';
import { DisputeRecord } from '../entities/dispute-record.entity';
import { ShopDisputeSetting } from '../entities/shop-dispute-setting.entity';
import { Orders } from 'src/modules/order/entities/orders.entity';
import { UserSetting } from 'src/modules/user/entities/user-setting.entity';
import { SettingRule } from 'src/modules/setting/entities/setting-rule.entity';
import { DisputeRiskController } from './dispute-risk.controller';

@Module({
  imports: [
    TypeOrmModule.forFeature([
      DisputeRiskScore,
      DisputeTriggeredSignal,
      DisputeShopifyRiskFact,
      DisputeRiskNotification,
      DisputeRecord,
      ShopDisputeSetting,
      Orders,
      UserSetting,
      SettingRule,
    ]),
  ],
  controllers: [DisputeRiskController],
  providers: [
    DisputeRiskScoringService,
    DisputeRiskAlertService,
    {
      provide: 'SettingRuleRepository',
      useFactory: (repo) => repo,
      inject: [{ token: TypeOrmModule.forFeature([SettingRule]), optional: false } as any],
    },
  ],
  exports: [DisputeRiskScoringService, DisputeRiskAlertService],
})
export class DisputeRiskScoringModule {}
```

Lưu ý: `SettingRuleRepository` provider cần dùng `@InjectRepository(SettingRule)` trực tiếp trong service thay vì custom provider. Thay thế approach: inject `@InjectRepository(SettingRule)` trực tiếp trong `DisputeRiskAlertService` (TypeORM repo tự resolve nếu entity nằm trong `TypeOrmModule.forFeature`). Cập nhật service constructor:

```typescript
// Trong DisputeRiskAlertService — thay thế @Inject('SettingRuleRepository') bằng:
@InjectRepository(SettingRule)
private readonly ruleRepo: Repository<SettingRule>,
```

Và xóa custom provider `SettingRuleRepository` khỏi module.

- [ ] **Step 2: Hook processAlert() vào scoreOrder()**

Modify: `dispute-risk-scoring.service.ts`

Thêm import + inject:
```typescript
import { DisputeRiskAlertService } from './dispute-risk-alert.service';

// Trong constructor, thêm:
private readonly alertService: DisputeRiskAlertService,
```

Thêm sau line 133 (logger.log), trước `} catch`:
```typescript
      this.logger.log(`Scored order ${orderId}: score=${score}, level=${blockifyLevel}, alert=${alertLevel}`);

      // DP05: REFINE — 4 filters → notification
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

- [ ] **Step 3: Verify build + existing tests pass**

Run: `cd blockify-fraud/backend && npx tsc --noEmit --pretty 2>&1 | head -20`
Expected: No errors

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="dispute/risk-scoring" --no-coverage 2>&1 | grep -E "^(PASS|FAIL|Tests:)"`
Expected: All PASS, no regressions

---

### Task 6: API Endpoints — Notifications + Settings Extension

**Files:**
- Modify: `blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk.controller.ts`
- Modify: `blockify-fraud/backend/src/modules/dispute/dispute.service.ts`
- Modify: `blockify-fraud/backend/src/modules/dispute/dto/dispute.dto.ts`

- [ ] **Step 1: Thêm notification endpoints vào DisputeRiskController**

```typescript
// dispute-risk.controller.ts — thêm imports:
import { Controller, Get, Put, Param, Query, UseGuards } from '@nestjs/common';
import { DisputeRiskNotification } from './entities/dispute-risk-notification.entity';
import { MoreThan } from 'typeorm';

// Thêm inject trong constructor:
@InjectRepository(DisputeRiskNotification)
private readonly notificationRepo: Repository<DisputeRiskNotification>,

// Thêm 2 endpoints:

@Get('dispute-risk-notifications')
@ApiOperation({ summary: 'Lấy danh sách risk alert notifications cho shop' })
async getRiskNotifications(
  @Query('shop') shopId: number,
  @Query('unreadOnly') unreadOnly?: string,
) {
  const where: any = { shopId };
  if (unreadOnly === 'true') where.read = false;

  const [notifications, unreadCount] = await Promise.all([
    this.notificationRepo.find({ where, order: { createdAt: 'DESC' }, take: 50 }),
    this.notificationRepo.count({ where: { shopId, read: false } }),
  ]);

  return { notifications, unreadCount };
}

@Put('dispute-risk-notifications/:id/read')
@ApiOperation({ summary: 'Đánh dấu notification đã đọc' })
async markNotificationRead(@Param('id') id: number) {
  await this.notificationRepo.update(id, { read: true });
  return { success: true };
}
```

- [ ] **Step 2: Mở rộng settings trong DisputeService**

Modify `dispute.service.ts` — trong `getSettings()`, thêm vào return object:

```typescript
// Sau policies: { ... },
emailAlertEnabled: setting.emailAlertEnabled ?? true,
emailAlertMinLevel: setting.emailAlertMinLevel ?? 'EMAIL_IN_APP',
```

Modify `toggleSettings()` — thêm xử lý 2 fields mới:

```typescript
// Sau setting.enabled = dto.enabled; thêm:
if (dto.emailAlertEnabled !== undefined) {
  setting.emailAlertEnabled = dto.emailAlertEnabled;
}
if (dto.emailAlertMinLevel !== undefined) {
  const validLevels = ['IN_APP', 'EMAIL_IN_APP', 'URGENT'];
  if (!validLevels.includes(dto.emailAlertMinLevel)) {
    throw new BadRequestException(`Invalid emailAlertMinLevel: ${dto.emailAlertMinLevel}. Must be one of: ${validLevels.join(', ')}`);
  }
  setting.emailAlertMinLevel = dto.emailAlertMinLevel;
}
```

- [ ] **Step 3: Mở rộng DTO**

Modify `dto/dispute.dto.ts` — thêm fields vào `ToggleDisputeSettingsDto`:

```typescript
@IsOptional()
@IsBoolean()
emailAlertEnabled?: boolean;

@IsOptional()
@IsString()
emailAlertMinLevel?: string;
```

- [ ] **Step 4: Cập nhật interface IDisputeSettingsResponse**

Modify `types/dispute.interface.ts` — thêm 2 fields vào interface:

```typescript
emailAlertEnabled: boolean;
emailAlertMinLevel: string;
```

- [ ] **Step 5: Verify build**

Run: `cd blockify-fraud/backend && npx tsc --noEmit --pretty 2>&1 | head -20`
Expected: No errors

---

### Task 7: Frontend Types + RTK Query Endpoints

**Files:**
- Create: `blockify-fraud/frontend/src/features/fraud-orders/model/dispute-notification.types.ts`
- Modify: `blockify-fraud/frontend/src/features/fraud-orders/api/fraud-orders.api.ts`
- Modify: `blockify-fraud/frontend/src/features/fraud-orders/index.ts`

- [ ] **Step 1: Tạo types**

```typescript
// model/dispute-notification.types.ts
export interface DisputeRiskNotificationItem {
  id: number;
  orderId: number;
  originalAlertLevel: string;
  finalAlertLevel: string;
  severity: string;
  title: string;
  message: string;
  actionUrl: string;
  read: boolean;
  emailSent: boolean;
  filtersApplied: string | null;
  createdAt: number;
}

export interface DisputeRiskNotificationsResponse {
  notifications: DisputeRiskNotificationItem[];
  unreadCount: number;
}
```

- [ ] **Step 2: Thêm RTK Query endpoints**

Modify `fraud-orders.api.ts` — thêm import:
```typescript
import type { DisputeRiskNotificationsResponse } from '../model/dispute-notification.types';
```

Thêm 2 endpoints trong queries section:
```typescript
getDisputeRiskNotifications: builder.query<DisputeRiskNotificationsResponse, { unreadOnly?: boolean }>({
  query: ({ unreadOnly }) => ({
    url: 'order/dispute-risk-notifications',
    method: 'GET',
    params: { ...apiRequestParams, unreadOnly: unreadOnly ? 'true' : undefined },
  }),
  providesTags: [{ type: TAGS.DISPUTE_RISK }],
}),
```

Thêm 1 mutation:
```typescript
markRiskNotificationRead: builder.mutation<{ success: boolean }, { id: number }>({
  query: ({ id }) => ({
    url: `order/dispute-risk-notifications/${id}/read`,
    method: 'PUT',
    params: { ...apiRequestParams },
  }),
  invalidatesTags: [{ type: TAGS.DISPUTE_RISK }],
}),
```

Thêm hooks vào destructured exports:
```typescript
useGetDisputeRiskNotificationsQuery,
useMarkRiskNotificationReadMutation,
```

- [ ] **Step 3: Cập nhật barrel exports**

Modify `index.ts` — thêm hooks + types exports.

- [ ] **Step 4: Verify build**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit 2>&1 | head -10`
Expected: No new errors

---

### Task 8: Frontend — DisputeRiskNotificationBanner

**Files:**
- Create: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/DisputeRiskNotificationBanner/DisputeRiskNotificationBanner.tsx`
- Create: `blockify-fraud/frontend/src/features/fraud-orders/ui/components/DisputeRiskNotificationBanner/index.ts`

- [ ] **Step 1: Tạo component**

```tsx
// DisputeRiskNotificationBanner.tsx
import { useCallback } from 'react';
import { Badge, Banner, BlockStack, Button, InlineStack, Text } from '@shopify/polaris';
import type { BadgeProps } from '@shopify/polaris';
import { useGetDisputeRiskNotificationsQuery, useMarkRiskNotificationReadMutation } from '@/features/fraud-orders/api';

const SEVERITY_TONE: Record<string, BadgeProps['tone']> = {
  critical: 'critical',
  warning: 'warning',
  info: 'info',
};

export function DisputeRiskNotificationBanner() {
  const { data } = useGetDisputeRiskNotificationsQuery({ unreadOnly: true });
  const [markRead] = useMarkRiskNotificationReadMutation();

  const handleMarkRead = useCallback((id: number) => { markRead({ id }); }, [markRead]);

  if (!data || data.unreadCount === 0) return null;

  return (
    <Banner tone="warning" title={`${data.unreadCount} unread risk alert${data.unreadCount > 1 ? 's' : ''}`}>
      <BlockStack gap="200">
        {data.notifications.slice(0, 5).map((n) => (
          <InlineStack key={n.id} align="space-between" blockAlign="center">
            <InlineStack gap="200" blockAlign="center">
              <Badge tone={SEVERITY_TONE[n.severity]}>{n.finalAlertLevel}</Badge>
              <Text as="span" variant="bodySm">{n.title}</Text>
            </InlineStack>
            <Button size="slim" onClick={() => handleMarkRead(n.id)}>Mark read</Button>
          </InlineStack>
        ))}
      </BlockStack>
    </Banner>
  );
}
```

- [ ] **Step 2: Barrel export + thêm vào components index**

```typescript
// index.ts
export { DisputeRiskNotificationBanner } from './DisputeRiskNotificationBanner';
```

Modify `fraud-orders/ui/components/index.ts` — thêm:
```typescript
export { DisputeRiskNotificationBanner } from './DisputeRiskNotificationBanner';
```

- [ ] **Step 3: Integrate vào FraudOrdersPage**

Modify `fraud-orders/ui/FraudOrdersPage.tsx` — import và thêm component trước FraudOrdersTable:

```tsx
import { DisputeRiskNotificationBanner } from './components/DisputeRiskNotificationBanner';

// Trong JSX, trước <FraudOrdersTable>:
<DisputeRiskNotificationBanner />
```

- [ ] **Step 4: Verify build**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit 2>&1 | head -10`
Expected: No new errors

---

### Task 9: Frontend — Risk Alert Settings Section

**Files:**
- Modify: Trang Settings dispute protection hiện có (tìm file chính xác trong `src/features/` hoặc `src/pages/`)

- [ ] **Step 1: Xác định file Settings page**

Tìm file chứa dispute protection settings UI:
Run: `grep -rn "emailAlertEnabled\|dispute.*setting\|dispute-protection.*setting" blockify-fraud/frontend/src/ --include="*.tsx" | head -10`

Hoặc tìm route `/dispute-protection` trong router.

- [ ] **Step 2: Thêm section Risk Alert Notifications**

Trong Settings page, thêm sau existing sections:

```tsx
import { Card, BlockStack, Text, InlineStack, Select } from '@shopify/polaris';

// State:
const [emailAlertEnabled, setEmailAlertEnabled] = useState(settings?.emailAlertEnabled ?? true);
const [emailAlertMinLevel, setEmailAlertMinLevel] = useState(settings?.emailAlertMinLevel ?? 'EMAIL_IN_APP');

// JSX:
<Card>
  <BlockStack gap="400">
    <Text variant="headingMd" as="h2">Risk Alert Notifications</Text>
    <InlineStack align="space-between" blockAlign="center">
      <Text as="span">Email alerts</Text>
      <Button onClick={() => setEmailAlertEnabled(!emailAlertEnabled)}>
        {emailAlertEnabled ? 'On' : 'Off'}
      </Button>
    </InlineStack>
    {emailAlertEnabled && (
      <Select
        label="Minimum alert level for email"
        options={[
          { label: 'Medium Risk (IN_APP)', value: 'IN_APP' },
          { label: 'High Risk (EMAIL_IN_APP)', value: 'EMAIL_IN_APP' },
          { label: 'Urgent Only', value: 'URGENT' },
        ]}
        value={emailAlertMinLevel}
        onChange={setEmailAlertMinLevel}
      />
    )}
    <Text as="p" tone="subdued" variant="bodySm">
      In-app notifications are always enabled for all risk levels except NO_ALERT.
    </Text>
  </BlockStack>
</Card>
```

Include trong save handler: thêm `emailAlertEnabled`, `emailAlertMinLevel` vào PUT request body.

- [ ] **Step 3: Verify build**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit 2>&1 | head -10`
Expected: No new errors

---

### Task 10: Final Verification

- [ ] **Step 1: Run toàn bộ backend tests**

Run: `cd blockify-fraud/backend && npx jest --testPathPattern="dispute/risk-scoring" --no-coverage`
Expected: All tests PASS, no regression

- [ ] **Step 2: Run backend lint + format**

Run: `cd blockify-fraud/backend && npm run isready`
Expected: format + lint + build all pass

- [ ] **Step 3: Run frontend build**

Run: `cd blockify-fraud/frontend && npx tsc --noEmit`
Expected: No new errors

- [ ] **Step 4: Verify migration**

Run: `cd blockify-fraud/backend && npm run build && npm run migration:run`
Expected: Migration applied successfully

- [ ] **Step 5: Manual smoke test**

1. Tạo test order trên dev shop
2. Kiểm tra backend logs: scoring + alert processing
3. Kiểm tra DB: `dispute_risk_notification` có record mới
4. Kiểm tra email inbox (nếu AWS SES configured)
5. Mở Fraud Orders page: banner hiển thị notifications
6. Settings: toggle email + chọn minLevel
