---
test_cases:
  - id: TC-TB02-storefront-display
  - group: trust-badge
  - linked_story: US-TB02-storefront-display
  - summary:
      happy: 6
      edge:  5
      error: 3
  - cases:

      - id: TC-TB02-storefront-display-H01
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Shopper truy cập trang có App Block khi merchant đã cấu hình nhiều badges — section hiển thị đầy đủ đúng nội dung.
        precondition: Merchant đã tạo ít nhất 3 badge trong Admin (US-TB01). App Block "Trust Badges" đã được thêm vào trang sản phẩm trong theme editor. App Proxy endpoint hoạt động bình thường.
        steps:
          - Mở trình duyệt và truy cập trang sản phẩm của store (ví dụ `/products/sample-product`).
          - Cuộn đến vị trí merchant đã đặt App Block.
          - Quan sát section trust badges.
        expected_result: Section trust badges hiển thị với tiêu đề section phía trên. Tất cả các badge xuất hiện đúng, mỗi badge có icon trong vòng tròn nền nhạt, tiêu đề in đậm và mô tả bên dưới. Nội dung khớp với những gì merchant đã nhập trong Admin.

      - id: TC-TB02-storefront-display-H02
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Tiêu đề section hiển thị đúng nội dung merchant đã cấu hình.
        precondition: Merchant đã cài đặt tiêu đề section (ví dụ "Why choose Cocopup?") trong cấu hình App Block hoặc trong Admin. App Block đã được thêm vào trang trong theme editor.
        steps:
          - Truy cập trang storefront có App Block "Trust Badges".
          - Quan sát phần tiêu đề phía trên danh sách badge.
        expected_result: Tiêu đề section (ví dụ "Why choose Cocopup?") hiển thị rõ ràng phía trên danh sách badge, đúng với nội dung merchant đã nhập.

      - id: TC-TB02-storefront-display-H03
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Thứ tự các badge trên storefront khớp với thứ tự (position) merchant đã sắp xếp trong Admin.
        precondition: Merchant đã tạo ít nhất 3 badge với thứ tự khác nhau (position 1, 2, 3) trong Admin. App Block đã được thêm vào trang storefront.
        steps:
          - Mở Admin, ghi nhớ thứ tự các badge theo position (ví dụ: Badge A — position 1, Badge B — position 2, Badge C — position 3).
          - Truy cập trang storefront có App Block "Trust Badges".
          - Quan sát thứ tự hiển thị các badge.
        expected_result: Các badge hiển thị theo đúng thứ tự position từ nhỏ đến lớn (Badge A → Badge B → Badge C), khớp với cấu hình trong Admin.

      - id: TC-TB02-storefront-display-H04
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Mỗi badge hiển thị đủ 3 thành phần giao diện theo đúng spec.
        precondition: Merchant đã tạo ít nhất 1 badge có đầy đủ icon, tiêu đề và mô tả. App Block đã được thêm vào trang storefront.
        steps:
          - Truy cập trang storefront có App Block "Trust Badges".
          - Quan sát từng badge trong danh sách.
        expected_result: Mỗi badge hiển thị: (1) icon SVG được render bên trong vòng tròn nền màu pastel nhạt, (2) tiêu đề badge in đậm ngay bên dưới icon, (3) văn bản mô tả bên dưới tiêu đề. CSS sử dụng prefix `.tb-*` không bị xung đột với theme.

      - id: TC-TB02-storefront-display-H05
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant thêm App Block vào vị trí bất kỳ trong theme editor và block hiển thị đúng vị trí trên storefront.
        precondition: Merchant có quyền truy cập theme editor của store. Đã có ít nhất 1 badge trong Admin.
        steps:
          - Merchant vào Shopify Admin → Online Store → Themes → Customize.
          - Chọn một trang (ví dụ trang chủ) và thêm App Block "Trust Badges" vào một section bất kỳ.
          - Lưu thay đổi.
          - Mở trang đó trên storefront trong cửa sổ mới.
          - Quan sát vị trí hiển thị của App Block.
        expected_result: App Block "Trust Badges" xuất hiện đúng vị trí merchant đã chọn trong theme editor, hiển thị đầy đủ nội dung badges.

      - id: TC-TB02-storefront-display-H06
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: App Proxy endpoint trả về dữ liệu badges công khai mà không yêu cầu xác thực từ phía shopper.
        precondition: App Proxy đã được cấu hình trong Shopify Partner Dashboard. Backend endpoint đang hoạt động. Merchant đã có ít nhất 1 badge trong DB.
        steps:
          - Gửi request `GET /apps/trust-badges/data?shop=<shop-domain>` không kèm bất kỳ token xác thực nào.
          - Quan sát response.
        expected_result: Response trả về `200 OK` với body JSON chứa mảng badges và settings của shop. Không yêu cầu `Authorization` header từ phía shopper.

