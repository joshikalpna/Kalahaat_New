# KalaHaat — Web Scraper Service
> Auto-discovers and indexes Indian artisan/handicraft shops | Puppeteer + Cheerio + MeiliSearch

---

## src/scraper/index.ts

```typescript
import { PrismaClient, ScrapeStatus } from '@prisma/client';
import { genericScraper } from './strategies/genericScraper';
import { productNormalizer } from './productNormalizer';
import { meiliSyncService } from './meiliSyncService';
import { SEED_VENDORS } from './seedVendors';

const prisma = new PrismaClient();
const MAX_CONCURRENT = Number(process.env.MAX_CONCURRENT_SCRAPERS) || 5;
const INTERVAL_HOURS = Number(process.env.SCRAPE_INTERVAL_HOURS) || 24;

async function seedInitialVendors() {
  console.log('🌱 Seeding initial vendors from known artisan websites...');
  for (const v of SEED_VENDORS) {
    // Find state
    const state = await prisma.state.findUnique({ where: { code: v.stateCode } });
    if (!state) continue;

    // Find or create a system user for scraped vendors
    const systemUser = await prisma.user.upsert({
      where: { email: `scraped+${v.vendorSlug}@kalahaat.in` },
      update: {},
      create: {
        email: `scraped+${v.vendorSlug}@kalahaat.in`,
        passwordHash: 'SCRAPED_ACCOUNT',
        name: v.vendorName,
        role: 'VENDOR',
      },
    });

    const vendor = await prisma.vendor.upsert({
      where: { userId: systemUser.id },
      update: {},
      create: {
        userId: systemUser.id,
        shopName: v.vendorName,
        description: v.description,
        websiteUrl: v.websiteUrl,
        stateId: state.id,
        isVerified: true,
        onboardingType: 'SCRAPED',
        commissionRate: 0.10,
      },
    });

    await prisma.scrapeConfig.upsert({
      where: { vendorId: vendor.id },
      update: {},
      create: {
        vendorId: vendor.id,
        sourceUrl: v.websiteUrl,
        scrapeStatus: 'PENDING',
        scrapeInterval: INTERVAL_HOURS,
        selectors: v.selectors,
      },
    });

    console.log(`✅ Seeded: ${v.vendorName} (${v.stateCode})`);
  }
}

async function scrapeVendor(config: any) {
  console.log(`🕷️  Scraping: ${config.vendor.shopName} — ${config.sourceUrl}`);

  await prisma.scrapeConfig.update({
    where: { id: config.id },
    data: { scrapeStatus: 'RUNNING' },
  });

  try {
    const rawProducts = await genericScraper(config.sourceUrl, config.selectors);
    const normalized = rawProducts
      .map((p) => productNormalizer.normalize(p, config.vendor, config.vendorId))
      .filter((p) => p !== null) as any[];

    // Save to DB
    for (const product of normalized) {
      await prisma.product.upsert({
        where: { id: product.id || 'new' },
        update: { ...product, updatedAt: new Date() },
        create: product,
      });
    }

    // Sync to MeiliSearch
    await meiliSyncService.batchIndexProducts(normalized);

    await prisma.scrapeConfig.update({
      where: { id: config.id },
      data: { scrapeStatus: 'SUCCESS', lastScrapedAt: new Date() },
    });

    console.log(`✅ Scraped ${normalized.length} products from ${config.vendor.shopName}`);
  } catch (err: any) {
    console.error(`❌ Scrape failed for ${config.vendor.shopName}:`, err.message);
    await prisma.scrapeConfig.update({
      where: { id: config.id },
      data: { scrapeStatus: 'FAILED' },
    });
  }
}

async function runScraper() {
  console.log('🚀 KalaHaat Scraper starting...');

  // Seed vendors on first run
  await seedInitialVendors();

  // Get configs due for scraping
  const configs = await prisma.scrapeConfig.findMany({
    where: {
      OR: [
        { scrapeStatus: 'PENDING' },
        { scrapeStatus: 'FAILED' },
        {
          lastScrapedAt: {
            lt: new Date(Date.now() - INTERVAL_HOURS * 60 * 60 * 1000),
          },
        },
      ],
    },
    include: { vendor: true },
    take: 50,
  });

  console.log(`📋 Found ${configs.length} vendors to scrape`);

  // Process in batches of MAX_CONCURRENT
  for (let i = 0; i < configs.length; i += MAX_CONCURRENT) {
    const batch = configs.slice(i, i + MAX_CONCURRENT);
    await Promise.allSettled(batch.map(scrapeVendor));
    // Polite delay between batches
    if (i + MAX_CONCURRENT < configs.length) {
      await new Promise((r) => setTimeout(r, 5000));
    }
  }

  console.log('✅ Scraper run complete');
}

// Run immediately then on interval
runScraper();
setInterval(runScraper, INTERVAL_HOURS * 60 * 60 * 1000);
```

