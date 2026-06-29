user_story:
  - id: US-DP05-risk-alert-notification
  - group: dispute-protection
  - title: Lọc & cảnh báo đơn rủi ro — REFINE 4 filters + email/in-app notification
  - goal: Sau khi DP04 tính xong alert level sơ bộ (ASSESS — matrix 3×4), hệ thống chạy Bước 2 (REFINE) qua 4 filters tuần tự để quyết định hành động cuối cùng cho mỗi đơn hàng — SKIP (bỏ qua), SOFTEN (hạ mức), BOOST (tăng mức), hoặc giữ nguyên. Kết quả cuối → gửi cảnh báo cho merchant qua email và/hoặc in-app notification tùy mức alert. Merchant có thể cấu hình notification preferences (bật/tắt email, chọn mức alert nào nhận thông báo). Mục tiêu: giảm noise cho merchant (không spam NO_ALERT/đơn đã cancel), tăng độ chính xác cảnh báo (VIP giảm mức, blocklist tăng mức), và đảm bảo merchant nhận được thông báo đúng lúc qua kênh họ chọn.
  - actor: Merchant (chủ shop Shopify đang dùng Blockify Fraud — Dispute Protection)
  - status: DRAFT
  - acceptance_criteria:
    - "AC1: **Filter 1 — Order Status**: Nếu đơn hàng đã bị cancel (`cancelledAt != null`) hoặc đã có dispute record trong DB (`dispute_records` table, cùng orderId + shopId) → action = SKIP, không gửi cảnh báo. Lý do: đơn đã cancel không cần cảnh báo, đơn đã có dispute đang được xử lý bởi luồng DP01."
    - "AC2: **Filter 2 — Dedup/Cooldown 24h tuyệt đối**: Nếu đơn hàng đã được gửi notification trong vòng 24h gần nhất (check bảng `dispute_risk_notification`, cùng orderId + shopId, createdAt < 24h) → action = SKIP, BẤT KỂ alert level có thay đổi hay không. Tránh spam merchant khi re-score bởi webhook `orders/updated` hoặc `RISK_ASSESSMENT_CHANGED`. Sau 24h cooldown hết hạn, nếu re-score trigger lại → cho phép gửi notification mới."
    - "AC3: **Filter 3 — Customer Context**: (a) Nếu customer email nằm trong blocklist của shop (bảng `rules`, criteria = email, priority = blacklist) → BOOST: tăng alert level lên 1 bậc (IN_APP→EMAIL_IN_APP, EMAIL_IN_APP→URGENT, URGENT giữ nguyên). (b) Nếu customer là VIP (đã mua >= 10 đơn thành công tại shop, `customer.numberOfOrders >= 10` từ Shopify customer data đã có trong DP04 input) → SOFTEN: giảm alert level xuống 1 bậc (URGENT→EMAIL_IN_APP, EMAIL_IN_APP→IN_APP, IN_APP→NO_ALERT). Blocklist BOOST được ưu tiên trước VIP SOFTEN nếu cả 2 cùng match."
    - "AC4: **Filter 4 — Notification Preferences**: Merchant cấu hình 2 tùy chọn: (a) `emailAlertEnabled` (boolean, default: true) — bật/tắt nhận email cảnh báo đơn rủi ro, (b) `emailAlertMinLevel` (enum: IN_APP | EMAIL_IN_APP | URGENT, default: EMAIL_IN_APP) — mức alert tối thiểu để gửi email. In-app notification luôn gửi cho tất cả mức trừ NO_ALERT (không phụ thuộc setting email)."
    - "AC5: **Final action sau 4 filters**: Nếu đơn vượt qua Filter 1+2 và final alert level (sau Filter 3 adjust) != NO_ALERT → tạo in-app notification record. Nếu final alert level >= `emailAlertMinLevel` VÀ `emailAlertEnabled = true` (Filter 4) → gửi thêm email. Nếu final alert level = NO_ALERT → không gửi gì. Filters chạy tuần tự — nếu Filter 1 hoặc 2 trả SKIP → dừng ngay, không chạy filter tiếp."
    - "AC6: **In-app notification**: Tạo record trong bảng mới `dispute_risk_notification` với: orderId, shopId, alertLevel, title (VD: 'High Risk Order — #1234'), message (VD: 'Dispute risk score 75/100 — 5 signals triggered'), actionUrl ('/fraud-orders'), severity (mapping: URGENT→critical, EMAIL_IN_APP→warning, IN_APP→info), read=false, createdAt. Frontend hiển thị notification count badge + danh sách trên Fraud Orders page (banner hoặc notification dropdown)."
    - "AC7: **Email cảnh báo**: Gửi email qua AWS SES (dùng `AwsApiService.sendEmail` hiện có) với template MJML mới `dispute-risk-alert.mjml`. Nội dung email 3 phần: (1) Header: alert level badge + order name + amount, (2) Body: gợi ý hành động chung theo mức (KHÔNG hiển thị chi tiết signals trong email — tránh đối thủ biết logic chấm điểm), (3) CTA button 'View Details in Blockify' → deep-link vào app. Subject: 'Blockify: [URGENT/HIGH RISK/MEDIUM RISK] Order #1234 — Action Required'."
    - "AC8: **Gợi ý hành động theo mức** (hiển thị trong email + in-app notification detail): IN_APP: 'Xem chi tiết rủi ro trong Blockify'. EMAIL_IN_APP: 'Xác minh danh tính khách hàng trước khi fulfill — kiểm tra email, SĐT, địa chỉ giao hàng'. URGENT: 'Cân nhắc tạm giữ hoặc huỷ đơn — nếu vẫn fulfill, quay video đóng gói và lưu tracking đầy đủ'."
    - "AC9: **REFINE chạy tự động ngay sau ASSESS**: Khi `DisputeRiskScoringService.scoreOrder()` xong (DP04 đã save score), gọi tiếp `DisputeRiskAlertService.processAlert(orderId, shopId)` để chạy 4 filters → gửi notification. Nếu REFINE fail (exception) → log error nhưng KHÔNG ảnh hưởng scoring đã save."
    - "AC10: **Settings UI**: Trên trang Settings của Dispute Protection, thêm section 'Risk Alert Notifications' với: (a) Toggle bật/tắt email alert, (b) Dropdown chọn mức alert tối thiểu để gửi email (chỉ hiện khi email enabled). Default: email ON, minLevel = EMAIL_IN_APP."
    - "AC11: **Đơn hàng cũ không bị spam**: REFINE chỉ chạy cho đơn hàng được score bởi webhook (orders/create, orders/updated, orders/fulfilled, RISK_ASSESSMENT_CHANGED). Không chạy retroactive cho đơn đã có trong DB trước khi feature bật."
    - "AC12: **BOOST/SOFTEN không thay đổi DB**: Giá trị `disputeRiskScore`, `disputeRiskLevel`, `alertLevel` trong bảng `dispute_risk_score` (DP04 output) giữ nguyên. REFINE chỉ tính `finalAlertLevel` dùng cho notification decision. `finalAlertLevel` được lưu vào bảng `dispute_risk_notification` (không vào `dispute_risk_score`)."
  - steps:
    - "S1: Webhook orders/create → DP04 scoreOrder() → save score → gọi processAlert()"
    - "S2: processAlert() chạy Filter 1: query đơn hàng check cancelledAt + query dispute_records check tồn tại → SKIP nếu match"
    - "S3: Filter 2: so sánh lastRescoredAt với now, so sánh alertLevel cũ vs mới → SKIP nếu cooldown + level không đổi"
    - "S4: Filter 3: query bảng rules tìm customer email trong blocklist → BOOST nếu match. Check numberOfOrders >= 10 → SOFTEN nếu match. BOOST ưu tiên trước."
    - "S5: Filter 4: đọc merchant notification preferences → quyết định gửi email hay chỉ in-app"
    - "S6: Tạo in-app notification record (nếu finalAlert != NO_ALERT)"
    - "S7: Gửi email (nếu finalAlert >= minLevel VÀ emailEnabled)"
    - "S8: Merchant nhận email → click CTA → navigate vào app → xem chi tiết signals trên Fraud Orders popover (DP04)"
    - "S9: Merchant vào Settings → tuỳ chỉnh notification preferences"
  - feasibility:
      verdict: FEASIBLE_WITH_CHANGES
      notes: Hạ tầng cần thiết đã có phần lớn — DP04 đã output alertLevel sẵn sàng cho REFINE consume. Email service (AwsApiService + MJML templates + Handlebars) đã hoạt động cho dispute chargeback notifications. Redis lock + cache đã có. Rules table (blocklist) đã có cho IP/email blocking. Settings endpoint GET/PUT đã có. Cần thêm service mới cho REFINE logic, bảng notification, template email, và settings fields.
      evidence:
        - "blockify-fraud/backend/src/modules/dispute/risk-scoring/dispute-risk-scoring.service.ts:75 — scoreOrder() output alertLevel, hook point cho processAlert() sau line 133 (logger.log)"
        - "blockify-fraud/backend/src/modules/dispute/risk-scoring/entities/dispute-risk-score.entity.ts — có field lastRescoredAt (Filter 2) và alertLevel (so sánh trước/sau)"
        - "blockify-fraud/backend/src/modules/dispute/dispute-notification.service.ts — AwsApiService.sendEmail() + MJML + Handlebars template pattern đã hoạt động (sendInstantChargeback, sendDailyDigest)"
        - "blockify-fraud/backend/src/modules/dispute/templates/dispute-chargeback-instant.mjml — template reference cho MJML mới"
        - "blockify-fraud/backend/src/modules/dispute/entities/dispute-record.entity.ts — dispute_records có orderId + identifierId cho Filter 1 check"
        - "blockify-fraud/backend/src/modules/dispute/dispute.controller.ts:48-56 — GET/PUT settings endpoint đã có, mở rộng thêm fields notification"
        - "Bảng rules (blocklist criteria=email) đã có trong hệ thống blocking — dùng cho Filter 3 BOOST check"
        - "blockify-fraud/backend/src/worker/rmq/processors/order.processor.ts — DP04 đã hook scoreOrder() vào order webhooks, thêm processAlert() call cùng pattern"
      gaps:
        - "Cần tạo service mới `DisputeRiskAlertService` — processAlert() method chạy 4 filters tuần tự"
        - "Cần tạo entity + migration cho bảng `dispute_risk_notification` (in-app notification records)"
        - "Cần tạo template MJML `dispute-risk-alert.mjml` cho email cảnh báo risk"
        - "Cần thêm fields notification preferences vào dispute settings (emailAlertEnabled, emailAlertMinLevel)"
        - "Cần frontend Settings section cho notification preferences (toggle + dropdown)"
        - "Cần frontend hiển thị notification count/list trên Fraud Orders page"
      last_verified: 2026-06-05

  - notes: |
      **Quan hệ với DP04:** DP05 consume output của DP04 (alertLevel từ matrix 3×4). DP04 = ASSESS (tính score + matrix), DP05 = REFINE (lọc + hành động). Hai bước chạy nối tiếp trong cùng 1 webhook handler call.

      **4 Filters chạy tuần tự — short-circuit:** Filter 1 (Order Status) → Filter 2 (Dedup) → Filter 3 (Customer Context) → Filter 4 (Notification Prefs). Nếu Filter 1 hoặc 2 trả SKIP → dừng ngay, không chạy filter tiếp.

      **BOOST/SOFTEN KHÔNG thay đổi score/level đã lưu trong `dispute_risk_score`.** DP04 data giữ nguyên. `finalAlertLevel` chỉ tồn tại trong `dispute_risk_notification` và dùng cho notification decision.

      **Email template generic — KHÔNG hiện signals:** Theo BA doc, email risk alert chỉ hiện risk level + gợi ý hành động chung + CTA link vào app. Lý do: tránh đối thủ/khách gian lận biết cách Blockify chấm điểm. Merchant muốn xem chi tiết → click link → xem popover trên Fraud Orders (DP04).

      **Scope boundary:**
      - DP01: notification khi dispute ĐÃ xảy ra (inquiry/chargeback/deadline/result)
      - DP05: cảnh báo TRƯỚC khi dispute xảy ra (đơn rủi ro cao từ scoring)
      - Slack integration: OUT OF SCOPE cho DP05 — thêm sau nếu cần (cần Slack OAuth, workspace connect, channel selector — phức tạp riêng)

