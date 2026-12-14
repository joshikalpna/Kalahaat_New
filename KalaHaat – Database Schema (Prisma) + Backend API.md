# KalaHaat — Database Schema + Backend API
> India Local Artisan Shop Aggregator | Node.js + Express + TypeScript + PostgreSQL + Prisma

---

## prisma/schema.prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── Enums ───────────────────────────────────────────────

enum Role {
  SHOPPER
  VENDOR
  ADMIN
}

enum OnboardingType {
  MANUAL
  SELF_REGISTERED
  SCRAPED
}

enum ScrapeStatus {
  PENDING
  RUNNING
  SUCCESS
  FAILED
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
  REFUNDED
}

enum CommissionStatus {
  PENDING
  SETTLED
}

// ─── Models ──────────────────────────────────────────────

model User {
  id           String    @id @default(uuid())
  email        String    @unique
  passwordHash String
  name         String
  phone        String?
  role         Role      @default(SHOPPER)
  createdAt    DateTime  @default(now())
  updatedAt    DateTime  @updatedAt

  addresses    Address[]
  orders       Order[]
  reviews      Review[]
  vendor       Vendor?
}

model Address {
  id        String  @id @default(uuid())
  userId    String
  line1     String
  line2     String?
  city      String
  state     String
  pincode   String
  isDefault Boolean @default(false)

  user      User    @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model State {
  id          String   @id @default(uuid())
  name        String   @unique
  code        String   @unique  // e.g. "RJ", "MH", "UP"
  imageUrl    String?
  description String?
  createdAt   DateTime @default(now())

  vendors     Vendor[]
  products    Product[]

  @@index([code])
}

model Category {
  id          String     @id @default(uuid())
  name        String     @unique
  slug        String     @unique
  description String?
  imageUrl    String?
  parentId    String?

  parent      Category?  @relation("SubCategories", fields: [parentId], references: [id])
  children    Category[] @relation("SubCategories")
  products    Product[]

  @@index([slug])
}

model Vendor {
  id                String         @id @default(uuid())
  userId            String         @unique
  shopName          String
  description       String?
  logoUrl           String?
  bannerUrl         String?
  websiteUrl        String?
  stateId           String
  isVerified        Boolean        @default(false)
  isActive          Boolean        @default(true)
  onboardingType    OnboardingType @default(SELF_REGISTERED)
  commissionRate    Float          @default(0.10)
  bankDetails       Json?
  razorpayAccountId String?
  createdAt         DateTime       @default(now())
  updatedAt         DateTime       @updatedAt

  user              User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  state             State          @relation(fields: [stateId], references: [id])
  products          Product[]
  orders            Order[]
  commissions       Commission[]
  scrapeConfig      ScrapeConfig?

  @@index([stateId])
  @@index([isVerified, isActive])
}

model ScrapeConfig {
  id            String       @id @default(uuid())
  vendorId      String       @unique
  sourceUrl     String
  lastScrapedAt DateTime?
  scrapeStatus  ScrapeStatus @default(PENDING)
  scrapeInterval Int         @default(24)  // hours
  selectors     Json         // CSS selectors for scraping
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  vendor        Vendor       @relation(fields: [vendorId], references: [id], onDelete: Cascade)
}

model Product {
  id            String    @id @default(uuid())
  vendorId      String
  categoryId    String
  stateId       String
  name          String
  description   String?
  price         Float
  salePrice     Float?
  stock         Int       @default(0)
  images        String[]
  tags          String[]
  isAvailable   Boolean   @default(true)
  isInApp       Boolean   @default(false)  // false = redirect to vendor site
  externalUrl   String?
  meilisearchId String?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  vendor        Vendor    @relation(fields: [vendorId], references: [id], onDelete: Cascade)
  category      Category  @relation(fields: [categoryId], references: [id])
  state         State     @relation(fields: [stateId], references: [id])
  orderItems    OrderItem[]
  reviews       Review[]

  @@index([vendorId])
  @@index([categoryId])
  @@index([stateId])
  @@index([isAvailable])
  @@index([price])
}

model Order {
  id                String      @id @default(uuid())
  userId            String
  vendorId          String
  status            OrderStatus @default(PENDING)
  subtotal          Float
  commissionAmount  Float
  vendorPayout      Float
  shippingAddress   Json
  razorpayOrderId   String?
  razorpayPaymentId String?
  createdAt         DateTime    @default(now())
  updatedAt         DateTime    @updatedAt

  user              User        @relation(fields: [userId], references: [id])
  vendor            Vendor      @relation(fields: [vendorId], references: [id])
  items             OrderItem[]
  commission        Commission?

  @@index([userId])
  @@index([vendorId])
  @@index([status])
}

model OrderItem {
  id        String   @id @default(uuid())
  orderId   String
  productId String
  vendorId  String
  quantity  Int
  price     Float

  order     Order    @relation(fields: [orderId], references: [id], onDelete: Cascade)
  product   Product  @relation(fields: [productId], references: [id])
}

model Review {
  id        String   @id @default(uuid())
  userId    String
  productId String
  rating    Int      // 1-5
  comment   String?
  images    String[]
  createdAt DateTime @default(now())

  user      User     @relation(fields: [userId], references: [id])
  product   Product  @relation(fields: [productId], references: [id])

  @@unique([userId, productId])
  @@index([productId])
}

model Commission {
  id        String           @id @default(uuid())
  orderId   String           @unique
  vendorId  String
  amount    Float
  status    CommissionStatus @default(PENDING)
  settledAt DateTime?
  createdAt DateTime         @default(now())

  order     Order            @relation(fields: [orderId], references: [id])
  vendor    Vendor           @relation(fields: [vendorId], references: [id])
}

model SearchLog {
  id             String   @id @default(uuid())
  query          String
  stateFilter    String?
  categoryFilter String?
  resultCount    Int
  userId         String?
  createdAt      DateTime @default(now())

  @@index([query])
  @@index([createdAt])
}
```

---

## src/index.ts

```typescript
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import compression from 'compression';
import morgan from 'morgan';
import rateLimit from 'express-rate-limit';
import dotenv from 'dotenv';
import { router } from './routes';
import { errorHandler } from './middleware/errorHandler';
import { logger } from './utils/logger';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 4000;

// ─── Security & Performance Middleware ───
app.use(helmet());
app.use(cors({ origin: process.env.CORS_ORIGINS?.split(',') || '*' }));
app.use(compression());
app.use(morgan('combined'));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// ─── Rate Limiting ───
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 200,
  message: { error: 'Too many requests, please try again later.' },
});
app.use('/api', limiter);

