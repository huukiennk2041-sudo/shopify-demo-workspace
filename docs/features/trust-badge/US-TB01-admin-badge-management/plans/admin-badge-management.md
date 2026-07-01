# Admin Badge Management Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sp-subagent-driven-development (recommended) or sp-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement CRUD badges + settings cho trang admin Trust Badge app, bao gồm backend NestJS API và frontend React + Polaris UI với drag-drop.

**Architecture:** Backend tách 2 NestJS modules (BadgeModule, SettingModule) với entities, DTOs (class-validator), services, controllers. Frontend gồm 3 components: BadgePage (trang chính), BadgeModal (thêm/sửa), BadgeList (danh sách drag-drop). Auth đã có sẵn (HeaderAuthGuard global từ US-TB03).

**Tech Stack:** NestJS 11, TypeORM, class-validator, React 18, Shopify Polaris 13, @dnd-kit/sortable

---

### Task 1: Badge Entity + DTOs

Tạo Badge entity và validation DTOs.

**Files:**
- Create: `backend/src/modules/badge/entities/badge.entity.ts`
- Create: `backend/src/modules/badge/dto/create-badge.dto.ts`
- Create: `backend/src/modules/badge/dto/update-badge.dto.ts`
- Create: `backend/src/modules/badge/dto/reorder-badges.dto.ts`

- [ ] **Step 1: Tạo Badge entity**

```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

@Entity('badges')
export class Badge {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  shop: string;

  @Column()
  icon: string;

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

- [ ] **Step 2: Tạo CreateBadgeDto**

```typescript
import { IsIn, IsNotEmpty, IsOptional, IsString, MaxLength } from 'class-validator';

const ALLOWED_ICONS = ['sparkle', 'star', 'lock', 'truck', 'shield', 'heart', 'check', 'clock'] as const;

export class CreateBadgeDto {
  @IsString()
  @IsIn([...ALLOWED_ICONS])
  icon: string;

  @IsString()
  @IsNotEmpty({ message: 'Tiêu đề không được để trống' })
  @MaxLength(100, { message: 'Tiêu đề tối đa 100 ký tự' })
  title: string;

  @IsOptional()
  @IsString()
  @MaxLength(250, { message: 'Mô tả tối đa 250 ký tự' })
  description: string;
}
```

- [ ] **Step 3: Tạo UpdateBadgeDto**

```typescript
import { IsIn, IsOptional, IsString, MaxLength } from 'class-validator';

const ALLOWED_ICONS = ['sparkle', 'star', 'lock', 'truck', 'shield', 'heart', 'check', 'clock'] as const;

export class UpdateBadgeDto {
  @IsOptional()
  @IsString()
  @IsIn([...ALLOWED_ICONS])
  icon?: string;

  @IsOptional()
  @IsString()
  @MaxLength(100, { message: 'Tiêu đề tối đa 100 ký tự' })
  title?: string;

  @IsOptional()
  @IsString()
  @MaxLength(250, { message: 'Mô tả tối đa 250 ký tự' })
  description?: string;
}
```

- [ ] **Step 4: Tạo ReorderBadgesDto**

```typescript
import { IsArray, IsNumber } from 'class-validator';

