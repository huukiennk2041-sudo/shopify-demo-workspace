test_cases:
  - id: TC-DP02-evidence-collection-submission
  - group: dispute-protection
  - linked_story: US-DP02-evidence-collection-submission
  - summary:
      happy: 13
      edge: 7
      error: 7
  - cases: (listed below)

> Linked story: [US-DP02-evidence-collection-submission](./US-DP02-evidence-collection-submission.md)
>
> **Mode: Mixed** — Backend (webhook handlers, API endpoints, PDF generation) + UI (evidence form, file upload, submit).
> `/self-test` dùng Integration mode cho các case backend (H01–H04, E03, E07, R03, R07) và Browser mode cho các case UI (H05–H13, E01–E02, E04–E06, R01–R02, R04–R06).
>
> Tổng: **27 test cases** — 13 happy / 7 edge / 7 error

---

## HAPPY

### TC-DP02-evidence-collection-submission-H01 — Auto-collect order data khi dispute được tạo
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Khi dispute record mới được tạo (từ US-DP01), backend tự động query Shopify GraphQL để thu thập dữ liệu order và lưu vào `dispute_evidence_drafts`.
- precondition: Dispute record vừa được tạo từ webhook (US-DP01 đã hoạt động). Order tồn tại trên Shopify với đầy đủ customer email, billing/shipping address, fulfillment data.
- steps:
  1. Trigger tạo dispute record mới (qua webhook `disputes/create` từ US-DP01)
  2. Đợi backend xử lý xong (polling `GET /api/disputes/:id/evidence` cho đến khi có data)
  3. Kiểm tra response trả về từ `GET /api/disputes/:id/evidence`
- expected_result: Response chứa các trường đã auto-fill: `customer_email_address`, `customer_first_name`, `customer_last_name`, `customer_purchase_ip`, `billing_address_*` (10 fields), `shipping_address_*` (10 fields), `product_description` từ line items. Dữ liệu khớp với order trên Shopify.

### TC-DP02-evidence-collection-submission-H02 — Proactive collect fulfillment data từ webhook orders/fulfilled
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Khi order được fulfill, webhook `orders/fulfilled` trigger backend thu thập fulfillment data và lưu vào `pre_dispute_evidence` — trước khi dispute xảy ra.
- precondition: App đã đăng ký webhook `orders/fulfilled`. Order tồn tại và vừa được fulfill với tracking number và carrier.
- steps:
  1. Fulfill order trên Shopify Admin (thêm tracking number + carrier)
  2. Đợi webhook `orders/fulfilled` được gửi tới backend
  3. Query DB bảng `pre_dispute_evidence` cho order đó
- expected_result: Bảng `pre_dispute_evidence` có record mới với `tracking_number`, `carrier`, `shipping_date` khớp với fulfillment vừa tạo.

### TC-DP02-evidence-collection-submission-H03 — Merge pre_dispute_evidence vào draft khi dispute tạo
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Khi dispute được tạo cho order đã có `pre_dispute_evidence` (đã fulfill trước), hệ thống merge fulfillment data vào `dispute_evidence_drafts`.
- precondition: Order đã fulfill → `pre_dispute_evidence` đã có fulfillment data. Dispute chưa tồn tại cho order này.
- steps:
  1. Trigger tạo dispute record cho order đã có `pre_dispute_evidence`
  2. `GET /api/disputes/:id/evidence`
- expected_result: Evidence draft chứa fulfillment data (tracking number, carrier, shipping date) từ `pre_dispute_evidence`, kết hợp với order data thu thập từ Shopify API.

### TC-DP02-evidence-collection-submission-H04 — Update evidence khi orders/updated với dispute NEEDS_RESPONSE
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Khi order được update (VD: thêm tracking mới) và order đó có dispute đang `NEEDS_RESPONSE`, backend tự động cập nhật evidence draft.
- precondition: Dispute tồn tại với status `NEEDS_RESPONSE`. Order được update trên Shopify (VD: thêm fulfillment mới).
- steps:
  1. Update order trên Shopify (thêm fulfillment hoặc tracking update)
  2. Đợi webhook `orders/updated` được xử lý
  3. `GET /api/disputes/:id/evidence`
- expected_result: Evidence draft được cập nhật với fulfillment/tracking data mới nhất. Các trường khác không bị mất.

### TC-DP02-evidence-collection-submission-H05 — Form evidence hiển thị với dữ liệu auto-fill
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant mở trang chi tiết dispute và thấy form evidence với các trường đã pre-fill từ order data.
- precondition: Dispute tồn tại với evidence draft đã auto-collect. Merchant đã đăng nhập.
- steps:
  1. Mở trang dispute detail (navigate tới `/disputes/:id`)
  2. Kiểm tra form evidence
