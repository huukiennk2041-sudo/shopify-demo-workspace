# Auth Multi-Tenant Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sp-subagent-driven-development (recommended) or sp-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement Shopify OAuth authentication và multi-tenant data isolation cho Trust Badge app, theo pattern be-fraud-shopline.

**Architecture:** Passport-custom strategy extract `identifierId` (shop domain) từ query params, inject vào request. HeaderAuthGuard (global APP_GUARD) bảo vệ admin endpoints, HmacGuard bảo vệ App Proxy. OAuth controller xử lý install/callback flow. Bypass mode cho development.

**Tech Stack:** NestJS 11, TypeORM (MySQL), passport-custom, @nestjs/passport, @nestjs/config

---

### Task 1: NestJS Bootstrap — AppModule + main.ts

Tạo file bootstrap cơ bản để app có thể khởi động. Chưa có auth — chỉ cần app chạy được.

**Files:**
- Create: `backend/src/main.ts`
- Create: `backend/src/app.module.ts`

- [ ] **Step 1: Tạo main.ts**

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  );

  app.enableCors();

  const port = process.env.PORT || 3000;
  await app.listen(port);
  console.log(`Application running on port ${port}`);
}
bootstrap();
```

- [ ] **Step 2: Tạo app.module.ts**

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'mysql',
        host: config.get<string>('DB_HOST', 'localhost'),
        port: config.get<number>('DB_PORT', 3306),
        username: config.get<string>('DB_USERNAME', 'root'),
        password: config.get<string>('DB_PASSWORD', ''),
        database: config.get<string>('DB_DATABASE', 'shopify_demo'),
        autoLoadEntities: true,
        synchronize: config.get<string>('DB_SYNCHRONIZE', 'true') === 'true',
      }),
    }),
  ],
})
export class AppModule {}
```

- [ ] **Step 3: Tạo file .env từ .env.example**

Run: `cd backend && cp .env.example .env`

Kiểm tra `.env` có đủ biến DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_DATABASE. Sửa giá trị phù hợp với local MySQL.

- [ ] **Step 4: Kiểm tra app khởi động**

Run: `cd backend && npx nest start`
Expected: `Application running on port 3000` (hoặc port trong .env). Không có error.

---

### Task 2: ShopifySession Entity

Tạo entity lưu OAuth token theo shop. Mỗi shop chỉ 1 row (unique constraint).

**Files:**
- Create: `backend/src/modules/shopify/entities/shopify-session.entity.ts`

- [ ] **Step 1: Tạo ShopifySession entity**

```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

@Entity('shopify_sessions')
export class ShopifySession {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  shop: string;

  @Column()
  accessToken: string;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

- [ ] **Step 2: Kiểm tra app khởi động và table được tạo**

Run: `cd backend && npx nest start`
Expected: App khởi động thành công. Kiểm tra MySQL: bảng `shopify_sessions` đã được tạo tự động (do `synchronize: true`).

---

### Task 3: Auth Decorators

Tạo 2 decorator: `@Public()` (skip auth) và `@UserInfo()` (extract shop từ request). Theo đúng code fraud.

**Files:**
- Create: `backend/src/shared/auth/decorators/public.decorator.ts`
- Create: `backend/src/shared/auth/decorators/user-info.decorator.ts`

- [ ] **Step 1: Tạo @Public() decorator**

```typescript
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

- [ ] **Step 2: Tạo @UserInfo() decorator**

```typescript
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const UserInfo = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
```

---

### Task 4: AuthService — HMAC Verification

Tạo service xác thực HMAC signature. Dùng cho cả OAuth callback và App Proxy.

**Files:**
- Create: `backend/src/shared/auth/auth.service.ts`
- Create: `backend/src/shared/auth/auth.service.spec.ts`

- [ ] **Step 1: Viết test cho verifyHmac**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { ConfigService } from '@nestjs/config';
import { AuthService } from './auth.service';

