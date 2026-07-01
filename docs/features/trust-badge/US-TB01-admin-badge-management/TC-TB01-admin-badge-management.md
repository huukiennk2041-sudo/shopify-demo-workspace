---
test_cases:
  - id: TC-TB01-admin-badge-management
  - group: trust-badge
  - linked_story: US-TB01-admin-badge-management
  - summary:
      happy: 9
      edge:  7
      error: 6
  - cases:

      # ── HAPPY ──────────────────────────────────────────────────────────────

      - id: TC-TB01-admin-badge-management-H01
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant mở app và thấy danh sách badges hiện tại sắp xếp đúng thứ tự position.
        precondition: Merchant đã đăng nhập Shopify Admin, app đã được cài đặt, database có ít nhất 2 badge với position khác nhau.
        steps:
          - Mở app trong Shopify Admin.
          - Quan sát danh sách badges hiển thị trên trang chính.
        expected_result: Danh sách badges hiển thị đúng thứ tự tăng dần theo position (badge có position nhỏ hơn xuất hiện trước). Mỗi item hiển thị icon, tiêu đề, và các nút Sửa/Xóa.

      - id: TC-TB01-admin-badge-management-H02
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant tạo badge mới với đầy đủ icon, tiêu đề, và mô tả — badge xuất hiện ngay cuối danh sách.
        precondition: Merchant đã mở app, hiện có ít hơn 6 badges.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Trong modal, chọn icon (ví dụ: **shield**).
          - Nhập tiêu đề "Giao hàng miễn phí".
          - Nhập mô tả "Miễn phí cho đơn trên 500k".
          - Nhấn nút **Lưu** trong modal.
        expected_result: Modal đóng lại. Badge mới "Giao hàng miễn phí" xuất hiện ở cuối danh sách với icon shield đã chọn. Không có toast lỗi xuất hiện.

      - id: TC-TB01-admin-badge-management-H03
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant tạo badge mới chỉ với tiêu đề (bỏ trống mô tả) — vẫn lưu thành công.
        precondition: Merchant đã mở app, hiện có ít hơn 6 badges.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Chọn icon (ví dụ: **star**).
          - Nhập tiêu đề "Bảo hành 12 tháng".
          - Để trống trường Mô tả.
          - Nhấn nút **Lưu** trong modal.
        expected_result: Modal đóng lại. Badge mới "Bảo hành 12 tháng" xuất hiện cuối danh sách. Không hiển thị lỗi validation nào.

      - id: TC-TB01-admin-badge-management-H04
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant sửa badge đã tạo — thay đổi icon, tiêu đề, và mô tả — dữ liệu được cập nhật ngay.
        precondition: Merchant đã mở app, có ít nhất 1 badge trong danh sách.
        steps:
          - Nhấn nút **Sửa** trên badge đầu tiên.
          - Trong modal, đổi icon sang **heart**.
          - Sửa tiêu đề thành "Đổi trả dễ dàng".
          - Sửa mô tả thành "Hoàn trả trong 30 ngày".
          - Nhấn nút **Lưu** trong modal.
        expected_result: Modal đóng lại. Badge trong danh sách hiển thị icon heart, tiêu đề "Đổi trả dễ dàng" và mô tả đã cập nhật.

      - id: TC-TB01-admin-badge-management-H05
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant xóa badge qua dialog xác nhận — badge biến mất và position các badge còn lại được re-index liên tục.
        precondition: Merchant đã mở app, có ít nhất 2 badges trong danh sách.
        steps:
          - Nhấn nút **Xóa** trên badge ở giữa danh sách.
          - Trong dialog xác nhận hiện ra, nhấn nút **Xác nhận** (hoặc tương đương).
        expected_result: Dialog đóng. Badge đã xóa biến mất khỏi danh sách. Các badge còn lại được re-index position liên tục từ 0 (không có khoảng trống trong dãy số).

      - id: TC-TB01-admin-badge-management-H06
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant kéo thả để đổi vị trí badge, sau đó nhấn Lưu — thứ tự mới được lưu xuống database.
        precondition: Merchant đã mở app, có ít nhất 3 badges trong danh sách.
        steps:
          - Kéo badge đầu tiên (position 0) xuống vị trí cuối danh sách.
          - Quan sát danh sách cập nhật thứ tự mới trên UI.
          - Nhấn nút **Lưu** chính (ngoài danh sách).
        expected_result: Toast thông báo lưu thành công xuất hiện. Khi tải lại trang, danh sách hiển thị đúng thứ tự mới (badge vừa kéo xuống nằm ở cuối).

      - id: TC-TB01-admin-badge-management-H07
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant thay đổi tiêu đề section rồi nhấn Lưu — tiêu đề mới được lưu xuống database.
        precondition: Merchant đã mở app.
        steps:
          - Xóa nội dung text field tiêu đề section và nhập "Cam kết của chúng tôi".
          - Nhấn nút **Lưu** chính.
        expected_result: Toast thông báo lưu thành công xuất hiện. Khi tải lại trang, text field tiêu đề section hiển thị "Cam kết của chúng tôi".

      - id: TC-TB01-admin-badge-management-H08
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant lần đầu mở app với tiêu đề section chưa được tùy chỉnh — hiển thị giá trị mặc định "Why choose us?".
        precondition: Merchant chưa từng lưu tiêu đề section tùy chỉnh (setting chưa có trong database).
        steps:
          - Mở app trong Shopify Admin lần đầu (hoặc sau khi reset setting).
        expected_result: Text field tiêu đề section hiển thị giá trị mặc định "Why choose us?".

      - id: TC-TB01-admin-badge-management-H09
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant quay lại app sau khi đã tạo/sửa/xóa badges — dữ liệu load lại đúng từ database.
        precondition: Merchant đã tạo 3 badges và lưu thành công, sau đó đóng tab.
        steps:
          - Mở lại app trong Shopify Admin.
        expected_result: Danh sách hiển thị đúng 3 badges đã lưu với đúng icon, tiêu đề, mô tả và thứ tự position. Loading state xuất hiện trong quá trình tải, biến mất khi dữ liệu sẵn sàng.

      # ── EDGE ───────────────────────────────────────────────────────────────

      - id: TC-TB01-admin-badge-management-E01
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant đạt đúng giới hạn 6 badges — nút "+ Thêm Badge" bị ẩn/disabled và hiển thị thông báo.
        precondition: Merchant đã mở app, hiện có đúng 6 badges.
        steps:
          - Quan sát khu vực nút **+ Thêm Badge** trên trang chính.
        expected_result: Nút **+ Thêm Badge** bị ẩn hoặc disabled (không thể click). Một thông báo cho merchant biết đã đạt giới hạn tối đa 6 badges.

      - id: TC-TB01-admin-badge-management-E02
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant nhập tiêu đề badge đúng 100 ký tự (giới hạn tối đa) — vẫn lưu thành công.
        precondition: Merchant đã mở modal thêm badge, hiện có ít hơn 6 badges.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Nhập tiêu đề dài đúng 100 ký tự (ví dụ: chuỗi 100 ký tự liên tiếp).
          - Chọn icon bất kỳ.
          - Nhấn **Lưu** trong modal.
        expected_result: Modal đóng. Badge mới xuất hiện trong danh sách với tiêu đề 100 ký tự hiển thị đầy đủ (hoặc truncate đúng cách trên UI).

      - id: TC-TB01-admin-badge-management-E03
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant nhập mô tả badge đúng 250 ký tự (giới hạn tối đa) — vẫn lưu thành công.
        precondition: Merchant đã mở modal thêm badge, hiện có ít hơn 6 badges.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Nhập tiêu đề hợp lệ.
          - Nhập mô tả dài đúng 250 ký tự.
          - Chọn icon bất kỳ.
          - Nhấn **Lưu** trong modal.
        expected_result: Modal đóng. Badge mới xuất hiện trong danh sách, mô tả đã lưu đúng 250 ký tự.

      - id: TC-TB01-admin-badge-management-E04
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant nhập tiêu đề section đúng 100 ký tự (giới hạn tối đa) và lưu thành công.
        precondition: Merchant đã mở app.
        steps:
          - Xóa tiêu đề section hiện tại.
          - Nhập chuỗi đúng 100 ký tự vào text field tiêu đề section.
          - Nhấn nút **Lưu** chính.
        expected_result: Toast thông báo lưu thành công. Khi tải lại trang, tiêu đề section hiển thị chuỗi 100 ký tự đã nhập.

      - id: TC-TB01-admin-badge-management-E05
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant nhấn Hủy trong modal thêm badge — không có badge nào được tạo.
        precondition: Merchant đã mở app, hiện có ít hơn 6 badges.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Nhập tiêu đề và chọn icon trong modal.
          - Nhấn nút **Hủy** trong modal.
        expected_result: Modal đóng lại. Danh sách badge không thay đổi — không có badge mới nào được thêm vào.

      - id: TC-TB01-admin-badge-management-E06
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant nhấn Hủy trong dialog xác nhận xóa — badge không bị xóa.
        precondition: Merchant đã mở app, có ít nhất 1 badge.
        steps:
          - Nhấn nút **Xóa** trên một badge.
          - Trong dialog xác nhận, nhấn **Hủy** (hoặc đóng dialog).
        expected_result: Dialog đóng. Badge vẫn còn trong danh sách, không có thay đổi.

      - id: TC-TB01-admin-badge-management-E07
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant mở app khi chưa có badge nào — danh sách rỗng và nút "+ Thêm Badge" vẫn hoạt động.
        precondition: Merchant đã mở app, database không có badge nào cho shop này.
        steps:
          - Mở app trong Shopify Admin.
        expected_result: Trang hiển thị trạng thái danh sách rỗng (empty state). Nút **+ Thêm Badge** hiển thị và có thể click.

      # ── ERROR ──────────────────────────────────────────────────────────────

      - id: TC-TB01-admin-badge-management-R01
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Merchant cố lưu badge mới với trường tiêu đề để trống — hiển thị lỗi validation, không lưu.
        precondition: Merchant đã mở modal thêm badge.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Chọn icon bất kỳ.
          - Để trống trường **Tiêu đề**.
          - Nhấn nút **Lưu** trong modal.
        expected_result: Modal không đóng. Trường Tiêu đề hiển thị thông báo lỗi (ví dụ: "Tiêu đề không được để trống" hoặc tương đương). Không có badge nào được thêm vào danh sách.

      - id: TC-TB01-admin-badge-management-R02
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Merchant nhập tiêu đề badge vượt quá 100 ký tự — hiển thị lỗi validation, không lưu.
        precondition: Merchant đã mở modal thêm badge.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Nhập tiêu đề dài 101 ký tự trở lên.
          - Chọn icon bất kỳ.
          - Nhấn nút **Lưu** trong modal.
        expected_result: Modal không đóng. Trường Tiêu đề hiển thị thông báo lỗi về giới hạn ký tự. Không có badge nào được thêm vào danh sách.

      - id: TC-TB01-admin-badge-management-R03
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Merchant nhập mô tả badge vượt quá 250 ký tự — hiển thị lỗi validation, không lưu.
        precondition: Merchant đã mở modal thêm badge.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Nhập tiêu đề hợp lệ.
          - Nhập mô tả dài 251 ký tự trở lên.
          - Chọn icon bất kỳ.
          - Nhấn nút **Lưu** trong modal.
        expected_result: Modal không đóng. Trường Mô tả hiển thị thông báo lỗi về giới hạn ký tự. Không có badge nào được thêm vào danh sách.

      - id: TC-TB01-admin-badge-management-R04
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Merchant nhập tiêu đề section vượt quá 100 ký tự và nhấn Lưu — hiển thị lỗi validation, không lưu.
        precondition: Merchant đã mở app.
        steps:
          - Xóa tiêu đề section hiện tại.
          - Nhập chuỗi dài 101 ký tự trở lên vào text field tiêu đề section.
          - Nhấn nút **Lưu** chính.
        expected_result: Text field tiêu đề section hiển thị thông báo lỗi về giới hạn ký tự. Dữ liệu không được lưu (khi tải lại trang, tiêu đề section vẫn là giá trị cũ).

      - id: TC-TB01-admin-badge-management-R05
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: API lưu badge thất bại (lỗi server/mạng) — hiển thị toast lỗi, dữ liệu không bị mất trên UI.
        precondition: Merchant đã mở app, đang ở bước nhấn Lưu trong modal thêm/sửa badge. Môi trường test được cấu hình để giả lập API trả về lỗi 500.
        steps:
          - Nhấn nút **+ Thêm Badge**.
          - Điền đầy đủ thông tin hợp lệ.
          - Nhấn **Lưu** trong modal (trong khi API được cấu hình trả về lỗi).
        expected_result: Toast thông báo lưu thất bại xuất hiện (ví dụ: "Lưu không thành công, vui lòng thử lại" hoặc tương đương). Modal vẫn còn mở (hoặc dữ liệu đã nhập không bị xóa) để merchant có thể thử lại.

      - id: TC-TB01-admin-badge-management-R06
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: API lưu thứ tự/tiêu đề section thất bại — hiển thị toast lỗi khi nhấn nút Lưu chính.
        precondition: Merchant đã kéo thả đổi thứ tự badge hoặc sửa tiêu đề section. Môi trường test được cấu hình để giả lập API trả về lỗi 500 khi gọi save.
        steps:
          - Kéo thả một badge sang vị trí khác.
          - Nhấn nút **Lưu** chính (trong khi API được cấu hình trả về lỗi).
        expected_result: Toast thông báo lưu thất bại xuất hiện. Thứ tự trên UI vẫn giữ nguyên (không bị reset về trạng thái cũ đột ngột mà không báo).