export class ReorderBadgesDto {
  @IsArray()
  @IsNumber({}, { each: true })
  orderedIds: number[];
}
```

---

### Task 2: BadgeService (TDD)

Tạo service xử lý business logic cho badges.

**Files:**
- Create: `backend/src/modules/badge/badge.service.ts`
- Create: `backend/src/modules/badge/badge.service.spec.ts`

- [ ] **Step 1: Viết test cho BadgeService**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { BadRequestException, NotFoundException } from '@nestjs/common';
import { BadgeService } from './badge.service';
import { Badge } from './entities/badge.entity';

describe('BadgeService', () => {
  let service: BadgeService;
  const mockRepo = {
    find: jest.fn(),
    findOne: jest.fn(),
    count: jest.fn(),
    create: jest.fn(),
    save: jest.fn(),
    delete: jest.fn(),
    createQueryBuilder: jest.fn(),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        BadgeService,
        { provide: getRepositoryToken(Badge), useValue: mockRepo },
      ],
    }).compile();
    service = module.get<BadgeService>(BadgeService);
    jest.clearAllMocks();
  });

  describe('findAll', () => {
    it('trả về badges sorted by position (H01)', async () => {
      const badges = [
        { id: 1, shop: 'test.myshopify.com', position: 0 },
        { id: 2, shop: 'test.myshopify.com', position: 1 },
      ];
      mockRepo.find.mockResolvedValue(badges);

      const result = await service.findAll('test.myshopify.com');
      expect(result).toEqual(badges);
      expect(mockRepo.find).toHaveBeenCalledWith({
        where: { shop: 'test.myshopify.com' },
        order: { position: 'ASC' },
      });
    });
  });

  describe('create', () => {
    it('tạo badge mới với position tự động (H02)', async () => {
      mockRepo.count.mockResolvedValue(2);
      const qb = { select: jest.fn().mockReturnThis(), where: jest.fn().mockReturnThis(), getRawOne: jest.fn().mockResolvedValue({ max: 1 }) };
      mockRepo.createQueryBuilder.mockReturnValue(qb);
      const newBadge = { id: 3, shop: 'test.myshopify.com', icon: 'star', title: 'Test', description: '', position: 2 };
      mockRepo.create.mockReturnValue(newBadge);
      mockRepo.save.mockResolvedValue(newBadge);

      const result = await service.create('test.myshopify.com', { icon: 'star', title: 'Test', description: '' });
      expect(result.position).toBe(2);
      expect(mockRepo.save).toHaveBeenCalled();
    });

    it('throw 400 khi đã có 6 badges (E01)', async () => {
      mockRepo.count.mockResolvedValue(6);

      await expect(
        service.create('test.myshopify.com', { icon: 'star', title: 'Test', description: '' }),
      ).rejects.toThrow(BadRequestException);
    });
  });

  describe('update', () => {
    it('cập nhật badge (H04)', async () => {
      const badge = { id: 1, shop: 'test.myshopify.com', icon: 'star', title: 'Old', description: '' };
      mockRepo.findOne.mockResolvedValue(badge);
      mockRepo.save.mockResolvedValue({ ...badge, title: 'New' });

      const result = await service.update('test.myshopify.com', 1, { title: 'New' });
      expect(result.title).toBe('New');
    });

    it('throw 404 khi badge không tồn tại', async () => {
      mockRepo.findOne.mockResolvedValue(null);

      await expect(
        service.update('test.myshopify.com', 999, { title: 'New' }),
      ).rejects.toThrow(NotFoundException);
    });
  });

  describe('remove', () => {
    it('xóa badge và re-index position (H05)', async () => {
      mockRepo.findOne.mockResolvedValue({ id: 2, shop: 'test.myshopify.com', position: 1 });
      mockRepo.delete.mockResolvedValue({ affected: 1 });
      const remaining = [
        { id: 1, shop: 'test.myshopify.com', position: 0 },
        { id: 3, shop: 'test.myshopify.com', position: 2 },
      ];
      mockRepo.find.mockResolvedValue(remaining);
      mockRepo.save.mockImplementation((badges: Badge[]) => Promise.resolve(badges));

      await service.remove('test.myshopify.com', 2);
      expect(mockRepo.delete).toHaveBeenCalledWith({ id: 2, shop: 'test.myshopify.com' });
      expect(mockRepo.save).toHaveBeenCalledWith([
        expect.objectContaining({ id: 1, position: 0 }),
        expect.objectContaining({ id: 3, position: 1 }),
      ]);
    });
  });

  describe('reorder', () => {
    it('cập nhật position theo orderedIds (H06)', async () => {
      const badges = [
        { id: 1, shop: 'test.myshopify.com', position: 0 },
        { id: 2, shop: 'test.myshopify.com', position: 1 },
        { id: 3, shop: 'test.myshopify.com', position: 2 },
      ];
      mockRepo.find.mockResolvedValue(badges);
      mockRepo.save.mockImplementation((b: Badge[]) => Promise.resolve(b));

      const result = await service.reorder('test.myshopify.com', [3, 1, 2]);
      expect(result[0].id).toBe(3);
      expect(result[0].position).toBe(0);
      expect(result[1].id).toBe(1);
      expect(result[1].position).toBe(1);
      expect(result[2].id).toBe(2);
      expect(result[2].position).toBe(2);
    });
  });
});
```