- expected_result: Form hiển thị các trường đã pre-fill: customer email, tên, IP, billing address, shipping address, product description. Các trường chưa có data hiển thị trống để merchant điền.

### TC-DP02-evidence-collection-submission-H06 — Upload file bằng chứng thành công
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant upload file cho một trong 6 file fields (VD: shipping_documentation_file).
- precondition: Dispute ở trạng thái NEEDS_RESPONSE, chưa submit. Merchant có file PDF dưới 5MB.
- steps:
  1. Mở trang dispute detail
  2. Tại field **Shipping Documentation**, click **Upload file**
  3. Chọn file PDF (< 5MB)
  4. Đợi upload hoàn tất
- expected_result: File hiển thị tên + preview trong field. Không có error. File được upload qua Shopify Files API (không phải S3 riêng).

### TC-DP02-evidence-collection-submission-H07 — Auto-generate narrative template
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Hệ thống tự động generate narrative template bằng tiếng Anh cho trường `uncategorized_text` dựa trên order data.
- precondition: Dispute có evidence draft với đầy đủ order data (customer, fulfillment, product).
- steps:
  1. Mở trang dispute detail
  2. Scroll đến phần **Uncategorized Text / Narrative**
  3. Kiểm tra nội dung đã generate
- expected_result: Trường `uncategorized_text` chứa narrative template bằng tiếng Anh, bao gồm các sections: identity verification, fulfillment details, product description, communication, policies, conclusion. Dữ liệu order được interpolate vào template (tên khách, tracking number, ngày giao hàng...). Merchant có thể chỉnh sửa nội dung.

### TC-DP02-evidence-collection-submission-H08 — Form hiển thị sections theo reason PRODUCT_NOT_RECEIVED
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Form evidence hiển thị đúng sections ưu tiên cho dispute reason `PRODUCT_NOT_RECEIVED` — focus tracking/proof of delivery.
- precondition: Dispute có reason = `PRODUCT_NOT_RECEIVED`.
- steps:
  1. Mở trang dispute detail cho dispute reason PRODUCT_NOT_RECEIVED
  2. Kiểm tra layout form evidence
- expected_result: Form ưu tiên hiển thị: tracking number, carrier, shipping date, delivery status, shipping documentation file. Các sections liên quan fulfillment/POD nổi bật ở đầu form.

### TC-DP02-evidence-collection-submission-H09 — Form hiển thị sections theo reason FRAUDULENT
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Form evidence hiển thị đúng sections ưu tiên cho dispute reason `FRAUDULENT` — focus AVS/CVV/IP verification.
- precondition: Dispute có reason = `FRAUDULENT`.
- steps:
  1. Mở trang dispute detail cho dispute reason FRAUDULENT
  2. Kiểm tra layout form evidence
- expected_result: Form ưu tiên hiển thị: customer purchase IP, AVS/CVV check results, billing address match, customer email. Các sections liên quan identity verification nổi bật ở đầu form.

### TC-DP02-evidence-collection-submission-H10 — Save draft thành công
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant lưu draft evidence để quay lại chỉnh sửa sau.
- precondition: Dispute ở trạng thái NEEDS_RESPONSE, chưa submit. Form có dữ liệu (auto-fill + một số trường merchant đã chỉnh).
- steps:
  1. Mở trang dispute detail
  2. Chỉnh sửa một vài trường (VD: thêm narrative text)
  3. Click **Save Draft**
- expected_result: Toast hiển thị "Draft saved" (hoặc tương đương). Khi reload trang, dữ liệu đã chỉnh vẫn còn nguyên.

### TC-DP02-evidence-collection-submission-H11 — Review checklist đầy đủ trước submit
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant xem checklist và tất cả items đều passed.
- precondition: Dispute có evidence draft đầy đủ: required fields đã điền, file upload rõ nét, narrative hợp lý, deadline còn >= 2 ngày.
- steps:
  1. Mở trang dispute detail
  2. Kiểm tra phần **Checklist** trước khi submit
- expected_result: Checklist hiển thị tất cả items đã passed (tick xanh): required fields đã điền, file uploads ok, narrative logic, deadline >= 2 ngày. Nút Submit Evidence được enable.

### TC-DP02-evidence-collection-submission-H12 — Generate PDF thành công
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant click "Generate PDF" và hệ thống tổng hợp evidence thành PDF chuyên nghiệp.
- precondition: Evidence draft có đầy đủ text fields, narrative, và ít nhất 1 file upload.
- steps:
  1. Mở trang dispute detail
  2. Click **Generate PDF**
  3. Đợi PDF generate xong
  4. Preview PDF
- expected_result: PDF hiển thị preview với cấu trúc: (1) Cover page — order info + dispute summary, (2) Evidence sections theo dispute reason, (3) Embedded images từ file uploads, (4) Narrative text, (5) Fulfillment timeline. PDF rõ ràng, chuyên nghiệp.

