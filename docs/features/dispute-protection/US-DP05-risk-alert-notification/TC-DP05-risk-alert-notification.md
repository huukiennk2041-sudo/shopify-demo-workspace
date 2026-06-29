test_cases:
  - id: TC-DP05-risk-alert-notification
  - group: dispute-protection
  - linked_story: US-DP05-risk-alert-notification
  - summary:
      happy: 10
      edge: 11
      error: 3

> **Story:** [US-DP05-risk-alert-notification](./US-DP05-risk-alert-notification.md)
> **Mode:** Mixed — Backend integration (REFINE filters, email, DB) + UI (Settings page)
> **Total:** 24 test cases (10 happy / 11 edge / 3 error)

---

## HAPPY

### TC-DP05-risk-alert-notification-H01 — Full flow: đơn mới alert EMAIL_IN_APP → in-app + email
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng mới được score bởi DP04 với alertLevel = EMAIL_IN_APP. REFINE chạy 4 filters, không bị SKIP/BOOST/SOFTEN. Merchant nhận cả in-app notification và email.
- precondition: Shop đã bật Dispute Protection. emailAlertEnabled = true, emailAlertMinLevel = EMAIL_IN_APP (default). Đơn hàng chưa cancel, chưa có dispute record, chưa có notification trong 24h. Customer email không nằm trong blocklist, numberOfOrders < 10 (không VIP).
- steps:
  1. Tạo đơn hàng trên dev shop sao cho DP04 score ra alertLevel = EMAIL_IN_APP (VD: Shopify riskLevel = MEDIUM, Blockify score 40-59)
  2. Chờ webhook `orders/create` trigger → DP04 scoreOrder() → processAlert()
  3. Kiểm tra bảng `dispute_risk_notification` — có record mới cho orderId này
  4. Kiểm tra email inbox của shop owner
- expected_result:
  - Bảng `dispute_risk_notification` có record với: orderId, shopId, alertLevel = EMAIL_IN_APP, severity = warning, read = false
  - Email được gửi đến shop owner email với subject chứa "HIGH RISK" và order name
  - Bảng `dispute_risk_score` KHÔNG bị thay đổi bởi REFINE (alertLevel giữ nguyên giá trị từ DP04)

### TC-DP05-risk-alert-notification-H02 — URGENT alert → email + in-app critical
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng score ra alertLevel = URGENT. Hệ thống gửi email + tạo in-app notification với severity = critical.
- precondition: Shop đã bật Dispute Protection. emailAlertEnabled = true, emailAlertMinLevel = EMAIL_IN_APP. Đơn chưa cancel, chưa dispute, chưa notification 24h. Customer không blocklist, không VIP.
- steps:
  1. Tạo đơn hàng sao cho DP04 output alertLevel = URGENT (VD: Shopify riskLevel = HIGH, Blockify score >= 40, hoặc recommendation = CANCEL)
  2. Chờ webhook trigger → scoreOrder() → processAlert()
  3. Kiểm tra bảng `dispute_risk_notification`
  4. Kiểm tra email inbox
- expected_result:
  - `dispute_risk_notification` record với alertLevel = URGENT, severity = critical
  - Email subject chứa "URGENT"
  - Email body chứa gợi ý: "Cân nhắc tạm giữ hoặc huỷ đơn"

### TC-DP05-risk-alert-notification-H03 — IN_APP alert → in-app only, không email
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng score ra alertLevel = IN_APP. Hệ thống chỉ tạo in-app notification, không gửi email (vì IN_APP < emailAlertMinLevel default EMAIL_IN_APP).
- precondition: emailAlertEnabled = true, emailAlertMinLevel = EMAIL_IN_APP (default). Đơn clean (không cancel, không dispute, không cooldown). Customer bình thường.
- steps:
  1. Tạo đơn hàng sao cho DP04 output alertLevel = IN_APP (VD: Shopify riskLevel = MEDIUM, Blockify score 0-19)
  2. Chờ webhook trigger → processAlert()
  3. Kiểm tra bảng `dispute_risk_notification`
  4. Kiểm tra email inbox
- expected_result:
  - `dispute_risk_notification` record với alertLevel = IN_APP, severity = info
  - KHÔNG có email gửi đi (IN_APP < EMAIL_IN_APP)