---

> **Story:** [US-TB02-storefront-display](../US-TB02-storefront-display.md)
> **Surface:** Mixed (UI — Storefront Liquid template + Backend — App Proxy endpoint)
> **Summary:** 6 happy / 5 edge / 3 error = **14 test cases** — tất cả PENDING

---

## HAPPY

### TC-TB02-storefront-display-H01 — Shopper thấy section trust badges đầy đủ khi có nhiều badges

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Shopper truy cập trang có App Block khi merchant đã cấu hình nhiều badges — section hiển thị đầy đủ đúng nội dung.
- precondition: Merchant đã tạo ít nhất 3 badge trong Admin (US-TB01). App Block "Trust Badges" đã được thêm vào trang sản phẩm trong theme editor. App Proxy endpoint hoạt động bình thường.
- steps:
  1. Mở trình duyệt và truy cập trang sản phẩm của store (ví dụ `/products/sample-product`).
  2. Cuộn đến vị trí merchant đã đặt App Block.
  3. Quan sát section trust badges.
- expected_result: Section trust badges hiển thị với tiêu đề section phía trên. Tất cả các badge xuất hiện đúng, mỗi badge có icon trong vòng tròn nền nhạt, tiêu đề in đậm và mô tả bên dưới. Nội dung khớp với những gì merchant đã nhập trong Admin.

### TC-TB02-storefront-display-H02 — Tiêu đề section hiển thị đúng nội dung đã cấu hình

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Tiêu đề section hiển thị đúng nội dung merchant đã cấu hình.
- precondition: Merchant đã cài đặt tiêu đề section (ví dụ "Why choose Cocopup?") trong cấu hình App Block hoặc trong Admin. App Block đã được thêm vào trang trong theme editor.
- steps:
  1. Truy cập trang storefront có App Block "Trust Badges".
  2. Quan sát phần tiêu đề phía trên danh sách badge.
- expected_result: Tiêu đề section (ví dụ "Why choose Cocopup?") hiển thị rõ ràng phía trên danh sách badge, đúng với nội dung merchant đã nhập.

### TC-TB02-storefront-display-H03 — Thứ tự badges trên storefront khớp với position trong Admin

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Thứ tự các badge trên storefront khớp với thứ tự (position) merchant đã sắp xếp trong Admin.
- precondition: Merchant đã tạo ít nhất 3 badge với thứ tự khác nhau (position 1, 2, 3) trong Admin. App Block đã được thêm vào trang storefront.
- steps:
  1. Mở Admin, ghi nhớ thứ tự các badge theo position (ví dụ: Badge A — position 1, Badge B — position 2, Badge C — position 3).
  2. Truy cập trang storefront có App Block "Trust Badges".
  3. Quan sát thứ tự hiển thị các badge.
- expected_result: Các badge hiển thị theo đúng thứ tự position từ nhỏ đến lớn (Badge A → Badge B → Badge C), khớp với cấu hình trong Admin.

### TC-TB02-storefront-display-H04 — Mỗi badge hiển thị đủ 3 thành phần: icon tròn, tiêu đề đậm, mô tả

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Mỗi badge hiển thị đủ 3 thành phần giao diện theo đúng spec.
- precondition: Merchant đã tạo ít nhất 1 badge có đầy đủ icon, tiêu đề và mô tả. App Block đã được thêm vào trang storefront.
- steps:
  1. Truy cập trang storefront có App Block "Trust Badges".
  2. Quan sát từng badge trong danh sách.
