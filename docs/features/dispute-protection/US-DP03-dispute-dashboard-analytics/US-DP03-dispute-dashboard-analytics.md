user_story:
  - id: US-DP03-dispute-dashboard-analytics
  - group: dispute-protection
  - title: Dashboard quản lý dispute và phân tích kết quả
  - goal: Merchant có trang dashboard tổng quan để xem danh sách dispute, lọc theo trạng thái/reason/ngày, xem chi tiết từng dispute, và theo dõi thống kê win/loss rate để đánh giá hiệu quả bảo vệ.
  - actor: Merchant (chủ shop Shopify đang dùng Blockify Fraud)
  - status: DRAFT
  - acceptance_criteria:
    - AC1: Merchant truy cập trang "Dispute Protection" từ navigation menu của app, thấy dashboard tổng quan với các số liệu — tổng dispute, đang chờ xử lý (NEEDS_RESPONSE), đang review (UNDER_REVIEW), đã thắng (WON), đã thua (LOST).
    - AC2: Dashboard hiển thị danh sách dispute dạng bảng với các cột — mã đơn hàng, khách hàng, lý do (reason), gateway (Shopify/PayPal/Stripe), số tiền, trạng thái, deadline. Bảng phân trang, sắp xếp được.
    - AC3: Merchant lọc danh sách theo — trạng thái (NEEDS_RESPONSE, UNDER_REVIEW, WON, LOST), loại (INQUIRY, CHARGEBACK), gateway (Shopify/PayPal/Stripe), lý do (5 reasons), khoảng thời gian. Có filter "Urgent" (deadline ≤ 3 ngày).
    - AC4: Dispute có trạng thái NEEDS_RESPONSE được highlight (badge đỏ) và hiển thị đầu danh sách mặc định. Dispute sắp hết deadline (<= 3 ngày) có badge "Urgent".
    - AC5: Merchant click vào dispute để xem trang chi tiết — thông tin đơn hàng (order #, customer, product list + link Shopify Order), thông tin dispute (reason, gateway, type, amount, initiated date), trạng thái evidence (chưa thu thập / đang soạn / đã submit), timeline các sự kiện. Nếu deadline ≤ 3 ngày, hiển thị banner đỏ cảnh báo. Có recommendation tip theo reason (VD: "Reason FRAUDULENT — Focus on AVS/CVV/IP evidence").
    - AC6: Từ trang chi tiết, merchant có 2 action: (1) "Submit Evidence" (primary) → navigate đến form evidence (US-DP02), (2) "Accept Dispute" (destructive) → modal confirm → mark dispute as accepted, không nộp evidence. Cả 2 chỉ hiện khi dispute ở trạng thái NEEDS_RESPONSE.
    - AC7: Dashboard có tab "Analytics" với 9 sections. Date range picker (7d/30d/60d/90d/Custom, mặc định 90 ngày) + gateway filter (Shopify/PayPal/Stripe/All). Mỗi metric có % change vs kỳ trước.
    - AC7a: Section 1 — Overview Stats (6 hero cards): Total Disputes, Dispute Rate (% vs total orders, warning đỏ nếu > 0.65%), Amount in Dispute (UNDER_REVIEW), Amount Protected (WON), Amount Lost (LOST), Win Rate (WON/(WON+LOST)).
    - AC7b: Section 2 — Status Breakdown (Pie chart): NEEDS_RESPONSE (đỏ), UNDER_REVIEW (vàng), WON (xanh lá), LOST (đen).
    - AC7c: Section 3 — Disputes Over Time (Line chart): X-axis ngày, multi-line INQUIRY vs CHARGEBACK, tooltip chi tiết.
    - AC7d: Section 4 — Win Rate by Reason (Horizontal bar): win rate + sample size cho mỗi reason. Click bar → drill-down Dispute List filtered theo reason.
    - AC7e: Section 5 — Disputes by Gateway (Stacked bar): breakdown per gateway (Shopify/PayPal/Stripe) theo status + win rate.
    - AC7f: Section 6 — Dispute Risk Distribution (30 ngày): phân bổ đơn theo mức risk (THAP/TRUNG_BINH/CAO/RAT_CAO) — link với US-DP04 risk scoring.
    - AC7g: Section 7 — Auto-Submit Performance (nếu bật US-DP06): auto-submitted count, manual count, win rate auto vs manual, avg readiness score.
    - AC7h: Section 8 — Insights & Recommendations: auto-generated text từ 6 rules cố định (query DB, template text). VD: "Dispute rate increased X% vs last month", "PayPal is your highest-risk gateway", "N disputes expiring in 2 days".
    - AC7i: Section 9 — Export CSV: button export với date range + filter hiện tại. Columns: dispute_id, order_id, gateway, type, reason, status, amount, currency, initiated_at, evidence_sent_on, finalized_on, result.
    - AC8: Khi không có dispute nào, dashboard hiển thị empty state thân thiện với thông điệp tích cực và link đến hướng dẫn phòng tránh dispute.
    - AC9: Tất cả merchant đều truy cập được Dispute Protection. Merchant Free plan bị giới hạn quản lý tối đa 1 dispute — khi đạt limit, hiển thị upgrade prompt gợi ý nâng cấp plan để quản lý không giới hạn. Merchant Premium+ không bị giới hạn.
  - steps:
    - S1: Merchant mở Blockify Fraud app, click vào "Dispute Protection" trên navigation.
    - S2: Dashboard load hiển thị tổng quan số liệu và danh sách dispute.
    - S3: Merchant dùng filter để tìm dispute cần xử lý (VD: NEEDS_RESPONSE).
    - S4: Merchant click vào dispute cụ thể → xem chi tiết + timeline.
    - S5: Từ chi tiết, merchant click "Submit Evidence" → navigate đến form evidence (US-DP02). Hoặc click "Accept Dispute" → modal confirm → chấp nhận thua.
    - S6: Merchant quay lại dashboard, click tab "Analytics" → chọn date range (30d) → xem 9 sections thống kê.
    - S7: Merchant click bar "FRAUDULENT" trong Win Rate by Reason → drill-down danh sách dispute filtered.
    - S8: Merchant click "Export CSV" → download báo cáo.
  - feasibility:
      verdict: FEASIBLE_WITH_CHANGES
      notes: >
        Frontend đã có pattern tốt cho dashboard (analytics page, fraud orders table với filters, pagination).
        Polaris components (IndexTable, IndexFilters, Badge, Card, Tabs) đều đã được sử dụng.
        Polaris Viz (LineChart, BarChart) đã import cho analytics. Cần xây page mới và API endpoints.
      evidence:
        - "frontend/src/pages/analytics/ — Analytics page pattern với tabs, charts, filters"
        - "frontend/src/features/fraud-orders/ui/FraudOrdersTable.tsx — Table với pagination, filters, sorting có thể tham khảo"
        - "frontend/src/features/fraud-orders/ui/FraudOrdersAnalytics.tsx — Summary stats card pattern"
        - "frontend/src/routes/index.tsx — Lazy-loaded routes pattern"
        - "frontend/src/redux/query/tagTypes.ts — Cache tags pattern cho RTK Query"
        - "frontend/src/constants/path.ts — Route constants"
      gaps:
        - "Cần tạo page mới DisputeProtection trong frontend/src/features/ hoặc frontend/src/pages/"
        - "Cần thêm route /dispute-protection vào routes/index.tsx"
        - "Cần thêm navigation link trong NavMenu"
        - "Cần API endpoints: GET /disputes (list + filters), GET /disputes/:id (detail), GET /disputes/analytics (stats)"
        - "Cần RTK Query endpoints + Redux slice cho dispute state"
        - "Cần i18n namespace mới (dispute_protection) với translations cho 7 ngôn ngữ"
      last_verified: 2026-05-26
  - notes: >
    Phụ thuộc US-DP01 (cần dispute records trong DB).
    Trang chi tiết dispute link đến form evidence từ US-DP02.
    Analytics chỉ tính trên dữ liệu disputes đã có — không dự đoán hay simulate.

## Related stories

- **US-DP01-dispute-webhook-notification** — Tạo dispute record (prerequisite)
- **US-DP02-evidence-collection-submission** — Form evidence (link từ dispute detail)

## Open questions for PO

> Answer these and edit the story file in place (update the acceptance criteria / steps / notes), then run `/create-test-case` against this file.

1. **(blocking) Dispute Protection có phải là tính năng trả phí (gated by plan) hay miễn phí cho tất cả merchant?**
   Why it matters: nếu gated by plan, cần thêm plan check và upgrade prompt. Nếu miễn phí, UI đơn giản hơn.
   Best guess: miễn phí cho Premium trở lên, Free plan thấy preview + upgrade prompt.
   answered: tất cả user đều sử dụng được. Free plan giới hạn 1 dispute, hiện upgrade prompt khi đạt limit. Premium+ không giới hạn. — confirmed by PO

2. **(blocking) Analytics section cần hiển thị dữ liệu bao lâu — 30 ngày, 60 ngày, hay 90 ngày?**
   Why it matters: ảnh hưởng query performance và lượng data cần lưu trữ.
   Best guess: 90 ngày, với date range picker cho phép merchant chọn.
   answered: 90 ngày, cho phép merchant filter theo ngày. — confirmed by PO

3. **(non-blocking) Navigation position — Dispute Protection nên ở đâu trong menu? Sau Fraud Orders, hay là tab mới trong Analytics?**
   Why it matters: ảnh hưởng discoverability và user flow.
   Best guess: mục riêng trong navigation, ngay sau Fraud Orders (vì đây là feature quan trọng, không nên ẩn trong tab).
   answered: mục riêng trong navigation, ngay sau Fraud Orders. — confirmed by PO

4. **(non-blocking) Empty state khi chưa có dispute — cần hiển thị gì?**
   Why it matters: nhiều merchant may never have disputes, empty state là first impression.
   Best guess: thông điệp tích cực ("No disputes yet!") + tips phòng tránh dispute + link đến Fraud Orders settings.