## Related stories

- **US-DP04-shopify-risk-signals** — Chấm điểm rủi ro (prerequisite — output alertLevel cho REFINE)
- **US-DP01-dispute-webhook-notification** — Notification khi dispute đã xảy ra (bổ trợ, luồng khác)

## Open questions for PO

> All questions answered — ready for `/create-test-case`.

1. **(blocking) Hệ thống in-app notification hiện tại của Blockify hoạt động thế nào?**
   answered: Chưa có notification center riêng. DP05 tạo bảng mới `dispute_risk_notification` và hiển thị dưới dạng banner + count badge trên Fraud Orders page.

2. **(blocking) Filter 3 — Blocklist: nguồn dữ liệu và VIP threshold?**
   answered: Blocklist dùng bảng `rules` (criteria=email, priority=blacklist). VIP = numberOfOrders >= 10. Logic BOOST/SOFTEN xác nhận đúng.

3. **(blocking) Notification preferences lưu ở đâu?**
   answered: Thêm 2 fields (`emailAlertEnabled`, `emailAlertMinLevel`) vào dispute settings hiện có trong `dispute.controller.ts` GET/PUT settings endpoint.

4. **(non-blocking) Email subject ngôn ngữ nào?**
   answered: Tiếng Anh — consistent với email dispute hiện có.

5. **(non-blocking) In-app và email hoạt động độc lập?**
   answered: Hai kênh hoạt động độc lập. Email setting chỉ control email. In-app luôn gửi cho mọi mức trừ NO_ALERT.

6. **(non-blocking) Cooldown 24h khi level thay đổi?**
   answered: Cooldown 24h tuyệt đối — không gửi lại ngay cả khi alert level thay đổi, tránh spam. AC2 đã cập nhật.