- [ ] **Step 2: Chạy test xác nhận FAIL**

Run: `cd backend && npx jest src/modules/badge/badge.service.spec.ts --verbose`
Expected: FAIL — `Cannot find module './badge.service'`

- [ ] **Step 3: Implement BadgeService**

```typescript
import { BadRequestException, Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Badge } from './entities/badge.entity';
import { CreateBadgeDto } from './dto/create-badge.dto';
import { UpdateBadgeDto } from './dto/update-badge.dto';

const MAX_BADGES = 6;

@Injectable()
export class BadgeService {
  constructor(
    @InjectRepository(Badge)
    private readonly badgeRepo: Repository<Badge>,
  ) {}

  async findAll(shop: string): Promise<Badge[]> {
    return this.badgeRepo.find({
      where: { shop },
      order: { position: 'ASC' },
    });
  }

  async create(shop: string, dto: CreateBadgeDto): Promise<Badge> {
    const count = await this.badgeRepo.count({ where: { shop } });
    if (count >= MAX_BADGES) {
      throw new BadRequestException(`Maximum ${MAX_BADGES} badges allowed`);
    }

    const maxResult = await this.badgeRepo
      .createQueryBuilder('badge')
      .select('MAX(badge.position)', 'max')
      .where('badge.shop = :shop', { shop })
      .getRawOne();

    const nextPosition = (maxResult?.max ?? -1) + 1;

    const badge = this.badgeRepo.create({
      shop,
      icon: dto.icon,
      title: dto.title,
      description: dto.description || '',
      position: nextPosition,
    });

    return this.badgeRepo.save(badge);
  }

  async update(shop: string, id: number, dto: UpdateBadgeDto): Promise<Badge> {
    const badge = await this.badgeRepo.findOne({ where: { id, shop } });
    if (!badge) {
      throw new NotFoundException('Badge not found');
    }

    if (dto.icon !== undefined) badge.icon = dto.icon;
    if (dto.title !== undefined) badge.title = dto.title;
    if (dto.description !== undefined) badge.description = dto.description;

    return this.badgeRepo.save(badge);
  }

  async remove(shop: string, id: number): Promise<void> {
    const badge = await this.badgeRepo.findOne({ where: { id, shop } });
    if (!badge) {
      throw new NotFoundException('Badge not found');
    }

    await this.badgeRepo.delete({ id, shop });

    const remaining = await this.badgeRepo.find({
      where: { shop },
      order: { position: 'ASC' },
    });

    remaining.forEach((b, index) => {
      b.position = index;
    });

    if (remaining.length > 0) {
      await this.badgeRepo.save(remaining);
    }
  }

  async reorder(shop: string, orderedIds: number[]): Promise<Badge[]> {
    const badges = await this.badgeRepo.find({ where: { shop } });
    const badgeMap = new Map(badges.map((b) => [b.id, b]));

    const reordered: Badge[] = [];
    orderedIds.forEach((id, index) => {
      const badge = badgeMap.get(id);
      if (badge) {
        badge.position = index;
        reordered.push(badge);
      }
    });

    await this.badgeRepo.save(reordered);
    return reordered;
  }
}
```

- [ ] **Step 4: Chạy test xác nhận PASS**

Run: `cd backend && npx jest src/modules/badge/badge.service.spec.ts --verbose`
Expected: PASS — 6 tests passed

---

### Task 3: BadgeController + BadgeModule

Tạo controller với routes match api.ts contract, và wiring module.

**Files:**
- Create: `backend/src/modules/badge/badge.controller.ts`
- Create: `backend/src/modules/badge/badge.module.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: Tạo BadgeController**

```typescript
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  ParseIntPipe,
  Post,
  Put,
  Req,
} from '@nestjs/common';
import { Request } from 'express';
import { BadgeService } from './badge.service';
import { CreateBadgeDto } from './dto/create-badge.dto';
import { UpdateBadgeDto } from './dto/update-badge.dto';
import { ReorderBadgesDto } from './dto/reorder-badges.dto';

@Controller('api/badges')
export class BadgeController {
  constructor(private readonly badgeService: BadgeService) {}