### TC-DP02-evidence-collection-submission-H13 — Submit evidence thành công, form chuyển read-only
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant submit evidence thành công, hệ thống gọi Shopify API, form chuyển sang read-only.
- precondition: Evidence draft đầy đủ, checklist passed, PDF đã generate. Dispute ở NEEDS_RESPONSE.
- steps:
  1. Mở trang dispute detail
  2. Click **Submit Evidence**
  3. Xác nhận submit trong dialog (nếu có)
  4. Đợi xử lý hoàn tất
- expected_result: Toast hiển thị xác nhận evidence đã gửi thành công. Form chuyển sang read-only — tất cả fields bị disable, nút Submit biến mất hoặc disable. PDF đã được upload lên Shopify Files API và gán vào đúng file fields.

---

## EDGE

### TC-DP02-evidence-collection-submission-E01 — Upload file đúng 5MB (boundary)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant upload file có kích thước chính xác 5MB — đúng giới hạn tối đa cho phép.
- precondition: Dispute ở trạng thái NEEDS_RESPONSE. Có file PDF đúng 5MB.
- steps:
  1. Mở trang dispute detail
  2. Upload file PDF có kích thước đúng 5MB vào field bất kỳ
- expected_result: Upload thành công, file hiển thị trong field. Không có error.

### TC-DP02-evidence-collection-submission-E02 — Narrative template với order thiếu một số trường
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Order thiếu một số thông tin (VD: không có shipping address, không có tracking) — narrative template vẫn generate được với dữ liệu có sẵn.
- precondition: Dispute cho order thiếu shipping address và fulfillment data (chưa fulfill).
- steps:
  1. Mở trang dispute detail
  2. Kiểm tra narrative template đã generate
- expected_result: Narrative template vẫn được generate bằng tiếng Anh, các sections có data thì interpolate đúng, các sections thiếu data thì bỏ qua hoặc ghi rõ "Not available". Không có lỗi render hay placeholder chưa thay thế (VD: `{{tracking_number}}`).

### TC-DP02-evidence-collection-submission-E03 — Dispute tạo cho order chưa fulfill (không có pre_dispute_evidence)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Dispute được tạo cho order chưa bao giờ fulfill — không có record trong `pre_dispute_evidence`.
- precondition: Order chưa fulfill (chưa có tracking). Dispute vừa tạo.
- steps:
  1. Trigger tạo dispute cho order chưa fulfill
  2. `GET /api/disputes/:id/evidence`
- expected_result: Evidence draft vẫn được tạo thành công với order data từ Shopify API (customer, address, product). Các trường fulfillment (tracking, carrier, shipping_date) trống. Không có error do thiếu `pre_dispute_evidence`.

### TC-DP02-evidence-collection-submission-E04 — Re-generate PDF sau khi chỉnh sửa evidence
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant generate PDF, chỉnh sửa narrative, rồi generate lại — PDF mới phản ánh thay đổi.
- precondition: Dispute có evidence draft đầy đủ. PDF đã generate lần đầu.
- steps:
  1. Mở trang dispute detail (PDF đã generate)
  2. Chỉnh sửa narrative text
  3. Click **Generate PDF** lần nữa
  4. Preview PDF mới
- expected_result: PDF mới chứa nội dung narrative đã chỉnh sửa. PDF cũ bị thay thế. Preview hiển thị đúng bản mới.

### TC-DP02-evidence-collection-submission-E05 — Save draft nhiều lần liên tiếp
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant save draft nhiều lần, mỗi lần chỉnh sửa thêm — dữ liệu không bị mất hoặc ghi đè sai.
- precondition: Dispute ở trạng thái NEEDS_RESPONSE.
- steps:
  1. Mở trang dispute detail
  2. Chỉnh sửa field A → click **Save Draft**
  3. Chỉnh sửa field B → click **Save Draft**
  4. Reload trang
- expected_result: Cả field A và field B đều giữ giá trị mới nhất sau khi reload. Không có data bị mất từ lần save trước.

### TC-DP02-evidence-collection-submission-E06 — Deadline còn đúng 2 ngày (boundary cho checklist)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Dispute có deadline còn đúng 2 ngày — checklist item "deadline >= 2 ngày" vẫn passed.
- precondition: Dispute có `respond_by` date cách hiện tại đúng 2 ngày (48h).
- steps:
  1. Mở trang dispute detail
  2. Kiểm tra checklist item liên quan deadline
- expected_result: Checklist item deadline hiển thị passed (tick xanh). Submit vẫn được enable. Nếu deadline < 2 ngày thì item hiển thị warning.