---

> **Linked story:** [US-TB01-admin-badge-management](../US-TB01-admin-badge-management.md)
> **Summary:** 22 test cases — 9 happy / 7 edge / 6 error
> **Mode:** UI (Browser) — tất cả các case kiểm tra giao diện Admin app trên trình duyệt

---

## HAPPY

### TC-TB01-admin-badge-management-H01 — Mở app, danh sách badges hiển thị đúng thứ tự position

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant mở app và thấy danh sách badges hiện tại sắp xếp đúng thứ tự position.
- precondition: Merchant đã đăng nhập Shopify Admin, app đã được cài đặt, database có ít nhất 2 badge với position khác nhau.
- steps:
  1. Mở app trong Shopify Admin.
  2. Quan sát danh sách badges hiển thị trên trang chính.
- expected_result: Danh sách badges hiển thị đúng thứ tự tăng dần theo position (badge có position nhỏ hơn xuất hiện trước). Mỗi item hiển thị icon, tiêu đề, và các nút Sửa/Xóa.

---

### TC-TB01-admin-badge-management-H02 — Tạo badge mới với đầy đủ thông tin

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant tạo badge mới với đầy đủ icon, tiêu đề, và mô tả — badge xuất hiện ngay cuối danh sách.
- precondition: Merchant đã mở app, hiện có ít hơn 6 badges.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Trong modal, chọn icon **shield**.
  3. Nhập tiêu đề "Giao hàng miễn phí".
  4. Nhập mô tả "Miễn phí cho đơn trên 500k".
  5. Nhấn nút **Lưu** trong modal.
