---
user_story:
  id: US-TB01-admin-badge-management
  group: trust-badge
  title: Merchant quản lý trust badges trong Admin
  goal: Cho phép merchant tạo, sửa, xóa và sắp xếp các trust badge qua giao diện admin của app, đồng thời tùy chỉnh tiêu đề section hiển thị trên storefront
  actor: Shopify merchant
  status: DRAFT
  acceptance_criteria:
    - AC-01: Merchant thấy danh sách các badge hiện tại khi mở app, sắp xếp theo thứ tự position
    - AC-02: Merchant tạo badge mới với icon (chọn từ 8 icon có sẵn), tiêu đề, và mô tả
    - AC-03: Merchant sửa nội dung badge đã tạo (icon, tiêu đề, mô tả)
    - AC-04: Merchant xóa badge với dialog xác nhận trước khi xóa
    - AC-05: Merchant kéo thả (drag & drop) để sắp xếp thứ tự hiển thị badge
    - AC-06: Merchant tùy chỉnh tiêu đề section (mặc định "Why choose us?")
    - AC-07: Giới hạn tối đa 6 badges — nút "Thêm Badge" bị ẩn/disabled và hiển thị thông báo khi đạt giới hạn
    - AC-08: Dữ liệu được lưu xuống database và load lại đúng khi merchant quay lại app
    - AC-09: Hiển thị toast notification khi lưu thành công hoặc thất bại
    - AC-10: Hiển thị loading state khi đang tải dữ liệu hoặc đang lưu
  steps:
    - "Merchant mở app trong Shopify Admin → trang chính hiển thị danh sách badges hiện tại"
    - "Merchant nhập/sửa tiêu đề section trong text field phía trên danh sách"
    - "Merchant nhấn nút '+ Thêm Badge' → modal hiện ra với form: Icon (Select), Tiêu đề (TextField), Mô tả (TextField)"
    - "Merchant chọn icon, nhập tiêu đề (bắt buộc) và mô tả → nhấn 'Lưu' trong modal"
    - "Badge mới xuất hiện cuối danh sách"
    - "Merchant nhấn nút 'Sửa' trên badge → modal hiện ra với dữ liệu hiện tại → sửa → nhấn 'Lưu'"
    - "Merchant nhấn nút 'Xóa' trên badge → dialog xác nhận → xác nhận → badge biến mất"
    - "Merchant kéo thả badge để đổi vị trí"
    - "Merchant nhấn 'Lưu' (nút chính) → thứ tự và tiêu đề section được lưu xuống database"
    - "Toast hiện lên xác nhận lưu thành công"
  feasibility:
    verdict: FEASIBLE_WITH_CHANGES
    notes: >
      Frontend scaffold đã có sẵn types.ts (Badge, BadgeIcon, ShopSetting interfaces),
      api.ts (đầy đủ CRUD + reorder + settings API client), App.tsx route tới BadgePage.
      Package @dnd-kit đã được install. Backend NestJS scaffold có package.json nhưng
      src/ hoàn toàn trống — cần tạo toàn bộ modules, entities, controllers, services.
    evidence:
      - "frontend/src/types.ts — Badge interface, BadgeIcon type union (8 icons), ALLOWED_ICONS, ICON_LABELS, ShopSetting interface"
      - "frontend/src/api.ts — fetchBadges, createBadge, updateBadge, deleteBadge, reorderBadges, fetchSettings, updateSettings"
      - "frontend/src/App.tsx:3 — import BadgePage (chưa tồn tại, cần tạo)"
      - "frontend/package.json — @dnd-kit/core, @dnd-kit/sortable, @shopify/polaris, @shopify/polaris-icons đã install"
      - "backend/package.json — NestJS + TypeORM + MySQL, nhưng src/ trống"
    gaps:
      - "Backend: cần tạo toàn bộ NestJS modules — Badge entity, BadgeController, BadgeService, Setting entity, SettingController, SettingService"
      - "Backend: cần tạo database migration cho bảng badges và settings"
      - "Frontend: cần tạo BadgePage component (trang chính admin)"
      - "Frontend: cần tạo BadgeModal component (modal thêm/sửa)"
      - "Frontend: cần tạo BadgeList component (danh sách với drag-drop)"
    last_verified: 2026-06-29
  notes: >
    Kiến trúc thực tế khác với plan gốc: plan giả định monolithic Shopify CLI Remix app
    (Prisma + SQLite), nhưng workspace thực tế dùng separate frontend (React + Polaris + Vite)
    và backend (NestJS + TypeORM + MySQL). API client trong frontend đã sẵn sàng —
    backend cần implement đúng contract mà api.ts kỳ vọng.

    Danh sách 8 icon có sẵn: sparkle, star, lock, truck, shield, heart, check, clock.

    Giao diện tham khảo (Admin):
    - Trang chính: text field tiêu đề section, danh sách badges (mỗi item có icon, title, nút Sửa/Xóa, handle kéo thả), nút "+ Thêm Badge", nút "Lưu"
    - Modal thêm/sửa: Select icon, TextField tiêu đề, TextField mô tả, nút Hủy + Lưu
---

## Open questions for PO

1. **(blocking)** answered: Lưu tất cả cùng lúc (reorder + section title) khi nhấn nút "Lưu" chính. CRUD badge (tạo/sửa/xóa) lưu ngay trong modal.

2. **(blocking)** answered: Tự động re-index lại position liên tục (0, 1, 2...) sau khi xóa.

3. **(non-blocking)** answered: Chỉ tiêu đề bắt buộc, mô tả có thể để trống.

4. **(non-blocking)** answered: Tiêu đề badge tối đa 100 ký tự, mô tả tối đa 250 ký tự, tiêu đề section tối đa 100 ký tự.