  @Get()
  findAll(@Req() req: Request) {
    const shop = (req.query as Record<string, string>).identifierId;
    return this.badgeService.findAll(shop);
  }

  @Post()
  create(@Req() req: Request, @Body() dto: CreateBadgeDto) {
    const shop = (req.body as Record<string, string>).identifierId;
    return this.badgeService.create(shop, dto);
  }

  @Put('reorder')
  reorder(@Req() req: Request, @Body() dto: ReorderBadgesDto) {
    const shop = (req.body as Record<string, string>).identifierId;
    return this.badgeService.reorder(shop, dto.orderedIds);
  }

  @Put(':id')
  update(
    @Req() req: Request,
    @Param('id', ParseIntPipe) id: number,
    @Body() dto: UpdateBadgeDto,
  ) {
    const shop = (req.body as Record<string, string>).identifierId;
    return this.badgeService.update(shop, id, dto);
  }

  @Delete(':id')
  remove(@Req() req: Request, @Param('id', ParseIntPipe) id: number) {
    const shop = (req.query as Record<string, string>).identifierId;
    return this.badgeService.remove(shop, id);
  }
}
```

**Lưu ý:** `reorder` route PHẢI đặt TRƯỚC `:id` route trong controller.

- [ ] **Step 2: Tạo BadgeModule**

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { Badge } from './entities/badge.entity';
import { BadgeController } from './badge.controller';
import { BadgeService } from './badge.service';

@Module({
  imports: [TypeOrmModule.forFeature([Badge])],
  controllers: [BadgeController],
  providers: [BadgeService],
  exports: [BadgeService],
})
export class BadgeModule {}
```

- [ ] **Step 3: Import BadgeModule vào AppModule**

Đọc `backend/src/app.module.ts`, thêm import:

```typescript
import { BadgeModule } from './modules/badge/badge.module';
```

Thêm `BadgeModule` vào imports array (sau `ProxyModule`).

- [ ] **Step 4: Chạy toàn bộ tests**

Run: `cd backend && npx jest --verbose`
Expected: Tất cả tests PASS (cũ 16 + mới 6 = 22)

---

### Task 4: Setting Entity + DTO + Service (TDD) + Controller + Module

Tạo toàn bộ Setting module trong 1 task (nhỏ hơn Badge module).

**Files:**
- Create: `backend/src/modules/setting/entities/setting.entity.ts`
- Create: `backend/src/modules/setting/dto/update-settings.dto.ts`
- Create: `backend/src/modules/setting/setting.service.ts`
- Create: `backend/src/modules/setting/setting.service.spec.ts`
- Create: `backend/src/modules/setting/setting.controller.ts`
- Create: `backend/src/modules/setting/setting.module.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: Tạo Setting entity**

```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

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

- [ ] **Step 2: Tạo UpdateSettingsDto**

```typescript
import { IsNotEmpty, IsString, MaxLength } from 'class-validator';

export class UpdateSettingsDto {
  @IsString()
  @IsNotEmpty({ message: 'Tiêu đề section không được để trống' })
  @MaxLength(100, { message: 'Tiêu đề section tối đa 100 ký tự' })
  sectionTitle: string;
}
```

- [ ] **Step 3: Viết test cho SettingService**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { SettingService } from './setting.service';
import { Setting } from './entities/setting.entity';

