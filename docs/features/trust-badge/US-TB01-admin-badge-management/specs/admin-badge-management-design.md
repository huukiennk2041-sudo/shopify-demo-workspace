# Spec: Merchant quản lý Trust Badges trong Admin

> **Story:** US-TB01-admin-badge-management
> **Test cases:** TC-TB01-admin-badge-management (22 cases: 9 happy, 7 edge, 6 error)
> **Approach:** Backend Badge + Setting modules riêng biệt, Frontend 3 components (BadgePage, BadgeModal, BadgeList)

---

## 1. Tổng quan

Story này bao gồm 2 phần:
- **Backend**: NestJS modules cho Badge CRUD + Setting CRUD, match đúng contract từ `frontend/src/api.ts`
- **Frontend**: React + Polaris UI cho trang admin quản lý badges

---

## 2. Backend — Badge Module

### 2.1 Badge Entity

```typescript
@Entity('badges')
export class Badge {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  shop: string;

  @Column()
  icon: string;  // validate trong DTO, không dùng enum DB

  @Column({ length: 100 })
  title: string;

  @Column({ length: 250, default: '' })
  description: string;

  @Column({ default: 0 })
  position: number;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

### 2.2 Badge DTOs

**CreateBadgeDto:**
```typescript
export class CreateBadgeDto {
  @IsIn(['sparkle','star','lock','truck','shield','heart','check','clock'])
  icon: string;

  @IsNotEmpty()
  @MaxLength(100)
  title: string;

  @IsOptional()
  @MaxLength(250)
  description: string;
}
```

**UpdateBadgeDto:** Tương tự nhưng tất cả fields `@IsOptional()`.

**ReorderBadgesDto:**
```typescript
export class ReorderBadgesDto {
  @IsArray()
  @IsNumber({}, { each: true })
  orderedIds: number[];
}
```

### 2.3 Badge Controller

| Method | Route | Guard | TC Coverage |
|--------|-------|-------|-------------|
| `GET /api/badges` | HeaderAuthGuard (global) | H01, H09, E07 |
| `POST /api/badges` | HeaderAuthGuard | H02, H03, E01, E02, E03, R01, R02, R03 |
| `PUT /api/badges/:id` | HeaderAuthGuard | H04 |
| `DELETE /api/badges/:id` | HeaderAuthGuard | H05, E06 |
| `PUT /api/badges/reorder` | HeaderAuthGuard | H06 |

**Lưu ý quan trọng:** Route `/api/badges/reorder` phải đăng ký TRƯỚC `/api/badges/:id` để NestJS không match `reorder` như `:id`.

### 2.4 Badge Service

- `findAll(shop)`: query WHERE shop, ORDER BY position ASC → H01, H09
- `create(shop, dto)`: kiểm tra count < 6 (throw 400 nếu >= 6 → E01), auto position = max + 1 → H02, H03
- `update(shop, id, dto)`: findOne WHERE id AND shop, throw 404 nếu không tìm → H04
- `remove(shop, id)`: delete WHERE id AND shop, sau đó re-index position (0, 1, 2...) → H05
- `reorder(shop, orderedIds)`: update position cho từng badge theo thứ tự trong orderedIds → H06

**Multi-tenant safety:** Mọi query filter theo `identifierId` (shop domain từ auth strategy). Không bao giờ dùng shop từ client params.

---

## 3. Backend — Setting Module

### 3.1 Setting Entity

```typescript
@Entity('settings')
export class Setting {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  shop: string;