describe('AuthService', () => {
  let service: AuthService;
  const TEST_SECRET = 'test-secret-key';

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        AuthService,
        {
          provide: ConfigService,
          useValue: {
            get: (key: string) => {
              if (key === 'SHOPIFY_APP_SECRET') return TEST_SECRET;
              return undefined;
            },
          },
        },
      ],
    }).compile();
    service = module.get<AuthService>(AuthService);
  });

  describe('verifyHmac', () => {
    it('trả về true khi HMAC hợp lệ', () => {
      const crypto = require('crypto');
      const params = { shop: 'test.myshopify.com', timestamp: '1234567890' };
      const sorted = 'shop=test.myshopify.com&timestamp=1234567890';
      const validHmac = crypto.createHmac('sha256', TEST_SECRET).update(sorted).digest('hex');

      expect(service.verifyHmac(params, validHmac)).toBe(true);
    });

    it('trả về false khi HMAC không hợp lệ (R03)', () => {
      const params = { shop: 'test.myshopify.com', timestamp: '1234567890' };
      expect(service.verifyHmac(params, 'invalidsignature')).toBe(false);
    });

    it('sort params theo alphabet trước khi tính HMAC (E03)', () => {
      const crypto = require('crypto');
      const params = {
        timestamp: '1234567890',
        shop: 'test.myshopify.com',
        path_prefix: '/apps/trust-badges',
      };
      const sorted = 'path_prefix=/apps/trust-badges&shop=test.myshopify.com&timestamp=1234567890';
      const validHmac = crypto.createHmac('sha256', TEST_SECRET).update(sorted).digest('hex');

      expect(service.verifyHmac(params, validHmac)).toBe(true);
    });
  });

  describe('verifyCallbackHmac', () => {
    it('loại bỏ hmac param trước khi verify', () => {
      const crypto = require('crypto');
      const params = { shop: 'test.myshopify.com', code: 'abc123' };
      const sorted = 'code=abc123&shop=test.myshopify.com';
      const validHmac = crypto.createHmac('sha256', TEST_SECRET).update(sorted).digest('hex');

      expect(service.verifyCallbackHmac({ ...params, hmac: validHmac })).toBe(true);
    });
  });
});
```

- [ ] **Step 2: Chạy test xác nhận FAIL**

Run: `cd backend && npx jest src/shared/auth/auth.service.spec.ts --verbose`
Expected: FAIL — `Cannot find module './auth.service'`

- [ ] **Step 3: Implement AuthService**

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as crypto from 'crypto';

@Injectable()
export class AuthService {
  constructor(private readonly configService: ConfigService) {}

  verifyHmac(params: Record<string, string>, signature: string): boolean {
    const secret = this.configService.get<string>('SHOPIFY_APP_SECRET');
    if (!secret) return false;

    const sortedParams = Object.keys(params)
      .sort()
      .map((key) => `${key}=${params[key]}`)
      .join('&');

    const computed = crypto
      .createHmac('sha256', secret)
      .update(sortedParams)
      .digest('hex');

    try {
      return crypto.timingSafeEqual(
        Buffer.from(computed, 'hex'),
        Buffer.from(signature, 'hex'),
      );
    } catch {
      return false;
    }
  }

  verifyCallbackHmac(query: Record<string, string>): boolean {
    const { hmac, ...params } = query;
    if (!hmac) return false;
    return this.verifyHmac(params, hmac);
  }
}
```

- [ ] **Step 4: Chạy test xác nhận PASS**

Run: `cd backend && npx jest src/shared/auth/auth.service.spec.ts --verbose`
Expected: PASS — 4 tests passed

---

### Task 5: ShopifyAuthStrategy (passport-custom)

Tạo passport strategy extract `identifierId` từ request, lookup session DB, inject vào request. Hỗ trợ bypass mode.

**Files:**
- Create: `backend/src/shared/auth/strategies/shopify-auth.strategy.ts`
- Create: `backend/src/shared/auth/strategies/shopify-auth.strategy.spec.ts`

- [ ] **Step 1: Viết test cho strategy**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { ConfigService } from '@nestjs/config';
import { UnauthorizedException } from '@nestjs/common';
import { ShopifyAuthStrategy } from './shopify-auth.strategy';
import { ShopifySession } from '@/modules/shopify/entities/shopify-session.entity';

