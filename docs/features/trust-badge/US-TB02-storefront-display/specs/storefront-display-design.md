# Spec: Hiển thị Trust Badges trên Storefront

> **Story:** US-TB02-storefront-display
> **Test cases:** TC-TB02-storefront-display (14 cases: 6 happy, 5 edge, 3 error)

---

## 1. Tổng quan

2 phần cần implement:
1. **Backend**: Cập nhật proxy endpoint từ placeholder → query thực Badge + Setting data
2. **Theme App Extension**: Liquid template + CSS + SVG icons cho storefront rendering

---

## 2. Backend — Cập nhật Proxy Endpoint

Proxy controller hiện trả placeholder. Cần inject BadgeService + SettingService để query thực.

```typescript
// proxy.controller.ts — updated
@Get('badges')
@Public()
@UseGuards(HmacGuard)
async getBadges(@Query('shop') shop: string) {
  const [badges, settings] = await Promise.all([
    this.badgeService.findAll(shop),
    this.settingService.findByShop(shop),
  ]);
  return { shop, badges, settings };
}
```

ProxyModule cần import BadgeModule + SettingModule.

TC coverage: H01-H06 (data trả đúng), E01-E04, R01-R03.

---

## 3. Theme App Extension

### 3.1 Cấu trúc thư mục

```
extensions/trust-badges/
  blocks/
    trust-badges.liquid    # App Block template
  assets/
    trust-badges.css       # Styling
  snippets/
    badge-icon.liquid      # 8 SVG icons
```

### 3.2 trust-badges.liquid

- Dùng JavaScript fetch gọi App Proxy endpoint
- Render section title + badge list
- Nếu không có badge → không render gì (AC-07, R01)
- Layout: vertical stack, responsive (AC-05)

### 3.3 trust-badges.css

- Prefix `.tb-*` tránh xung đột theme
- Icon trong hình tròn nền pastel (AC-03)
- Title in đậm (AC-03)
- Responsive mobile (AC-05)

### 3.4 badge-icon.liquid

- 8 SVG icons inline: sparkle, star, lock, truck, shield, heart, check, clock
- Render dựa trên `icon` parameter

---

## 4. TC Coverage

| TC ID | Covered by |
|-------|------------|
| H01 | Proxy endpoint query real data + Liquid render |
| H02 | Settings.sectionTitle rendered |
| H03 | Badges sorted by position (findAll ORDER BY) |
| H04 | Liquid template: icon circle + bold title + description |
| H05 | Theme editor App Block placement |
| H06 | Proxy endpoint public + HMAC |
| E01 | Liquid render single badge |
| E02 | CSS handles long text |
| E03 | badge-icon.liquid all 8 SVG icons |
| E04 | App Block on homepage |
| E05 | CSS responsive mobile |
| R01 | JS check: empty badges → hide section |
| R02 | Proxy returns empty → hide section |
| R03 | Fetch fails → no crash, no technical error shown |