// ─── Routes ───
app.use('/api/v1', router);

// ─── Health Check ───
app.get('/health', (_, res) => res.json({ status: 'ok', timestamp: new Date().toISOString() }));

// ─── Error Handler ───
app.use(errorHandler);

app.listen(PORT, () => {
  logger.info(`🚀 KalaHaat API running on port ${PORT}`);
});

export default app;
```

---

## src/config/database.ts

```typescript
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;

export async function connectDB() {
  await prisma.$connect();
  console.log('✅ PostgreSQL connected via Prisma');
}

export async function disconnectDB() {
  await prisma.$disconnect();
}
```

---

## src/config/redis.ts

```typescript
import Redis from 'ioredis';

export const redis = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');

redis.on('connect', () => console.log('✅ Redis connected'));
redis.on('error', (err) => console.error('Redis error:', err));

export async function cacheGet<T>(key: string): Promise<T | null> {
  const data = await redis.get(key);
  return data ? JSON.parse(data) : null;
}

export async function cacheSet(key: string, value: unknown, ttlSeconds = 300): Promise<void> {
  await redis.set(key, JSON.stringify(value), 'EX', ttlSeconds);
}

export async function cacheDel(key: string): Promise<void> {
  await redis.del(key);
}

export async function cacheInvalidatePattern(pattern: string): Promise<void> {
  const keys = await redis.keys(pattern);
  if (keys.length > 0) await redis.del(...keys);
}
```

---

## src/config/meilisearch.ts

```typescript
import { MeiliSearch } from 'meilisearch';

export const meili = new MeiliSearch({
  host: process.env.MEILI_URL || 'http://localhost:7700',
  apiKey: process.env.MEILI_MASTER_KEY,
});

export const PRODUCTS_INDEX = 'products';

export async function initMeiliSearch() {
  try {
    await meili.createIndex(PRODUCTS_INDEX, { primaryKey: 'id' });
    const index = meili.index(PRODUCTS_INDEX);

    await index.updateSearchableAttributes([
      'name', 'description', 'tags', 'stateName',
      'categoryName', 'vendorName', 'shopName',
    ]);

    await index.updateFilterableAttributes([
      'stateId', 'stateCode', 'categoryId', 'vendorId',
      'isAvailable', 'isInApp', 'price', 'salePrice',
    ]);

    await index.updateSortableAttributes(['price', 'salePrice', 'createdAt']);

    console.log('✅ MeiliSearch initialized');
  } catch (error) {
    console.error('MeiliSearch init error:', error);
  }
}
```

---

## src/middleware/auth.ts

```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { AppError } from './errorHandler';

