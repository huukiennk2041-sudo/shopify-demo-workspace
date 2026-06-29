# Dispute Protection — Bản đồ tài liệu

Hệ thống tài liệu cho tính năng Dispute Protection, chia thành 4 nhóm.

## Nhóm 1: Plan triển khai

| File                                                     | Nội dung                                                                                                                                           | Dòng  |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| [plan-core.md](./plan-core.md)                           | Tổng quan, Inquiry vs Chargeback, Kiến trúc, DB Schema (6 bảng), 6 luồng dữ liệu, API Endpoints, Shopify Integration, Cron Jobs, Tasks (Phase 1-7) | ~1200 |
| [plan-paypal-stripe.md](./plan-dispute-paypal-stripe.md) | PayPal & Stripe Direct — API, evidence fields, form sections, Provider Pattern, Tasks (Phase 8-10)                                                 | ~780  |

## Nhóm 2: Form theo Product Type

| File                                                     | Product Type                                     | Sections đặc thù                                                               |
| -------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------ |
| [plan-form-physical.md](./plan-form-physical.md)         | `PHYSICAL` — Sản phẩm vật lý                     | Tracking/POD, video đóng gói, ảnh 6 mặt kiện, hàng trả về                      |
| [plan-form-digital.md](./plan-form-digital.md)           | `DIGITAL` — Download, SaaS, license              | Email giao link/key, access log, usage metrics, license proof                  |
| [plan-form-subscription.md](./plan-form-subscription.md) | `SUBSCRIPTION_PHYSICAL` & `SUBSCRIPTION_DIGITAL` | Subscription status, cancellation policy, billing history, renewal email, ToS  |
| [plan-form-b2b.md](./plan-form-b2b.md)                   | `B2B` — Bán buôn/doanh nghiệp                    | Purchase Order, hợp đồng, hoá đơn, biên nhận chữ ký, email B2B                 |
| [plan-form-common.md](./plan-form-common.md)             | Chung (tất cả types)                             | Sections chung + sections theo reason + ma trận hiển thị reason × product_type |

## Nhóm 3: Kinh nghiệm & UI

| File                                                   | Nội dung                                                                                                                      |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| [plan-experience.md](./plan-experience.md)             | Kinh nghiệm thực chiến, hệ thống 3 lớp bằng chứng, quy trình 5 bước, chiến lược theo reason, tipping points, sai lầm phổ biến |
| [plan-ui-notifications.md](./plan-ui-notifications.md) | UI wireframes (Dashboard, Order Risk, Analytics), Notification templates (email Inquiry/Chargeback/deadline/kết quả, in-app)  |

## Nhóm 4: Data Mapping theo Dispute Reason

| File                                                                   | Dispute Reason          | Chiến lược                                                  | Tỉ lệ thắng |
| ---------------------------------------------------------------------- | ----------------------- | ----------------------------------------------------------- | ----------- |
| [dispute-product-not-received.md](./dispute-product-not-received.md)   | `PRODUCT_NOT_RECEIVED`  | Tracking + POD + địa chỉ khớp                               | 60-90%      |
| [dispute-fraudulent.md](./dispute-fraudulent.md)                       | `FRAUDULENT`            | AVS/CVV + 3DS + wallet + lịch sử khách                      | 30-60%      |
| [dispute-unrecognized.md](./dispute-unrecognized.md)                   | `UNRECOGNIZED`          | Billing descriptor + mô tả sản phẩm + xác thực              | 35-65%      |
| [dispute-duplicate.md](./dispute-duplicate.md)                         | `DUPLICATE`             | So sánh 2 đơn / refund receipt / auth vs capture            | 50-90%      |
| [dispute-subscription-canceled.md](./dispute-subscription-canceled.md) | `SUBSCRIPTION_CANCELED` | Subscription status + cancellation policy + billing history | 40-70%      |

## Nhóm 5: Kiến thức nền tảng

| File                                                             | Nội dung                                                          |
| ---------------------------------------------------------------- | ----------------------------------------------------------------- |
| [shopify-fraud-signals.md](./shopify-fraud-signals.md)           | 25 tín hiệu rủi ro, bảng chấm điểm, GraphQL queries               |
| [shopify-dispute-guide.md](./shopify-dispute-guide.md)           | Quy trình bảo vệ 5 phase, Dispute API, evidence fields, checklist |
| [shopify-dispute-protection.md](./shopify-dispute-protection.md) | Tổng hợp 3 giai đoạn: Phát hiện → Cảnh báo → Bảo vệ               |

## Sơ đồ quan hệ

```
README.md (BẠN ĐANG Ở ĐÂY)
│
├── Plan triển khai
│   ├── plan-core.md ─────────── Kiến trúc, DB, Luồng, API, Tasks
│   └── plan-paypal-stripe.md ── PayPal & Stripe integration
│
├── Form theo Product Type
│   ├── plan-form-physical.md ── Sản phẩm vật lý
│   ├── plan-form-digital.md ─── Sản phẩm digital
│   ├── plan-form-subscription.md Subscription
│   ├── plan-form-b2b.md ─────── B2B
│   └── plan-form-common.md ──── Sections chung + Ma trận
│
├── Kinh nghiệm & UI
│   ├── plan-experience.md ───── Kinh nghiệm thực chiến
│   └── plan-ui-notifications.md UI + Notifications
│
├── Data Mapping (5 reasons)
│   ├── dispute-product-not-received.md
│   ├── dispute-fraudulent.md
│   ├── dispute-unrecognized.md
│   ├── dispute-duplicate.md
│   └── dispute-subscription-canceled.md
│
└── Kiến thức nền tảng
    ├── shopify-fraud-signals.md
    ├── shopify-dispute-guide.md
    └── shopify-dispute-protection.md
```