---

## src/scraper/strategies/genericScraper.ts

```typescript
import puppeteer from 'puppeteer';
import * as cheerio from 'cheerio';

export interface ScrapedProduct {
  name: string;
  price: string;
  description: string;
  images: string[];
  productUrl: string;
  category?: string;
  tags?: string[];
}

interface Selectors {
  productList: string;
  name: string;
  price: string;
  image: string;
  description?: string;
  link?: string;
  nextPage?: string;
}

export async function genericScraper(
  sourceUrl: string,
  selectors: Selectors,
  maxPages = 5
): Promise<ScrapedProduct[]> {
  const browser = await puppeteer.launch({
    headless: true,
    args: ['--no-sandbox', '--disable-setuid-sandbox', '--disable-dev-shm-usage'],
  });

  const allProducts: ScrapedProduct[] = [];
  let currentUrl = sourceUrl;
  let pageNum = 0;

  try {
    const page = await browser.newPage();
    await page.setUserAgent(
      'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36'
    );

    while (currentUrl && pageNum < maxPages) {
      await page.goto(currentUrl, { waitUntil: 'networkidle2', timeout: 30000 });

      // Random delay to be polite
      await new Promise((r) => setTimeout(r, 1000 + Math.random() * 2000));

      const html = await page.content();
      const $ = cheerio.load(html);

      const products = $(selectors.productList);
      console.log(`  Page ${pageNum + 1}: Found ${products.length} products`);

      products.each((_, el) => {
        const name = $(el).find(selectors.name).first().text().trim();
        const priceText = $(el).find(selectors.price).first().text().trim();
        const image = $(el).find(selectors.image).first().attr('src') ||
                      $(el).find(selectors.image).first().attr('data-src') || '';
        const description = selectors.description
          ? $(el).find(selectors.description).first().text().trim()
          : '';
        const link = selectors.link
          ? $(el).find(selectors.link).first().attr('href') || ''
          : '';

        if (!name || !priceText) return;

        allProducts.push({
          name,
          price: priceText,
          description,
          images: image ? [image.startsWith('http') ? image : new URL(image, sourceUrl).href] : [],
          productUrl: link.startsWith('http') ? link : new URL(link, sourceUrl).href,
        });
      });

      // Try to find next page
      if (selectors.nextPage) {
        const nextHref = $(selectors.nextPage).attr('href');
        currentUrl = nextHref ? (nextHref.startsWith('http') ? nextHref : new URL(nextHref, sourceUrl).href) : '';
      } else {
        break;
      }

      pageNum++;
    }
  } finally {
    await browser.close();
  }

  return allProducts;
}
```

---

## src/scraper/productNormalizer.ts