- expected_result: Modal đóng lại. Badge mới "Giao hàng miễn phí" xuất hiện ở cuối danh sách với icon shield đã chọn. Không có toast lỗi xuất hiện.

---

### TC-TB01-admin-badge-management-H03 — Tạo badge mới chỉ với tiêu đề (mô tả để trống)

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant tạo badge mới chỉ với tiêu đề (bỏ trống mô tả) — vẫn lưu thành công.
- precondition: Merchant đã mở app, hiện có ít hơn 6 badges.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Chọn icon **star**.
  3. Nhập tiêu đề "Bảo hành 12 tháng".
  4. Để trống trường Mô tả.
  5. Nhấn nút **Lưu** trong modal.
- expected_result: Modal đóng lại. Badge mới "Bảo hành 12 tháng" xuất hiện cuối danh sách. Không hiển thị lỗi validation nào.

---

### TC-TB01-admin-badge-management-H04 — Sửa badge đã tạo — đổi icon, tiêu đề, mô tả

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant sửa badge đã tạo — thay đổi icon, tiêu đề, và mô tả — dữ liệu được cập nhật ngay.
- precondition: Merchant đã mở app, có ít nhất 1 badge trong danh sách.
- steps:
  1. Nhấn nút **Sửa** trên badge đầu tiên.
  2. Trong modal, đổi icon sang **heart**.
  3. Sửa tiêu đề thành "Đổi trả dễ dàng".
  4. Sửa mô tả thành "Hoàn trả trong 30 ngày".
  5. Nhấn nút **Lưu** trong modal.