### TC-DP05-risk-alert-notification-H04 — NO_ALERT → không gửi gì
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng score ra alertLevel = NO_ALERT. Hệ thống không tạo notification, không gửi email.
- precondition: Đơn clean. Customer bình thường.
- steps:
  1. Tạo đơn hàng sao cho DP04 output alertLevel = NO_ALERT (VD: Shopify riskLevel = LOW, Blockify score 0-19)
  2. Chờ webhook trigger → processAlert()
  3. Kiểm tra bảng `dispute_risk_notification`
  4. Kiểm tra email inbox
- expected_result:
  - KHÔNG có record mới trong `dispute_risk_notification`
  - KHÔNG có email gửi đi

### TC-DP05-risk-alert-notification-H05 — Filter 3 BOOST: blocklist email → tăng 1 bậc
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Customer email nằm trong blocklist → alert level được BOOST lên 1 bậc. VD: IN_APP → EMAIL_IN_APP.
- precondition: Đơn clean. Customer email đã được thêm vào bảng `rules` (criteria=email, priority=blacklist) trước đó. DP04 score ra alertLevel = IN_APP.
- steps:
  1. Thêm email customer (VD: fraud@test.com) vào blocklist shop qua API hoặc UI blocking rules
  2. Tạo đơn hàng với customer email = fraud@test.com sao cho DP04 output alertLevel = IN_APP
  3. Chờ webhook trigger → processAlert()
  4. Kiểm tra `dispute_risk_notification`
- expected_result:
  - `dispute_risk_notification` record với finalAlertLevel = EMAIL_IN_APP (BOOST từ IN_APP)
  - Email được gửi (vì EMAIL_IN_APP >= minLevel default)
  - Bảng `dispute_risk_score`.alertLevel vẫn = IN_APP (không bị thay đổi)

### TC-DP05-risk-alert-notification-H06 — Filter 3 SOFTEN: VIP customer → giảm 1 bậc
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Customer VIP (>= 10 đơn thành công) → alert level được SOFTEN xuống 1 bậc. VD: URGENT → EMAIL_IN_APP.
- precondition: Đơn clean. Customer có numberOfOrders >= 10 (VIP). Email KHÔNG nằm trong blocklist. DP04 score ra alertLevel = URGENT.
- steps:
  1. Tạo đơn hàng với customer có >= 10 đơn thành công, sao cho DP04 output alertLevel = URGENT
  2. Chờ webhook trigger → processAlert()
  3. Kiểm tra `dispute_risk_notification`
- expected_result:
  - `dispute_risk_notification` record với finalAlertLevel = EMAIL_IN_APP (SOFTEN từ URGENT)
  - Bảng `dispute_risk_score`.alertLevel vẫn = URGENT

### TC-DP05-risk-alert-notification-H07 — Settings UI: toggle email + chọn minLevel
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant mở Settings, thay đổi notification preferences, save thành công.
- precondition: Merchant đã đăng nhập, Dispute Protection đã bật.
- steps:
  1. Mở trang Settings của Dispute Protection
  2. Tìm section "Risk Alert Notifications"
  3. Tắt toggle email alert (emailAlertEnabled = false)
  4. Save settings
  5. Bật lại toggle email alert
  6. Chọn dropdown minLevel = URGENT
  7. Save settings
  8. `GET /dispute/settings` kiểm tra giá trị
- expected_result:
  - Section "Risk Alert Notifications" hiển thị với toggle email + dropdown minLevel
  - Khi tắt email toggle, dropdown minLevel bị ẩn/disabled
  - Sau save lần 2: `emailAlertEnabled = true`, `emailAlertMinLevel = URGENT`
  - API GET trả về đúng giá trị đã save

### TC-DP05-risk-alert-notification-H08 — Email format: 3 phần, subject tiếng Anh, không signals
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Kiểm tra nội dung email risk alert đúng format theo AC7 — không chứa chi tiết signals.
- precondition: emailAlertEnabled = true. Đơn trigger alert EMAIL_IN_APP hoặc URGENT.
- steps:
  1. Trigger email risk alert cho 1 đơn hàng (từ H01 hoặc H02)
  2. Mở email trong inbox
  3. Kiểm tra subject line
  4. Kiểm tra nội dung email body