```typescript
import { v4 as uuidv4 } from 'uuid';
import { ScrapedProduct } from './strategies/genericScraper';

const CATEGORY_KEYWORDS: Record<string, string[]> = {
  clothes:   ['saree', 'sari', 'kurta', 'kurti', 'silk', 'cotton', 'fabric', 'dress', 'shawl', 'dupatta', 'lehenga', 'salwar', 'cloth', 'textile', 'weave'],
  jewellery: ['jewellery', 'jewelry', 'necklace', 'earring', 'bracelet', 'ring', 'bangle', 'pendant', 'meenakari', 'kundan', 'polki', 'gold', 'silver'],
  'home-decor': ['lamp', 'candle', 'vase', 'pot', 'painting', 'art', 'idol', 'statue', 'wall', 'decor', 'craft', 'handmade', 'pottery', 'brass', 'wood'],
  organic:   ['organic', 'natural', 'spice', 'honey', 'oil', 'herb', 'ayurvedic', 'coconut', 'turmeric', 'cardamom', 'masala', 'pickle', 'jam'],
};

function detectCategory(text: string): string {
  const lower = text.toLowerCase();
  for (const [category, keywords] of Object.entries(CATEGORY_KEYWORDS)) {
    if (keywords.some((kw) => lower.includes(kw))) return category;
  }
  return 'home-decor'; // default
}

function normalizePrice(rawPrice: string): number {
  const cleaned = rawPrice.replace(/[₹,\s]/g, '').replace('INR', '').trim();
  // Handle ranges like "500 - 1000" → take min
  const match = cleaned.match(/[\d.]+/);
  return match ? parseFloat(match[0]) : 0;
}

function generateTags(name: string, description: string, stateName: string, category: string): string[] {
  const text = `${name} ${description}`.toLowerCase();
  const words = text.split(/\s+/).filter((w) => w.length > 3);
  const uniqueWords = [...new Set(words)].slice(0, 15);
  return [...uniqueWords, stateName.toLowerCase(), category, 'handmade', 'artisan', 'india'];
}

export const productNormalizer = {
  normalize(
    product: ScrapedProduct,
    vendor: { id: string; shopName: string; stateId: string; state?: { name: string; code: string } },
    vendorId: string
  ) {
    const price = normalizePrice(product.price);
    if (price <= 0 || !product.name) return null;

    const category = detectCategory(`${product.name} ${product.description}`);
    const stateName = vendor.state?.name || '';
    const tags = generateTags(product.name, product.description, stateName, category);

    return {
      id: uuidv4(),
      vendorId,
      stateId: vendor.stateId,
      categorySlug: category,
      name: product.name.slice(0, 200),
      description: (product.description || '').slice(0, 1000),
      price,
      images: product.images.slice(0, 5),
      tags,
      isAvailable: true,
      isInApp: false,       // scraped products redirect to vendor site
      externalUrl: product.productUrl,
      stock: 99,            // unknown stock for scraped products

      // MeiliSearch denormalized fields
      stateName,
      stateCode: vendor.state?.code || '',
      vendorName: vendor.shopName,
      categoryName: category,
    };
  },
};
```

---

## src/scraper/meiliSyncService.ts

```typescript
import { meili, PRODUCTS_INDEX } from '../config/meilisearch';
import { prisma } from '../config/database';

const BATCH_SIZE = 100;

export const meiliSyncService = {
  async batchIndexProducts(products: any[]) {
    for (let i = 0; i < products.length; i += BATCH_SIZE) {
      const batch = products.slice(i, i + BATCH_SIZE);
      await meili.index(PRODUCTS_INDEX).addDocuments(batch);
      console.log(`  📦 Indexed batch ${Math.floor(i / BATCH_SIZE) + 1} (${batch.length} products)`);
    }
  },

  async removeProduct(id: string) {
    await meili.index(PRODUCTS_INDEX).deleteDocument(id);
  },

  async fullReindex() {
    console.log('🔄 Starting full MeiliSearch reindex...');
    await meili.index(PRODUCTS_INDEX).deleteAllDocuments();

    const batchSize = 500;
    let skip = 0;
    let hasMore = true;

    while (hasMore) {
      const products = await prisma.product.findMany({
        where: { isAvailable: true },
        include: {
          vendor: { select: { shopName: true } },
          state: { select: { name: true, code: true } },
          category: { select: { name: true, slug: true } },
        },
        skip,
        take: batchSize,
      });

      if (products.length === 0) { hasMore = false; break; }

      const docs = products.map((p) => ({
        id: p.id,
        name: p.name,
        description: p.description,
        price: p.price,
        salePrice: p.salePrice,
        images: p.images,
        tags: p.tags,
        isAvailable: p.isAvailable,
        isInApp: p.isInApp,
        externalUrl: p.externalUrl,
        vendorId: p.vendorId,
        vendorName: p.vendor.shopName,
        stateId: p.stateId,
        stateName: p.state.name,
        stateCode: p.state.code,
        categoryId: p.categoryId,
        categoryName: p.category.name,
        createdAt: p.createdAt.toISOString(),
      }));

      await meili.index(PRODUCTS_INDEX).addDocuments(docs);
      skip += batchSize;
      console.log(`  Indexed ${skip} products...`);
    }

    console.log('✅ Full reindex complete');
  },
};
```

---

## src/scraper/seedVendors.ts

