---
test_cases:
  - id: TC-TB03-auth-multi-tenant
    group: trust-badge
    linked_story: US-TB03-auth-multi-tenant
    summary:
      happy: 5
      edge:  4
      error: 5
    cases:

      # ── HAPPY ──────────────────────────────────────────────────────────────

      - id: TC-TB03-auth-multi-tenant-H01
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant cài app lần đầu — OAuth flow hoàn tất, session được lưu thành công
        precondition: >
          App đã đăng ký trên Partner Dashboard với API key và API secret hợp lệ.
          Merchant đang dùng development store chưa cài app này.
        steps:
          - Merchant truy cập link cài đặt app (hoặc nhấn Install trên Shopify App Store).
          - Shopify hiển thị OAuth consent screen với các quyền app yêu cầu.
          - Merchant nhấn **Install app** để chấp nhận.
          - Shopify redirect về app callback URL kèm `code` và `shop` params.
          - App backend exchange `code` lấy access token, lưu session vào database.
        expected_result: >
          Merchant được redirect vào app (dashboard hoặc trang chủ) mà không bị lỗi.
          Database có bản ghi session/token cho shop domain của merchant.
          Mọi request tiếp theo từ frontend gửi kèm session identifier hợp lệ đều nhận được response 200.

      - id: TC-TB03-auth-multi-tenant-H02
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Merchant đã cài app mở lại — app tự load đúng dữ liệu shop, không yêu cầu chọn thủ công
        precondition: >
          Merchant đã cài app thành công (H01 đã pass).
          Session hợp lệ đang tồn tại trong database.
        steps:
          - Merchant mở app từ Shopify Admin (Admin → Apps → tên app).
          - Frontend gửi `GET /api/badges` kèm session identifier (URL params hoặc header) của shop hiện tại.
        expected_result: >
          Response 200, body là danh sách badges thuộc đúng shop của merchant.
          Merchant không thấy màn hình OAuth hay prompt đăng nhập lại.
          Không có trường `shop` của store khác lẫn trong kết quả.

      - id: TC-TB03-auth-multi-tenant-H03
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Admin API endpoint trả dữ liệu khi request có session hợp lệ
        precondition: >
          Merchant đã cài app, session hợp lệ tồn tại trong database.
          Ít nhất 1 badge đã được tạo cho shop này.
        steps:
          - Gửi `GET /api/badges` với header hoặc URL param chứa session identifier hợp lệ của shop.
        expected_result: >
          Response 200 với body JSON là mảng badges của đúng shop.
          Không có badge nào của shop khác trong kết quả.

      - id: TC-TB03-auth-multi-tenant-H04
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: App Proxy trả dữ liệu badge khi HMAC hợp lệ và đúng shop
        precondition: >
          Merchant đã cài app, có ít nhất 1 badge active cho shop này.
          App Proxy đã được cấu hình trên Partner Dashboard.
        steps:
          - Shopify gửi `GET /proxy/badges?shop=<shop-domain>&signature=<hmac>&...` đến App Proxy endpoint của app (Shopify tự tạo HMAC từ API secret).
        expected_result: >
          Response 200 với body JSON là danh sách badges active của đúng `shop` trong query params.
          Backend không yêu cầu merchant login hay session.

      - id: TC-TB03-auth-multi-tenant-H05
        test-result: PENDING
        test-result-note: ""
        type: happy_path
        description: Hai shop khác nhau cài app — mỗi shop thấy đúng dữ liệu của mình (data isolation)
        precondition: >
          Shop A và Shop B đều đã cài app thành công và có session hợp lệ.
          Shop A có badge "Badge A1", Shop B có badge "Badge B1".
        steps:
          - Gửi `GET /api/badges` với session của Shop A.
          - Gửi `GET /api/badges` với session của Shop B.
        expected_result: >
          Request từ Shop A: response chỉ chứa "Badge A1", không có "Badge B1".
          Request từ Shop B: response chỉ chứa "Badge B1", không có "Badge A1".

      # ── EDGE ───────────────────────────────────────────────────────────────

      - id: TC-TB03-auth-multi-tenant-E01
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Merchant cài lại app (reinstall) — session cũ bị thay thế, session mới hợp lệ
        precondition: >
          Merchant đã cài app trước đó (session cũ tồn tại trong database).
          Merchant đã gỡ app rồi cài lại.
        steps:
          - Merchant thực hiện lại luồng cài app (OAuth flow như H01).
          - Sau khi cài lại thành công, gửi `GET /api/badges` với session mới.
        expected_result: >
          App hoàn tất OAuth, lưu token mới cho shop.
          Request với session mới nhận response 200.
          Session cũ (nếu còn lưu) không gây xung đột — backend dùng token mới nhất.

      - id: TC-TB03-auth-multi-tenant-E02
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Session hết hạn — merchant mở lại app, được redirect OAuth để làm mới session
        precondition: >
          Session của merchant trong database đã hết hạn hoặc bị xóa.
        steps:
          - Merchant mở app từ Shopify Admin.
          - Frontend gửi `GET /api/badges` kèm session identifier đã hết hạn.
        expected_result: >
          Backend trả về 401 hoặc redirect về OAuth flow.
          Merchant không thấy dữ liệu của phiên cũ.
          Sau khi hoàn tất OAuth mới, merchant truy cập được app bình thường.

      - id: TC-TB03-auth-multi-tenant-E03
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: App Proxy nhận request với nhiều query params ngoài `shop` và `signature` — HMAC vẫn validate đúng
        precondition: >
          App Proxy đã cấu hình. Shopify gửi request kèm các params mặc định
          (ví dụ: `path_prefix`, `timestamp`, `shop`, `signature`).
        steps:
          - Shopify gửi `GET /proxy/badges?shop=<shop>&path_prefix=<prefix>&timestamp=<ts>&signature=<hmac>` đến App Proxy endpoint.
        expected_result: >
          Backend validate HMAC thành công (tính HMAC trên toàn bộ params theo thứ tự alphabet, trừ `signature`).
          Response 200 với dữ liệu badge đúng shop.

      - id: TC-TB03-auth-multi-tenant-E04
        test-result: PENDING
        test-result-note: ""
        type: edge_case
        description: Shop domain chứa subdomain đầy đủ (ví dụ `my-store-123.myshopify.com`) — lọc và lưu đúng
        precondition: >
          Merchant cài app với shop domain dạng `my-store-123.myshopify.com`.
        steps:
          - Merchant hoàn tất OAuth flow với shop domain `my-store-123.myshopify.com`.
          - Gửi `GET /api/badges` kèm session của shop này.
          - Kiểm tra database: trường `shop` trong bảng badges/session chứa đúng domain.
        expected_result: >
          OAuth thành công, session lưu đúng domain `my-store-123.myshopify.com`.
          Response `GET /api/badges` trả về badges được filter theo đúng domain đó.
          Database không lưu domain bị cắt ngắn hay biến đổi.

      # ── ERROR ──────────────────────────────────────────────────────────────

      - id: TC-TB03-auth-multi-tenant-R01
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Admin API endpoint bị gọi không có session identifier — trả về 401
        precondition: Không có session identifier nào được gửi kèm request.
        steps:
          - Gửi `GET /api/badges` không có session identifier (không có URL param, không có header auth).
        expected_result: >
          Response 401 Unauthorized.
          Body JSON chứa thông báo lỗi, ví dụ `{ "statusCode": 401, "message": "Unauthorized" }`.
          Không có dữ liệu badge nào bị trả về.

      - id: TC-TB03-auth-multi-tenant-R02
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Admin API endpoint bị gọi với session identifier giả/không hợp lệ — trả về 401
        precondition: Có session identifier trong request nhưng giá trị không tồn tại trong database.
        steps:
          - Gửi `GET /api/badges` kèm session identifier giả, ví dụ `?shop=fake-shop.myshopify.com&token=invalidtoken123`.
        expected_result: >
          Response 401 Unauthorized.
          Body JSON chứa thông báo lỗi.
          Không có dữ liệu nào bị lộ.

      - id: TC-TB03-auth-multi-tenant-R03
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: App Proxy nhận request với HMAC sai — backend từ chối
        precondition: App Proxy endpoint đang chạy với API secret hợp lệ được cấu hình.
        steps:
          - Gửi `GET /proxy/badges?shop=<shop-domain>&signature=invalidsignature&timestamp=<ts>` đến App Proxy endpoint.
        expected_result: >
          Response 403 Forbidden hoặc 401 Unauthorized.
          Body JSON hoặc text chứa thông báo lỗi xác thực HMAC.
          Không có dữ liệu badge nào bị trả về.

      - id: TC-TB03-auth-multi-tenant-R04
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: App Proxy nhận request không có HMAC signature — backend từ chối
        precondition: App Proxy endpoint đang chạy.
        steps:
          - Gửi `GET /proxy/badges?shop=<shop-domain>` đến App Proxy endpoint (thiếu param `signature`).
        expected_result: >
          Response 403 Forbidden hoặc 400 Bad Request.
          Backend không trả về dữ liệu badge.
          Thông báo lỗi cho biết thiếu hoặc không hợp lệ HMAC signature.

      - id: TC-TB03-auth-multi-tenant-R05
        test-result: PENDING
        test-result-note: ""
        type: error_case
        description: Merchant A cố truy cập dữ liệu của Shop B qua admin API — không thấy dữ liệu Shop B
        precondition: >
          Shop A và Shop B đều đã cài app.
          Shop B có badge "Badge B1".
          Tester có session hợp lệ của Shop A.
        steps:
          - Gửi `GET /api/badges` kèm session hợp lệ của Shop A nhưng thêm query param `shop=shop-b.myshopify.com` để cố override shop filter.
        expected_result: >
          Response chỉ chứa badges của Shop A (session quyết định shop, không phải query param).
          "Badge B1" không xuất hiện trong kết quả.
          Backend sử dụng shop domain từ session đã validate, bỏ qua mọi giá trị `shop` do client tự truyền.