- expected_result: Mỗi badge hiển thị: (1) icon SVG được render bên trong vòng tròn nền màu pastel nhạt, (2) tiêu đề badge in đậm ngay bên dưới icon, (3) văn bản mô tả bên dưới tiêu đề. CSS sử dụng prefix `.tb-*` không bị xung đột với theme.

### TC-TB02-storefront-display-H05 — Merchant thêm App Block vào vị trí bất kỳ trong theme editor

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant thêm App Block vào vị trí bất kỳ trong theme editor và block hiển thị đúng vị trí trên storefront.
- precondition: Merchant có quyền truy cập theme editor của store. Đã có ít nhất 1 badge trong Admin.
- steps:
  1. Merchant vào Shopify Admin → Online Store → Themes → Customize.
  2. Chọn một trang (ví dụ trang chủ) và thêm App Block "Trust Badges" vào một section bất kỳ.
  3. Lưu thay đổi.
  4. Mở trang đó trên storefront trong cửa sổ mới.
  5. Quan sát vị trí hiển thị của App Block.
- expected_result: App Block "Trust Badges" xuất hiện đúng vị trí merchant đã chọn trong theme editor, hiển thị đầy đủ nội dung badges.

### TC-TB02-storefront-display-H06 — App Proxy endpoint trả dữ liệu công khai không cần auth từ shopper

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: App Proxy endpoint trả về dữ liệu badges công khai mà không yêu cầu xác thực từ phía shopper.
- precondition: App Proxy đã được cấu hình trong Shopify Partner Dashboard. Backend endpoint đang hoạt động. Merchant đã có ít nhất 1 badge trong DB.
- steps:
  1. Gửi request `GET /apps/trust-badges/data?shop=<shop-domain>` không kèm bất kỳ token xác thực nào.
  2. Quan sát response.
- expected_result: Response trả về `200 OK` với body JSON chứa mảng badges và settings của shop. Không yêu cầu `Authorization` header từ phía shopper.

---

## EDGE

### TC-TB02-storefront-display-E01 — Merchant chỉ có đúng 1 badge — hiển thị đúng không lỗi layout

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Khi merchant chỉ cấu hình đúng 1 badge, section vẫn hiển thị đúng mà không bị lỗi layout hay khoảng trắng thừa.
- precondition: Merchant chỉ có đúng 1 badge trong DB. App Block đã được thêm vào trang storefront.
- steps:
  1. Truy cập trang storefront có App Block "Trust Badges".
  2. Quan sát section trust badges.
- expected_result: Section hiển thị đúng 1 badge với đầy đủ icon, tiêu đề, mô tả. Không có khoảng trắng thừa hay lỗi layout do chỉ có 1 phần tử trong danh sách.

### TC-TB02-storefront-display-E02 — Badge có tiêu đề và mô tả rất dài — không vỡ layout

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Badge có tiêu đề và mô tả dài bất thường — giao diện không bị vỡ hay tràn ra ngoài container.
- precondition: Merchant đã tạo 1 badge với tiêu đề dài (ví dụ 80 ký tự) và mô tả dài (ví dụ 300 ký tự). App Block đã được thêm vào trang storefront.
- steps:
  1. Truy cập trang storefront có App Block "Trust Badges".
  2. Quan sát badge có nội dung dài.
  3. Kiểm tra trên cả desktop và mobile.
- expected_result: Tiêu đề và mô tả hiển thị đầy đủ hoặc bị cắt gọn đúng cách (word-wrap hoặc ellipsis). Không có phần tử nào tràn ra ngoài container hoặc che khuất nội dung xung quanh.

### TC-TB02-storefront-display-E03 — Tất cả 8 loại icon SVG đều render đúng trên storefront

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Tất cả 8 loại icon SVG (sparkle, star, lock, truck, shield, heart, check, clock) đều được render inline đúng trong Liquid snippet.
- precondition: Merchant đã tạo 8 badge, mỗi badge dùng một loại icon khác nhau. App Block đã được thêm vào trang storefront.
- steps:
  1. Truy cập trang storefront có App Block "Trust Badges".
  2. Quan sát lần lượt từng badge với các icon khác nhau.
