user_story:
  - id: US-DP02-evidence-collection-submission
  - group: dispute-protection
  - title: Thu thập bằng chứng tự động và hỗ trợ merchant submit evidence cho 3 gateway
  - goal: Khi dispute xảy ra, hệ thống tự động thu thập dữ liệu từ order (email, IP, địa chỉ, fulfillment, transaction) + auto-fill shop policies và pre-fill vào form 5 tabs. Merchant review, upload file, edit narrative, save draft (auto-save 30s), generate PDF, rồi submit qua gateway API tương ứng (Shopify/PayPal/Stripe). Form hiển thị evidence readiness score để merchant biết mức độ hoàn thiện.
  - actor: Merchant (chủ shop Shopify đang dùng Blockify Fraud)
  - status: DRAFT
  - acceptance_criteria:
    - AC1: Khi dispute record được tạo (từ US-DP01), hệ thống tự động query Shopify GraphQL để thu thập dữ liệu order — customer email, first/last name, purchase IP, billing address (10 fields), shipping address (10 fields), product description từ line items, fulfillment data (tracking, carrier, delivery status).
    - AC1b: Khi nhận webhook `orders/fulfilled`, hệ thống thu thập fulfillment data (tracking number, carrier, shipping date) và lưu vào bảng `pre_dispute_evidence` **ngay lập tức — trước khi dispute xảy ra**. Đây là proactive evidence collection, đảm bảo dữ liệu vận chuyển luôn sẵn sàng nếu dispute phát sinh sau.
    - AC1c: Khi nhận webhook `orders/updated`, hệ thống kiểm tra nếu order đó có dispute đang NEEDS_RESPONSE → cập nhật evidence draft với dữ liệu mới nhất (đặc biệt fulfillment status, tracking updates, delivery confirmation).
    - AC1d: Khi dispute được tạo, hệ thống merge dữ liệu từ `pre_dispute_evidence` (nếu đã thu thập trước đó từ orders/fulfilled) vào `dispute_evidence_drafts`, giúp form evidence có sẵn fulfillment data ngay lập tức.
    - AC2: Dữ liệu thu thập được lưu vào bảng `dispute_evidence_drafts` (khi có dispute) và `pre_dispute_evidence` (proactive, trước dispute) với các cột map 1:1 với Shopify evidence fields (customer_email_address, customer_first_name, customer_last_name, customer_purchase_ip, billing_address_*, shipping_address_*, product_description).
    - AC2b: Hệ thống auto-fill shop policies vào evidence form — pull từ `shop.refundPolicy.body`, `shop.shippingPolicy.body`, `shop.cancellationPolicy.body` (Shopify GraphQL). Render cả 2 dạng: text (cho field text trong evidence) + PDF (cho file attachment). Merchant có thể override nội dung đã auto-fill.
    - AC3: Merchant mở trang chi tiết dispute → click "Submit Evidence" → form evidence 5 tabs: Tab 1 — Customer Info (pre-filled: email, name, IP, billing/shipping address ~10 fields mỗi cái). Tab 2 — Order Info (pre-filled: product description, tracking, carrier, fulfillment date, AVS/CVV/BIN). Tab 3 — Files (6 file upload fields: shipping_documentation, customer_communication, refund_policy, cancellation_policy, service_documentation, uncategorized. ≤5MB PDF/PNG/JPG). Tab 4 — Narrative (auto-generated ~500 từ English, edit hint + char counter). Tab 5 — Review & Submit (evidence readiness score "78% — Đủ điều kiện", checklist 4 mục, buttons Generate PDF + Submit). Chuyển tab giữ state đã edit.
    - AC3b: Evidence readiness score tính % hoàn thành dựa trên: auto-fill fields có data, narrative đã generate, tracking number có, file uploads có. Hiển thị trên Tab 5 Review. US-DP06 dùng score này để quyết định auto-submit.
    - AC3c: Auto-save draft mỗi 30 giây. Toast nhỏ "Draft saved" khi auto-save thành công.
    - AC4: Merchant có thể upload file cho 6 file fields. Mỗi field chỉ nhận 1 file. File constraints per gateway: Shopify (≤5MB, PDF/PNG/JPG, Shopify Files API), Stripe (≤8MB, PDF/PNG/JPG, Stripe Files API), PayPal (≤10MB, PDF/PNG/JPG/GIF, documents[] array). Provider pattern: generic EvidenceForm model → IDisputeProvider interface → per-gateway mapping.
    - AC5: Hệ thống tự động generate narrative template cho trường narrative (Shopify: uncategorizedText, Stripe: uncategorized_text, PayPal: notes) dựa trên dữ liệu order (identity verification, fulfillment, product, communication, policies, conclusion). Chỉ English. Merchant chỉnh sửa được trước submit.
    - AC6: Phase này chỉ triển khai cho **physical product**. Form hiển thị các trường khác nhau tuỳ theo dispute reason (PRODUCT_NOT_RECEIVED focus tracking/POD, FRAUDULENT focus AVS/CVV/IP, DUPLICATE focus so sánh 2 đơn, SUBSCRIPTION_CANCELED focus cancellation policy). Các sections đặc thù cho digital, subscription, B2B sẽ làm story riêng sau.
    - AC7: Trước khi submit, merchant thấy checklist kiểm tra đầy đủ (tất cả required fields đã điền, file upload rõ nét, narrative logic, còn trước deadline >= 2 ngày).
    - AC7b: Khi merchant click "Generate PDF", hệ thống tổng hợp toàn bộ evidence (text fields + narrative + file uploads) thành một hoặc nhiều file PDF có cấu trúc chuyên nghiệp. PDF bao gồm: (1) Cover page với order info + dispute summary, (2) Evidence sections theo dispute reason, (3) Embedded images từ file uploads, (4) Narrative text, (5) Fulfillment timeline. Merchant có thể preview PDF trước khi submit.
    - AC7c: PDF được generate ở backend, upload lên Shopify Files API, rồi gán vào các file fields tương ứng (shippingDocumentationFile, customerCommunicationFile, uncategorizedFile, v.v.). Nếu tổng evidence gộp được vào 1 PDF thì dùng `uncategorizedFile`, nếu cần tách thì phân bổ vào đúng file field.
    - AC7d: Pre-Submit Checklist Modal: khi merchant click "Submit Evidence" ở Tab 5, hiện modal với warning "This action cannot be undone. You can only submit evidence ONCE." (cho Shopify), checklist items, checkbox "I confirm this is my final evidence", button "Submit Now" (primary destructive, disabled until checkbox ticked).
    - AC8: Khi merchant click Submit, hệ thống gọi gateway API tương ứng: Shopify (disputeEvidenceUpdate mutation, one-shot), Stripe (POST /v1/disputes/{id}, có thể update nhiều lần), PayPal (POST /v1/customer/disputes/{id}/provide-evidence, có thể update nhiều lần). Provider pattern map generic form → gateway-specific schema. Shopify submit chỉ 1 lần → form read-only. Stripe/PayPal cho phép update trước deadline → form vẫn editable, có nút "Update Evidence".
    - AC9: Nếu submit thất bại (lỗi API, timeout), merchant thấy error message rõ ràng và có thể thử lại.
    - AC10: Merchant có thể lưu draft (chưa submit) và quay lại chỉnh sửa sau. Auto-save 30s bổ trợ.
  - steps:
    - S0: (Proactive) Order được fulfill → webhook `orders/fulfilled` → backend thu thập fulfillment data (tracking, carrier) → lưu vào `pre_dispute_evidence`. Xảy ra TRƯỚC khi có dispute.
    - S1: Dispute mới được tạo từ webhook (US-DP01).
    - S1b: Backend merge dữ liệu từ `pre_dispute_evidence` (nếu có) vào `dispute_evidence_drafts`.
    - S1c: (Ongoing) Khi order được updated, webhook `orders/updated` trigger cập nhật evidence draft nếu có dispute NEEDS_RESPONSE.
    - S2: Backend tự động query Shopify API để thu thập thêm order data (customer, address, transactions) → lưu vào dispute_evidence_drafts.
    - S3: Merchant mở trang dispute detail, thấy form evidence đã pre-fill.
    - S4: Merchant bổ sung thông tin thủ công — upload file bằng chứng, chỉnh sửa narrative.
    - S5: Merchant click "Save Draft" để lưu nháp.
    - S6: Merchant review checklist, đảm bảo đầy đủ.
    - S6b: Merchant click "Generate PDF" → backend tổng hợp evidence thành PDF → merchant preview.
    - S6c: Merchant có thể re-generate nếu muốn chỉnh sửa thêm trước khi submit.
    - S7: Merchant click "Submit Evidence" → hệ thống upload PDF lên Shopify Files → gọi Shopify API với PDF + text fields → form chuyển read-only.
    - S8: Merchant nhận confirmation (toast) rằng evidence đã được gửi thành công.
  - feasibility:
      verdict: FEASIBLE_WITH_CHANGES
      notes: >
        Shopify GraphQL types và mutation cho disputeEvidenceUpdate đã có trong codebase.
        File upload infrastructure (S3) đã tồn tại. Cần xây form UI, auto-collect logic,
        narrative template engine, và API endpoints mới.
      evidence:
        - "backend/src/share/api/types/graphql-api/admin.types.d.ts — DisputeEvidenceUpdatePayload, ShopifyPaymentsDisputeEvidence types có sẵn"
        - "backend/src/share/api/services/shopify-graphql.service.ts — GraphQL service có thể mở rộng thêm mutation"
        - "backend/src/modules/upload/ — Upload module hiện có cho file upload"
        - "frontend/src/features/fraud-orders/ — FBE pattern có thể tái sử dụng cho dispute feature"
        - "docs/features/dispute-protection/shopify-dispute-protection.md — Bảng map evidence fields → DB columns đầy đủ"
      gaps:
        - "Cần tạo bảng dispute_evidence_drafts trong MySQL với ~30 cột map 1:1 Shopify evidence fields"
        - "Cần xây auto-collect service query Shopify API khi dispute tạo"
        - "Cần xây narrative template engine (interpolate order data vào template)"
        - "Cần xây dispute evidence form UI (Polaris) với dynamic sections theo reason"
        - "Cần thêm disputeEvidenceUpdate mutation vào shopify-graphql.service.ts"
        - "Cần PDF generation service ở backend (puppeteer/pdfkit/html-to-pdf) với template chuyên nghiệp theo dispute reason"
        - "Cần API endpoints: GET /disputes/:id/evidence (draft), PUT /disputes/:id/evidence (save draft), POST /disputes/:id/evidence/generate-pdf (preview), POST /disputes/:id/evidence/submit"
        - "Cần đăng ký webhook orders/fulfilled và handler để proactive collect fulfillment data vào pre_dispute_evidence"
        - "Cần tạo bảng pre_dispute_evidence để lưu fulfillment data trước khi dispute xảy ra"
        - "Cần merge logic: pre_dispute_evidence → dispute_evidence_drafts khi dispute được tạo"
        - "Cần handler cho orders/updated webhook: check nếu order có dispute NEEDS_RESPONSE → re-collect fulfillment/tracking data"
      last_verified: 2026-05-26
  - notes: >
    Phụ thuộc US-DP01 (cần dispute record tồn tại trước).
    Chỉ cover Shopify Payments — PayPal/Stripe evidence submission là stories riêng.
    Shopify chỉ cho submit evidence 1 lần duy nhất, không thể sửa sau khi gửi — đây là constraint quan trọng.

## Related stories

- **US-DP01-dispute-webhook-notification** — Tạo dispute record (prerequisite)
- **US-DP03-dispute-dashboard-analytics** — Dashboard hiển thị dispute list & analytics
- **US-DP06-auto-submit-evidence** — Tự động submit evidence (phụ thuộc US-DP02)

## Open questions for PO

None — ready for `/create-test-case`.