---

> **Linked story:** [US-TB03-auth-multi-tenant](../US-TB03-auth-multi-tenant.md)
>
> **Mode:** Backend — tất cả test cases được thực hiện qua HTTP request (curl hoặc script); không có bước UI trình duyệt.
>
> **Tổng số test cases:** 14 — 5 happy / 4 edge / 5 error
>
> **Lưu ý:** Cần tạo app trên Partner Dashboard và cấu hình `.env` với `SHOPIFY_API_KEY` / `SHOPIFY_API_SECRET` trước khi chạy bất kỳ test case nào (xem Open questions #4 trong story).

## HAPPY

### TC-TB03-auth-multi-tenant-H01 — Merchant cài app lần đầu qua OAuth flow thành công

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant truy cập link cài đặt, chấp nhận OAuth consent, app lưu session vào database.
- precondition: App đã đăng ký trên Partner Dashboard. Merchant dùng development store chưa cài app.
- steps:
  1. Merchant truy cập link cài đặt app (hoặc nhấn Install trên Shopify App Store).
  2. Shopify hiển thị OAuth consent screen với các quyền app yêu cầu.
  3. Merchant nhấn **Install app** để chấp nhận.
  4. Shopify redirect về app callback URL kèm `code` và `shop` params.
  5. App backend exchange `code` lấy access token, lưu session/token vào database.
- expected_result: Merchant được redirect vào app (dashboard) mà không có lỗi. Database có bản ghi session/token cho shop domain. Mọi request tiếp theo gửi session hợp lệ đều nhận 200.

---

### TC-TB03-auth-multi-tenant-H02 — Merchant mở lại app, tự load đúng dữ liệu shop

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant đã cài app mở lại từ Shopify Admin — app tải đúng dữ liệu shop mà không yêu cầu thao tác thủ công.
- precondition: Merchant đã cài app thành công. Session hợp lệ tồn tại trong database.
- steps:
  1. Merchant mở app từ Shopify Admin (Admin → Apps → tên app).
  2. Frontend gửi `GET /api/badges` kèm session identifier của shop hiện tại.
- expected_result: Response 200 với danh sách badges của đúng shop. Không có màn hình OAuth hay prompt đăng nhập. Không có dữ liệu shop khác lẫn trong kết quả.

---

### TC-TB03-auth-multi-tenant-H03 — Admin API endpoint trả dữ liệu khi có session hợp lệ

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Gọi admin API với session hợp lệ — nhận được dữ liệu badge của đúng shop.
- precondition: Merchant đã cài app. Session hợp lệ tồn tại. Ít nhất 1 badge đã tạo cho shop này.
- steps:
  1. Gửi `GET /api/badges` với header hoặc URL param chứa session identifier hợp lệ của shop.
- expected_result: Response 200, body là mảng badges của đúng shop. Không có badge của shop khác trong kết quả.

---

### TC-TB03-auth-multi-tenant-H04 — App Proxy trả dữ liệu badge khi HMAC hợp lệ

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Shopify gửi request đến App Proxy với HMAC hợp lệ — backend xác thực và trả dữ liệu badge.
- precondition: Merchant đã cài app. Có ít nhất 1 badge active. App Proxy đã cấu hình trên Partner Dashboard.
- steps:
  1. Shopify gửi `GET /proxy/badges?shop=<shop-domain>&signature=<hmac>&timestamp=<ts>` đến App Proxy endpoint (Shopify tự tạo HMAC từ API secret).
- expected_result: Response 200 với body JSON là danh sách badges active của đúng shop. Backend không yêu cầu merchant login hay session.

---

### TC-TB03-auth-multi-tenant-H05 — Hai shop khác nhau cài app, mỗi shop thấy đúng dữ liệu của mình

- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Kiểm tra data isolation — Shop A và Shop B không thấy dữ liệu của nhau.
- precondition: Shop A và Shop B đều đã cài app. Shop A có badge "Badge A1", Shop B có badge "Badge B1".
- steps:
  1. Gửi `GET /api/badges` với session của Shop A.
  2. Gửi `GET /api/badges` với session của Shop B.
- expected_result: Request từ Shop A chỉ trả về "Badge A1", không có "Badge B1". Request từ Shop B chỉ trả về "Badge B1", không có "Badge A1".

---

## EDGE

### TC-TB03-auth-multi-tenant-E01 — Merchant cài lại app (reinstall) — session mới hợp lệ, không xung đột

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant gỡ app rồi cài lại — session cũ được thay thế bởi session mới, app hoạt động bình thường.
- precondition: Merchant đã cài app trước đó (session cũ tồn tại trong database). Merchant đã gỡ app rồi cài lại.
- steps:
  1. Merchant thực hiện lại luồng cài app (OAuth flow như H01).
  2. Sau khi cài lại thành công, gửi `GET /api/badges` với session mới.
- expected_result: App hoàn tất OAuth, lưu token mới. Request với session mới nhận 200. Session cũ không gây xung đột — backend dùng token mới nhất.

---

### TC-TB03-auth-multi-tenant-E02 — Session hết hạn — merchant được redirect OAuth để làm mới

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Session đã hết hạn trong database — merchant mở app được redirect OAuth thay vì thấy dữ liệu cũ.
- precondition: Session của merchant trong database đã hết hạn hoặc bị xóa.
- steps:
  1. Merchant mở app từ Shopify Admin.
  2. Frontend gửi `GET /api/badges` kèm session identifier đã hết hạn.
- expected_result: Backend trả về 401 hoặc redirect về OAuth flow. Merchant không thấy dữ liệu của phiên cũ. Sau khi hoàn tất OAuth mới, merchant truy cập được app bình thường.

---

### TC-TB03-auth-multi-tenant-E03 — App Proxy nhận request với nhiều query params — HMAC vẫn validate đúng

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Shopify gửi kèm các params mặc định như `path_prefix`, `timestamp` — HMAC vẫn được tính và validate đúng trên toàn bộ params.
- precondition: App Proxy đã cấu hình. Shopify gửi request kèm các params mặc định.
- steps:
  1. Shopify gửi `GET /proxy/badges?shop=<shop>&path_prefix=<prefix>&timestamp=<ts>&signature=<hmac>` đến App Proxy endpoint.
- expected_result: Backend validate HMAC thành công (tính HMAC trên toàn bộ params theo thứ tự alphabet, trừ `signature`). Response 200 với dữ liệu badge đúng shop.

---

### TC-TB03-auth-multi-tenant-E04 — Shop domain dạng `my-store-123.myshopify.com` — lưu và lọc đúng

- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Shop domain với subdomain có số và dấu gạch ngang — backend lưu nguyên vẹn và dùng làm filter chính xác.
- precondition: Merchant cài app với shop domain `my-store-123.myshopify.com`.
- steps:
  1. Merchant hoàn tất OAuth flow với shop domain `my-store-123.myshopify.com`.
  2. Gửi `GET /api/badges` kèm session của shop này.
  3. Kiểm tra database: trường `shop` trong bảng session/badges chứa đúng domain.
- expected_result: OAuth thành công, session lưu đúng `my-store-123.myshopify.com`. Response `GET /api/badges` trả về badges filter theo đúng domain đó. Database không lưu domain bị cắt ngắn hay biến đổi.

---

## ERROR

### TC-TB03-auth-multi-tenant-R01 — Admin API không có session identifier — trả về 401

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Gọi admin API hoàn toàn không có session identifier — backend từ chối với 401.
- precondition: Không có session identifier nào được gửi kèm request.
- steps:
  1. Gửi `GET /api/badges` không có session identifier (không có URL param, không có header auth).
- expected_result: Response 401 Unauthorized. Body JSON chứa thông báo lỗi, ví dụ `{ "statusCode": 401, "message": "Unauthorized" }`. Không có dữ liệu badge nào bị trả về.

---

### TC-TB03-auth-multi-tenant-R02 — Admin API với session identifier giả — trả về 401

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Session identifier tồn tại trong request nhưng không hợp lệ (giả mạo) — backend từ chối với 401.
- precondition: Tester tự tạo session identifier không hợp lệ.
- steps:
  1. Gửi `GET /api/badges` kèm session identifier giả, ví dụ `?shop=fake-shop.myshopify.com&token=invalidtoken123`.
- expected_result: Response 401 Unauthorized. Body JSON chứa thông báo lỗi. Không có dữ liệu nào bị lộ.

---

### TC-TB03-auth-multi-tenant-R03 — App Proxy nhận HMAC sai — backend từ chối

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Request đến App Proxy có param `signature` nhưng giá trị sai — backend xác thực HMAC thất bại và từ chối.
- precondition: App Proxy endpoint đang chạy với API secret hợp lệ được cấu hình.
- steps:
  1. Gửi `GET /proxy/badges?shop=<shop-domain>&signature=invalidsignature&timestamp=<ts>` đến App Proxy endpoint.
- expected_result: Response 403 Forbidden hoặc 401 Unauthorized. Body chứa thông báo lỗi xác thực HMAC. Không có dữ liệu badge nào bị trả về.

---

### TC-TB03-auth-multi-tenant-R04 — App Proxy không có HMAC signature — backend từ chối

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Request đến App Proxy hoàn toàn thiếu param `signature` — backend từ chối vì không thể xác thực.
- precondition: App Proxy endpoint đang chạy.
- steps:
  1. Gửi `GET /proxy/badges?shop=<shop-domain>` đến App Proxy endpoint (thiếu param `signature`).
- expected_result: Response 403 Forbidden hoặc 400 Bad Request. Backend không trả về dữ liệu badge. Thông báo lỗi cho biết thiếu hoặc không hợp lệ HMAC signature.

---

### TC-TB03-auth-multi-tenant-R05 — Merchant A cố override shop param để lấy dữ liệu Shop B — bị chặn

- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant A gửi session hợp lệ của mình nhưng cố tình truyền `shop=shop-b.myshopify.com` — backend bỏ qua override, chỉ dùng shop từ session.
- precondition: Shop A và Shop B đều đã cài app. Shop B có badge "Badge B1". Tester có session hợp lệ của Shop A.
- steps:
  1. Gửi `GET /api/badges` kèm session hợp lệ của Shop A và thêm query param `shop=shop-b.myshopify.com`.
- expected_result: Response chỉ chứa badges của Shop A. "Badge B1" không xuất hiện. Backend sử dụng shop domain từ session đã validate, bỏ qua giá trị `shop` do client tự truyền.