- expected_result:
  - Subject tiếng Anh, format: "Blockify: [LEVEL] Order #[name] — Action Required"
  - Email body có 3 phần: (1) header với alert level + order info, (2) gợi ý hành động chung (không liệt kê signal cụ thể), (3) CTA button "View Details in Blockify"
  - KHÔNG có chi tiết signals (tên signal, điểm, nhóm) trong email
  - CTA link trỏ đến app URL đúng

### TC-DP05-risk-alert-notification-H09 — Gợi ý hành động khác nhau theo 3 mức
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Mỗi mức alert có gợi ý hành động khác nhau trong email và in-app notification.
- precondition: emailAlertEnabled = true, emailAlertMinLevel = IN_APP (để test cả 3 mức gửi email).
- steps:
  1. Trigger 3 đơn hàng với alert levels: IN_APP, EMAIL_IN_APP, URGENT
  2. Kiểm tra nội dung gợi ý trong `dispute_risk_notification` records
  3. Kiểm tra nội dung email (cho EMAIL_IN_APP và URGENT)
- expected_result:
  - IN_APP: gợi ý chứa "Xem chi tiết rủi ro trong Blockify"
  - EMAIL_IN_APP: gợi ý chứa "Xác minh danh tính khách hàng trước khi fulfill"
  - URGENT: gợi ý chứa "Cân nhắc tạm giữ hoặc huỷ đơn"

### TC-DP05-risk-alert-notification-H10 — REFINE exception → scoring vẫn safe
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: processAlert() throw exception (VD: DB connection drop khi tạo notification) → scoring từ DP04 không bị ảnh hưởng.
- precondition: DP04 đã score đơn hàng thành công. Giả lập lỗi trong processAlert() (VD: notification table bị lock/unavailable).
- steps:
  1. Tạo đơn hàng trigger scoring + alert
  2. Giả lập processAlert() throw error (VD: disconnect DB giữa chừng)
  3. Kiểm tra bảng `dispute_risk_score`
  4. Kiểm tra backend logs
- expected_result:
  - Bảng `dispute_risk_score` có record scoring đầy đủ (DP04 data intact)
  - Backend log có error message từ processAlert() (VD: "Risk alert processing failed for order X: ...")
  - Webhook handler trả về thành công (không retry vì scoring đã save)

---

## EDGE

### TC-DP05-risk-alert-notification-E01 — Filter 1: đơn đã cancel → SKIP
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng đã bị cancel (cancelledAt != null) → Filter 1 trả SKIP, không gửi notification.
- precondition: DP04 đã score đơn với alertLevel cao (VD: URGENT). Đơn đã bị cancel trên Shopify.
- steps:
  1. Tạo đơn hàng → DP04 score xong
  2. Cancel đơn hàng trên Shopify admin
  3. Trigger re-score (webhook orders/updated)
  4. Kiểm tra `dispute_risk_notification`
- expected_result:
  - KHÔNG có record mới trong `dispute_risk_notification` (Filter 1 SKIP)
  - KHÔNG có email

### TC-DP05-risk-alert-notification-E02 — Filter 1: đơn đã có dispute record → SKIP
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng đã có dispute record trong bảng `dispute_records` → Filter 1 trả SKIP.
- precondition: DP04 đã score đơn với alertLevel cao. Đơn này đã có dispute record (tạo bởi DP01 khi dispute webhook đến).
- steps:
  1. Đơn hàng đã có dispute record (VD: merchant đã bị chargeback cho đơn này)
  2. Trigger re-score cho đơn này
  3. Kiểm tra `dispute_risk_notification`
- expected_result:
  - KHÔNG có record mới trong `dispute_risk_notification`
  - Log ghi nhận: "Order [id] skipped — has existing dispute record"

### TC-DP05-risk-alert-notification-E03 — Filter 2: cooldown 24h chưa hết → SKIP
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn đã được gửi notification cách đây < 24h → Filter 2 trả SKIP bất kể alert level thay đổi.
- precondition: Đơn đã có record trong `dispute_risk_notification` với createdAt < 24h trước.
- steps:
  1. Trigger lần 1: đơn hàng score → processAlert() → notification gửi thành công
  2. Trigger lần 2 (trong vòng 24h): webhook orders/updated → re-score → processAlert()
  3. Kiểm tra `dispute_risk_notification` — đếm số records
- expected_result:
  - Chỉ có 1 record notification (từ lần 1)
  - Lần 2 bị SKIP dù alert level có thể thay đổi