describe('SettingService', () => {
  let service: SettingService;
  const mockRepo = {
    findOne: jest.fn(),
    upsert: jest.fn(),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        SettingService,
        { provide: getRepositoryToken(Setting), useValue: mockRepo },
      ],
    }).compile();
    service = module.get<SettingService>(SettingService);
    jest.clearAllMocks();
  });

  describe('findByShop', () => {
    it('trả về setting từ DB khi tồn tại (H07)', async () => {
      mockRepo.findOne.mockResolvedValue({ shop: 'test.myshopify.com', sectionTitle: 'Custom Title' });
      const result = await service.findByShop('test.myshopify.com');
      expect(result.sectionTitle).toBe('Custom Title');
    });

    it('trả về default khi chưa có setting (H08)', async () => {
      mockRepo.findOne.mockResolvedValue(null);
      const result = await service.findByShop('test.myshopify.com');
      expect(result.sectionTitle).toBe('Why choose us?');
    });
  });

  describe('update', () => {
    it('upsert setting (H07)', async () => {
      mockRepo.upsert.mockResolvedValue(undefined);
      mockRepo.findOne.mockResolvedValue({ shop: 'test.myshopify.com', sectionTitle: 'New Title' });

      const result = await service.update('test.myshopify.com', 'New Title');
      expect(mockRepo.upsert).toHaveBeenCalledWith(
        { shop: 'test.myshopify.com', sectionTitle: 'New Title' },
        ['shop'],
      );
      expect(result.sectionTitle).toBe('New Title');
    });
  });
});
```

- [ ] **Step 4: Chạy test xác nhận FAIL**

Run: `cd backend && npx jest src/modules/setting/setting.service.spec.ts --verbose`
Expected: FAIL — `Cannot find module './setting.service'`

- [ ] **Step 5: Implement SettingService**

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Setting } from './entities/setting.entity';

const DEFAULT_SECTION_TITLE = 'Why choose us?';

@Injectable()
export class SettingService {
  constructor(
    @InjectRepository(Setting)
    private readonly settingRepo: Repository<Setting>,
  ) {}

  async findByShop(shop: string): Promise<{ shop: string; sectionTitle: string }> {
    const setting = await this.settingRepo.findOne({ where: { shop } });
    if (!setting) {
      return { shop, sectionTitle: DEFAULT_SECTION_TITLE };
    }
    return { shop: setting.shop, sectionTitle: setting.sectionTitle };
  }

  async update(shop: string, sectionTitle: string): Promise<{ shop: string; sectionTitle: string }> {
    await this.settingRepo.upsert({ shop, sectionTitle }, ['shop']);
    const setting = await this.settingRepo.findOne({ where: { shop } });
    return { shop: setting!.shop, sectionTitle: setting!.sectionTitle };
  }
}
```

- [ ] **Step 6: Chạy test xác nhận PASS**

Run: `cd backend && npx jest src/modules/setting/setting.service.spec.ts --verbose`
Expected: PASS — 3 tests passed

- [ ] **Step 7: Tạo SettingController**

```typescript
import { Body, Controller, Get, Put, Req } from '@nestjs/common';
import { Request } from 'express';
import { SettingService } from './setting.service';
import { UpdateSettingsDto } from './dto/update-settings.dto';

@Controller('api/settings')
export class SettingController {
  constructor(private readonly settingService: SettingService) {}

  @Get()
  findByShop(@Req() req: Request) {
    const shop = (req.query as Record<string, string>).identifierId;
    return this.settingService.findByShop(shop);
  }

  @Put()
  update(@Req() req: Request, @Body() dto: UpdateSettingsDto) {
    const shop = (req.body as Record<string, string>).identifierId;
    return this.settingService.update(shop, dto.sectionTitle);
  }
}
```

- [ ] **Step 8: Tạo SettingModule**

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { Setting } from './entities/setting.entity';
import { SettingController } from './setting.controller';
import { SettingService } from './setting.service';

@Module({
  imports: [TypeOrmModule.forFeature([Setting])],
  controllers: [SettingController],
  providers: [SettingService],
  exports: [SettingService],
})
export class SettingModule {}
```

- [ ] **Step 9: Import SettingModule vào AppModule**

Thêm `import { SettingModule } from './modules/setting/setting.module';` và `SettingModule` vào imports array.

- [ ] **Step 10: Chạy toàn bộ tests**

Run: `cd backend && npx jest --verbose`
Expected: Tất cả tests PASS (22 cũ + 3 mới = 25)

---

### Task 5: Frontend — BadgeModal Component

Tạo modal thêm/sửa badge với validation.

**Files:**
- Create: `frontend/src/components/BadgeModal.tsx`

- [ ] **Step 1: Tạo BadgeModal**

```tsx
import { useState, useCallback, useEffect } from 'react';
import { Modal, FormLayout, Select, TextField } from '@shopify/polaris';
import type { Badge, BadgeIcon } from '../types';
import { ALLOWED_ICONS, ICON_LABELS } from '../types';
import { createBadge, updateBadge } from '../api';

interface BadgeModalProps {
  open: boolean;
  badge: Badge | null;
  onClose: () => void;
  onSaved: (badge: Badge) => void;
  onError: (message: string) => void;
}

