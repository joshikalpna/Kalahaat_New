# 🪔 KalaHaat — India's Local Artisan Shop Aggregator

> Discover and shop authentic handcrafted products from local artisans across all 28 states of India.
> Clothes · Jewellery · Home Decor · Organic Products

---

## 🗺️ What is KalaHaat?

**KalaHaat** (कलाहाट — "Market of Art") is a hybrid aggregator marketplace that:

- 🔍 **Discovers** local Indian artisan shops automatically via web scraping
- 🏪 **Lists** products from all 28 states in one searchable platform
- 🛒 **Sells** in-app (Razorpay checkout) OR redirects to the vendor's own site
- 💰 **Earns** 10% commission per in-app sale
- 📦 **Onboards** vendors manually, via self-registration, or via auto-scraping

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     KalaHaat Platform                    │
├─────────────────────────────┬───────────────────────────┤
│         Frontend            │         Backend            │
│   Next.js 14 + Tailwind     │   Node.js + Express + TS   │
│   React Query + Zustand     │   Prisma ORM               │
│   Razorpay (client)         │   Razorpay (server)        │
│   Framer Motion             │   JWT Auth                 │
└─────────────────────────────┴───────────────────────────┤
│                     Infrastructure                       │
│   PostgreSQL 16   Redis 7   MeiliSearch 1.5             │
├──────────────────────────────────────────────────────────┤
│                     Scraper Service                      │
│   Puppeteer + Cheerio   Product Normalizer              │
│   13+ Seed Vendors → All 28 States                      │
└──────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
kalahaat/
├── src/                        # Backend (Node.js + Express)
│   ├── index.ts                # App entry point
│   ├── config/
│   │   ├── database.ts         # Prisma client
│   │   ├── redis.ts            # Redis client + cache helpers
│   │   └── meilisearch.ts      # MeiliSearch client + index setup
│   ├── middleware/
│   │   ├── auth.ts             # JWT verification + role guard
│   │   └── errorHandler.ts     # Global error handler + async wrapper
│   ├── routes/
│   │   └── index.ts            # Route aggregator
│   ├── controllers/
│   │   ├── authController.ts   # Register, Login, Profile
│   │   ├── stateController.ts  # 28 states + products + vendors
│   │   ├── vendorController.ts # Vendor CRUD + onboarding
│   │   ├── productController.ts# Product CRUD + MeiliSearch sync
│   │   ├── orderController.ts  # Razorpay orders + payment verify
│   │   ├── searchController.ts # MeiliSearch full-text search
│   │   └── adminController.ts  # Admin dashboard + vendor approval
│   ├── services/
│   │   └── commissionService.ts# Commission calculation + settlement
│   ├── scraper/
│   │   ├── index.ts            # Scraper orchestrator + scheduler
│   │   ├── seedVendors.ts      # 13+ known Indian artisan websites
│   │   ├── productNormalizer.ts# Category detect + price normalize
│   │   ├── meiliSyncService.ts # Batch index + full reindex
│   │   └── strategies/
│   │       └── genericScraper.ts  # Puppeteer + Cheerio engine
│   └── utils/
│       └── logger.ts           # Winston logger
├── prisma/
│   └── schema.prisma           # Full database schema (12 models)
├── frontend/                   # Frontend (Next.js 14)
│   ├── app/
│   │   ├── layout.tsx          # Root layout + Navbar + Footer
│   │   ├── page.tsx            # Homepage
│   │   ├── search/page.tsx     # Search with filters
│   │   ├── states/
│   │   │   ├── page.tsx        # All states grid
│   │   │   └── [stateSlug]/page.tsx  # State detail
│   │   ├── products/
│   │   │   └── [id]/page.tsx   # Product detail
│   │   ├── cart/page.tsx       # Cart + Razorpay checkout
│   │   ├── auth/
│   │   │   ├── login/page.tsx  # Login
│   │   │   └── register/page.tsx  # Register
│   │   └── vendor/
│   │       ├── register/page.tsx  # Vendor self-registration
│   │       └── dashboard/page.tsx # Vendor dashboard
│   ├── components/
│   │   ├── Navbar.tsx          # Sticky navbar + state dropdown + cart
│   │   ├── Footer.tsx          # Footer with links
│   │   ├── HeroSection.tsx     # Hero banner with search
│   │   ├── ProductCard.tsx     # Product card (in-app + redirect)
│   │   ├── StateCard.tsx       # State card with animations
│   │   ├── StatesGrid.tsx      # 28 states grid
│   │   └── CategoriesSection.tsx # 4 category tiles
│   ├── store/
│   │   └── cartStore.ts        # Zustand cart (persisted)
│   └── lib/
│       └── api.ts              # Axios client + all API calls
├── docker-compose.yml          # PostgreSQL + Redis + MeiliSearch + Backend
├── Dockerfile                  # Multi-stage Node.js build
├── package.json                # Backend dependencies
├── tsconfig.json               # TypeScript config
└── env.example                 # Environment variables template
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- Docker & Docker Compose
- Git

