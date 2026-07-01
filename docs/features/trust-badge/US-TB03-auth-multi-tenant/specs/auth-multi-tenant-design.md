# Spec: Xác thực Shopify OAuth & Phân tách dữ liệu theo shop

> **Story:** US-TB03-auth-multi-tenant
> **Test cases:** TC-TB03-auth-multi-tenant (14 cases: 5 happy, 4 edge, 5 error)
> **Approach:** Passport-Custom Strategy + NestJS Guard (theo pattern be-fraud-shopline)

---

## Shopify integration decisions

- **API version:** 2025-01
- **Admin API scopes required:** (cấu hình qua `SHOPIFY_APP_SCOPE` trong .env)
- **Session mode:** offline token only (custom/dev app, không cần online token riêng)
- **Auth pattern:** passport-custom strategy + HeaderAuthGuard + HmacGuard
- **Bypass mode:** development mode dùng `BYPASS_TOKEN` thay cho OAuth thật

---

## 1. Tổng quan kiến trúc

Theo đúng pattern `be-fraud-shopline/src/shared/auth/`, tạo auth module trong `backend/src/shared/auth/` với các thành phần:

```
backend/src/shared/auth/
  auth.module.ts               # NestJS module, import PassportModule
  auth.service.ts              # HMAC verification logic
  strategies/
    shopify-auth.strategy.ts   # passport-custom: extract identifierId
  guards/
    header-auth.guard.ts       # extends AuthGuard('auth'), check @Public()
    hmac.guard.ts              # validate HMAC cho App Proxy
  decorators/
    public.decorator.ts        # @Public() skip auth
    user-info.decorator.ts     # @UserInfo() extract shop từ request
```

OAuth flow endpoints nằm trong `backend/src/modules/shopify/`:

```
backend/src/modules/shopify/
  shopify.module.ts
  shopify.controller.ts        # GET /shopify/auth, GET /shopify/callback
  shopify.service.ts           # OAuth logic: build URL, exchange code, upsert session
```

---

## 2. Database Entity

### ShopifySession

```typescript
@Entity('shopify_sessions')
export class ShopifySession {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  shop: string;                // "my-store-123.myshopify.com" — E04

  @Column()
  accessToken: string;         // offline access token

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

- `shop` là unique — mỗi shop chỉ 1 row
- Khi reinstall (E01): upsert — update `accessToken` và `updatedAt` cho shop đã tồn tại
- Shop domain lưu nguyên vẹn, không cắt ngắn hay biến đổi (E04)

---

## 3. Auth Strategy (passport-custom)

### ShopifyAuthStrategy

Theo đúng pattern `be-fraud-shopline/strategies/shopline-auth.strategy.ts`:

```typescript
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
    // 1. Extract identifierId từ query (urlParams hoặc shop)
    const identifierId = (request.query as Record<string, string>)?.urlParams
      || (request.query as Record<string, string>)?.shop
      || '';

    if (!identifierId) {
      throw new UnauthorizedException();  // R01: không có session identifier
    }

    // 2. Bypass mode (development)
    const appMode = this.configService.get<string>('APP_MODE');
    const bypassToken = this.configService.get<string>('BYPASS_TOKEN');
    if (appMode === 'development' && bypassToken && identifierId === bypassToken) {
      // Dev mode: accept với shop từ query param
      const devShop = (request.query as Record<string, string>)?.shop || 'dev-store.myshopify.com';
      this.injectIdentifierId(request, devShop);
      return { user: devShop };
    }

    // 3. Lookup session trong DB
    const session = await this.sessionRepo.findOne({ where: { shop: identifierId } });
    if (!session) {
      throw new UnauthorizedException();  // R02: session không tồn tại
    }

    // 4. Inject identifierId vào request (theo pattern fraud)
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

**Luồng xử lý:**
- Frontend gửi `urlParams=my-store.myshopify.com` → strategy extract → lookup DB → inject `identifierId` → controllers dùng `identifierId` để filter query (R05: bỏ qua mọi `shop` param do client tự truyền)
- Không có `urlParams` → 401 (R01)
- `urlParams` không khớp session nào trong DB → 401 (R02)
- Bypass mode: `APP_MODE=development` + `urlParams=by-pass-dev` → accept với dev shop