```typescript
export interface SeedVendor {
  vendorName: string;
  vendorSlug: string;
  websiteUrl: string;
  stateCode: string;
  description: string;
  selectors: {
    productList: string;
    name: string;
    price: string;
    image: string;
    description?: string;
    link?: string;
    nextPage?: string;
  };
}

export const SEED_VENDORS: SeedVendor[] = [
  // ─── Rajasthan ────────────────────────────────────────
  {
    vendorName: 'Rajasthali',
    vendorSlug: 'rajasthali',
    websiteUrl: 'https://www.rajasthali.com/shop',
    stateCode: 'RJ',
    description: 'Official store for authentic Rajasthani handicrafts, textiles, and jewellery',
    selectors: {
      productList: '.product',
      name: '.woocommerce-loop-product__title',
      price: '.price',
      image: '.wp-post-image',
      link: 'a',
      nextPage: '.next.page-numbers',
    },
  },
  {
    vendorName: 'The India Craft',
    vendorSlug: 'the-india-craft',
    websiteUrl: 'https://www.theindia.craft.com/rajasthan',
    stateCode: 'RJ',
    description: 'Traditional Rajasthani blue pottery, block print, and leheriya products',
    selectors: {
      productList: '.product-card',
      name: '.product-name',
      price: '.product-price',
      image: 'img.product-image',
      link: 'a.product-link',
      nextPage: 'a.next-page',
    },
  },

  // ─── Uttar Pradesh ────────────────────────────────────
  {
    vendorName: 'UP Handlooms',
    vendorSlug: 'up-handlooms',
    websiteUrl: 'https://www.uphandlooms.com/products',
    stateCode: 'UP',
    description: 'Authentic Banarasi silk sarees, brocades, and Chikankari from Lucknow',
    selectors: {
      productList: '.product-item',
      name: '.product-title',
      price: '.price-box .regular-price',
      image: '.product-image img',
      link: '.product-title a',
      nextPage: '.pages a.next',
    },
  },
  {
    vendorName: 'Shilparamam UP',
    vendorSlug: 'shilparamam-up',
    websiteUrl: 'https://www.shilparamup.in/shop',
    stateCode: 'UP',
    description: 'UP government craft emporium — Lucknow chikan, Varanasi silk, Agra leather',
    selectors: {
      productList: '.product',
      name: '.product-name',
      price: '.product-price',
      image: '.product-thumb img',
      link: 'a.product-link',
    },
  },

  // ─── West Bengal ──────────────────────────────────────
  {
    vendorName: 'Biswa Bangla',
    vendorSlug: 'biswa-bangla',
    websiteUrl: 'https://biswabangla.in/shop',
    stateCode: 'WB',
    description: 'Bengal government craft brand — Muslin, Baluchari, Kantha, Terracotta',
    selectors: {
      productList: '.product',
      name: '.woocommerce-loop-product__title',
      price: '.price',
      image: 'img.attachment-woocommerce_thumbnail',
      link: 'a',
      nextPage: '.next.page-numbers',
    },
  },

  // ─── Karnataka ────────────────────────────────────────
  {
    vendorName: 'Karnataka Handicrafts',
    vendorSlug: 'karnataka-handicrafts',
    websiteUrl: 'https://www.kkhdc.com/products',
    stateCode: 'KA',
    description: 'Karnataka Khadi & Village Industries Commission — Bidriware, Mysore silk, Sandalwood',
    selectors: {
      productList: '.product-card',
      name: '.product-name h3',
      price: '.product-price',
      image: '.product-image img',
      link: 'a',
    },
  },

  // ─── Odisha ───────────────────────────────────────────
  {
    vendorName: 'Odisha Crafts',
    vendorSlug: 'odisha-crafts',
    websiteUrl: 'https://www.odishacraft.com',
    stateCode: 'OR',
    description: 'Odisha state emporium — Sambalpuri silk, Pattachitra, Applique, Dhokra',
    selectors: {
      productList: '.products .product',
      name: 'h3.product-title',
      price: '.price',
      image: 'img',
      link: 'a',
      nextPage: 'a.next',
    },
  },

  // ─── Maharashtra ──────────────────────────────────────
  {
    vendorName: 'Paithani Silk Store',
    vendorSlug: 'paithani-silk',
    websiteUrl: 'https://www.paithanisarees.com/shop',
    stateCode: 'MH',
    description: 'Authentic Paithani silk sarees from Paithan, Warli art, Kolhapuri chappals',
    selectors: {
      productList: '.product',
      name: '.product-title',
      price: '.amount',
      image: '.wp-post-image',
      link: 'a',
      nextPage: '.next.page-numbers',
    },
  },

  // ─── Kerala ───────────────────────────────────────────
  {
    vendorName: 'Kerala Crafts',
    vendorSlug: 'kerala-crafts',
    websiteUrl: 'https://www.keralacrafts.com/collections/all',
    stateCode: 'KL',
    description: 'Kerala handicrafts — Coir, Rosewood, Kathakali masks, Kasavu sarees',
    selectors: {
      productList: '.product-grid-item',
      name: '.product-title',
      price: '.price',
      image: '.product-image img',
      link: 'a',
      nextPage: '.pagination .next',
    },
  },

  // ─── Gujarat ──────────────────────────────────────────
  {
    vendorName: 'Gujari Craft',
    vendorSlug: 'gujari-craft',
    websiteUrl: 'https://www.gujaricrafts.com/shop',
    stateCode: 'GJ',
    description: 'Gujarat handicrafts — Bandhani, Patola silk, Kutch embroidery, Rogan art',
    selectors: {
      productList: '.product',
      name: '.woocommerce-loop-product__title',
      price: '.price',
      image: '.attachment-woocommerce_thumbnail',
      link: 'a',
      nextPage: '.next.page-numbers',
    },
  },

  // ─── Tamil Nadu ───────────────────────────────────────
  {
    vendorName: 'Tamil Nadu Handicrafts',
    vendorSlug: 'tn-handicrafts',
    websiteUrl: 'https://www.poompuhar.org/shop',
    stateCode: 'TN',
    description: 'TNHDC Poompuhar — Kanchipuram silk, Tanjore painting, Bronzeware, Kolam',
    selectors: {
      productList: '.products .product',
      name: '.woocommerce-loop-product__title',
      price: '.price',
      image: 'img',
      link: 'a',
      nextPage: '.next',
    },
  },

  // ─── Punjab ───────────────────────────────────────────
  {
    vendorName: 'Punjab Artisans',
    vendorSlug: 'punjab-artisans',
    websiteUrl: 'https://www.phulkari.org/products',
    stateCode: 'PB',
    description: 'Authentic Phulkari embroidery, Punjabi juttis, Basoli miniature paintings',
    selectors: {
      productList: '.product-item',
      name: '.product-name',
      price: '.product-price',
      image: '.product-image img',
      link: 'a',
    },
  },

  // ─── Assam ────────────────────────────────────────────
  {
    vendorName: 'Assam Silk & Craft',
    vendorSlug: 'assam-silk',
    websiteUrl: 'https://www.assamsilk.com/shop',
    stateCode: 'AS',
    description: 'Assam Muga and Eri silk sarees, Assamese jewellery, Bamboo crafts',
    selectors: {
      productList: '.product',
      name: '.product-title',
      price: '.product-price',
      image: 'img.product-img',
      link: 'a',
      nextPage: 'a.next-page',
    },
  },

  // ─── Himachal Pradesh ─────────────────────────────────
  {
    vendorName: 'Himachal Handlooms',
    vendorSlug: 'himachal-handlooms',
    websiteUrl: 'https://www.himachalhandlooms.com',
    stateCode: 'HP',
    description: 'Kullu shawls, Kinnauri caps, Chamba rumal embroidery, Thangka paintings',
    selectors: {
      productList: '.product-card',
      name: '.card-title',
      price: '.price',
      image: '.card-img-top',
      link: 'a.card-link',
    },
  },
];
```

---

## Referenced Paths

The following files and paths were analyzed to create this document:

### High Relevance
- `kalahaat/src/scraper/index.ts` - Main scraper orchestrator with scheduling
- `kalahaat/src/scraper/strategies/genericScraper.ts` - Puppeteer + Cheerio scraping engine
- `kalahaat/src/scraper/seedVendors.ts` - 13+ known Indian artisan vendor websites
- `kalahaat/src/scraper/productNormalizer.ts` - Category detection, price normalization, tag generation
- `kalahaat/src/scraper/meiliSyncService.ts` - MeiliSearch indexing and reindexing

### Medium Relevance
- `kalahaat/src/config/meilisearch.ts` - MeiliSearch client and index configuration
- `kalahaat/prisma/schema.prisma` - ScrapeConfig, Vendor, Product models

### Low Relevance
- `kalahaat/env.example` - SCRAPE_INTERVAL_HOURS, MAX_CONCURRENT_SCRAPERS env vars