### 1. Clone & Setup

```bash
git clone <your-repo-url>
cd kalahaat

# Copy env file and fill in values
cp env.example .env
```

### 2. Fill in .env

```env
PORT=4000
NODE_ENV=development
JWT_SECRET=your_super_secret_jwt_key_here

DATABASE_URL=postgresql://kalahaat:kalahaat_secret@localhost:5432/kalahaat_db
REDIS_URL=redis://localhost:6379
MEILI_URL=http://localhost:7700
MEILI_MASTER_KEY=kalahaat_meili_master_key

# Get these from https://dashboard.razorpay.com
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
RAZORPAY_KEY_SECRET=your_razorpay_secret

DEFAULT_COMMISSION_RATE=0.10
SCRAPE_INTERVAL_HOURS=24
MAX_CONCURRENT_SCRAPERS=5
```

### 3. Start Infrastructure (Docker)

```bash
# Start PostgreSQL, Redis, MeiliSearch
docker-compose up postgres redis meilisearch -d

# Verify services are running
docker-compose ps
```

### 4. Setup Backend

```bash
# Install dependencies
npm install

# Generate Prisma client
npm run prisma:generate

# Run database migrations
npm run prisma:migrate

# Seed Indian states data
npm run prisma:seed

# Start backend development server
npm run dev
# → Backend running on http://localhost:4000
```

### 5. Setup Frontend

```bash
cd frontend

# Install dependencies
npm install

# Create frontend env
echo "NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1" > .env.local
echo "NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx" >> .env.local

# Start frontend
npm run dev
# → Frontend running on http://localhost:3000
```

### 6. Run the Scraper

```bash
# From the root kalahaat/ directory
npm run scrape
# → Auto-discovers 13+ seed vendors and scrapes their products
# → Indexes all products into MeiliSearch
```

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register (SHOPPER or VENDOR) |
| POST | `/api/v1/auth/login` | Login |
| GET  | `/api/v1/auth/profile` | Get profile (auth required) |

### States
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/states` | All 28 Indian states |
| GET | `/api/v1/states/:code` | State details (e.g. /states/RJ) |
| GET | `/api/v1/states/:code/products` | Products from a state |
| GET | `/api/v1/states/:code/vendors` | Vendors from a state |

### Search
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/search?q=&stateCode=&categoryId=&minPrice=&maxPrice=&sort=` | Full-text search |
| GET | `/api/v1/search/suggestions?q=` | Autocomplete |
| GET | `/api/v1/search/trending` | Trending searches |

### Vendors
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/vendors/register` | Self-register as vendor |
| GET  | `/api/v1/vendors/:id` | Vendor profile |
| GET  | `/api/v1/vendors/me` | My vendor profile |

### Orders (auth required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/orders` | Create order (Razorpay) |
| POST | `/api/v1/orders/verify-payment` | Verify Razorpay payment |
| GET  | `/api/v1/orders/my` | My orders |