### TC-DP05-risk-alert-notification-E04 — Filter 2: cooldown 24h đã hết → cho phép gửi lại
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn đã được gửi notification cách đây > 24h → Filter 2 cho phép, gửi notification mới.
- precondition: Đơn có record `dispute_risk_notification` với createdAt > 24h trước. Đơn chưa cancel, chưa dispute.
- steps:
  1. Lần 1: trigger notification thành công
  2. Chờ 24h (hoặc chỉnh createdAt trong DB để simulate)
  3. Lần 2: trigger re-score → processAlert()
  4. Kiểm tra `dispute_risk_notification`
- expected_result:
  - Có 2 records notification (cả 2 lần đều gửi thành công)
  - Email gửi lại ở lần 2

### TC-DP05-risk-alert-notification-E05 — Filter 3: customer vừa blocklist vừa VIP → BOOST ưu tiên
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Customer email nằm trong blocklist VÀ numberOfOrders >= 10 (VIP) → BOOST ưu tiên trước, SOFTEN không áp dụng.
- precondition: Customer email trong blocklist. Customer có >= 10 đơn. DP04 score alertLevel = IN_APP.
- steps:
  1. Thêm customer email vào blocklist
  2. Tạo đơn hàng với customer VIP + blocklist, DP04 output alertLevel = IN_APP
  3. Chờ processAlert()
  4. Kiểm tra `dispute_risk_notification`
- expected_result:
  - finalAlertLevel = EMAIL_IN_APP (BOOST từ IN_APP, SOFTEN không áp dụng)
  - KHÔNG phải NO_ALERT (nếu SOFTEN chạy trước thì sẽ giảm xuống NO_ALERT — sai)

### TC-DP05-risk-alert-notification-E06 — SOFTEN IN_APP → NO_ALERT → không gửi gì
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: VIP customer với alert IN_APP → SOFTEN xuống NO_ALERT → không tạo notification.
- precondition: Customer VIP (>= 10 đơn), email KHÔNG trong blocklist. DP04 score alertLevel = IN_APP.
- steps:
  1. Tạo đơn hàng với customer VIP, DP04 output alertLevel = IN_APP
  2. Chờ processAlert()
  3. Kiểm tra `dispute_risk_notification`
- expected_result:
  - KHÔNG có record notification (SOFTEN IN_APP → NO_ALERT)
  - KHÔNG có email

### TC-DP05-risk-alert-notification-E07 — BOOST URGENT → vẫn URGENT (cap)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Blocklist customer với alert URGENT → BOOST nhưng đã ở mức cao nhất → giữ URGENT.
- precondition: Customer email trong blocklist. DP04 score alertLevel = URGENT.
- steps:
  1. Tạo đơn hàng với blocklist customer, DP04 output alertLevel = URGENT
  2. Chờ processAlert()
  3. Kiểm tra `dispute_risk_notification`
- expected_result:
  - finalAlertLevel = URGENT (vẫn URGENT, không overflow)
  - Email + in-app gửi bình thường

### TC-DP05-risk-alert-notification-E08 — emailAlertEnabled=false → chỉ in-app
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant tắt email alert → chỉ nhận in-app notification, không email.
- precondition: emailAlertEnabled = false. Đơn clean, DP04 score alertLevel = URGENT.
- steps:
  1. `PUT /dispute/settings` set emailAlertEnabled = false
  2. Tạo đơn hàng → DP04 score URGENT → processAlert()
  3. Kiểm tra `dispute_risk_notification`
  4. Kiểm tra email inbox
- expected_result:
  - `dispute_risk_notification` record có (in-app hoạt động độc lập)
  - KHÔNG có email gửi đi

### TC-DP05-risk-alert-notification-E09 — emailAlertMinLevel=URGENT, alert=EMAIL_IN_APP → in-app only
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant set minLevel = URGENT, đơn score EMAIL_IN_APP → không đủ mức gửi email.
- precondition: emailAlertEnabled = true, emailAlertMinLevel = URGENT. Đơn clean.
- steps:
  1. `PUT /dispute/settings` set emailAlertMinLevel = URGENT
  2. Tạo đơn hàng → DP04 score alertLevel = EMAIL_IN_APP → processAlert()
  3. Kiểm tra `dispute_risk_notification`
  4. Kiểm tra email inbox