export interface AuthRequest extends Request {
  user?: { id: string; role: string; email: string };
}

export function verifyToken(req: AuthRequest, res: Response, next: NextFunction) {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) throw new AppError('Authentication required', 401);

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as {
      id: string; role: string; email: string;
    };
    req.user = decoded;
    next();
  } catch {
    throw new AppError('Invalid or expired token', 401);
  }
}

export function requireRole(...roles: string[]) {
  return (req: AuthRequest, res: Response, next: NextFunction) => {
    if (!req.user || !roles.includes(req.user.role)) {
      throw new AppError('Forbidden: insufficient permissions', 403);
    }
    next();
  };
}
```

---

## src/middleware/errorHandler.ts

```typescript
import { Request, Response, NextFunction } from 'express';

export class AppError extends Error {
  statusCode: number;
  isOperational: boolean;

  constructor(message: string, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

export function asyncWrapper(fn: Function) {
  return (req: Request, res: Response, next: NextFunction) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
}

export function errorHandler(err: any, req: Request, res: Response, next: NextFunction) {
  const statusCode = err.statusCode || 500;
  const message = err.isOperational ? err.message : 'Internal server error';

  if (process.env.NODE_ENV === 'development') {
    console.error('ERROR:', err);
  }

  res.status(statusCode).json({
    success: false,
    error: message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
  });
}
```

---

## src/routes/index.ts

```typescript
import { Router } from 'express';
import { authRouter } from './auth.routes';
import { stateRouter } from './state.routes';
import { vendorRouter } from './vendor.routes';
import { productRouter } from './product.routes';
import { orderRouter } from './order.routes';
import { searchRouter } from './search.routes';
import { adminRouter } from './admin.routes';

export const router = Router();

router.use('/auth',     authRouter);
router.use('/states',   stateRouter);
router.use('/vendors',  vendorRouter);
router.use('/products', productRouter);
router.use('/orders',   orderRouter);
router.use('/search',   searchRouter);
router.use('/admin',    adminRouter);
```

---

## src/controllers/authController.ts

```typescript
import { Request, Response } from 'express';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { prisma } from '../config/database';
import { AppError, asyncWrapper } from '../middleware/errorHandler';
import { AuthRequest } from '../middleware/auth';

function signToken(user: { id: string; role: string; email: string }) {
  return jwt.sign(user, process.env.JWT_SECRET!, { expiresIn: '7d' });
}

export const register = asyncWrapper(async (req: Request, res: Response) => {
  const { email, password, name, phone, role } = req.body;

  const existing = await prisma.user.findUnique({ where: { email } });
  if (existing) throw new AppError('Email already registered', 409);

  const passwordHash = await bcrypt.hash(password, 12);
  const user = await prisma.user.create({
    data: { email, passwordHash, name, phone, role: role === 'VENDOR' ? 'VENDOR' : 'SHOPPER' },
    select: { id: true, email: true, name: true, role: true },
  });

  const token = signToken({ id: user.id, role: user.role, email: user.email });
  res.status(201).json({ success: true, token, user });
});

export const login = asyncWrapper(async (req: Request, res: Response) => {
  const { email, password } = req.body;

  const user = await prisma.user.findUnique({ where: { email } });
  if (!user) throw new AppError('Invalid credentials', 401);

  const valid = await bcrypt.compare(password, user.passwordHash);
  if (!valid) throw new AppError('Invalid credentials', 401);

  const token = signToken({ id: user.id, role: user.role, email: user.email });
  res.json({
    success: true,
    token,
    user: { id: user.id, email: user.email, name: user.name, role: user.role },
  });
});

export const getProfile = asyncWrapper(async (req: AuthRequest, res: Response) => {
  const user = await prisma.user.findUnique({
    where: { id: req.user!.id },
    select: { id: true, email: true, name: true, phone: true, role: true, addresses: true },
  });
  res.json({ success: true, user });
});

export const updateProfile = asyncWrapper(async (req: AuthRequest, res: Response) => {
  const { name, phone } = req.body;
  const user = await prisma.user.update({
    where: { id: req.user!.id },
    data: { name, phone },
    select: { id: true, email: true, name: true, phone: true, role: true },
  });
  res.json({ success: true, user });
});
```

---

## src/controllers/stateController.ts

```typescript
import { Request, Response } from 'express';
import { prisma } from '../config/database';
import { cacheGet, cacheSet } from '../config/redis';
import { asyncWrapper } from '../middleware/errorHandler';

export const getAllStates = asyncWrapper(async (req: Request, res: Response) => {
  const cached = await cacheGet('states:all');
  if (cached) return res.json({ success: true, data: cached });

  const states = await prisma.state.findMany({
    include: {
      _count: { select: { vendors: true, products: true } },
    },
    orderBy: { name: 'asc' },
  });

  await cacheSet('states:all', states, 3600);
  res.json({ success: true, data: states });
});

export const getStateByCode = asyncWrapper(async (req: Request, res: Response) => {
  const { code } = req.params;
  const cached = await cacheGet(`state:${code}`);
  if (cached) return res.json({ success: true, data: cached });

  const state = await prisma.state.findUnique({
    where: { code: code.toUpperCase() },
    include: { _count: { select: { vendors: true, products: true } } },
  });

  if (!state) throw new Error('State not found');
  await cacheSet(`state:${code}`, state, 3600);
  res.json({ success: true, data: state });
});

export const getStateProducts = asyncWrapper(async (req: Request, res: Response) => {
  const { code } = req.params;
  const page = Number(req.query.page) || 1;
  const limit = Number(req.query.limit) || 20;
  const categoryId = req.query.categoryId as string;
  const skip = (page - 1) * limit;

  const state = await prisma.state.findUnique({ where: { code: code.toUpperCase() } });
  if (!state) throw new Error('State not found');

  const [products, total] = await Promise.all([
    prisma.product.findMany({
      where: { stateId: state.id, isAvailable: true, ...(categoryId && { categoryId }) },
      include: { vendor: { select: { shopName: true, logoUrl: true } }, category: true },
      skip,
      take: limit,
      orderBy: { createdAt: 'desc' },
    }),
    prisma.product.count({ where: { stateId: state.id, isAvailable: true } }),
  ]);

  res.json({ success: true, data: products, pagination: { page, limit, total, pages: Math.ceil(total / limit) } });
});

export const getStateVendors = asyncWrapper(async (req: Request, res: Response) => {
  const { code } = req.params;
  const page = Number(req.query.page) || 1;
  const limit = Number(req.query.limit) || 20;
  const skip = (page - 1) * limit;

  const state = await prisma.state.findUnique({ where: { code: code.toUpperCase() } });
  if (!state) throw new Error('State not found');

  const [vendors, total] = await Promise.all([
    prisma.vendor.findMany({
      where: { stateId: state.id, isActive: true, isVerified: true },
      include: { _count: { select: { products: true } } },
      skip,
      take: limit,
    }),
    prisma.vendor.count({ where: { stateId: state.id, isActive: true, isVerified: true } }),
  ]);

  res.json({ success: true, data: vendors, pagination: { page, limit, total, pages: Math.ceil(total / limit) } });
});
```

---

## src/controllers/searchController.ts

```typescript
import { Request, Response } from 'express';
import { meili, PRODUCTS_INDEX } from '../config/meilisearch';
import { prisma } from '../config/database';
import { cacheGet, cacheSet } from '../config/redis';
import { asyncWrapper } from '../middleware/errorHandler';

export const search = asyncWrapper(async (req: Request, res: Response) => {
  const { q = '', stateId, stateCode, categoryId, minPrice, maxPrice, sort, page = 1, limit = 20 } = req.query;

  const filters: string[] = ['isAvailable = true'];
  if (stateId)    filters.push(`stateId = "${stateId}"`);
  if (stateCode)  filters.push(`stateCode = "${stateCode}"`);
  if (categoryId) filters.push(`categoryId = "${categoryId}"`);
  if (minPrice)   filters.push(`price >= ${minPrice}`);
  if (maxPrice)   filters.push(`price <= ${maxPrice}`);

  const sortOptions: string[] = [];
  if (sort === 'price_asc')  sortOptions.push('price:asc');
  if (sort === 'price_desc') sortOptions.push('price:desc');
  if (sort === 'newest')     sortOptions.push('createdAt:desc');

  const result = await meili.index(PRODUCTS_INDEX).search(q as string, {
    filter: filters.join(' AND '),
    sort: sortOptions,
    offset: (Number(page) - 1) * Number(limit),
    limit: Number(limit),
    attributesToHighlight: ['name', 'description'],
  });

  // Log search
  await prisma.searchLog.create({
    data: {
      query: q as string,
      stateFilter: (stateCode || stateId) as string,
      categoryFilter: categoryId as string,
      resultCount: result.estimatedTotalHits || 0,
    },
  });

  res.json({
    success: true,
    data: result.hits,
    total: result.estimatedTotalHits,
    page: Number(page),
    limit: Number(limit),
  });
});

export const getSuggestions = asyncWrapper(async (req: Request, res: Response) => {
  const { q } = req.query;
  if (!q || (q as string).length < 2) return res.json({ success: true, data: [] });

  const result = await meili.index(PRODUCTS_INDEX).search(q as string, {
    limit: 5,
    attributesToRetrieve: ['name', 'categoryName', 'stateName'],
  });

  res.json({ success: true, data: result.hits });
});

export const getTrending = asyncWrapper(async (req: Request, res: Response) => {
  const cached = await cacheGet('trending:products');
  if (cached) return res.json({ success: true, data: cached });

  // Top searched queries in last 7 days
  const trending = await prisma.searchLog.groupBy({
    by: ['query'],
    where: { createdAt: { gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000) } },
    _count: { query: true },
    orderBy: { _count: { query: 'desc' } },
    take: 10,
  });

  await cacheSet('trending:products', trending, 1800);
  res.json({ success: true, data: trending });
});
```

---

## src/controllers/orderController.ts

```typescript
import { Request, Response } from 'express';
import Razorpay from 'razorpay';
import crypto from 'crypto';
import { prisma } from '../config/database';
import { AppError, asyncWrapper } from '../middleware/errorHandler';
import { AuthRequest } from '../middleware/auth';
import { commissionService } from '../services/commissionService';

const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_KEY_ID!,
  key_secret: process.env.RAZORPAY_KEY_SECRET!,
});