export default function BadgeModal({ open, badge, onClose, onSaved, onError }: BadgeModalProps) {
  const [icon, setIcon] = useState<string>(badge?.icon || 'sparkle');
  const [title, setTitle] = useState(badge?.title || '');
  const [description, setDescription] = useState(badge?.description || '');
  const [titleError, setTitleError] = useState('');
  const [descError, setDescError] = useState('');
  const [saving, setSaving] = useState(false);

  useEffect(() => {
    if (open) {
      setIcon(badge?.icon || 'sparkle');
      setTitle(badge?.title || '');
      setDescription(badge?.description || '');
      setTitleError('');
      setDescError('');
    }
  }, [open, badge]);

  const validate = useCallback((): boolean => {
    let valid = true;
    if (!title.trim()) {
      setTitleError('Tiêu đề không được để trống');
      valid = false;
    } else if (title.length > 100) {
      setTitleError('Tiêu đề tối đa 100 ký tự');
      valid = false;
    } else {
      setTitleError('');
    }

    if (description.length > 250) {
      setDescError('Mô tả tối đa 250 ký tự');
      valid = false;
    } else {
      setDescError('');
    }
    return valid;
  }, [title, description]);

  const handleSave = useCallback(async () => {
    if (!validate()) return;

    setSaving(true);
    try {
      let saved: Badge;
      if (badge) {
        saved = await updateBadge(badge.id, { icon, title: title.trim(), description: description.trim() });
      } else {
        saved = await createBadge({ icon, title: title.trim(), description: description.trim() });
      }
      onSaved(saved);
    } catch (err) {
      onError(err instanceof Error ? err.message : 'Lưu không thành công');
    } finally {
      setSaving(false);
    }
  }, [badge, icon, title, description, validate, onSaved, onError]);

  const iconOptions = ALLOWED_ICONS.map((ic: BadgeIcon) => ({
    label: ICON_LABELS[ic],
    value: ic,
  }));

  return (
    <Modal
      open={open}
      onClose={onClose}
      title={badge ? 'Sửa Badge' : 'Thêm Badge'}
      primaryAction={{
        content: 'Lưu',
        onAction: handleSave,
        loading: saving,
      }}
      secondaryActions={[{ content: 'Hủy', onAction: onClose }]}
    >
      <Modal.Section>
        <FormLayout>
          <Select label="Icon" options={iconOptions} value={icon} onChange={setIcon} />
          <TextField
            label="Tiêu đề"
            value={title}
            onChange={setTitle}
            error={titleError}
            maxLength={100}
            showCharacterCount
            autoComplete="off"
          />
          <TextField
            label="Mô tả"
            value={description}
            onChange={setDescription}
            error={descError}
            maxLength={250}
            showCharacterCount
            multiline={2}
            autoComplete="off"
          />
        </FormLayout>
      </Modal.Section>
    </Modal>
  );
}
```

---

### Task 6: Frontend — BadgeList Component

Tạo danh sách badges với drag-drop và xóa confirm.

**Files:**
- Create: `frontend/src/components/BadgeList.tsx`

- [ ] **Step 1: Tạo BadgeList**

```tsx
import { useState, useCallback } from 'react';
import { Button, InlineStack, BlockStack, Text, Modal, TextContainer } from '@shopify/polaris';
import { DndContext, closestCenter, type DragEndEvent } from '@dnd-kit/core';
import { SortableContext, useSortable, verticalListSortingStrategy, arrayMove } from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';
import type { Badge } from '../types';
import { ICON_LABELS, type BadgeIcon } from '../types';

interface BadgeListProps {
  badges: Badge[];
  onReorder: (badges: Badge[]) => void;
  onEdit: (badge: Badge) => void;
  onDelete: (badge: Badge) => void;
}