- expected_result: Modal đóng lại. Badge trong danh sách hiển thị icon heart, tiêu đề "Đổi trả dễ dàng" và mô tả đã cập nhật.

---

### TC-TB01-admin-badge-management-H05 — Xóa badge qua dialog xác nhận — position tự động re-index

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant xóa badge qua dialog xác nhận — badge biến mất và position các badge còn lại được re-index liên tục.
- precondition: Merchant đã mở app, có ít nhất 2 badges trong danh sách.
- steps:
  1. Nhấn nút **Xóa** trên badge ở giữa danh sách.
  2. Trong dialog xác nhận hiện ra, nhấn nút **Xác nhận** (hoặc tương đương).
- expected_result: Dialog đóng. Badge đã xóa biến mất khỏi danh sách. Các badge còn lại được re-index position liên tục từ 0 (không có khoảng trống trong dãy số).

---

### TC-TB01-admin-badge-management-H06 — Kéo thả đổi thứ tự badge rồi lưu — thứ tự mới được ghi vào database

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant kéo thả để đổi vị trí badge, sau đó nhấn Lưu — thứ tự mới được lưu xuống database.
- precondition: Merchant đã mở app, có ít nhất 3 badges trong danh sách.
- steps:
  1. Kéo badge đầu tiên (position 0) xuống vị trí cuối danh sách.
  2. Quan sát danh sách cập nhật thứ tự mới trên UI.
  3. Nhấn nút **Lưu** chính (ngoài danh sách).