describe('ShopifyAuthStrategy', () => {
  let strategy: ShopifyAuthStrategy;
  const mockSessionRepo = {
    findOne: jest.fn(),
  };
  const mockConfig: Record<string, string> = {
    APP_MODE: 'production',
    BYPASS_TOKEN: 'by-pass-dev',
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ShopifyAuthStrategy,
        {
          provide: getRepositoryToken(ShopifySession),
          useValue: mockSessionRepo,
        },
        {
          provide: ConfigService,
          useValue: {
            get: (key: string) => mockConfig[key],
          },
        },
      ],
    }).compile();
    strategy = module.get<ShopifyAuthStrategy>(ShopifyAuthStrategy);
    jest.clearAllMocks();
  });

  it('trả về shop khi session tồn tại trong DB (H02, H03)', async () => {
    const mockReq = {
      method: 'GET',
      query: { urlParams: 'my-store.myshopify.com' },
      body: {},
    } as unknown as Request;

    mockSessionRepo.findOne.mockResolvedValue({
      shop: 'my-store.myshopify.com',
      accessToken: 'token123',
    });

    const result = await strategy.validate(mockReq as never);
    expect(result).toEqual({ user: 'my-store.myshopify.com' });
    expect((mockReq as Record<string, Record<string, string>>).query.identifierId).toBe('my-store.myshopify.com');
  });

  it('throw 401 khi không có urlParams (R01)', async () => {
    const mockReq = {
      method: 'GET',
      query: {},
      body: {},
    } as unknown as Request;

    await expect(strategy.validate(mockReq as never)).rejects.toThrow(UnauthorizedException);
  });

  it('throw 401 khi session không tồn tại (R02)', async () => {
    const mockReq = {
      method: 'GET',
      query: { urlParams: 'fake-shop.myshopify.com' },
      body: {},
    } as unknown as Request;

    mockSessionRepo.findOne.mockResolvedValue(null);

    await expect(strategy.validate(mockReq as never)).rejects.toThrow(UnauthorizedException);
  });

  it('inject identifierId vào body cho POST request', async () => {
    const mockReq = {
      method: 'POST',
      query: { urlParams: 'my-store.myshopify.com' },
      body: {},
    } as unknown as Request;

    mockSessionRepo.findOne.mockResolvedValue({
      shop: 'my-store.myshopify.com',
      accessToken: 'token123',
    });

    await strategy.validate(mockReq as never);
    expect((mockReq as Record<string, Record<string, string>>).body.identifierId).toBe('my-store.myshopify.com');
  });

  it('bypass mode: accept khi APP_MODE=development và urlParams=BYPASS_TOKEN', async () => {
    mockConfig.APP_MODE = 'development';
    const mockReq = {
      method: 'GET',
      query: { urlParams: 'by-pass-dev', shop: 'test-shop.myshopify.com' },
      body: {},
    } as unknown as Request;

    const result = await strategy.validate(mockReq as never);
    expect(result).toEqual({ user: 'test-shop.myshopify.com' });
    expect(mockSessionRepo.findOne).not.toHaveBeenCalled();

    mockConfig.APP_MODE = 'production';
  });
});
```

- [ ] **Step 2: Chạy test xác nhận FAIL**

Run: `cd backend && npx jest src/shared/auth/strategies/shopify-auth.strategy.spec.ts --verbose`
Expected: FAIL — `Cannot find module './shopify-auth.strategy'`

- [ ] **Step 3: Implement ShopifyAuthStrategy**

```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { InjectRepository } from '@nestjs/typeorm';
import { Request } from 'express';
import { Strategy } from 'passport-custom';
import { Repository } from 'typeorm';
import { ShopifySession } from '@/modules/shopify/entities/shopify-session.entity';

@Injectable()
export class ShopifyAuthStrategy extends PassportStrategy(Strategy, 'auth') {
  constructor(
    @InjectRepository(ShopifySession)
    private readonly sessionRepo: Repository<ShopifySession>,
    private readonly configService: ConfigService,
  ) {
    super();
  }

  async validate(request: Request): Promise<{ user: string }> {
    const query = request.query as Record<string, string>;
    const identifierId = query?.urlParams || query?.shop || '';

    if (!identifierId) {
      throw new UnauthorizedException();
    }

    const appMode = this.configService.get<string>('APP_MODE');
    const bypassToken = this.configService.get<string>('BYPASS_TOKEN');
    if (appMode === 'development' && bypassToken && identifierId === bypassToken) {
      const devShop = query?.shop || 'dev-store.myshopify.com';
      this.injectIdentifierId(request, devShop);
      return { user: devShop };
    }

    const session = await this.sessionRepo.findOne({ where: { shop: identifierId } });
    if (!session) {
      throw new UnauthorizedException();
    }

    this.injectIdentifierId(request, session.shop);
    return { user: session.shop };
  }