### Admin (ADMIN role required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET  | `/api/v1/admin/stats` | Dashboard stats |
| GET  | `/api/v1/admin/vendors/pending` | Pending vendor approvals |
| PUT  | `/api/v1/admin/vendors/:id/approve` | Approve vendor |

---

## 🗺️ Indian States Seeded

All 28 states + 8 Union Territories:

| State | Code | Known Crafts |
|-------|------|-------------|
| Rajasthan | RJ | Blue Pottery, Block Print, Leheriya, Jaipuri Jewellery |
| Uttar Pradesh | UP | Banarasi Silk, Chikankari, Brassware |
| West Bengal | WB | Kantha, Baluchari, Muslin, Terracotta |
| Karnataka | KA | Bidriware, Mysore Silk, Sandalwood Carvings |
| Tamil Nadu | TN | Kanchipuram Silk, Tanjore Painting, Bronzeware |
| Gujarat | GJ | Bandhani, Patola, Kutch Embroidery |
| Kerala | KL | Coir Products, Rosewood, Kasavu Sarees |
| Odisha | OR | Sambalpuri Silk, Pattachitra, Dhokra |
| Maharashtra | MH | Paithani Silk, Warli Art, Kolhapuri Chappals |
| Punjab | PB | Phulkari, Punjabi Juttis, Basoli Paintings |
| Assam | AS | Muga & Eri Silk, Assamese Jewellery |
| Himachal Pradesh | HP | Kullu Shawls, Kinnauri Caps, Thangka |
| ... and all remaining 16+ states | | |

---

## 💰 Business Model

```
Shopper pays ₹1,000 for a Banarasi saree
        ↓
KalaHaat charges 10% commission = ₹100
        ↓
Vendor receives ₹900 payout
```

Commission is tracked per order in the `Commission` table.
Admin can settle commissions via `/api/v1/admin/commissions/settle/:vendorId`.

---

## 🔒 Security Features

- JWT authentication (7-day tokens)
- Role-based access control (SHOPPER / VENDOR / ADMIN)
- Razorpay webhook signature verification
- Rate limiting (200 req/15min)
- Helmet.js security headers
- Redis caching (reduce DB load)
- Input validation via Joi

---

## 📱 Mobile App (React Native)

The mobile app shares the same backend API. To start:

```bash
cd mobile/
npm install
npx expo start
```

Uses the same `lib/api.ts` pattern with Expo-compatible AsyncStorage for token management.

---

## 🚢 Deployment

### Backend (Railway / Render / DigitalOcean)
```bash
# Build
npm run build

# Start
npm start
```

### Frontend (Vercel)
```bash
cd frontend
vercel deploy
```

### Full Docker Stack
```bash
docker-compose up --build -d
```

---

## 📊 MeiliSearch Dashboard

Access the MeiliSearch admin UI at: `http://localhost:7700`

Use your `MEILI_MASTER_KEY` to log in and browse the `products` index.

---

## 🤝 Contributing

1. Fork the repo
2. Create feature branch: `git checkout -b feature/add-state-xyz`
3. Commit: `git commit -m 'feat: add Manipur state vendors'`
4. Push & open PR

---

## 📄 License

MIT © KalaHaat 2024

---

## Referenced Paths

The following files and paths were analyzed to create this document:

### High Relevance
- `kalahaat/` - Root project directory structure
- `kalahaat/src/` - Backend application source
- `kalahaat/frontend/` - Next.js frontend application
- `kalahaat/prisma/schema.prisma` - Database models
- `kalahaat/docker-compose.yml` - Infrastructure services

### Medium Relevance
- `kalahaat/src/scraper/` - Web scraper service
- `kalahaat/env.example` - Environment variables reference
- `kalahaat/package.json` - Backend dependencies

### Low Relevance
- `kalahaat/Dockerfile` - Container build configuration
- `kalahaat/tsconfig.json` - TypeScript configuration
