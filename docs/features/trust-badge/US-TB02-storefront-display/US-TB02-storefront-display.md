---
user_story:
  id: US-TB02-storefront-display
  group: trust-badge
  title: Hiển thị trust badges trên Storefront
  goal: Cho phép khách hàng (shopper) thấy các trust badge trên storefront để tăng sự tin tưởng khi mua hàng
  actor: Khách hàng (shopper)
  status: DRAFT
  acceptance_criteria:
    - AC-01: Trust badges hiển thị đúng nội dung merchant đã cấu hình (icon, tiêu đề, mô tả)
    - AC-02: Badges hiển thị theo thứ tự merchant đã sắp xếp (position)
    - AC-03: Mỗi badge gồm icon (trong hình tròn nền nhạt), tiêu đề (in đậm), và mô tả
    - AC-04: Tiêu đề section hiển thị phía trên danh sách badges (vd "Why choose Cocopup?")
    - AC-05: Giao diện responsive — hiển thị tốt trên cả mobile và desktop
    - AC-06: Merchant có thể thêm App Block vào bất kỳ vị trí nào trong theme editor
    - AC-07: Nếu không có badge nào, không render gì (không hiện section trống)
    - AC-08: Dữ liệu badge được lấy từ App Proxy endpoint (public, không cần auth từ phía shopper)
  steps:
    - "Merchant vào theme editor → thêm App Block 'Trust Badges' vào vị trí mong muốn (trang sản phẩm, trang chủ...)"
    - "Khách hàng truy cập trang có App Block → section trust badges hiển thị"
    - "Tiêu đề section hiện phía trên (vd 'Why choose Cocopup?')"
    - "Danh sách badges hiển thị theo thứ tự: mỗi badge có icon tròn, tiêu đề đậm, mô tả bên dưới"
    - "Trên mobile, layout tự động responsive (stack dọc)"
    - "Nếu merchant chưa tạo badge nào, section không hiển thị gì"
  feasibility:
    verdict: FEASIBLE_WITH_CHANGES
    notes: >
      Workspace hiện không có Theme App Extension directory. Cần tạo extension mới
      với Liquid template, CSS, và SVG icons. Backend cần thêm App Proxy endpoint
      (public, trả JSON badges + settings cho storefront). Frontend api.ts không liên quan
      đến story này — storefront dùng JavaScript fetch trực tiếp từ Liquid template.
    evidence:
      - "Không tìm thấy thư mục extensions/ trong workspace"
      - "backend/package.json — NestJS scaffold, cần thêm public endpoint cho App Proxy"
      - "Plan gốc mô tả App Proxy tại GET /apps/trust-badges/data?shop=xxx"
    gaps:
      - "Cần tạo Theme App Extension: blocks/trust-badges.liquid, assets/trust-badges.css, snippets/badge-icon.liquid"
      - "Cần tạo App Proxy endpoint trên backend (public, không yêu cầu auth, trả JSON)"
      - "Cần xác thực HMAC signature từ Shopify trên App Proxy endpoint"
      - "Cần cấu hình app proxy trong shopify.app.toml (hoặc Shopify Partner Dashboard)"
      - "Cần tạo 8 SVG icons inline cho storefront (sparkle, star, lock, truck, shield, heart, check, clock)"
    last_verified: 2026-06-29
  notes: >
    Story này phụ thuộc dữ liệu từ US-TB01 (badges phải tồn tại trong database) và
    US-TB03 (App Proxy cần biết shop domain để query). Tuy nhiên, có thể phát triển
    Liquid template và CSS song song nếu dùng mock data.

    Giao diện tham khảo (Storefront theo mockup):
    - Tiêu đề section căn giữa hoặc căn trái
    - Mỗi badge: icon trong vòng tròn nền pastel → tiêu đề in đậm → mô tả dòng dưới
    - Layout: vertical stack, khoảng cách đều giữa các badge
    - CSS dùng prefix .tb-* để tránh xung đột với theme

    Related stories: US-TB01-admin-badge-management, US-TB03-auth-multi-tenant
---

## Open questions for PO

1. **(blocking)** answered: Cấu hình thủ công trong Shopify Partner Dashboard vì workspace không dùng Shopify CLI template.

2. **(blocking)** answered: Tạo extension riêng, quản lý trong thư mục extensions/ của workspace, deploy qua Shopify CLI (`shopify app deploy`).

3. **(non-blocking)** answered: Vertical stack (1 cột) theo mockup trong plan — đơn giản và phù hợp với mọi vị trí trong theme.

4. **(non-blocking)** answered: Dùng cùng bộ 8 SVG icon, render inline trong Liquid snippet.