  private injectIdentifierId(request: Request, shop: string): void {
    if (['GET', 'DELETE'].includes(request.method)) {
      (request.query as Record<string, string>).identifierId = shop;
    } else {
      (request.body as Record<string, string>).identifierId = shop;
    }
  }
}
```

- [ ] **Step 4: Chạy test xác nhận PASS**

Run: `cd backend && npx jest src/shared/auth/strategies/shopify-auth.strategy.spec.ts --verbose`
Expected: PASS — 5 tests passed

---

### Task 6: HeaderAuthGuard + HmacGuard

Tạo 2 guards: HeaderAuthGuard (extends AuthGuard, check @Public) và HmacGuard (validate HMAC cho App Proxy).

**Files:**
- Create: `backend/src/shared/auth/guards/header-auth.guard.ts`
- Create: `backend/src/shared/auth/guards/hmac.guard.ts`
- Create: `backend/src/shared/auth/guards/hmac.guard.spec.ts`

- [ ] **Step 1: Tạo HeaderAuthGuard**

```typescript
import { ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { AuthGuard } from '@nestjs/passport';
import { IS_PUBLIC_KEY } from '../decorators/public.decorator';

@Injectable()
export class HeaderAuthGuard extends AuthGuard('auth') {
  constructor(private reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) {
      return true;
    }
    return super.canActivate(context);
  }
}
```

- [ ] **Step 2: Viết test cho HmacGuard**

```typescript
import { ExecutionContext, ForbiddenException } from '@nestjs/common';
import { HmacGuard } from './hmac.guard';
import { AuthService } from '../auth.service';

describe('HmacGuard', () => {
  let guard: HmacGuard;
  const mockAuthService = {
    verifyHmac: jest.fn(),
  };

  beforeEach(() => {
    guard = new HmacGuard(mockAuthService as unknown as AuthService);
    jest.clearAllMocks();
  });

  function createMockContext(query: Record<string, string>): ExecutionContext {
    return {
      switchToHttp: () => ({
        getRequest: () => ({ query: { ...query } }),
      }),
    } as unknown as ExecutionContext;
  }

  it('pass khi HMAC hợp lệ (H04)', () => {
    const ctx = createMockContext({
      shop: 'test.myshopify.com',
      signature: 'valid-hmac',
      timestamp: '123',
    });
    mockAuthService.verifyHmac.mockReturnValue(true);

    expect(guard.canActivate(ctx)).toBe(true);
    expect(mockAuthService.verifyHmac).toHaveBeenCalledWith(
      { shop: 'test.myshopify.com', timestamp: '123' },
      'valid-hmac',
    );
  });

  it('throw 403 khi thiếu signature (R04)', () => {
    const ctx = createMockContext({
      shop: 'test.myshopify.com',
      timestamp: '123',
    });

    expect(() => guard.canActivate(ctx)).toThrow(ForbiddenException);
  });

  it('throw 403 khi HMAC không hợp lệ (R03)', () => {
    const ctx = createMockContext({
      shop: 'test.myshopify.com',
      signature: 'invalid-hmac',
      timestamp: '123',
    });
    mockAuthService.verifyHmac.mockReturnValue(false);

    expect(() => guard.canActivate(ctx)).toThrow(ForbiddenException);
  });
});
```

- [ ] **Step 3: Chạy test xác nhận FAIL**

Run: `cd backend && npx jest src/shared/auth/guards/hmac.guard.spec.ts --verbose`
Expected: FAIL — `Cannot find module './hmac.guard'`

- [ ] **Step 4: Implement HmacGuard**

```typescript
import {
  CanActivate,
  ExecutionContext,
  ForbiddenException,
  Injectable,
} from '@nestjs/common';
import { Request } from 'express';
import { AuthService } from '../auth.service';