export const createOrder = asyncWrapper(async (req: AuthRequest, res: Response) => {
  const { items, shippingAddress } = req.body;
  // items: [{ productId, quantity }]

  // Fetch products & validate
  const productIds = items.map((i: any) => i.productId);
  const products = await prisma.product.findMany({
    where: { id: { in: productIds }, isAvailable: true, isInApp: true },
    include: { vendor: true },
  });

  if (products.length !== items.length) throw new AppError('Some products unavailable', 400);

  const subtotal = items.reduce((sum: number, item: any) => {
    const product = products.find((p) => p.id === item.productId)!;
    return sum + product.price * item.quantity;
  }, 0);

  const vendor = products[0].vendor;
  const commissionRate = vendor.commissionRate;
  const commissionAmount = subtotal * commissionRate;
  const vendorPayout = subtotal - commissionAmount;

  // Create Razorpay order
  const rpOrder = await razorpay.orders.create({
    amount: Math.round(subtotal * 100), // paise
    currency: 'INR',
    receipt: `KH_${Date.now()}`,
  });

  // Save order
  const order = await prisma.order.create({
    data: {
      userId: req.user!.id,
      vendorId: vendor.id,
      subtotal,
      commissionAmount,
      vendorPayout,
      shippingAddress,
      razorpayOrderId: rpOrder.id,
      items: {
        create: items.map((item: any) => {
          const product = products.find((p) => p.id === item.productId)!;
          return { productId: item.productId, vendorId: vendor.id, quantity: item.quantity, price: product.price };
        }),
      },
    },
    include: { items: true },
  });

  res.status(201).json({
    success: true,
    order,
    razorpay: { orderId: rpOrder.id, amount: rpOrder.amount, currency: rpOrder.currency },
  });
});

