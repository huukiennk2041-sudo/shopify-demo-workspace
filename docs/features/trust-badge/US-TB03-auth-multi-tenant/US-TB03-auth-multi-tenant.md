---
user_story:
  id: US-TB03-auth-multi-tenant
  group: trust-badge
  title: Xác thực Shopify OAuth & phân tách dữ liệu theo shop
  goal: Đảm bảo app sử dụng Shopify OAuth để xác thực merchant, và mỗi shop chỉ thấy/quản lý dữ liệu badge của chính mình
  actor: Shopify merchant (và developer với tư cách người triển khai)
  status: DRAFT
  acceptance_criteria:
    - AC-01: App sử dụng Shopify OAuth flow — merchant cài app từ Shopify App Store hoặc link cài đặt, được redirect qua OAuth, và quay lại app với session hợp lệ
    - AC-02: Mỗi shop có dữ liệu badge riêng biệt — merchant shop A không thấy badge của shop B
    - AC-03: Mọi API endpoint admin (CRUD badges, settings) kiểm tra session hợp lệ trước khi xử lý request. Request không có session hợp lệ trả về 401
    - AC-04: App Proxy endpoint phục vụ dữ liệu badge cho storefront là public (không yêu cầu merchant login) nhưng xác thực HMAC signature từ Shopify và lọc theo shop domain
    - AC-05: Database lưu trường `shop` (domain) trong mọi bảng và mọi query đều filter theo shop của session hiện tại
    - AC-06: Khi merchant mở lại app, dữ liệu tải đúng shop của họ mà không cần chọn thủ công
  steps:
    - "Merchant nhấn 'Install' trên Shopify App Store hoặc link cài đặt"
    - "Shopify redirect merchant qua OAuth consent screen"
    - "Merchant chấp nhận → redirect về app với session token"
    - "App lưu session, frontend nhận session qua URL params hoặc App Bridge"
    - "Mọi API call từ frontend gửi kèm session identifier (URL params hoặc header)"
    - "Backend validate session, extract shop domain, dùng làm filter cho mọi database query"
    - "Merchant thấy chỉ badges của shop mình"
    - "App Proxy nhận request từ Shopify (có HMAC signature) → validate → trả dữ liệu theo shop"
  feasibility:
    verdict: FEASIBLE_WITH_CHANGES
    notes: >
      Backend NestJS scaffold đã có @nestjs/passport và passport-custom trong dependencies,
      cho thấy auth đã được plan từ đầu. Tuy nhiên chưa có code nào trong src/.
      Frontend api.ts đã xử lý urlParams (extract shop từ URL) — pattern phổ biến
      cho Shopify embedded app. Cần tạo toàn bộ auth module từ đầu.
    evidence:
      - "backend/package.json:24-25 — @nestjs/passport ^11.0.0, passport ^0.7.0, passport-custom ^1.1.1 đã install"
      - "frontend/src/api.ts:5-8 — getUrlParams() extract shop từ URL, buildQuery() gửi kèm mọi request"
      - "frontend/src/api.ts:15-17 — buildBody() gửi urlParams trong body cho POST/PUT requests"
      - "backend/src/ — thư mục trống, chưa có auth module nào"
    gaps:
      - "Backend: cần tạo Shopify auth module (OAuth flow, session management, token storage)"
      - "Backend: cần tạo auth guard (NestJS Guard) validate session cho admin endpoints"
      - "Backend: cần tạo HMAC validation middleware cho App Proxy endpoint"
      - "Backend: cần entity/table lưu session hoặc shop token"
      - "Cần cấu hình Shopify app credentials (API key, API secret) trong .env"
    last_verified: 2026-06-29
  notes: >
    Story này là nền tảng cho US-TB01 và US-TB02. Không có auth, admin endpoints
    không an toàn và App Proxy không xác thực được shop.

    Kiến trúc auth trong workspace này khác với Shopify CLI template:
    - Shopify CLI template: auth built-in (cookie-based session, auto-refresh token)
    - Workspace này: cần tự implement auth module trên NestJS

    Passport-custom strategy cho phép tạo custom Shopify session validation.
    Frontend đã có pattern gửi urlParams — backend cần parse và validate.

    Related stories: US-TB01-admin-badge-management, US-TB02-storefront-display
---

## Open questions for PO

1. **(blocking)** answered: Development store (custom app) — đây là demo app nên chỉ cần cài trên dev store.

2. **(blocking)** answered: Database (MySQL) — cùng database với badges/settings, vì app cần survive server restart.

3. **(non-blocking)** answered: Offline access token — cần cho App Proxy (storefront request không có merchant session).

4. **(non-blocking)** answered: Chưa — cần tạo app trong Partner Dashboard trước khi test.