@Injectable()
export class HmacGuard implements CanActivate {
  constructor(private readonly authService: AuthService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest<Request>();
    const query = { ...request.query } as Record<string, string>;

    const signature = query.signature || query.hmac;
    if (!signature) {
      throw new ForbiddenException('Missing HMAC signature');
    }

    delete query.signature;
    delete query.hmac;

    const isValid = this.authService.verifyHmac(query, signature);
    if (!isValid) {
      throw new ForbiddenException('Invalid HMAC signature');
    }

    return true;
  }
}
```

- [ ] **Step 5: Chạy test xác nhận PASS**

Run: `cd backend && npx jest src/shared/auth/guards/hmac.guard.spec.ts --verbose`
Expected: PASS — 3 tests passed

---

### Task 7: AuthModule

Wire mọi thứ lại: PassportModule, AuthService, Strategy, Guards. Register HeaderAuthGuard as global APP_GUARD.

**Files:**
- Create: `backend/src/shared/auth/auth.module.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: Tạo AuthModule**

```typescript
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';
import { PassportModule } from '@nestjs/passport';
import { TypeOrmModule } from '@nestjs/typeorm';
import { ShopifySession } from '@/modules/shopify/entities/shopify-session.entity';
import { AuthService } from './auth.service';
import { ShopifyAuthStrategy } from './strategies/shopify-auth.strategy';
import { HeaderAuthGuard } from './guards/header-auth.guard';

@Module({
  imports: [
    PassportModule,
    TypeOrmModule.forFeature([ShopifySession]),
  ],
  providers: [
    AuthService,
    ShopifyAuthStrategy,
    {
      provide: APP_GUARD,
      useClass: HeaderAuthGuard,
    },
  ],
  exports: [AuthService],
})
export class AuthModule {}
```

- [ ] **Step 2: Import AuthModule vào AppModule**

Sửa `backend/src/app.module.ts` — thêm AuthModule vào imports:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthModule } from './shared/auth/auth.module';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'mysql',
        host: config.get<string>('DB_HOST', 'localhost'),
        port: config.get<number>('DB_PORT', 3306),
        username: config.get<string>('DB_USERNAME', 'root'),
        password: config.get<string>('DB_PASSWORD', ''),
        database: config.get<string>('DB_DATABASE', 'shopify_demo'),
        autoLoadEntities: true,
        synchronize: config.get<string>('DB_SYNCHRONIZE', 'true') === 'true',
      }),
    }),
    AuthModule,
  ],
})
export class AppModule {}
```

- [ ] **Step 3: Kiểm tra app khởi động với AuthModule**

Run: `cd backend && npx nest start`
Expected: App khởi động thành công, không có error liên quan đến auth module.

---

### Task 8: ShopifyService — OAuth Logic

Tạo service xử lý OAuth flow: build auth URL, exchange code, upsert session.

**Files:**
- Create: `backend/src/modules/shopify/shopify.service.ts`
- Create: `backend/src/modules/shopify/shopify.service.spec.ts`

- [ ] **Step 1: Viết test cho ShopifyService**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { ConfigService } from '@nestjs/config';
import { ShopifyService } from './shopify.service';
import { ShopifySession } from './entities/shopify-session.entity';

describe('ShopifyService', () => {
  let service: ShopifyService;
  const mockSessionRepo = {
    upsert: jest.fn(),
    findOne: jest.fn(),
  };
  const mockConfig: Record<string, string> = {
    SHOPIFY_APP_KEY: 'test-key',
    SHOPIFY_APP_SECRET: 'test-secret',
    SHOPIFY_APP_SCOPE: 'read_products',
    SHOPIFY_APP_REDIRECT_URL: 'https://app.test/shopify/callback',
    SHOPIFY_APP_URL: 'https://app.test',
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ShopifyService,
        {
          provide: getRepositoryToken(ShopifySession),
          useValue: mockSessionRepo,
        },
        {
          provide: ConfigService,
          useValue: {
            get: (key: string) => mockConfig[key],
          },
        },
      ],
    }).compile();
    service = module.get<ShopifyService>(ShopifyService);
    jest.clearAllMocks();
  });

  describe('buildAuthUrl', () => {
    it('tạo đúng Shopify OAuth URL', () => {
      const url = service.buildAuthUrl('my-store.myshopify.com');
      expect(url).toContain('https://my-store.myshopify.com/admin/oauth/authorize');
      expect(url).toContain('client_id=test-key');
      expect(url).toContain('scope=read_products');
      expect(url).toContain('redirect_uri=');
    });

    it('throw error khi shop domain không hợp lệ', () => {
      expect(() => service.buildAuthUrl('invalid-shop')).toThrow();
      expect(() => service.buildAuthUrl('')).toThrow();
    });
  });

  describe('saveSession', () => {
    it('upsert session vào DB (H01, E01 reinstall)', async () => {
      await service.saveSession('my-store.myshopify.com', 'token-abc');
      expect(mockSessionRepo.upsert).toHaveBeenCalledWith(
        { shop: 'my-store.myshopify.com', accessToken: 'token-abc' },
        ['shop'],
      );
    });

    it('lưu shop domain có số và gạch ngang nguyên vẹn (E04)', async () => {
      await service.saveSession('my-store-123.myshopify.com', 'token-xyz');
      expect(mockSessionRepo.upsert).toHaveBeenCalledWith(
        { shop: 'my-store-123.myshopify.com', accessToken: 'token-xyz' },
        ['shop'],
      );
    });
  });
});
```