  @Column({ length: 100, default: 'Why choose us?' })
  sectionTitle: string;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

### 3.2 Setting Controller

| Method | Route | TC Coverage |
|--------|-------|-------------|
| `GET /api/settings` | H08 (default), H07 (custom) |
| `PUT /api/settings` | H07, E04, R04 |

### 3.3 Setting Service

- `findByShop(shop)`: findOne WHERE shop. Nếu không tồn tại → trả default `{ sectionTitle: 'Why choose us?' }` → H08
- `update(shop, sectionTitle)`: upsert (tạo mới nếu chưa có, update nếu đã có) → H07

### 3.4 Update Settings DTO

```typescript
export class UpdateSettingsDto {
  @IsNotEmpty()
  @MaxLength(100)
  sectionTitle: string;
}
```

---

## 4. Frontend — BadgePage

File: `frontend/src/pages/BadgePage.tsx`

**State:**
- `badges: Badge[]` — danh sách badges
- `sectionTitle: string` — tiêu đề section
- `loading: boolean` — loading state (H09, AC-10)
- `saving: boolean` — saving state
- `modalOpen: boolean` — modal thêm/sửa
- `editingBadge: Badge | null` — null = add mode, Badge = edit mode
- `toastMessage: string | null` — toast content
- `toastError: boolean` — toast type

**On mount:**
1. Set `loading = true`
2. Gọi song song `fetchBadges()` + `fetchSettings()`
3. Set state, `loading = false`

**Layout (Polaris):**
```
<Page title="Trust Badge Manager">
  <Layout>
    <Layout.Section>
      <Card>
        <TextField label="Tiêu đề section" value={sectionTitle} maxLength={100} />
      </Card>
    </Layout.Section>
    <Layout.Section>
      <Card>
        {badges.length === 0 ? <EmptyState> : <BadgeList>}
        {badges.length < 6 ? <Button onClick={openAddModal}>+ Thêm Badge</Button> : <Banner warning>}
      </Card>
    </Layout.Section>
    <Layout.Section>
      <Button primary onClick={handleSave}>Lưu</Button>
    </Layout.Section>
  </Layout>
  {modalOpen && <BadgeModal ... />}
  {toastMessage && <Toast ... />}
</Page>
```

**Nút "Lưu" chính** (handleSave):
1. Validate sectionTitle (max 100, R04)
2. Gọi `reorderBadges(orderedIds)` + `updateSettings(sectionTitle)` song song
3. Success → toast "Lưu thành công" (H06, H07, AC-09)
4. Error → toast "Lưu thất bại" (R06, AC-09)

---

## 5. Frontend — BadgeModal

File: `frontend/src/components/BadgeModal.tsx`

**Props:**
```typescript
interface BadgeModalProps {
  open: boolean;
  badge: Badge | null;  // null = add, Badge = edit
  onClose: () => void;
  onSaved: (badge: Badge) => void;
}
```

**Form fields:**
- Select icon (ALLOWED_ICONS + ICON_LABELS) — default 'sparkle'
- TextField title — required, maxLength 100 (R01, R02, E02)
- TextField description — optional, maxLength 250 (R03, E03)

**Validation (frontend-side, trước khi gọi API):**
- Title trống → error "Tiêu đề không được để trống" (R01)
- Title > 100 chars → error "Tiêu đề tối đa 100 ký tự" (R02)
- Description > 250 chars → error "Mô tả tối đa 250 ký tự" (R03)

**Save flow:**
1. Validate → nếu fail, hiện inline errors, modal không đóng
2. Gọi createBadge (add) hoặc updateBadge (edit)
3. Success → `onSaved(badge)`, đóng modal (H02, H03, H04)
4. Error → toast "Lưu không thành công" (R05), modal vẫn mở

**Hủy:** đóng modal, không gọi API (E05)

---

## 6. Frontend — BadgeList

File: `frontend/src/components/BadgeList.tsx`

**Props:**
```typescript
interface BadgeListProps {
  badges: Badge[];
  onReorder: (badges: Badge[]) => void;
  onEdit: (badge: Badge) => void;
  onDelete: (badge: Badge) => void;
}
```

**Drag-drop:** @dnd-kit/sortable
- `DndContext` + `SortableContext` + `useSortable` hook
- `onDragEnd` → tính thứ tự mới → `onReorder(newBadges)`
- Chỉ reorder local state, chưa gọi API (API gọi khi nhấn "Lưu" chính)

**Mỗi badge item:**
- Drag handle (icon 6 chấm)
- Icon badge (SVG hoặc Polaris Icon)
- Title text
- Nút "Sửa" → `onEdit(badge)`
- Nút "Xóa" → confirm dialog (Polaris Modal) → xác nhận → `onDelete(badge)` → gọi `deleteBadge(id)` → refresh list

**Xóa flow:**
1. Nhấn Xóa → confirm dialog (E06: hủy = không xóa)
2. Xác nhận → gọi `deleteBadge(id)` → re-fetch badges
3. Backend tự re-index position (H05)

---

## 7. Error Handling

| Scenario | Frontend behavior | Backend behavior | TC |
|----------|------------------|-----------------|-----|
| Title trống | Inline error, modal stays open | 400 Bad Request | R01 |
| Title > 100 chars | Inline error, modal stays open | 400 Bad Request | R02 |
| Description > 250 chars | Inline error, modal stays open | 400 Bad Request | R03 |
| Section title > 100 chars | Inline error, Lưu disabled | 400 Bad Request | R04 |
| API create/update fails | Toast "Lưu không thành công", modal stays | 500 Internal Server Error | R05 |
| API reorder/settings fails | Toast "Lưu thất bại" | 500 Internal Server Error | R06 |
| >= 6 badges, try to add | Button disabled + Banner warning | 400 "Maximum 6 badges" | E01 |

---

## 8. TC Coverage Cross-Check

| TC ID | Scenario | Covered by |
|-------|----------|------------|
| H01 | Load danh sách đúng position | Section 2.4: findAll ORDER BY position |
| H02 | Tạo badge đầy đủ | Section 2.4: create + Section 5: BadgeModal add |
| H03 | Tạo badge chỉ title | Section 2.2: description @IsOptional + Section 5 |
| H04 | Sửa badge | Section 2.4: update + Section 5: BadgeModal edit |
| H05 | Xóa + re-index | Section 2.4: remove + re-index position |
| H06 | Drag-drop + Lưu | Section 6: BadgeList dnd + Section 4: handleSave |
| H07 | Sửa section title + Lưu | Section 4: handleSave → updateSettings |
| H08 | Default section title | Section 3.3: findByShop trả default |
| H09 | Reload đúng data | Section 4: on mount fetch + Section 2.4 |
| E01 | Max 6 badges | Section 2.4: create check count + Section 4: Button disabled |
| E02 | Title đúng 100 chars | Section 2.2: @MaxLength(100) accepts 100 |
| E03 | Description đúng 250 chars | Section 2.2: @MaxLength(250) accepts 250 |
| E04 | Section title đúng 100 chars | Section 3.4: @MaxLength(100) accepts 100 |
| E05 | Hủy modal | Section 5: onClose, không gọi API |
| E06 | Hủy dialog xóa | Section 6: confirm dialog cancel |
| E07 | Empty state | Section 4: EmptyState khi badges.length === 0 |
| R01 | Title trống | Section 5: validation + Section 2.2: @IsNotEmpty |
| R02 | Title > 100 | Section 5: validation + Section 2.2: @MaxLength(100) |
| R03 | Desc > 250 | Section 5: validation + Section 2.2: @MaxLength(250) |
| R04 | Section title > 100 | Section 4: validation + Section 3.4: @MaxLength(100) |
| R05 | API save badge fail | Section 5: catch error → toast |
| R06 | API save reorder/settings fail | Section 4: catch error → toast |

22/22 TC IDs covered. Không có gap.

---

## 9. File Structure

```
backend/src/modules/badge/
  badge.module.ts
  badge.controller.ts
  badge.service.ts
  badge.service.spec.ts
  entities/badge.entity.ts
  dto/create-badge.dto.ts
  dto/update-badge.dto.ts
  dto/reorder-badges.dto.ts

backend/src/modules/setting/
  setting.module.ts
  setting.controller.ts
  setting.service.ts
  setting.service.spec.ts
  entities/setting.entity.ts
  dto/update-settings.dto.ts

frontend/src/pages/BadgePage.tsx
frontend/src/components/BadgeModal.tsx
frontend/src/components/BadgeList.tsx
```