- expected_result: Toast thông báo lưu thành công xuất hiện. Khi tải lại trang, danh sách hiển thị đúng thứ tự mới (badge vừa kéo xuống nằm ở cuối).

---

### TC-TB01-admin-badge-management-H07 — Thay đổi tiêu đề section rồi lưu — tiêu đề mới được ghi vào database

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant thay đổi tiêu đề section rồi nhấn Lưu — tiêu đề mới được lưu xuống database.
- precondition: Merchant đã mở app.
- steps:
  1. Xóa nội dung text field tiêu đề section và nhập "Cam kết của chúng tôi".
  2. Nhấn nút **Lưu** chính.
- expected_result: Toast thông báo lưu thành công xuất hiện. Khi tải lại trang, text field tiêu đề section hiển thị "Cam kết của chúng tôi".

---

### TC-TB01-admin-badge-management-H08 — Lần đầu mở app — tiêu đề section hiển thị giá trị mặc định

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant lần đầu mở app với tiêu đề section chưa được tùy chỉnh — hiển thị giá trị mặc định "Why choose us?".
- precondition: Merchant chưa từng lưu tiêu đề section tùy chỉnh (setting chưa có trong database).
- steps:
  1. Mở app trong Shopify Admin lần đầu (hoặc sau khi reset setting).
- expected_result: Text field tiêu đề section hiển thị giá trị mặc định "Why choose us?".

---

### TC-TB01-admin-badge-management-H09 — Quay lại app sau khi thao tác — dữ liệu load lại đúng từ database

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant quay lại app sau khi đã tạo/sửa/xóa badges — dữ liệu load lại đúng từ database.
- precondition: Merchant đã tạo 3 badges và lưu thành công, sau đó đóng tab.
- steps:
  1. Mở lại app trong Shopify Admin.
- expected_result: Danh sách hiển thị đúng 3 badges đã lưu với đúng icon, tiêu đề, mô tả và thứ tự position. Loading state xuất hiện trong quá trình tải, biến mất khi dữ liệu sẵn sàng.

---

## EDGE

### TC-TB01-admin-badge-management-E01 — Đạt đúng 6 badges — nút "+ Thêm Badge" bị ẩn/disabled

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant đạt đúng giới hạn 6 badges — nút "+ Thêm Badge" bị ẩn/disabled và hiển thị thông báo.
- precondition: Merchant đã mở app, hiện có đúng 6 badges.
- steps:
  1. Quan sát khu vực nút **+ Thêm Badge** trên trang chính.