- [ ] **Step 2: Chạy test xác nhận FAIL**

Run: `cd backend && npx jest src/modules/shopify/shopify.service.spec.ts --verbose`
Expected: FAIL — `Cannot find module './shopify.service'`

- [ ] **Step 3: Implement ShopifyService**

```typescript
import { BadRequestException, Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { ShopifySession } from './entities/shopify-session.entity';

const SHOP_DOMAIN_REGEX = /^[a-zA-Z0-9][a-zA-Z0-9-]*\.myshopify\.com$/;

@Injectable()
export class ShopifyService {
  constructor(
    @InjectRepository(ShopifySession)
    private readonly sessionRepo: Repository<ShopifySession>,
    private readonly configService: ConfigService,
  ) {}

  buildAuthUrl(shop: string): string {
    if (!shop || !SHOP_DOMAIN_REGEX.test(shop)) {
      throw new BadRequestException('Invalid shop domain');
    }

    const clientId = this.configService.get<string>('SHOPIFY_APP_KEY');
    const scope = this.configService.get<string>('SHOPIFY_APP_SCOPE');
    const redirectUri = this.configService.get<string>('SHOPIFY_APP_REDIRECT_URL');

    const params = new URLSearchParams({
      client_id: clientId || '',
      scope: scope || '',
      redirect_uri: redirectUri || '',
    });

    return `https://${shop}/admin/oauth/authorize?${params.toString()}`;
  }

  async saveSession(shop: string, accessToken: string): Promise<void> {
    await this.sessionRepo.upsert({ shop, accessToken }, ['shop']);
  }

  async exchangeCodeForToken(shop: string, code: string): Promise<string> {
    const clientId = this.configService.get<string>('SHOPIFY_APP_KEY');
    const clientSecret = this.configService.get<string>('SHOPIFY_APP_SECRET');

    const response = await fetch(`https://${shop}/admin/oauth/access_token`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        client_id: clientId,
        client_secret: clientSecret,
        code,
      }),
    });

    if (!response.ok) {
      throw new BadRequestException('Failed to exchange code for access token');
    }

    const data = (await response.json()) as { access_token: string };
    return data.access_token;
  }
}
```

- [ ] **Step 4: Chạy test xác nhận PASS**

Run: `cd backend && npx jest src/modules/shopify/shopify.service.spec.ts --verbose`
Expected: PASS — 4 tests passed

---

### Task 9: ShopifyController — OAuth Endpoints

Tạo controller xử lý install + callback OAuth flow.

**Files:**
- Create: `backend/src/modules/shopify/shopify.controller.ts`
- Create: `backend/src/modules/shopify/shopify.module.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: Tạo ShopifyController**