---

## 4. Guards

### 4.1 HeaderAuthGuard

Theo pattern `be-fraud-shopline/guards/header-auth.guard.ts`:

```typescript
@Injectable()
export class HeaderAuthGuard extends AuthGuard('auth') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext): boolean | Promise<boolean> | Observable<boolean> {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;  // @Public() endpoints skip auth
    return super.canActivate(context);
  }
}
```

- Apply global (APP_GUARD) hoặc per-controller
- `@Public()` decorator cho endpoints không cần auth (vd: App Proxy dùng HMAC riêng)

### 4.2 HmacGuard

Cho App Proxy endpoint — validate HMAC signature từ Shopify:

```typescript
@Injectable()
export class HmacGuard implements CanActivate {
  constructor(private readonly authService: AuthService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest<Request>();
    const query = { ...request.query } as Record<string, string>;

    // Extract signature, remove from params trước khi tính HMAC
    const signature = query.signature || query.hmac;
    if (!signature) {
      throw new ForbiddenException('Missing HMAC signature');  // R04
    }

    delete query.signature;
    delete query.hmac;

    const isValid = this.authService.verifyHmac(query, signature);
    if (!isValid) {
      throw new ForbiddenException('Invalid HMAC signature');  // R03
    }

    return true;
  }
}
```

---

## 5. AuthService

HMAC verification logic — tương tự `be-fraud-shopline/auth.service.ts`:

```typescript
@Injectable()
export class AuthService {
  constructor(private readonly configService: ConfigService) {}

  verifyHmac(params: Record<string, string>, signature: string): boolean {
    const secret = this.configService.get<string>('SHOPIFY_APP_SECRET');
    // Sort params alphabetically, build query string
    const sortedParams = Object.keys(params)
      .sort()
      .map(key => `${key}=${params[key]}`)
      .join('&');
    const computed = crypto
      .createHmac('sha256', secret)
      .update(sortedParams)
      .digest('hex');
    return crypto.timingSafeEqual(
      Buffer.from(computed, 'hex'),
      Buffer.from(signature, 'hex'),
    );
  }

  verifyCallbackHmac(query: Record<string, string>): boolean {
    const hmac = query.hmac;
    const params = { ...query };
    delete params.hmac;
    return this.verifyHmac(params, hmac);
  }
}
```

- `verifyHmac`: dùng cho cả App Proxy (E03: nhiều params) và OAuth callback
- `timingSafeEqual`: chống timing attack

---

## 6. Decorators

### @Public()

```typescript
export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

### @UserInfo()

```typescript
export const UserInfo = createParamDecorator(
  (data: string, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    const user = request.user;
    return data ? user?.[data] : user;
  },
);
```

Dùng trong controller: `@UserInfo('user') shop: string` → lấy shop domain từ validated session.

---

## 7. OAuth Flow (ShopifyController + ShopifyService)

### 7.1 Install endpoint

```
GET /shopify/auth?shop=my-store.myshopify.com
```

- Validate `shop` param (regex: `/^[a-zA-Z0-9][a-zA-Z0-9\-]*\.myshopify\.com$/`)
- Build OAuth URL: `https://{shop}/admin/oauth/authorize?client_id={API_KEY}&scope={SCOPE}&redirect_uri={CALLBACK_URL}`
- Redirect 302

### 7.2 Callback endpoint

```
GET /shopify/callback?code=xxx&shop=xxx&hmac=xxx&timestamp=xxx
```

- Validate HMAC trên query params (dùng `AuthService.verifyCallbackHmac()`)
- Exchange `code` lấy access token:
  ```
  POST https://{shop}/admin/oauth/access_token
  Body: { client_id, client_secret, code }
  Response: { access_token, scope }
  ```
- Upsert `ShopifySession`: nếu shop đã tồn tại → update accessToken (E01 reinstall)
- Redirect merchant vào frontend: `{SHOPIFY_APP_URL}?shop={shop}`

### 7.3 Multi-tenant safety (R05)

Mọi controller endpoint dùng `identifierId` từ request (đã inject bởi strategy) — **KHÔNG BAO GIỜ** dùng `shop` param từ client. Strategy là single source of truth cho shop identity.

---