- expected_result:
  - `dispute_risk_notification` record có (in-app gửi vì EMAIL_IN_APP != NO_ALERT)
  - KHÔNG có email (EMAIL_IN_APP < URGENT minLevel)

### TC-DP05-risk-alert-notification-E10 — Đơn cũ không bị retroactive notification
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng đã có trong DB trước khi DP05 feature bật → không trigger REFINE retroactive.
- precondition: Có đơn hàng đã được DP04 score trước đó (VD: đã có `dispute_risk_score` record).
- steps:
  1. Kiểm tra đơn hàng cũ đã có score nhưng chưa có notification record
  2. Verify rằng KHÔNG có cron hay batch job nào chạy processAlert() cho đơn cũ
  3. Trigger re-score cho đơn cũ bằng webhook orders/updated
  4. Kiểm tra `dispute_risk_notification`
- expected_result:
  - Nếu re-score trigger thì processAlert() chạy bình thường (vì có webhook trigger)
  - Nhưng KHÔNG có batch/cron retroactive cho hàng nghìn đơn cũ

### TC-DP05-risk-alert-notification-E11 — DB score không bị thay đổi bởi BOOST/SOFTEN
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Xác nhận rằng BOOST/SOFTEN chỉ ảnh hưởng notification, KHÔNG thay đổi `dispute_risk_score`.
- precondition: Customer trong blocklist. DP04 score alertLevel = EMAIL_IN_APP.
- steps:
  1. Tạo đơn hàng với blocklist customer → DP04 score alertLevel = EMAIL_IN_APP → processAlert() BOOST → URGENT
  2. `SELECT * FROM dispute_risk_score WHERE orderId = X`
  3. `SELECT * FROM dispute_risk_notification WHERE orderId = X`
- expected_result:
  - `dispute_risk_score.alertLevel = EMAIL_IN_APP` (giá trị gốc từ DP04, KHÔNG đổi)
  - `dispute_risk_notification.alertLevel = URGENT` (finalAlertLevel sau BOOST)

---

## ERROR

### TC-DP05-risk-alert-notification-R01 — processAlert() exception → scoring intact
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: processAlert() throw exception (VD: DB connection issue khi insert notification) → DP04 scoring data không bị ảnh hưởng, webhook handler không crash.
- precondition: DP04 score đơn thành công.
- steps:
  1. Giả lập lỗi DB khi insert vào `dispute_risk_notification` (VD: table bị drop hoặc connection timeout)
  2. Trigger webhook orders/create → DP04 scoreOrder() thành công → processAlert() throw
  3. Kiểm tra bảng `dispute_risk_score`
  4. Kiểm tra backend logs
- expected_result:
  - `dispute_risk_score` record tồn tại đầy đủ (scoring không bị rollback)
  - Backend log có error: "Risk alert processing failed for order [id]: [error message]"
  - Webhook handler trả ACK (không retry toàn bộ)

### TC-DP05-risk-alert-notification-R02 — Shop email null → email skip, in-app vẫn tạo
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Shop owner chưa có email trong settings (edge case hiếm) → email bị skip nhưng in-app notification vẫn tạo.
- precondition: Shop không có email (hoặc email field null). DP04 score alertLevel = URGENT. emailAlertEnabled = true.
- steps:
  1. Tạo đơn hàng → DP04 score URGENT → processAlert()
  2. processAlert() cố gửi email → không có email destination
  3. Kiểm tra `dispute_risk_notification`
  4. Kiểm tra backend logs
- expected_result:
  - `dispute_risk_notification` record có (in-app tạo thành công)
  - KHÔNG có email gửi đi
  - Backend log có warning: "No email found for shop [id] — email alert skipped"

### TC-DP05-risk-alert-notification-R03 — Settings update invalid minLevel → validation error
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant gửi PUT settings với emailAlertMinLevel không hợp lệ → API trả validation error.
- precondition: Merchant đã đăng nhập.
- steps:
  1. `PUT /dispute/settings` với body `{ "emailAlertMinLevel": "INVALID_VALUE" }`
  2. Kiểm tra response
  3. `GET /dispute/settings` kiểm tra giá trị không bị thay đổi
- expected_result:
  - Response `400 Bad Request` với message chỉ rõ giá trị không hợp lệ
  - Settings giữ nguyên giá trị cũ (không bị overwrite)
