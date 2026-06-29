# Dispute Protection — Story Index

> Tính năng bảo vệ merchant khỏi dispute/chargeback: Phát hiện rủi ro, Cảnh báo, Thu thập & submit bằng chứng.

## Stories

| ID | Title | Status | Feasibility | Open Questions | Test Cases |
|----|-------|--------|-------------|----------------|------------|
| US-DP01 | [Bật/tắt Dispute Protection, webhook & thông báo](./US-DP01-dispute-webhook-notification/US-DP01-dispute-webhook-notification.md) | DRAFT | FEASIBLE_WITH_CHANGES | ready | [TC-DP01](./US-DP01-dispute-webhook-notification/TC-DP01-dispute-webhook-notification.md) — 21 test cases (9 happy / 7 edge / 5 error) |
| US-DP02 | [Thu thập bằng chứng & submit evidence](./US-DP02-evidence-collection-submission/US-DP02-evidence-collection-submission.md) | DRAFT | FEASIBLE_WITH_CHANGES | ready | [TC-DP02](./US-DP02-evidence-collection-submission/TC-DP02-evidence-collection-submission.md) — 27 test cases (13 happy / 7 edge / 7 error) |
| US-DP03 | [Dashboard quản lý dispute & analytics](./US-DP03-dispute-dashboard-analytics/US-DP03-dispute-dashboard-analytics.md) | DRAFT | FEASIBLE_WITH_CHANGES | ready | [TC-DP03](./US-DP03-dispute-dashboard-analytics/TC-DP03-dispute-dashboard-analytics.md) — 18 test cases (9 happy / 5 edge / 4 error) |
| US-DP04 | [Chấm điểm rủi ro — Matrix (Shopify riskLevel × Blockify 20 signals)](./US-DP04-shopify-risk-signals/US-DP04-shopify-risk-signals.md) | DRAFT | FEASIBLE_WITH_CHANGES | ready | [TC-DP04](./US-DP04-shopify-risk-signals/TC-DP04-shopify-risk-signals.md) — 31 test cases (17 happy / 10 edge / 4 error) |
| US-DP05 | [Lọc & cảnh báo đơn rủi ro — REFINE 4 filters + notification](./US-DP05-risk-alert-notification/US-DP05-risk-alert-notification.md) | DRAFT | FEASIBLE_WITH_CHANGES | ready | [TC-DP05](./US-DP05-risk-alert-notification/TC-DP05-risk-alert-notification.md) — 24 test cases (10 happy / 11 edge / 3 error) |
| US-DP06 | [Tự động submit evidence khi đủ điều kiện](./US-DP06-auto-submit-evidence/US-DP06-auto-submit-evidence.md) | DRAFT | FEASIBLE_WITH_CHANGES | 4 (3 blocking) | — |

## Dependencies

```
US-DP04 (Risk Scoring) ──→ US-DP05 (Risk Alert)
US-DP01 (Webhook/Record) ──→ US-DP02 (Evidence) ──→ US-DP06 (Auto-Submit)
US-DP01 (Webhook/Record) ──→ US-DP03 (Dashboard)
```

## Future stories (chưa viết)

- PayPal Disputes Integration (Provider Pattern + PayPal API)
- Stripe Direct Integration (Stripe API + Early Fraud Warning)
- New Dispute Reasons (NOT_AS_DESCRIBED, CREDIT_NOT_PROCESSED)
- Evidence Form by Product Type (Physical, Digital, Subscription, B2B)

## Reference docs

- [README.md](./README.md) — Bản đồ tài liệu dispute protection
- [plan-dispute-protection.txt](./plan-dispute-protection.txt) — Plan core (kiến trúc, DB, 28 tasks)
- [plan-dispute-paypal-stripe.md](./plan-dispute-paypal-stripe.md) — PayPal & Stripe extension (18 tasks)
- [shopify-dispute-protection.md](./shopify-dispute-protection.md) — Tổng hợp 3 phase