function SortableBadgeItem({
  badge,
  onEdit,
  onDelete,
}: {
  badge: Badge;
  onEdit: () => void;
  onDelete: () => void;
}) {
  const { attributes, listeners, setNodeRef, transform, transition } = useSortable({ id: badge.id });

  const style = {
    transform: CSS.Transform.toString(transform),
    transition,
    padding: '12px',
    border: '1px solid #e1e3e5',
    borderRadius: '8px',
    backgroundColor: '#fff',
    marginBottom: '8px',
  };

  return (
    <div ref={setNodeRef} style={style}>
      <InlineStack align="space-between" blockAlign="center">
        <InlineStack gap="300" blockAlign="center">
          <span {...attributes} {...listeners} style={{ cursor: 'grab', userSelect: 'none' }}>
            ⠿
          </span>
          <Text as="span" fontWeight="semibold">
            [{ICON_LABELS[badge.icon as BadgeIcon] || badge.icon}]
          </Text>
          <Text as="span">{badge.title}</Text>
        </InlineStack>
        <InlineStack gap="200">
          <Button size="slim" onClick={onEdit}>Sửa</Button>
          <Button size="slim" tone="critical" onClick={onDelete}>Xóa</Button>
        </InlineStack>
      </InlineStack>
    </div>
  );
}

export default function BadgeList({ badges, onReorder, onEdit, onDelete }: BadgeListProps) {
  const [deleteTarget, setDeleteTarget] = useState<Badge | null>(null);

  const handleDragEnd = useCallback(
    (event: DragEndEvent) => {
      const { active, over } = event;
      if (!over || active.id === over.id) return;

      const oldIndex = badges.findIndex((b) => b.id === active.id);
      const newIndex = badges.findIndex((b) => b.id === over.id);
      const newBadges = arrayMove(badges, oldIndex, newIndex);
      onReorder(newBadges);
    },
    [badges, onReorder],
  );

  const confirmDelete = useCallback(() => {
    if (deleteTarget) {
      onDelete(deleteTarget);
      setDeleteTarget(null);
    }
  }, [deleteTarget, onDelete]);

  return (
    <>
      <DndContext collisionDetection={closestCenter} onDragEnd={handleDragEnd}>
        <SortableContext items={badges.map((b) => b.id)} strategy={verticalListSortingStrategy}>
          <BlockStack gap="0">
            {badges.map((badge) => (
              <SortableBadgeItem
                key={badge.id}
                badge={badge}
                onEdit={() => onEdit(badge)}
                onDelete={() => setDeleteTarget(badge)}
              />
            ))}
          </BlockStack>
        </SortableContext>
      </DndContext>

      <Modal
        open={deleteTarget !== null}
        onClose={() => setDeleteTarget(null)}
        title="Xác nhận xóa"
        primaryAction={{ content: 'Xóa', onAction: confirmDelete, destructive: true }}
        secondaryActions={[{ content: 'Hủy', onAction: () => setDeleteTarget(null) }]}
      >
        <Modal.Section>
          <TextContainer>
            <p>Bạn có chắc muốn xóa badge &quot;{deleteTarget?.title}&quot;?</p>
          </TextContainer>
        </Modal.Section>
      </Modal>
    </>
  );
}
```

---

### Task 7: Frontend — BadgePage (Main Page)

Tạo trang chính quản lý badges: load data, section title, badge list, modal, toast.

**Files:**
- Modify: `frontend/src/pages/BadgePage.tsx`

- [ ] **Step 1: Implement BadgePage đầy đủ**

```tsx
import { useState, useEffect, useCallback } from 'react';
import {
  Page,
  Layout,
  Card,
  TextField,
  Button,
  Banner,
  Spinner,
  Toast,
  BlockStack,
  EmptyState,
  Frame,
} from '@shopify/polaris';
import type { Badge } from '../types';
import { fetchBadges, fetchSettings, reorderBadges, updateSettings, deleteBadge } from '../api';
import BadgeModal from '../components/BadgeModal';
import BadgeList from '../components/BadgeList';

const MAX_BADGES = 6;