export const verifyPayment = asyncWrapper(async (req: AuthRequest, res: Response) => {
  const { razorpayOrderId, razorpayPaymentId, razorpaySignature } = req.body;

  const expectedSig = crypto
    .createHmac('sha256', process.env.RAZORPAY_KEY_SECRET!)
    .update(`${razorpayOrderId}|${razorpayPaymentId}`)
    .digest('hex');

  if (expectedSig !== razorpaySignature) throw new AppError('Payment verification failed', 400);

  const order = await prisma.order.update({
    where: { razorpayOrderId },
    data: { status: 'CONFIRMED', razorpayPaymentId },
  });

  await commissionService.createCommissionRecord(order.id, order.vendorId, order.commissionAmount);

  res.json({ success: true, message: 'Payment verified', orderId: order.id });
});

export const getMyOrders = asyncWrapper(async (req: AuthRequest, res: Response) => {
  const orders = await prisma.order.findMany({
    where: { userId: req.user!.id },
    include: { items: { include: { product: true } }, vendor: { select: { shopName: true, logoUrl: true } } },
    orderBy: { createdAt: 'desc' },
  });
  res.json({ success: true, data: orders });
});

export const getVendorOrders = asyncWrapper(async (req: AuthRequest, res: Response) => {
  const vendor = await prisma.vendor.findUnique({ where: { userId: req.user!.id } });
  if (!vendor) throw new AppError('Vendor profile not found', 404);

  const orders = await prisma.order.findMany({
    where: { vendorId: vendor.id },
    include: { items: { include: { product: true } }, user: { select: { name: true, email: true, phone: true } } },
    orderBy: { createdAt: 'desc' },
  });
  res.json({ success: true, data: orders });
});
```

---

## src/controllers/adminController.ts

```typescript
import { Request, Response } from 'express';
import { prisma } from '../config/database';
import { asyncWrapper } from '../middleware/errorHandler';

