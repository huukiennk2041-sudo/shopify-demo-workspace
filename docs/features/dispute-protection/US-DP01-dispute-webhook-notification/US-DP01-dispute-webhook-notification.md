user_story:
  - id: US-DP01-dispute-webhook-notification
  - group: dispute-protection
  - title: Settings — Bật/tắt Dispute Protection, multi-gateway, business profile, notifications, store policies
  - goal: Merchant cấu hình toàn bộ Dispute Protection từ 1 trang Settings duy nhất — bật/tắt feature, kết nối payment gateways (Shopify Payments native, PayPal OAuth, Stripe API key), nhập business profile (dùng trong email), cấu hình notifications (risk alerts + dispute lifecycle), và quản lý store policies (auto-sync từ Shopify, override nếu cần). Khi DP tắt, hiện banner cảnh báo. Khi bật, subscribe webhooks tương ứng với gateways đã kết nối.
  - actor: Merchant (chủ shop Shopify đang dùng Blockify Fraud)
  - status: DRAFT
  - acceptance_criteria:
    - "AC1: **Toggle Dispute Protection**: Trên Settings page, sidebar nav item 'Dispute Protection' (icon CreditCardIcon, badge 'New'). Content area hiển thị heading 'Dispute Protection' + badge 'New' + toggle 'Enable Dispute Protection'. Khi tắt → hiện Banner tone='warning': 'Dispute Protection is off — orders aren't monitored for dispute risk and disputes won't sync. Turn it on to resume.' Khi tắt, ẩn toàn bộ 4 sections bên dưới."
    - "AC2: **Business Profile section**: Card 'Business profile' với 3 fields: (a) Business name (text input, autoComplete='organization'), (b) Your full name (text input, help text: 'Used in the email greeting \"Dear {firstName},\"'), (c) Timezone (Select dropdown: America/Los_Angeles, America/New_York, Europe/London, Asia/Ho_Chi_Minh). Dữ liệu lưu vào shop_dispute_setting."
    - "AC3: **Payment Gateways section**: Card 'Payment gateways' hiển thị danh sách 3 gateways trong bordered list: (a) Shopify Payments — native, auto-connect khi Shopify Payments active, StatusDot xanh/xám, detail text '23 disputes · Last webhook 2h ago', Connect = modal giải thích 'managed by Shopify, connects automatically', (b) PayPal — OAuth flow, detail 'OAuth · store@example.com · 16 disputes', Connect = modal 'You'll be redirected to PayPal to authorize Blockify' + permission list + info banner, (c) Stripe — API key input, detail 'Not connected' khi chưa kết nối, Connect = modal với TextField 'Stripe Secret Key' placeholder 'sk_live_...' + info banner. Mỗi gateway có nút Connect (primary) hoặc Disconnect. Disconnect = confirmation modal destructive."
    - "AC4: **Notifications section**: Card 'Notifications' với: (a) 'Where' field — email input (shared cho tất cả notifications, support nhiều email separated by commas), (b) 'Risk alerts (before dispute)' — 4 checkboxes: Very high, High, Medium, Low (tương ứng alert levels từ DP04/DP05), (c) 'Dispute lifecycle (during/after)' — 3 checkboxes: New Inquiry, New Chargeback (urgent), Result Won/Lost. Default: Very high + High checked, Medium + Low unchecked, tất cả lifecycle checked."
    - "AC5: **Store Policies section**: Card 'Store policies' với description 'Auto-generated from your Shopify policies and used as evidence. Override any if needed.' Bordered list 5 policies: Refund policy, Shipping policy, Cancellation policy, Privacy policy, Subscription policy. Mỗi policy hiện Badge tone='success' 'Synced' nếu đã sync từ Shopify, hoặc Badge tone='attention' 'Not set' nếu chưa. Nút 'View' (nếu synced) hoặc 'Add' (nếu chưa)."
    - "AC6: **Gateway Connect/Disconnect Modals**: (a) Shopify Payments connect modal: title 'Shopify Payments', body 'managed by Shopify and connects automatically — no API key or external login required', info banner, primaryAction 'Reconnect'. (b) PayPal connect modal: title 'Connect PayPal', body redirect explanation + permission list (Read dispute & transaction details, Submit evidence on your behalf before the deadline) + info banner 'A secure window will open at paypal.com', primaryAction 'Continue to PayPal'. (c) Stripe connect modal: title 'Connect Stripe', body + TextField 'Stripe Secret Key' + info banner + link 'Where do I find my secret key?', primaryAction 'Connect'. (d) Disconnect modal: title 'Disconnect {name}?', body 'Disconnecting will stop receiving new disputes from {name}. Existing disputes stay in your list — you can reconnect anytime.', primaryAction destructive 'Disconnect'."
    - "AC7: **Webhook subscription**: Khi gateway được connect, backend subscribe webhooks tương ứng: Shopify (DISPUTES_CREATE, DISPUTES_UPDATE, DISPUTES_FINALIZE), PayPal (CUSTOMER.DISPUTE.*), Stripe (charge.dispute.*). Khi disconnect, unsubscribe."
    - "AC8: **Dispute record creation**: Khi nhận webhook dispute mới, tạo record trong dispute_records với metadata: gateway, type (INQUIRY/CHARGEBACK), reason, amount, currency, deadline, status (NEEDS_RESPONSE), orderId, customerId, shopId."
    - "AC9: **Lifecycle notifications**: Gửi email + in-app notification tại mỗi lifecycle event theo merchant preferences (AC4c): New Inquiry, New Chargeback (với deadline), Result Won/Lost. Email dùng template MJML hiện có."
  - steps:
    - "S1: Merchant vào Settings → click 'Dispute Protection' trong sidebar"
    - "S2: Toggle Enable → DP bật, hiện 4 sections"
    - "S3: Nhập Business profile (tên, timezone)"
    - "S4: Connect gateways — click Connect → modal → authorize/input key → connected"
    - "S5: Cấu hình Notifications — chọn risk levels + lifecycle events"
    - "S6: Review Store policies — tự động sync, override nếu cần"
    - "S7: Webhook subscriptions active → disputes bắt đầu sync"
    - "S8: Dispute mới → tạo record + gửi notification theo preferences"
  - feasibility:
      verdict: FEASIBLE_WITH_CHANGES
      notes: |
        Settings page infrastructure đã có (OptionList sidebar, OptionSettings enum, configItems pattern).
        GatewayConnectionsCard đã tồn tại (PayPal OAuth + Stripe API key flow). Cần refactor theo mockup mới (thêm Shopify Payments native, UI bordered list thay vì card riêng).
        RiskAlertSettingsSection đã có (toggle + min level). Cần mở rộng thành full Notifications section (risk checkboxes + lifecycle checkboxes + email input).
        Business Profile và Store Policies là sections hoàn toàn mới.
        Backend dispute settings endpoint đã có (GET/PUT). Cần thêm fields mới.
      gaps:
        - "Cần tạo component DisputeProtectionSettings mới gộp tất cả 4 sections"
        - "Cần refactor GatewayConnectionsCard → bordered list UI với Shopify Payments native"
        - "Cần tạo BusinessProfileCard component mới"
        - "Cần tạo StorePoliciesCard component mới"
        - "Cần mở rộng NotificationsCard từ RiskAlertSettingsSection hiện có"
        - "Cần thêm connect/disconnect modals cho 3 gateway types"
        - "Cần backend fields mới: businessName, fullName, timezone, riskAlertLevels, lifecycleNotifications, policies"
      last_verified: 2026-06-10

## Open questions for PO

1. **Store policies sync mechanism**: Policies tự động pull từ Shopify GraphQL `shop.shopPolicies` hay merchant phải nhấn Sync? (best guess: auto-sync khi DP bật, re-sync mỗi 24h + manual refresh)
2. **Multiple email addresses**: Mockup gợi ý "Separate multiple addresses with commas" — có giới hạn số lượng email không? (best guess: max 5 emails)
3. **Shopify Payments auto-detect**: Shopify Payments có tự động detect và connect khi merchant dùng Shopify Payments không? (best guess: yes, detect via shop.paymentSettings GraphQL)