export default function BadgePage() {
  const [badges, setBadges] = useState<Badge[]>([]);
  const [sectionTitle, setSectionTitle] = useState('');
  const [sectionTitleError, setSectionTitleError] = useState('');
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);
  const [modalOpen, setModalOpen] = useState(false);
  const [editingBadge, setEditingBadge] = useState<Badge | null>(null);
  const [toastMessage, setToastMessage] = useState('');
  const [toastError, setToastError] = useState(false);

  const loadData = useCallback(async () => {
    setLoading(true);
    try {
      const [badgeData, settingData] = await Promise.all([fetchBadges(), fetchSettings()]);
      setBadges(badgeData);
      setSectionTitle(settingData.sectionTitle);
    } catch {
      setToastMessage('Không thể tải dữ liệu');
      setToastError(true);
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    loadData();
  }, [loadData]);

  const handleSave = useCallback(async () => {
    if (sectionTitle.length > 100) {
      setSectionTitleError('Tiêu đề section tối đa 100 ký tự');
      return;
    }
    setSectionTitleError('');
    setSaving(true);
    try {
      const orderedIds = badges.map((b) => b.id);
      await Promise.all([reorderBadges(orderedIds), updateSettings(sectionTitle)]);
      setToastMessage('Lưu thành công');
      setToastError(false);
    } catch {
      setToastMessage('Lưu thất bại');
      setToastError(true);
    } finally {
      setSaving(false);
    }
  }, [badges, sectionTitle]);

  const openAddModal = useCallback(() => {
    setEditingBadge(null);
    setModalOpen(true);
  }, []);

  const openEditModal = useCallback((badge: Badge) => {
    setEditingBadge(badge);
    setModalOpen(true);
  }, []);

  const handleModalSaved = useCallback(
    (saved: Badge) => {
      setModalOpen(false);
      if (editingBadge) {
        setBadges((prev) => prev.map((b) => (b.id === saved.id ? saved : b)));
      } else {
        setBadges((prev) => [...prev, saved]);
      }
    },
    [editingBadge],
  );

  const handleDelete = useCallback(async (badge: Badge) => {
    try {
      await deleteBadge(badge.id);
      setBadges((prev) => prev.filter((b) => b.id !== badge.id));
    } catch {
      setToastMessage('Xóa thất bại');
      setToastError(true);
    }
  }, []);

  if (loading) {
    return (
      <Page title="Trust Badge Manager">
        <div style={{ display: 'flex', justifyContent: 'center', padding: '60px' }}>
          <Spinner size="large" />
        </div>
      </Page>
    );
  }

  return (
    <Page title="Trust Badge Manager">
      <Layout>
        <Layout.Section>
          <Card>
            <BlockStack gap="400">
              <TextField
                label="Tiêu đề section"
                value={sectionTitle}
                onChange={(val) => {
                  setSectionTitle(val);
                  if (val.length <= 100) setSectionTitleError('');
                }}
                error={sectionTitleError}
                maxLength={100}
                showCharacterCount
                autoComplete="off"
              />
            </BlockStack>
          </Card>
        </Layout.Section>

        <Layout.Section>
          <Card>
            <BlockStack gap="400">
              {badges.length === 0 ? (
                <EmptyState
                  heading="Chưa có badge nào"
                  image=""
                >
                  <p>Tạo badge đầu tiên để bắt đầu.</p>
                </EmptyState>
              ) : (
                <BadgeList
                  badges={badges}
                  onReorder={setBadges}
                  onEdit={openEditModal}
                  onDelete={handleDelete}
                />
              )}

              {badges.length >= MAX_BADGES ? (
                <Banner tone="warning">
                  Đã đạt giới hạn tối đa {MAX_BADGES} badges.
                </Banner>
              ) : (
                <Button onClick={openAddModal}>+ Thêm Badge</Button>
              )}
            </BlockStack>
          </Card>
        </Layout.Section>

        <Layout.Section>
          <Button variant="primary" onClick={handleSave} loading={saving}>
            Lưu
          </Button>
        </Layout.Section>
      </Layout>

      <BadgeModal
        open={modalOpen}
        badge={editingBadge}
        onClose={() => setModalOpen(false)}
        onSaved={handleModalSaved}
        onError={(msg) => {
          setToastMessage(msg);
          setToastError(true);
        }}
      />

      {toastMessage && (
        <Toast
          content={toastMessage}
          error={toastError}
          onDismiss={() => setToastMessage('')}
        />
      )}
    </Page>
  );
}
```

- [ ] **Step 2: Kiểm tra frontend build**

Run: `cd frontend && npx tsc --noEmit`
Expected: No TypeScript errors

- [ ] **Step 3: Chạy toàn bộ backend tests**

Run: `cd backend && npx jest --verbose`
Expected: Tất cả tests PASS (25 tests)