- expected_result: Tất cả 8 icon hiển thị đúng hình dạng, không bị broken (không có icon trống hoặc hiển thị ký tự lạ). Mỗi icon nằm trong vòng tròn nền pastel đúng theo thiết kế.

### TC-TB02-storefront-display-E04 — App Block được đặt ở trang chủ (không phải trang sản phẩm) — vẫn hiển thị đúng

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: App Block có thể được thêm vào bất kỳ trang nào, không giới hạn trang sản phẩm — kiểm tra với trang chủ.
- precondition: Merchant đã thêm App Block "Trust Badges" vào trang chủ trong theme editor. Đã có ít nhất 1 badge trong Admin.
- steps:
  1. Truy cập trang chủ của store (`/`).
  2. Quan sát section trust badges.
- expected_result: Section trust badges hiển thị đúng trên trang chủ, giống như khi đặt trên trang sản phẩm.

### TC-TB02-storefront-display-E05 — Layout responsive trên màn hình mobile — stack dọc 1 cột

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Trên thiết bị mobile, các badge tự động xếp thành 1 cột dọc theo đúng thiết kế responsive.
- precondition: Merchant đã tạo ít nhất 3 badge. App Block đã được thêm vào trang storefront.
- steps:
  1. Mở trang storefront có App Block "Trust Badges" trên trình duyệt.
  2. Thu nhỏ cửa sổ trình duyệt về kích thước mobile (dưới 768px) hoặc dùng DevTools chế độ mobile.
  3. Quan sát layout của section trust badges.
- expected_result: Các badge xếp thành 1 cột dọc (vertical stack), khoảng cách đều giữa các badge, không bị tràn ngang hay cắt mất nội dung. Toàn bộ section hiển thị tốt trên màn hình nhỏ.

---

## ERROR

### TC-TB02-storefront-display-R01 — Merchant chưa tạo badge nào — section không render gì cả

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Khi merchant chưa tạo badge nào, App Block không render section trust badges — trang không hiển thị section trống.
- precondition: Merchant không có badge nào trong DB cho shop này. App Block đã được thêm vào trang storefront.
- steps:
  1. Truy cập trang storefront có App Block "Trust Badges".
  2. Quan sát vị trí đặt App Block.
- expected_result: Không có section trust badges nào được render ra HTML. Không xuất hiện tiêu đề section trống, container rỗng, hay khoảng trắng thừa ở vị trí App Block.

### TC-TB02-storefront-display-R02 — App Proxy trả mảng badges rỗng — section không render gì cả

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Khi App Proxy endpoint trả về mảng badges rỗng (`[]`), Liquid template không render section.
- precondition: App Proxy endpoint hoạt động bình thường nhưng trả về `{ "badges": [], "settings": {...} }`. App Block đã được thêm vào trang storefront.
- steps:
  1. Đảm bảo App Proxy trả về response `200 OK` với `badges: []`.
  2. Truy cập trang storefront có App Block "Trust Badges".
  3. Quan sát vị trí đặt App Block.
- expected_result: Không có section trust badges nào được render. Trang không hiển thị section trống hay placeholder nào. Hành vi giống TC-TB02-storefront-display-R01.

### TC-TB02-storefront-display-R03 — App Proxy endpoint không khả dụng — storefront không crash

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Khi App Proxy endpoint không phản hồi hoặc trả về lỗi, trang storefront không bị crash và không hiển thị thông báo lỗi kỹ thuật ra ngoài.
- precondition: App Proxy endpoint đang không khả dụng (tắt backend hoặc simulate timeout). App Block đã được thêm vào trang storefront.
- steps:
  1. Tắt backend hoặc cấu hình App Proxy để trả về lỗi (ví dụ 500 hoặc timeout).
  2. Truy cập trang storefront có App Block "Trust Badges".
  3. Quan sát toàn bộ trang.
- expected_result: Trang storefront tải bình thường, phần còn lại của trang không bị ảnh hưởng. Section trust badges không hiển thị (hoặc ẩn gracefully). Không có stack trace hay thông báo lỗi kỹ thuật nào lộ ra ngoài cho shopper thấy.
