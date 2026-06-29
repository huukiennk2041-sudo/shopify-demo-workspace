test_cases:
  - id: TC-DP04-shopify-risk-signals
  - group: dispute-protection
  - linked_story: US-DP04-shopify-risk-signals
  - summary:
      happy: 17
      edge: 10
      error: 4

> **Linked story:** [US-DP04-shopify-risk-signals](./US-DP04-shopify-risk-signals.md)
> **Mode:** Mixed (Backend — scoring engine, webhook handler, DB / UI — Fraud Orders table, badge, popover)
> **Tổng:** 31 test cases — 17 happy / 10 edge / 4 error
> **Lưu ý:** BIN lookup (tín hiệu #25) deferred theo PO → thực tế 20 signals (Address còn 3 thay vì 4). Story text chưa cập nhật con số.

---

## HAPPY

### TC-DP04-shopify-risk-signals-H01 — Full flow: đơn hàng mới → scoring → lưu DB
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng mới được tạo trên Shopify, hệ thống nhận webhook `orders/create`, query GraphQL lấy risk data, chạy scoring engine, lưu kết quả vào DB.
- precondition: Shop đã cài Blockify. Khách hàng chuẩn bị đặt đơn thanh toán bằng thẻ tín dụng.
- steps:
  1. Khách hàng đặt đơn trên shop (thanh toán bằng thẻ tín dụng)
  2. Shopify gửi webhook `orders/create` → backend nhận
  3. Backend query Shopify GraphQL lấy `order.risk`, `transactions`, `customer`, `billingAddress`, `shippingAddress`
  4. Scoring engine chạy 20 tín hiệu Blockify → tính tổng → map mức → combine matrix
  5. Kiểm tra DB record của order
- expected_result: DB ghi nhận các fields: `shopify_risk_level` (HIGH/MEDIUM/LOW), `blockify_score` (0-100), `blockify_level` (THAP/TRUNG_BINH/CAO/RAT_CAO), `alert_level` (output matrix), `triggered_signals` (JSON array chứa danh sách tín hiệu triggered kèm điểm). Tất cả fields không null.

### TC-DP04-shopify-risk-signals-H02 — Matrix: Shopify HIGH x Blockify RAT_CAO → URGENT
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng có Shopify riskLevel = HIGH và Blockify score >= 60 (RAT_CAO). Matrix trả alert level = URGENT.
- precondition: Đơn hàng mới với Shopify `assessments[0].riskLevel = HIGH`. Đơn có nhiều tín hiệu rủi ro (AVS N, CVV N, khách mới, billing ≠ shipping country) để Blockify score >= 60.
- steps:
  1. Đơn hàng được tạo với các điều kiện trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả trong DB
- expected_result: `shopify_risk_level = HIGH`, `blockify_level = RAT_CAO`, `alert_level = URGENT`. Alert type = email + SMS.

### TC-DP04-shopify-risk-signals-H03 — Matrix: Shopify LOW x Blockify THAP → NO ALERT
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng an toàn — Shopify riskLevel = LOW, Blockify score < 20 (THAP). Matrix trả NO ALERT.
- precondition: Đơn hàng mới với Shopify `riskLevel = LOW`. Đơn từ khách cũ, AVS match, CVV match, billing = shipping, digital wallet.
- steps:
  1. Đơn hàng được tạo với các điều kiện trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả trong DB
- expected_result: `shopify_risk_level = LOW`, `blockify_level = THAP`, `alert_level = NO_ALERT`. Không gửi email/SMS.

### TC-DP04-shopify-risk-signals-H04 — Matrix: Shopify HIGH x Blockify THAP → Email+In-app
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Shopify đánh giá HIGH nhưng Blockify score thấp (chỉ Shopify lo ngại, dữ liệu Blockify không confirm). Matrix trả alert mức vừa.
- precondition: Đơn hàng mới với Shopify `riskLevel = HIGH`. Blockify score < 20 (khách cũ, AVS match, billing = shipping).
- steps:
  1. Đơn hàng được tạo với các điều kiện trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả trong DB
- expected_result: `shopify_risk_level = HIGH`, `blockify_level = THAP`, `alert_level` = Email+In-app (không phải URGENT, không phải NO ALERT).

### TC-DP04-shopify-risk-signals-H05 — Matrix: Shopify LOW x Blockify RAT_CAO → Email+In-app
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Shopify đánh giá LOW nhưng Blockify phát hiện nhiều tín hiệu rủi ro (score >= 60). Matrix trả alert mức vừa.
- precondition: Đơn hàng mới với Shopify `riskLevel = LOW`. Blockify score >= 60 (AVS N, CVV N, khách mới, guest checkout, billing ≠ shipping country).
- steps:
  1. Đơn hàng được tạo với các điều kiện trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả trong DB
- expected_result: `shopify_risk_level = LOW`, `blockify_level = RAT_CAO`, `alert_level` = Email+In-app (không phải URGENT).

### TC-DP04-shopify-risk-signals-H06 — Matrix: Shopify MEDIUM x Blockify CAO → alert level tương ứng
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Cả 2 nguồn đều ở mức trung bình-cao. Kiểm tra matrix cho ô MEDIUM × CAO.
- precondition: Đơn hàng mới với Shopify `riskLevel = MEDIUM`. Blockify score 40-59 (CAO).
- steps:
  1. Đơn hàng được tạo với các điều kiện trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả trong DB
- expected_result: `shopify_risk_level = MEDIUM`, `blockify_level = CAO`, `alert_level` theo matrix 3×4. Alert level phù hợp (không phải NO_ALERT, không phải URGENT).

### TC-DP04-shopify-risk-signals-H07 — recommendation CANCEL → force URGENT bất kể Blockify score
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Shopify `recommendation = CANCEL` → override matrix, force alert level = URGENT (AC2).
- precondition: Đơn hàng mới với Shopify `order.risk.recommendation = CANCEL`. Blockify score thấp (VD: 10, mức THAP).
- steps:
  1. Đơn hàng được tạo — Shopify recommendation = CANCEL
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả trong DB
- expected_result: `alert_level = URGENT` bất kể `blockify_level`. Override matrix — recommendation CANCEL luôn = URGENT.

### TC-DP04-shopify-risk-signals-H08 — riskLevel NONE/PENDING → treat như LOW
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Khi Shopify trả riskLevel = NONE hoặc PENDING, hệ thống treat như LOW trong matrix (AC2).
- precondition: Đơn hàng mới với Shopify `assessments[0].riskLevel = NONE` (hoặc `PENDING`). Blockify score = 30 (TRUNG_BINH).
- steps:
  1. Đơn hàng được tạo — riskLevel = NONE
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `shopify_risk_level` trong DB
  4. Lặp lại với riskLevel = PENDING
- expected_result: `shopify_risk_level` được lưu là `LOW` trong cả 2 trường hợp. Matrix tính theo cột LOW.

### TC-DP04-shopify-risk-signals-H09 — RISK_ASSESSMENT_CHANGED webhook → re-score cập nhật
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Shopify cập nhật risk assessment sau khi phân tích thêm → webhook `ORDERS_RISK_ASSESSMENT_CHANGED` → hệ thống re-score (AC1b).
- precondition: Đơn hàng đã được score lần đầu (riskLevel = LOW, blockify_score = 25). Shopify sau đó cập nhật risk → riskLevel = HIGH.
- steps:
  1. Đơn hàng đã tồn tại với score ban đầu (LOW / 25 / TRUNG_BINH)
  2. Shopify gửi webhook `ORDERS_RISK_ASSESSMENT_CHANGED`
  3. Backend query lại GraphQL lấy risk data mới
  4. Scoring engine re-score
  5. Kiểm tra DB record
- expected_result: `shopify_risk_level` cập nhật thành `HIGH`. `alert_level` thay đổi tương ứng theo matrix mới (HIGH × TRUNG_BINH). `triggered_signals` giữ nguyên (Blockify signals không đổi vì raw data order không đổi).

### TC-DP04-shopify-risk-signals-H10 — Payment signals: AVS N và CVV N cộng điểm đúng
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng có AVS result = N (không khớp) và CVV result = N → cả 2 tín hiệu triggered, cộng điểm theo bảng.
- precondition: Đơn hàng mới thanh toán bằng thẻ. `paymentDetails.avsResultCode = N`, `paymentDetails.cvvResultCode = N`.
- steps:
  1. Đơn hàng được tạo với AVS=N, CVV=N
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` trong DB
- expected_result: `triggered_signals` chứa tín hiệu AVS không khớp (signal #11) và CVV không khớp (signal #12), mỗi tín hiệu cộng điểm theo mức Cao (+20). Tổng từ 2 signals = +40.

### TC-DP04-shopify-risk-signals-H11 — Customer signals: khách mới + email chưa xác minh
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng từ khách mới (numberOfOrders = 1) và email chưa xác minh (verifiedEmail = false) → 2 tín hiệu customer triggered.
- precondition: Đơn hàng mới. Customer có `numberOfOrders = 1`, `verifiedEmail = false`, `createdAt` cùng ngày.
- steps:
  1. Đơn hàng được tạo từ khách mới, email chưa verify
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` trong DB
- expected_result: `triggered_signals` chứa: khách mới/đơn đầu tiên (signal #18, +10), email chưa xác minh (signal #20, +10), tài khoản mới tạo (signal #19, +20). Tổng customer signals = +40.

### TC-DP04-shopify-risk-signals-H12 — Digital wallet → positive signal giảm rủi ro
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Thanh toán qua digital wallet (Apple Pay, Google Pay, Shop Pay) → hệ thống ghi nhận positive signal (AC8). Tín hiệu #13 (no wallet) KHÔNG triggered.
- precondition: Đơn hàng mới thanh toán qua Apple Pay. `paymentDetails.wallet = APPLE_PAY`.
- steps:
  1. Đơn hàng được tạo với wallet = APPLE_PAY
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` trong DB
- expected_result: Tín hiệu #13 (thanh toán không wallet) KHÔNG có trong `triggered_signals`. Wallet được ghi nhận là positive signal. `blockify_score` không bị cộng điểm từ tín hiệu #13.

### TC-DP04-shopify-risk-signals-H13 — FAILURE count: chỉ tính mức cao nhất, không cộng dồn
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng có nhiều transaction failures với error codes ở nhiều mức rủi ro. Hệ thống chỉ tính mức cao nhất, không cộng dồn (AC7).
- precondition: Đơn hàng có 3 failed transactions với error codes: `CARD_TESTING` (Rất cao +30), `INCORRECT_CVC` (Cao +20), `CARD_DECLINED` (Trung bình +10).
- steps:
  1. Đơn hàng được tạo với các failed transactions trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` — xem có cộng dồn 30+20+10 hay chỉ lấy max
- expected_result: Chỉ tính mức cao nhất: `CARD_TESTING` (+30). KHÔNG cộng dồn thành 60. `triggered_signals` ghi nhận tín hiệu failure ở mức Rất cao.

### TC-DP04-shopify-risk-signals-H14 — FAILURE bonus: >= 3 loại error codes → cộng thêm
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng có >= 3 loại error codes khác nhau trong failed transactions → bonus cộng thêm (AC7, #5d).
- precondition: Đơn hàng có failed transactions với >= 3 loại error codes khác nhau, VD: `CARD_TESTING`, `INCORRECT_CVC`, `INCORRECT_ZIP`, `DO_NOT_HONOR`.
- steps:
  1. Đơn hàng được tạo với 4 failed transactions, mỗi transaction có error code khác nhau
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` — xem có bonus
- expected_result: Ngoài điểm failure mức cao nhất, `triggered_signals` chứa thêm bonus "error codes đa dạng" với điểm cộng thêm. Tổng điểm failure = max mức + bonus.

### TC-DP04-shopify-risk-signals-H15 — Order COD/bank transfer → payment signals skip
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng thanh toán COD hoặc bank transfer — không có card payment details → tất cả payment/transaction signals skip (0 điểm), chỉ tính customer/order/address (AC — PO confirmed: skip = 0 điểm, không penalty).
- precondition: Đơn hàng mới thanh toán COD. Không có `paymentDetails` (null).
- steps:
  1. Đơn hàng COD được tạo
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` — chỉ có customer/order/address signals
- expected_result: Không có payment signals (#5-#13) trong `triggered_signals`. `blockify_score` chỉ tính từ customer (#17-#20, #24), order (#21-#23), address (#14-#16) signals. Payment signals = 0 điểm (skip, không penalty).

### TC-DP04-shopify-risk-signals-H16 — Frontend: cột Dispute Risk trên Fraud Orders table
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Trang Fraud Orders hiển thị thêm cột "Dispute Risk" bên cạnh cột IP Risk hiện có, với badge màu tương ứng mức rủi ro (AC5).
- precondition: Đã có ít nhất 3 đơn hàng đã được score với các mức khác nhau (THAP, TRUNG_BINH, CAO/RAT_CAO). Merchant đăng nhập Shopify Admin.
- steps:
  1. Mở trang Fraud Orders trong Shopify Admin
  2. Quan sát bảng danh sách đơn hàng — tìm cột "Dispute Risk"
  3. Kiểm tra badge màu trên từng đơn
- expected_result: Cột "Dispute Risk" hiển thị bên cạnh cột IP Risk hiện có. Badge màu: xanh (THAP), vàng (TRUNG_BINH), cam (CAO), đỏ (RAT_CAO). Mỗi đơn có badge tương ứng với `blockify_level` trong DB.

### TC-DP04-shopify-risk-signals-H17 — Frontend: popover chi tiết 2 sections
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant click vào badge Dispute Risk → popover hiện 2 sections: (1) Blockify signals triggered, (2) Shopify assessment facts (AC6).
- precondition: Đơn hàng đã được score, có triggered_signals và Shopify facts. Merchant đang ở trang Fraud Orders.
- steps:
  1. Tìm đơn hàng có badge Dispute Risk cam/đỏ
  2. Click vào badge
  3. Quan sát popover
- expected_result: Popover hiện 2 sections rõ ràng: **(1) Blockify signals** — danh sách tín hiệu triggered kèm điểm (VD: "AVS không khớp +20", "Khách mới +10"). **(2) Shopify facts** — danh sách facts kèm sentiment (VD: "The billing address doesn't match shipping — NEGATIVE"). Section Shopify facts chỉ hiển thị, KHÔNG cộng điểm.

---

## EDGE

### TC-DP04-shopify-risk-signals-E01 — Guest checkout: customer = null
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng từ guest checkout (không đăng nhập) — `customer = null`. Tín hiệu guest triggered, các tín hiệu customer khác skip.
- precondition: Đơn hàng mới từ guest checkout (không tạo tài khoản). Order data có `customer = null`.
- steps:
  1. Khách mua hàng không đăng nhập (guest checkout)
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals`
- expected_result: Tín hiệu #17 (guest checkout, +10) triggered. Các tín hiệu #18 (first order), #19 (new account), #20 (unverified email), #24 (past disputes) KHÔNG có trong `triggered_signals` (skip vì không có customer data). Scoring hoàn thành bình thường.

### TC-DP04-shopify-risk-signals-E02 — Score boundary: 19 (THAP) vs 20 (TRUNG_BINH)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Kiểm tra ranh giới chính xác giữa mức THAP và TRUNG_BINH (AC3: 0-19 = THAP, 20-39 = TRUNG_BINH).
- precondition: 2 đơn hàng: (A) signals tổng = 19 điểm, (B) signals tổng = 20 điểm.
- steps:
  1. Đơn A: tạo với combination signals = 19 điểm → scoring
  2. Đơn B: tạo với combination signals = 20 điểm → scoring
  3. Kiểm tra `blockify_level` của cả 2
- expected_result: Đơn A: `blockify_score = 19`, `blockify_level = THAP` (xanh). Đơn B: `blockify_score = 20`, `blockify_level = TRUNG_BINH` (vàng).

### TC-DP04-shopify-risk-signals-E03 — Score boundary: 39 (TRUNG_BINH) vs 40 (CAO)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Kiểm tra ranh giới chính xác giữa mức TRUNG_BINH và CAO (AC3: 20-39 = TRUNG_BINH, 40-59 = CAO).
- precondition: 2 đơn hàng: (A) signals tổng = 39 điểm, (B) signals tổng = 40 điểm.
- steps:
  1. Đơn A: tạo với combination signals = 39 điểm → scoring
  2. Đơn B: tạo với combination signals = 40 điểm → scoring
  3. Kiểm tra `blockify_level` của cả 2
- expected_result: Đơn A: `blockify_score = 39`, `blockify_level = TRUNG_BINH` (vàng). Đơn B: `blockify_score = 40`, `blockify_level = CAO` (cam).

### TC-DP04-shopify-risk-signals-E04 — Score boundary: 59 (CAO) vs 60 (RAT_CAO)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Kiểm tra ranh giới chính xác giữa mức CAO và RAT_CAO (AC3: 40-59 = CAO, 60+ = RAT_CAO).
- precondition: 2 đơn hàng: (A) signals tổng = 59 điểm, (B) signals tổng = 60 điểm.
- steps:
  1. Đơn A: tạo với combination signals = 59 điểm → scoring
  2. Đơn B: tạo với combination signals = 60 điểm → scoring
  3. Kiểm tra `blockify_level` của cả 2
- expected_result: Đơn A: `blockify_score = 59`, `blockify_level = CAO` (cam). Đơn B: `blockify_score = 60`, `blockify_level = RAT_CAO` (đỏ).

### TC-DP04-shopify-risk-signals-E05 — Không tín hiệu nào triggered → score = 0
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng hoàn toàn sạch — khách cũ, digital wallet, AVS match, CVV match, billing = shipping, giá trị bình thường → không tín hiệu nào triggered.
- precondition: Đơn hàng mới từ khách cũ (numberOfOrders > 10, verifiedEmail = true), Apple Pay, AVS = Y, CVV = M, billing = shipping, giá trị đơn bình thường.
- steps:
  1. Đơn hàng được tạo với tất cả điều kiện "sạch"
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra kết quả
- expected_result: `blockify_score = 0`, `blockify_level = THAP`, `triggered_signals = []` (mảng rỗng). Scoring hoàn thành, không lỗi.

### TC-DP04-shopify-risk-signals-E06 — Nhiều tín hiệu triggered → tổng cộng chính xác
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng có nhiều tín hiệu từ nhiều nhóm triggered cùng lúc → kiểm tra tổng cộng chính xác.
- precondition: Đơn hàng mới với: AVS = N (+20), CVV = N (+20), khách mới numberOfOrders=1 (+10), email chưa verify (+10), billing country ≠ shipping country (+20). Tổng kỳ vọng = 80.
- steps:
  1. Đơn hàng được tạo với các điều kiện trên
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `blockify_score` và `triggered_signals`
- expected_result: `blockify_score = 80`, `blockify_level = RAT_CAO`. `triggered_signals` chứa đúng 5 tín hiệu với điểm tương ứng. Tổng = 20+20+10+10+20 = 80.

### TC-DP04-shopify-risk-signals-E07 — Order có nhiều transactions (retry sau fail)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng có nhiều transactions do khách retry sau khi fail — scoring tính từ tất cả transactions.
- precondition: Đơn hàng có 3 transactions: (1) FAILURE errorCode=INCORRECT_CVC, (2) FAILURE errorCode=CARD_DECLINED, (3) SUCCESS. Thanh toán cuối cùng thành công.
- steps:
  1. Đơn hàng tạo với lịch sử 3 transactions
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals` — tín hiệu failure
- expected_result: Tín hiệu failure triggered — chỉ tính mức cao nhất giữa INCORRECT_CVC (Cao) và CARD_DECLINED (Trung bình) → Cao (+20). Có 2 loại error code nhưng < 3 → không bonus. Transaction SUCCESS cuối cùng vẫn được xử lý bình thường.

### TC-DP04-shopify-risk-signals-E08 — Re-score: alert level thay đổi khi risk cập nhật
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Sau re-score (RISK_CHANGED), alert level thay đổi do Shopify riskLevel mới → DB cập nhật đúng.
- precondition: Đơn hàng đã score lần đầu: `shopify_risk_level = LOW`, `blockify_score = 45` (CAO), `alert_level = Email+In-app`. Sau đó Shopify cập nhật riskLevel → HIGH.
- steps:
  1. Xác nhận score ban đầu: LOW × CAO
  2. Shopify gửi `ORDERS_RISK_ASSESSMENT_CHANGED` — riskLevel mới = HIGH
  3. Backend re-score
  4. Kiểm tra DB
- expected_result: `shopify_risk_level` cập nhật thành `HIGH`. `alert_level` thay đổi theo matrix HIGH × CAO (mức cao hơn ban đầu). `blockify_score` giữ nguyên 45 (Blockify signals không đổi).

### TC-DP04-shopify-risk-signals-E09 — PayPal payment → card-specific signals skip
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng thanh toán qua PayPal — không có `CardPaymentDetails` → các tín hiệu AVS, CVV, wallet skip.
- precondition: Đơn hàng mới thanh toán qua PayPal. `paymentDetails` không phải `CardPaymentDetails` (không có avsResultCode, cvvResultCode, wallet).
- steps:
  1. Đơn hàng PayPal được tạo
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals`
- expected_result: Tín hiệu #11 (AVS), #12 (CVV), #13 (no wallet) KHÔNG có trong `triggered_signals`. Scoring vẫn tính các tín hiệu khác (customer, order, address). Không penalty cho việc thiếu card data.

### TC-DP04-shopify-risk-signals-E10 — Billing = Shipping → address signals không triggered
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Billing address hoàn toàn khớp shipping address → tất cả address mismatch signals = 0.
- precondition: Đơn hàng mới. `billingAddress` và `shippingAddress` có cùng `countryCodeV2`, `provinceCode`, `city`, `zip`, `firstName`, `lastName`.
- steps:
  1. Đơn hàng được tạo với billing = shipping address
  2. Webhook `orders/create` → backend scoring
  3. Kiểm tra `triggered_signals`
- expected_result: Tín hiệu #14 (billing country ≠ shipping), #15 (billing ≠ shipping address), #16 (tên billing ≠ shipping) KHÔNG có trong `triggered_signals`. Address signals = 0 điểm.

---

## ERROR

### TC-DP04-shopify-risk-signals-R01 — Order chưa có score data → UI hiển thị trạng thái phù hợp
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Đơn hàng cũ (trước khi feature được deploy) hoặc đơn chưa được score → cột Dispute Risk phải hiển thị trạng thái phù hợp, không crash.
- precondition: Merchant đăng nhập Shopify Admin. Có đơn hàng cũ không có `dispute_risk_score` trong DB (null).
- steps:
  1. Mở trang Fraud Orders
  2. Tìm đơn hàng cũ (pre-feature) trong bảng
  3. Quan sát cột Dispute Risk
  4. Click vào vị trí badge (nếu có)
- expected_result: Cột Dispute Risk hiển thị "—" hoặc "N/A" (không hiển thị badge màu). Click không gây crash — popover hiện thông báo "Chưa có dữ liệu rủi ro" hoặc không mở popover.

### TC-DP04-shopify-risk-signals-R02 — RISK_CHANGED cho order không tồn tại trong DB
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Webhook `ORDERS_RISK_ASSESSMENT_CHANGED` nhận cho order chưa được xử lý bởi hệ thống (chưa có record trong DB) → xử lý gracefully.
- precondition: Shopify gửi webhook `ORDERS_RISK_ASSESSMENT_CHANGED` cho order ID không có trong DB Blockify.
- steps:
  1. Gửi/trigger webhook `ORDERS_RISK_ASSESSMENT_CHANGED` với order ID không tồn tại trong DB
  2. Kiểm tra logs backend
  3. Kiểm tra DB — không có orphan record
- expected_result: Backend log warning (order not found). Không tạo orphan score record. Không throw exception hoặc crash worker. Webhook được acknowledge (không retry vô hạn).

### TC-DP04-shopify-risk-signals-R03 — Shopify GraphQL trả null cho risk/transaction/customer
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Shopify GraphQL trả về null/empty cho tất cả risk fields (risk = null, transactions = [], customer = null) → scoring vẫn hoàn thành.
- precondition: Đơn hàng mới. Shopify GraphQL trả `order.risk = null`, `transactions = []`, `customer = null`. Chỉ có billing/shipping address.
- steps:
  1. Đơn hàng được tạo (edge case — data rất thiếu)
  2. Webhook `orders/create` → backend query GraphQL → nhận null data
  3. Scoring engine chạy
  4. Kiểm tra DB
- expected_result: Scoring hoàn thành không crash. `shopify_risk_level = LOW` (NONE → treat LOW per AC2). Tất cả payment/customer signals skip. Chỉ address signals được tính (nếu có). `blockify_score` phản ánh đúng signals có dữ liệu. `triggered_signals` chỉ chứa signals có data.

### TC-DP04-shopify-risk-signals-R04 — Webhook ORDERS_RISK_ASSESSMENT_CHANGED HMAC không hợp lệ
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Webhook `ORDERS_RISK_ASSESSMENT_CHANGED` nhận với HMAC signature không hợp lệ → reject.
- precondition: Request đến endpoint webhook `ORDERS_RISK_ASSESSMENT_CHANGED` với header HMAC sai hoặc thiếu.
- steps:
  1. Gửi request đến endpoint webhook với HMAC không hợp lệ
  2. Kiểm tra response
  3. Kiểm tra DB — không thay đổi
- expected_result: Response `401 Unauthorized`. Không xử lý re-score. DB không thay đổi. Log ghi nhận HMAC validation failure.