- expected_result: Nút **+ Thêm Badge** bị ẩn hoặc disabled (không thể click). Một thông báo cho merchant biết đã đạt giới hạn tối đa 6 badges.

---

### TC-TB01-admin-badge-management-E02 — Tiêu đề badge đúng 100 ký tự — lưu thành công

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhập tiêu đề badge đúng 100 ký tự (giới hạn tối đa) — vẫn lưu thành công.
- precondition: Merchant đã mở modal thêm badge, hiện có ít hơn 6 badges.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Nhập tiêu đề dài đúng 100 ký tự.
  3. Chọn icon bất kỳ.
  4. Nhấn **Lưu** trong modal.
- expected_result: Modal đóng. Badge mới xuất hiện trong danh sách với tiêu đề 100 ký tự hiển thị đầy đủ (hoặc truncate đúng cách trên UI).

---

### TC-TB01-admin-badge-management-E03 — Mô tả badge đúng 250 ký tự — lưu thành công

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhập mô tả badge đúng 250 ký tự (giới hạn tối đa) — vẫn lưu thành công.
- precondition: Merchant đã mở modal thêm badge, hiện có ít hơn 6 badges.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Nhập tiêu đề hợp lệ.
  3. Nhập mô tả dài đúng 250 ký tự.
  4. Chọn icon bất kỳ.
  5. Nhấn **Lưu** trong modal.
- expected_result: Modal đóng. Badge mới xuất hiện trong danh sách, mô tả đã lưu đúng 250 ký tự.

---

### TC-TB01-admin-badge-management-E04 — Tiêu đề section đúng 100 ký tự — lưu thành công

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhập tiêu đề section đúng 100 ký tự (giới hạn tối đa) và lưu thành công.
- precondition: Merchant đã mở app.
- steps:
  1. Xóa tiêu đề section hiện tại.
  2. Nhập chuỗi đúng 100 ký tự vào text field tiêu đề section.
  3. Nhấn nút **Lưu** chính.
- expected_result: Toast thông báo lưu thành công. Khi tải lại trang, tiêu đề section hiển thị chuỗi 100 ký tự đã nhập.

---

### TC-TB01-admin-badge-management-E05 — Nhấn Hủy trong modal thêm badge — không có badge nào được tạo

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhấn Hủy trong modal thêm badge — không có badge nào được tạo.
- precondition: Merchant đã mở app, hiện có ít hơn 6 badges.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Nhập tiêu đề và chọn icon trong modal.
  3. Nhấn nút **Hủy** trong modal.
- expected_result: Modal đóng lại. Danh sách badge không thay đổi — không có badge mới nào được thêm vào.

---

### TC-TB01-admin-badge-management-E06 — Nhấn Hủy trong dialog xác nhận xóa — badge không bị xóa

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhấn Hủy trong dialog xác nhận xóa — badge không bị xóa.
- precondition: Merchant đã mở app, có ít nhất 1 badge.
- steps:
  1. Nhấn nút **Xóa** trên một badge.
  2. Trong dialog xác nhận, nhấn **Hủy** (hoặc đóng dialog).
- expected_result: Dialog đóng. Badge vẫn còn trong danh sách, không có thay đổi.

---

### TC-TB01-admin-badge-management-E07 — Mở app khi chưa có badge nào — danh sách rỗng, nút thêm vẫn hoạt động

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant mở app khi chưa có badge nào — danh sách rỗng và nút "+ Thêm Badge" vẫn hoạt động.
- precondition: Merchant đã mở app, database không có badge nào cho shop này.
- steps:
  1. Mở app trong Shopify Admin.
- expected_result: Trang hiển thị trạng thái danh sách rỗng (empty state). Nút **+ Thêm Badge** hiển thị và có thể click.

---

## ERROR

### TC-TB01-admin-badge-management-R01 — Tạo badge với tiêu đề để trống — validation lỗi, modal không đóng

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant cố lưu badge mới với trường tiêu đề để trống — hiển thị lỗi validation, không lưu.
- precondition: Merchant đã mở modal thêm badge.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Chọn icon bất kỳ.
  3. Để trống trường **Tiêu đề**.
  4. Nhấn nút **Lưu** trong modal.