export const getDashboardStats = asyncWrapper(async (req: Request, res: Response) => {
  const [totalVendors, totalProducts, totalOrders, commissionStats] = await Promise.all([
    prisma.vendor.count({ where: { isActive: true } }),
    prisma.product.count({ where: { isAvailable: true } }),
    prisma.order.count(),
    prisma.commission.aggregate({ _sum: { amount: true }, where: { status: 'SETTLED' } }),
  ]);

  const revenue = await prisma.order.aggregate({
    _sum: { subtotal: true },
    where: { status: { in: ['CONFIRMED', 'SHIPPED', 'DELIVERED'] } },
  });

  res.json({
    success: true,
    stats: {
      totalVendors,
      totalProducts,
      totalOrders,
      totalRevenue: revenue._sum.subtotal || 0,
      totalCommissionEarned: commissionStats._sum.amount || 0,
    },
  });
});

export const listPendingVendors = asyncWrapper(async (req: Request, res: Response) => {
  const vendors = await prisma.vendor.findMany({
    where: { isVerified: false, isActive: true },
    include: { user: { select: { name: true, email: true, phone: true } }, state: true },
    orderBy: { createdAt: 'asc' },
  });
  res.json({ success: true, data: vendors });
});

export const approveVendor = asyncWrapper(async (req: Request, res: Response) => {
  const { vendorId } = req.params;
  const vendor = await prisma.vendor.update({
    where: { id: vendorId },
    data: { isVerified: true },
  });
  res.json({ success: true, vendor });
});
```

---

## src/services/commissionService.ts

```typescript
import { prisma } from '../config/database';

export const commissionService = {
  calculateCommission(orderTotal: number, rate = 0.10): number {
    return parseFloat((orderTotal * rate).toFixed(2));
  },

  async createCommissionRecord(orderId: string, vendorId: string, amount: number) {
    return prisma.commission.create({
      data: { orderId, vendorId, amount, status: 'PENDING' },
    });
  },

  async settleCommissions(vendorId: string) {
    const pending = await prisma.commission.findMany({
      where: { vendorId, status: 'PENDING' },
    });
    const total = pending.reduce((sum, c) => sum + c.amount, 0);

    await prisma.commission.updateMany({
      where: { vendorId, status: 'PENDING' },
      data: { status: 'SETTLED', settledAt: new Date() },
    });

    return { settledCount: pending.length, totalAmount: total };
  },
};
```

---

## src/utils/logger.ts

```typescript
import winston from 'winston';

export const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.colorize(),
    winston.format.printf(({ level, message, timestamp }) => `${timestamp} ${level}: ${message}`)
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' }),
  ],
});
```

---

## Referenced Paths

The following files and paths were analyzed to create this document:

### High Relevance
- `kalahaat/prisma/schema.prisma` - Complete Prisma ORM schema for all models
- `kalahaat/src/index.ts` - Express application entry point
- `kalahaat/src/config/` - Database, Redis, and MeiliSearch configuration
- `kalahaat/src/controllers/` - All REST API controller logic
- `kalahaat/src/middleware/` - Auth and error handling middleware
- `kalahaat/src/services/commissionService.ts` - Business logic for commission management

### Medium Relevance
- `kalahaat/src/routes/` - Express route definitions
- `kalahaat/src/utils/logger.ts` - Winston logging utility

### Low Relevance
- `kalahaat/docker-compose.yml` - Infrastructure services
- `kalahaat/package.json` - Node.js dependencies
