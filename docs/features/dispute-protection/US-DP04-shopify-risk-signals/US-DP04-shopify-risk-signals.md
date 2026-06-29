user_story:
  - id: US-DP04-shopify-risk-signals
  - group: dispute-protection
  - title: Chấm điểm rủi ro đơn hàng — Matrix (Shopify riskLevel × Blockify 20 signals)
  - goal: Khi đơn hàng được tạo/cập nhật/fulfilled, hệ thống chấm điểm rủi ro từ 2 nguồn ĐỘC LẬP: (1) Shopify riskLevel (HIGH/MEDIUM/LOW) đọc từ order.risk — black-box, cross-shop intelligence, KHÔNG tính vào điểm Blockify, (2) Blockify score 0-100 (20 signal tự tính từ raw data, BA numbering #1-20: Payment 9, Customer 5, Order 3, Address 3; BIN #21 deferred). 2 scores combine qua MATRIX 3×4 → ra alert level sơ bộ (Bước 1 — ASSESS). Bước 2 (REFINE: 4 filters) thuộc US-DP05. Tránh double-count.
  - actor: Merchant (chủ shop Shopify đang dùng Blockify Fraud)
  - status: DRAFT
  - acceptance_criteria:
    - AC1: Khi webhook `orders/create`, `orders/updated`, hoặc `orders/fulfilled` được nhận, hệ thống query Shopify GraphQL để lấy thêm dữ liệu — order.risk (recommendation, assessments, facts), order.transactions (status, errorCode, paymentDetails gồm avsResultCode, cvvResultCode, bin, wallet), order.customer (createdAt, numberOfOrders, verifiedEmail), billing/shipping address.
    - AC1b: Hệ thống đăng ký thêm webhook `ORDERS_RISK_ASSESSMENT_CHANGED`. Khi Shopify cập nhật risk assessment (VD: sau khi phân tích thêm), hệ thống re-score đơn hàng với dữ liệu risk mới nhất và cập nhật dispute_risk_score/level.
    - AC2: Input 1 — Shopify riskLevel: đọc từ order.risk.assessments[0].riskLevel (HIGH/MEDIUM/LOW). NONE/PENDING treat như LOW. order.risk.recommendation = CANCEL → override force URGENT. order.risk.facts[] chỉ hiển thị cho merchant (mô tả vì sao Shopify đánh giá), KHÔNG cộng điểm.
    - AC2b: Input 2 — Blockify score: 20 signal tự tính từ raw data Shopify (BA numbering #1-20; BIN #21 deferred). KHÔNG bao gồm Shopify riskLevel/recommendation/facts. Mỗi signal triggered cộng điểm theo mức: Rất cao +30, Cao +20, Trung bình +10, Thấp +0. 4 nhóm: Payment/Transaction (#1-9, 9 signals), Customer Profile (#13-16 + #20, 5 signals), Order Data (#17-19, 3 signals), Address (#10-12, 3 signals).
    - AC2c: MATRIX 3×4 — combine Shopify riskLevel (trục dọc) × Blockify mức (trục ngang) → alert level sơ bộ (Bước 1 — ASSESS). Full matrix: HIGH×THAP=EMAIL_IN_APP, HIGH×TRUNG_BINH=EMAIL_IN_APP, HIGH×CAO=URGENT, HIGH×RAT_CAO=URGENT, MEDIUM×THAP=IN_APP, MEDIUM×TRUNG_BINH=IN_APP, MEDIUM×CAO=EMAIL_IN_APP, MEDIUM×RAT_CAO=EMAIL_IN_APP, LOW×THAP=NO_ALERT, LOW×TRUNG_BINH=NO_ALERT, LOW×CAO=IN_APP, LOW×RAT_CAO=EMAIL_IN_APP. Bước 2 (REFINE: 4 filters → action cuối) thuộc US-DP05. Chi tiết xem BA doc `4. RISK-SCORING.md`.
    - AC3: Blockify score 0-100 phân loại 4 mức — THAP (0-19, xanh), TRUNG_BINH (20-39, vàng), CAO (40-59, cam), RAT_CAO (60+, đỏ). Alert level cuối cùng là output của matrix, KHÔNG phải mức Blockify đơn lẻ.
    - AC4: Kết quả lưu vào 3 bảng DB riêng (không đụng Orders entity hiện có): (1) `dispute_risk_score` — shopify_risk_level, blockify_score, blockify_level, alert_level, scored_at. (2) `dispute_triggered_signal` — chi tiết từng signal triggered (OneToMany). (3) `dispute_shopify_risk_fact` — Shopify facts (OneToMany). Relations cascade.
    - AC5: Trên trang Fraud Orders hiện có, mỗi đơn hàng hiển thị thêm cột "Dispute Risk" với badge màu tương ứng (xanh/vàng/cam/đỏ) bên cạnh cột risk score IP/VPN hiện có.
    - AC6: Merchant click vào badge dispute risk → popover hiện 2 sections: (1) Blockify signals triggered (VD: "AVS không khớp +20", "Khách mới +10") — chi tiết từng signal, (2) Shopify assessment facts (VD: "The billing address doesn't match shipping" — NEGATIVE) — chỉ hiển thị, không cộng điểm.
    - AC7: Logic chấm điểm failure group (signals #1-6 theo BA numbering): chỉ tính signal có điểm CAO NHẤT trong nhóm, không cộng dồn. Bonus: >= 3 loại error codes khác nhau → thêm +10.
    - AC8: Digital wallet (Apple Pay, Google Pay, Shop Pay) giảm rủi ro — hệ thống ghi nhận như tín hiệu positive.
  - steps:
    - S1: Khách hàng đặt đơn trên shop của merchant.
    - S2: Shopify gửi webhook `orders/create` → backend nhận (flow hiện có). Cũng trigger trên `orders/updated` và `orders/fulfilled`.
    - S2b: (Async) Shopify gửi webhook `ORDERS_RISK_ASSESSMENT_CHANGED` khi risk assessment được cập nhật → backend re-score đơn hàng.
    - S3: Backend query thêm order.risk, transactions, customer từ Shopify GraphQL (1 combined query).
    - S4: Risk scoring engine chạy 20 tín hiệu Blockify (BA #1-20) → tính tổng điểm → map về 4 mức. Combine với Shopify riskLevel qua matrix → ra alert level sơ bộ (Bước 1). Bước 2 filters thuộc US-DP05.
    - S5: Kết quả lưu vào DB.
    - S6: Merchant mở trang Fraud Orders, thấy badge "Dispute Risk" trên mỗi đơn.
    - S7: Merchant click badge → xem chi tiết tín hiệu triggered.
  - feasibility:
      verdict: FEASIBLE_WITH_CHANGES
      notes: >
        App đã có risk scoring engine (IP/VPN-based) và order webhook handler.
        Tuy nhiên, engine hiện tại chấm điểm dựa trên IP/network signals, KHÔNG dựa trên Shopify order signals.
        Cần xây thêm scoring module mới hoạt động song song, hoặc mở rộng engine hiện có.
        GraphQL queries cho order.risk, transactions, customer đã có type definitions.
      evidence:
        - "backend/src/share/risk-scoring/ — Risk scoring engine hiện có (IP/VPN-based: base scores Residential=5, VPN=50, TOR=75)"
        - "backend/src/share/risk-scoring/services/risk-scoring.service.ts — Multiplicative scoring model"
        - "backend/src/worker/rmq/services/order-worker.service.ts — Order worker đã xử lý orders/create webhook"
        - "backend/src/share/api/types/graphql-api/admin.types.d.ts — OrderRiskSummary, OrderRiskAssessment, CardPaymentDetails types có sẵn"
        - "backend/src/modules/order/entities/orders.entity.ts — Orders entity đã có highestRiskScore (IP-based)"
        - "frontend/src/features/fraud-orders/lib/riskTier.ts — Frontend risk tier mapping hiện có"
        - "frontend/src/features/fraud-orders/ui/FraudOrdersTable.tsx — Table có thể thêm cột mới"
      gaps:
        - "Cần xây Shopify signals scoring module mới (25 tín hiệu, bảng điểm, khác với IP-based scoring hiện có)"
        - "Cần thêm cột dispute_risk_score, dispute_risk_level, dispute_risk_signals (JSON) vào orders entity"
        - "Cần query thêm order.risk, transactions.paymentDetails trong order webhook handler"
        - "Cần BIN lookup service bên ngoài (binlist.net hoặc tương đương) cho tín hiệu #25"
        - "Cần thêm cột Dispute Risk vào FraudOrdersTable với badge và popover chi tiết"
        - "Cần đăng ký webhook ORDERS_RISK_ASSESSMENT_CHANGED và handler để re-score khi Shopify cập nhật risk"
      last_verified: 2026-05-26
  - notes: >
    Story này độc lập với US-DP01/02/03 (dispute handling flow).
    Đây là Phase A (Phát hiện) — hoạt động trên mọi đơn hàng, không chỉ đơn có dispute.
    Risk scoring engine hiện có (IP/VPN) vẫn giữ nguyên — Shopify signals scoring chạy song song, hiển thị riêng.
    BA reference: `4. RISK-SCORING.md` — signal numbering #1-21 (BA), matrix 3×4, alert flow 2 bước (Bước 1 = DP04, Bước 2 = DP05).
    3 scores song song: (1) IP Risk (existing highestRiskScore), (2) Shopify Risk (riskLevel), (3) Dispute Risk (20 signals).
    DB design: 3 bảng mới (dispute_risk_score, dispute_triggered_signal, dispute_shopify_risk_fact) — không đụng Orders entity.

## Related stories

- **US-DP05-risk-alert-notification** — Cảnh báo merchant khi phát hiện đơn rủi ro cao (phụ thuộc US-DP04)
- **US-DP01-dispute-webhook-notification** — Dispute record (độc lập nhưng bổ trợ)

## Open questions for PO

> Answer these and edit the story file in place (update the acceptance criteria / steps / notes), then run `/create-test-case` against this file.

1. **(blocking) Dispute risk score hiển thị song song với IP risk score hiện có, hay gộp thành 1 score tổng hợp?**
   Why it matters: nếu gộp, cần redesign scoring model. Nếu song song, UI cần 2 cột riêng biệt.
   Best guess: song song — 2 cột riêng biệt trên Fraud Orders table (IP Risk + Dispute Risk), vì bản chất khác nhau (network signals vs payment/order signals).
   answered: song song — 2 cột riêng biệt (IP Risk + Dispute Risk). — confirmed by PO

2. **(blocking) BIN lookup cần tích hợp service bên ngoài (binlist.net). Chi phí và rate limit có chấp nhận được cho 30K active shops không?**
   Why it matters: tín hiệu #25 (BIN country vs shipping country) cần BIN lookup. Nếu không khả thi, cần bỏ tín hiệu này hoặc tìm alternative.
   Best guess: dùng binlist.net (miễn phí, rate limit 10 req/min) + cache BIN results trong Redis. Nếu quá chậm, defer sang phase sau.
   answered: hiện tại chưa cần tích hợp BIN lookup — bỏ tín hiệu BIN country khỏi MVP, defer sang phase sau. — confirmed by PO

3. **(blocking) Scoring chạy cho TẤT CẢ đơn hàng hay chỉ đơn hàng từ Shopify Payments?**
   Why it matters: một số tín hiệu (AVS, CVV) chỉ có cho card payments, không có cho COD/bank transfer.
   Best guess: chạy cho tất cả đơn, nhưng tín hiệu không áp dụng (VD: AVS cho COD) được skip (0 điểm), không penalty.
   answered: chạy cho tất cả đơn, tín hiệu không áp dụng được skip (0 điểm), không penalty. — confirmed by PO

4. **(non-blocking) Merchant có thể tùy chỉnh bảng điểm (thay đổi trọng số từng tín hiệu) không?**
   Why it matters: mỗi business có mức rủi ro chấp nhận khác nhau.
   Best guess: MVP dùng bảng điểm cố định. Customization làm story riêng sau.
   answered: MVP dùng bảng điểm cố định, customization làm story riêng sau. — confirmed by PO