- expected_result: Modal không đóng. Trường Tiêu đề hiển thị thông báo lỗi (ví dụ: "Tiêu đề không được để trống" hoặc tương đương). Không có badge nào được thêm vào danh sách.

---

### TC-TB01-admin-badge-management-R02 — Tiêu đề badge vượt quá 100 ký tự — validation lỗi, modal không đóng

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhập tiêu đề badge vượt quá 100 ký tự — hiển thị lỗi validation, không lưu.
- precondition: Merchant đã mở modal thêm badge.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Nhập tiêu đề dài 101 ký tự trở lên.
  3. Chọn icon bất kỳ.
  4. Nhấn nút **Lưu** trong modal.
- expected_result: Modal không đóng. Trường Tiêu đề hiển thị thông báo lỗi về giới hạn ký tự. Không có badge nào được thêm vào danh sách.

---

### TC-TB01-admin-badge-management-R03 — Mô tả badge vượt quá 250 ký tự — validation lỗi, modal không đóng

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhập mô tả badge vượt quá 250 ký tự — hiển thị lỗi validation, không lưu.
- precondition: Merchant đã mở modal thêm badge.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Nhập tiêu đề hợp lệ.
  3. Nhập mô tả dài 251 ký tự trở lên.
  4. Chọn icon bất kỳ.
  5. Nhấn nút **Lưu** trong modal.
- expected_result: Modal không đóng. Trường Mô tả hiển thị thông báo lỗi về giới hạn ký tự. Không có badge nào được thêm vào danh sách.

---

### TC-TB01-admin-badge-management-R04 — Tiêu đề section vượt quá 100 ký tự — validation lỗi, không lưu

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant nhập tiêu đề section vượt quá 100 ký tự và nhấn Lưu — hiển thị lỗi validation, không lưu.
- precondition: Merchant đã mở app.
- steps:
  1. Xóa tiêu đề section hiện tại.
  2. Nhập chuỗi dài 101 ký tự trở lên vào text field tiêu đề section.
  3. Nhấn nút **Lưu** chính.
- expected_result: Text field tiêu đề section hiển thị thông báo lỗi về giới hạn ký tự. Dữ liệu không được lưu (khi tải lại trang, tiêu đề section vẫn là giá trị cũ).

---

### TC-TB01-admin-badge-management-R05 — API lưu badge thất bại (lỗi server) — toast lỗi, dữ liệu không mất

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: API lưu badge thất bại (lỗi server/mạng) — hiển thị toast lỗi, dữ liệu không bị mất trên UI.
- precondition: Merchant đã mở app, đang ở bước nhấn Lưu trong modal thêm/sửa badge. Môi trường test được cấu hình để giả lập API trả về lỗi 500.
- steps:
  1. Nhấn nút **+ Thêm Badge**.
  2. Điền đầy đủ thông tin hợp lệ (icon, tiêu đề, mô tả).
  3. Nhấn **Lưu** trong modal (trong khi API được cấu hình trả về lỗi 500).
- expected_result: Toast thông báo lưu thất bại xuất hiện (ví dụ: "Lưu không thành công, vui lòng thử lại" hoặc tương đương). Modal vẫn còn mở (hoặc dữ liệu đã nhập không bị xóa) để merchant có thể thử lại.

---

### TC-TB01-admin-badge-management-R06 — API lưu thứ tự/tiêu đề section thất bại — toast lỗi khi nhấn Lưu chính

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: API lưu thứ tự/tiêu đề section thất bại — hiển thị toast lỗi khi nhấn nút Lưu chính.
- precondition: Merchant đã kéo thả đổi thứ tự badge hoặc sửa tiêu đề section. Môi trường test được cấu hình để giả lập API trả về lỗi 500 khi gọi save.
- steps:
  1. Kéo thả một badge sang vị trí khác.
  2. Nhấn nút **Lưu** chính (trong khi API được cấu hình trả về lỗi 500).
- expected_result: Toast thông báo lưu thất bại xuất hiện. Thứ tự trên UI vẫn giữ nguyên (không bị reset về trạng thái cũ đột ngột mà không báo).