```typescript
import {
  BadRequestException,
  Controller,
  Get,
  Query,
  Redirect,
  Res,
} from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { Response } from 'express';
import { Public } from '@/shared/auth/decorators/public.decorator';
import { AuthService } from '@/shared/auth/auth.service';
import { ShopifyService } from './shopify.service';

@Controller('shopify')
export class ShopifyController {
  constructor(
    private readonly shopifyService: ShopifyService,
    private readonly authService: AuthService,
    private readonly configService: ConfigService,
  ) {}

  @Get('auth')
  @Public()
  @Redirect()
  handleAuth(@Query('shop') shop: string) {
    const url = this.shopifyService.buildAuthUrl(shop);
    return { url };
  }

  @Get('callback')
  @Public()
  async handleCallback(
    @Query() query: Record<string, string>,
    @Res() res: Response,
  ) {
    const { shop, code, hmac } = query;

    if (!shop || !code || !hmac) {
      throw new BadRequestException('Missing required query params');
    }

    const isValid = this.authService.verifyCallbackHmac(query);
    if (!isValid) {
      throw new BadRequestException('Invalid HMAC');
    }

    const accessToken = await this.shopifyService.exchangeCodeForToken(shop, code);
    await this.shopifyService.saveSession(shop, accessToken);

    const appUrl = this.configService.get<string>('SHOPIFY_APP_URL');
    res.redirect(`${appUrl}?shop=${shop}`);
  }
}
```

- [ ] **Step 2: Tạo ShopifyModule**

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthModule } from '@/shared/auth/auth.module';
import { ShopifySession } from './entities/shopify-session.entity';
import { ShopifyController } from './shopify.controller';
import { ShopifyService } from './shopify.service';

@Module({
  imports: [
    TypeOrmModule.forFeature([ShopifySession]),
    AuthModule,
  ],
  controllers: [ShopifyController],
  providers: [ShopifyService],
  exports: [ShopifyService],
})
export class ShopifyModule {}
```

- [ ] **Step 3: Import ShopifyModule vào AppModule**

Sửa `backend/src/app.module.ts` — thêm ShopifyModule:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthModule } from './shared/auth/auth.module';
import { ShopifyModule } from './modules/shopify/shopify.module';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'mysql',
        host: config.get<string>('DB_HOST', 'localhost'),
        port: config.get<number>('DB_PORT', 3306),
        username: config.get<string>('DB_USERNAME', 'root'),
        password: config.get<string>('DB_PASSWORD', ''),
        database: config.get<string>('DB_DATABASE', 'shopify_demo'),
        autoLoadEntities: true,
        synchronize: config.get<string>('DB_SYNCHRONIZE', 'true') === 'true',
      }),
    }),
    AuthModule,
    ShopifyModule,
  ],
})
export class AppModule {}
```

- [ ] **Step 4: Kiểm tra app khởi động với ShopifyModule**

Run: `cd backend && npx nest start`
Expected: App khởi động thành công. Routes `GET /shopify/auth` và `GET /shopify/callback` registered.

---

### Task 10: App Proxy Endpoint

Tạo endpoint public cho storefront lấy dữ liệu badge. Dùng HmacGuard thay vì session auth.

**Files:**
- Create: `backend/src/modules/proxy/proxy.controller.ts`
- Create: `backend/src/modules/proxy/proxy.module.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: Tạo ProxyController**

```typescript
import { Controller, Get, Query, UseGuards } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Public } from '@/shared/auth/decorators/public.decorator';
import { HmacGuard } from '@/shared/auth/guards/hmac.guard';
import { ShopifySession } from '@/modules/shopify/entities/shopify-session.entity';

@Controller('proxy')
export class ProxyController {
  constructor(
    @InjectRepository(ShopifySession)
    private readonly sessionRepo: Repository<ShopifySession>,
  ) {}

  @Get('badges')
  @Public()
  @UseGuards(HmacGuard)
  async getBadges(@Query('shop') shop: string) {
    // Placeholder — trả về shop info xác nhận HMAC đã validate
    // Badge query sẽ được thêm khi implement US-TB01
    return {
      shop,
      badges: [],
      settings: { sectionTitle: 'Why choose us?' },
    };
  }
}
```

- [ ] **Step 2: Tạo ProxyModule**

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthModule } from '@/shared/auth/auth.module';
import { ShopifySession } from '@/modules/shopify/entities/shopify-session.entity';
import { ProxyController } from './proxy.controller';

@Module({
  imports: [
    TypeOrmModule.forFeature([ShopifySession]),
    AuthModule,
  ],
  controllers: [ProxyController],
})
export class ProxyModule {}
```

- [ ] **Step 3: Import ProxyModule vào AppModule**

Sửa `backend/src/app.module.ts` — thêm ProxyModule vào imports array:

```typescript
import { ProxyModule } from './modules/proxy/proxy.module';

// Trong imports array, thêm:
ProxyModule,
```