### TC-DP02-evidence-collection-submission-E07 — Webhook orders/updated cho order không có dispute
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Webhook `orders/updated` đến cho order không có dispute nào — backend xử lý mà không lỗi.
- precondition: Order không có dispute record nào trong hệ thống.
- steps:
  1. Update order trên Shopify (VD: thêm note)
  2. Đợi webhook `orders/updated` được xử lý
  3. Kiểm tra logs backend
- expected_result: Backend nhận webhook, kiểm tra không có dispute NEEDS_RESPONSE cho order → bỏ qua (no-op). Không có error trong logs.

---

## ERROR

### TC-DP02-evidence-collection-submission-R01 — Upload file vượt quá 5MB
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant upload file lớn hơn 5MB — hệ thống từ chối với thông báo rõ ràng.
- precondition: Dispute ở trạng thái NEEDS_RESPONSE. Merchant có file > 5MB.
- steps:
  1. Mở trang dispute detail
  2. Upload file PDF 6MB vào field bất kỳ
- expected_result: Upload bị từ chối. Hiển thị error message: "File size exceeds 5MB limit" (hoặc tương đương). File không được lưu. Các field khác không bị ảnh hưởng.

### TC-DP02-evidence-collection-submission-R02 — Upload file sai định dạng
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant upload file không phải PDF/PNG/JPG — hệ thống từ chối.
- precondition: Dispute ở trạng thái NEEDS_RESPONSE. Merchant có file .docx hoặc .gif.
- steps:
  1. Mở trang dispute detail
  2. Upload file `.docx` vào field bất kỳ
- expected_result: Upload bị từ chối. Hiển thị error message: "Only PDF, PNG, and JPG files are accepted" (hoặc tương đương). File không được lưu.

### TC-DP02-evidence-collection-submission-R03 — Submit evidence thất bại (API error) và retry
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Shopify API trả về lỗi khi submit — merchant thấy error và có thể thử lại.
- precondition: Dispute đầy đủ evidence, sẵn sàng submit. Shopify API sẽ trả error (VD: timeout, 500).
- steps:
  1. Mở trang dispute detail
  2. Click **Submit Evidence**
  3. Đợi response (giả lập Shopify API lỗi)
  4. Kiểm tra UI sau khi lỗi
- expected_result: Error message hiển thị rõ ràng cho merchant (VD: "Failed to submit evidence. Please try again."). Form vẫn editable — không chuyển read-only. Nút Submit vẫn enable để merchant retry.

### TC-DP02-evidence-collection-submission-R04 — Submit evidence lần 2 sau khi đã submit thành công
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant cố submit evidence lần nữa sau khi đã submit thành công — hệ thống chặn.
- precondition: Dispute đã submit evidence thành công. Form đang ở trạng thái read-only.
- steps:
  1. Mở trang dispute detail (đã submit)
  2. Cố gắng trigger submit (VD: gọi trực tiếp `POST /api/disputes/:id/evidence/submit`)
- expected_result: API trả về error (VD: `400 Bad Request` hoặc `409 Conflict`) với message "Evidence already submitted". Không có mutation nào được gọi tới Shopify. UI vẫn read-only.

### TC-DP02-evidence-collection-submission-R05 — Merchant truy cập dispute không thuộc shop mình
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant cố truy cập evidence form của dispute thuộc shop khác.
- precondition: Merchant đã đăng nhập với shop A. Dispute thuộc shop B.
- steps:
  1. Gọi `GET /api/disputes/:id/evidence` với dispute ID thuộc shop khác
- expected_result: API trả về `403 Forbidden` hoặc `404 Not Found`. Không trả về bất kỳ evidence data nào của shop khác.

### TC-DP02-evidence-collection-submission-R06 — Checklist chưa đầy đủ, submit bị chặn
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant cố submit khi checklist còn items chưa passed — hệ thống chặn.
- precondition: Dispute có evidence draft nhưng thiếu required fields (VD: chưa upload shipping documentation cho reason PRODUCT_NOT_RECEIVED).
- steps:
  1. Mở trang dispute detail
  2. Kiểm tra checklist — có items chưa passed
  3. Click **Submit Evidence**
- expected_result: Submit bị chặn. Hiển thị thông báo cụ thể liệt kê các items chưa đạt (VD: "Missing: Shipping documentation file"). Nút Submit bị disable hoặc click không có hiệu lực.

### TC-DP02-evidence-collection-submission-R07 — Generate PDF thất bại
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Backend không generate được PDF (VD: service lỗi) — merchant thấy error và form không bị ảnh hưởng.
- precondition: Evidence draft có data. PDF generation service gặp lỗi.
- steps:
  1. Mở trang dispute detail
  2. Click **Generate PDF**
  3. Đợi response (backend trả lỗi)
- expected_result: Error message hiển thị cho merchant (VD: "Failed to generate PDF. Please try again."). Form evidence vẫn editable, dữ liệu không bị mất. Merchant có thể thử Generate PDF lại.