## 8. App Proxy Endpoint

```
GET /proxy/badges?shop=xxx&signature=xxx&timestamp=xxx&path_prefix=xxx
```

- `@Public()` — skip HeaderAuthGuard (không cần merchant session)
- `@UseGuards(HmacGuard)` — validate HMAC signature từ Shopify
- Extract `shop` từ query params (đã validate qua HMAC → trusted)
- Query DB: badges + settings WHERE shop = {shop}
- Return JSON

Cover: H04 (HMAC hợp lệ), E03 (nhiều params), R03 (HMAC sai), R04 (thiếu HMAC)

---

## 9. Error Handling

| Scenario | HTTP Code | Response |
|----------|-----------|----------|
| Không có session identifier (R01) | 401 | `{ statusCode: 401, message: "Unauthorized" }` |
| Session identifier giả/không tồn tại (R02) | 401 | `{ statusCode: 401, message: "Unauthorized" }` |
| HMAC sai (R03) | 403 | `{ statusCode: 403, message: "Invalid HMAC signature" }` |
| Thiếu HMAC (R04) | 403 | `{ statusCode: 403, message: "Missing HMAC signature" }` |
| Merchant A cố override shop (R05) | 200 | Trả về badges của Shop A (session quyết định, bỏ qua override) |

R05 không phải error response — backend âm thầm dùng shop từ session, trả về đúng data của shop đó.

---

## 10. Bypass Mode (Development)

Khi `APP_MODE=development` trong `.env`:

- Frontend gửi `urlParams=by-pass-dev` (giá trị `BYPASS_TOKEN`)
- Strategy nhận bypass token → accept với shop mặc định `dev-store.myshopify.com` (hoặc shop từ query param `shop` nếu có)
- Cho phép test H03, H05, R01, R02, R05 mà không cần Shopify Partner Dashboard
- OAuth flow (H01, E01, E02) vẫn cần real credentials

---

## 11. TC Coverage Cross-Check

| TC ID | Scenario | Covered by |
|-------|----------|------------|
| H01 | OAuth install lần đầu | Section 7: OAuth flow, upsert session |
| H02 | Mở lại app, load đúng shop | Section 3: strategy lookup session → inject identifierId |
| H03 | Admin API với session hợp lệ | Section 3 + 4.1: strategy validate → HeaderAuthGuard pass |
| H04 | App Proxy với HMAC hợp lệ | Section 8 + 4.2: HmacGuard validate → query by shop |
| H05 | Data isolation 2 shops | Section 3: identifierId filter, Section 7.3: multi-tenant |
| E01 | Reinstall, session mới | Section 7.2: upsert (shop unique) |
| E02 | Session hết hạn | Section 3: findOne return null → 401 → redirect OAuth |
| E03 | App Proxy nhiều params | Section 5: sort all params alphabetically → HMAC |
| E04 | Shop domain có số/gạch ngang | Section 2: shop lưu nguyên vẹn, Column type TEXT |
| R01 | Không có session identifier | Section 3: identifierId empty → throw 401 |
| R02 | Session giả | Section 3: findOne return null → throw 401 |
| R03 | HMAC sai | Section 4.2 + 5: timingSafeEqual fail → throw 403 |
| R04 | Thiếu HMAC | Section 4.2: signature null → throw 403 |
| R05 | Override shop param | Section 7.3 + 3: strategy inject identifierId từ session, bỏ qua client shop |

Tất cả 14 TC IDs đều được cover. Không có gap.

---

## 12. Phụ thuộc & Cấu hình

### .env variables cần thiết

```
APP_MODE=development
SHOPIFY_APP_KEY=xxx
SHOPIFY_APP_SECRET=xxx
SHOPIFY_APP_SCOPE=read_products,write_products
SHOPIFY_APP_REDIRECT_URL=https://your-app.ngrok.io/shopify/callback
SHOPIFY_APP_URL=https://your-app.ngrok.io
BYPASS_TOKEN=by-pass-dev
```

### Dependencies (đã có trong package.json)

- `@nestjs/passport` ^11.0.0
- `passport` ^0.7.0
- `passport-custom` ^1.1.1
- `@nestjs/config` ^4.0.0
- `typeorm` ^0.3.20 + `mysql2`