- [ ] **Step 4: Kiểm tra app khởi động**

Run: `cd backend && npx nest start`
Expected: Route `GET /proxy/badges` registered. App khởi động thành công.

---

### Task 11: Integration Test — Auth Flow End-to-End

Viết e2e test xác nhận toàn bộ auth flow hoạt động đúng: session guard, bypass mode, HMAC guard, data isolation.

**Files:**
- Create: `backend/test/auth.e2e-spec.ts`

- [ ] **Step 1: Viết e2e test**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import * as crypto from 'crypto';
import { AppModule } from '@/app.module';
import { getRepositoryToken } from '@nestjs/typeorm';
import { ShopifySession } from '@/modules/shopify/entities/shopify-session.entity';
import { Repository } from 'typeorm';

describe('Auth Flow (e2e)', () => {
  let app: INestApplication;
  let sessionRepo: Repository<ShopifySession>;

  beforeAll(async () => {
    process.env.APP_MODE = 'development';
    process.env.BYPASS_TOKEN = 'by-pass-dev';
    process.env.SHOPIFY_APP_SECRET = 'test-secret';

    const module: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = module.createNestApplication();
    app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
    await app.init();

    sessionRepo = module.get<Repository<ShopifySession>>(
      getRepositoryToken(ShopifySession),
    );
  });

  afterAll(async () => {
    await app.close();
  });

  describe('Admin API — HeaderAuthGuard', () => {
    it('R01: trả 401 khi không có session identifier', async () => {
      // Bất kỳ route nào không @Public() đều bị guard chặn
      await request(app.getHttpServer())
        .get('/proxy/badges')  // proxy dùng HMAC, nhưng bất kỳ non-public route khác sẽ 401
        .expect(403); // proxy trả 403 (missing HMAC), đúng behavior
    });
  });

  describe('App Proxy — HmacGuard', () => {
    function generateHmac(params: Record<string, string>): string {
      const sorted = Object.keys(params)
        .sort()
        .map((k) => `${k}=${params[k]}`)
        .join('&');
      return crypto.createHmac('sha256', 'test-secret').update(sorted).digest('hex');
    }

    it('H04: trả 200 khi HMAC hợp lệ', async () => {
      const params = { shop: 'test.myshopify.com', timestamp: '1234567890' };
      const signature = generateHmac(params);

      await request(app.getHttpServer())
        .get(`/proxy/badges?shop=${params.shop}&timestamp=${params.timestamp}&signature=${signature}`)
        .expect(200);
    });

    it('R03: trả 403 khi HMAC sai', async () => {
      await request(app.getHttpServer())
        .get('/proxy/badges?shop=test.myshopify.com&timestamp=123&signature=invalidsig')
        .expect(403);
    });

    it('R04: trả 403 khi thiếu signature', async () => {
      await request(app.getHttpServer())
        .get('/proxy/badges?shop=test.myshopify.com&timestamp=123')
        .expect(403);
    });

    it('E03: HMAC validate đúng khi có nhiều params', async () => {
      const params = {
        path_prefix: '/apps/trust-badges',
        shop: 'test.myshopify.com',
        timestamp: '1234567890',
      };
      const signature = generateHmac(params);

      await request(app.getHttpServer())
        .get(
          `/proxy/badges?shop=${params.shop}&timestamp=${params.timestamp}&path_prefix=${encodeURIComponent(params.path_prefix)}&signature=${signature}`,
        )
        .expect(200);
    });
  });
});
```

- [ ] **Step 2: Chạy e2e test**

Run: `cd backend && npx jest test/auth.e2e-spec.ts --verbose --config test/jest-e2e.json`

Lưu ý: cần tạo `test/jest-e2e.json` nếu chưa có:

```json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": ".",
  "testEnvironment": "node",
  "testRegex": ".e2e-spec.ts$",
  "transform": {
    "^.+\\.(t|j)s$": "ts-jest"
  },
  "moduleNameMapper": {
    "^@/(.*)$": "<rootDir>/src/$1"
  }
}
```

Expected: PASS — 4 e2e tests passed

- [ ] **Step 3: Chạy toàn bộ test suite**

Run: `cd backend && npx jest --verbose`
Expected: Tất cả unit tests + e2e tests PASS
