# KalaHaat — Frontend Application
> Next.js 14 + TailwindCSS + Zustand + React Query | Indian Artisan Shop Aggregator

---

## frontend/package.json

```json
{
  "name": "kalahaat-frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "14.0.4",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "axios": "^1.6.2",
    "@tanstack/react-query": "^5.14.2",
    "zustand": "^4.4.7",
    "framer-motion": "^10.16.16",
    "lucide-react": "^0.303.0",
    "react-hot-toast": "^2.4.1",
    "razorpay": "^2.9.2",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.2.0"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "autoprefixer": "^10.4.16",
    "postcss": "^8.4.32",
    "tailwindcss": "^3.4.0",
    "typescript": "^5"
  }
}
```

---

## frontend/tailwind.config.ts

```typescript
import type { Config } from 'tailwindcss';

const config: Config = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50:  '#fff5f0',
          100: '#ffe6d9',
          200: '#ffc9a8',
          300: '#ffa372',
          400: '#ff7c3a',
          500: '#FF6B35', // Saffron Orange — brand primary
          600: '#e85a1f',
          700: '#c44312',
          800: '#9e340e',
          900: '#7d280b',
        },
        secondary: {
          50:  '#f0faf4',
          100: '#d9f2e3',
          200: '#a8e0c0',
          300: '#72c99a',
          400: '#3daf6f',
          500: '#2D6A4F', // Deep Green — brand secondary
          600: '#245a41',
          700: '#1a4531',
          800: '#113321',
          900: '#0b2417',
        },
        accent: {
          50:  '#fffdf0',
          100: '#fff9d9',
          200: '#fff0a3',
          300: '#ffe566',
          400: '#FFD166', // Golden Yellow — accent
          500: '#f5c025',
          600: '#d9a30f',
          700: '#b07f08',
          800: '#8a6006',
          900: '#694904',
        },
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
        display: ['Playfair Display', 'serif'],
      },
      backgroundImage: {
        'hero-pattern': "url('/images/india-pattern.svg')",
      },
    },
  },
  plugins: [],
};

export default config;
```

---

## frontend/app/layout.tsx

```tsx
import type { Metadata } from 'next';
import { Inter, Playfair_Display } from 'next/font/google';
import './globals.css';
import { Navbar } from '@/components/Navbar';
import { Footer } from '@/components/Footer';
import { Providers } from './providers';
import { Toaster } from 'react-hot-toast';

const inter = Inter({ subsets: ['latin'], variable: '--font-inter' });
const playfair = Playfair_Display({ subsets: ['latin'], variable: '--font-playfair' });

export const metadata: Metadata = {
  title: 'KalaHaat — Discover India\'s Artisan Treasures',
  description: 'Shop authentic handcrafted products from local artisans across all 28 states of India. Clothes, jewellery, home decor, and organic products.',
  keywords: 'India handcraft, artisan, local shops, handicraft, jewellery, clothes, home decor, organic',
  openGraph: {
    title: 'KalaHaat — India\'s Artisan Marketplace',
    description: 'Discover authentic handmade products from every corner of India',
    images: ['/og-image.jpg'],
  },
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`${inter.variable} ${playfair.variable}`}>
      <body className="bg-gray-50 min-h-screen flex flex-col">
        <Providers>
          <Navbar />
          <main className="flex-1">{children}</main>
          <Footer />
          <Toaster position="top-right" />
        </Providers>
      </body>
    </html>
  );
}
```

---

## frontend/app/providers.tsx

```tsx
'use client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useState } from 'react';

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient({
    defaultOptions: { queries: { staleTime: 60 * 1000, retry: 1 } },
  }));
  return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
}
```

---

## frontend/app/page.tsx (Homepage)

```tsx
import { HeroSection } from '@/components/HeroSection';
import { StatesGrid } from '@/components/StatesGrid';
import { CategoriesSection } from '@/components/CategoriesSection';
import { FeaturedProducts } from '@/components/FeaturedProducts';
import { HowItWorks } from '@/components/HowItWorks';
import { WhyKalaHaat } from '@/components/WhyKalaHaat';

export default function HomePage() {
  return (
    <div className="w-full">
      <HeroSection />
      <CategoriesSection />
      <StatesGrid />
      <FeaturedProducts />
      <HowItWorks />
      <WhyKalaHaat />
    </div>
  );
}
```

---

## frontend/components/HeroSection.tsx

```tsx
'use client';
import { motion } from 'framer-motion';
import { Search } from 'lucide-react';
import { useRouter } from 'next/navigation';
import { useState } from 'react';

export function HeroSection() {
  const router = useRouter();
  const [query, setQuery] = useState('');

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault();
    if (query.trim()) router.push(`/search?q=${encodeURIComponent(query)}`);
  };

  return (
    <section className="relative min-h-[600px] bg-gradient-to-br from-primary-600 via-primary-500 to-accent-400 flex items-center overflow-hidden">
      {/* Decorative pattern */}
      <div className="absolute inset-0 opacity-10 bg-hero-pattern bg-repeat" />

      <div className="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 text-center">
        <motion.div
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8 }}
        >
          <p className="text-white/80 text-lg font-medium mb-4 tracking-widest uppercase">
            🇮🇳 Made in India, for India
          </p>
          <h1 className="font-display text-5xl md:text-7xl font-bold text-white mb-6 leading-tight">
            Discover India's Hidden
            <span className="block text-accent-300">Artisan Treasures</span>
          </h1>
          <p className="text-white/90 text-xl max-w-2xl mx-auto mb-12">
            Shop authentic handcrafted products from local artisans across all 28 states.
            From Rajasthani jewellery to Bengali silk — all in one place.
          </p>

          <form onSubmit={handleSearch} className="max-w-2xl mx-auto">
            <div className="flex gap-3 bg-white rounded-2xl p-2 shadow-2xl">
              <Search className="ml-3 my-auto text-gray-400 shrink-0" size={22} />
              <input
                type="text"
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Search for silk sarees, brass lamps, organic honey..."
                className="flex-1 text-gray-700 outline-none text-lg py-3 px-2 bg-transparent"
              />
              <button
                type="submit"
                className="bg-primary-500 hover:bg-primary-600 text-white font-semibold px-8 py-3 rounded-xl transition-colors"
              >
                Search
              </button>
            </div>
          </form>

          <div className="mt-8 flex flex-wrap gap-3 justify-center">
            {['Banarasi Silk', 'Rajasthani Jewellery', 'Kerala Spices', 'Madhubani Art', 'Pashmina Shawls'].map((tag) => (
              <button
                key={tag}
                onClick={() => router.push(`/search?q=${encodeURIComponent(tag)}`)}
                className="bg-white/20 hover:bg-white/30 text-white text-sm px-4 py-2 rounded-full transition-colors cursor-pointer"
              >
                {tag}
              </button>
            ))}
          </div>
        </motion.div>
      </div>
    </section>
  );
}
```

---

## frontend/components/StatesGrid.tsx

```tsx
'use client';
import { useQuery } from '@tanstack/react-query';
import { StateCard } from './StateCard';
import { api } from '@/lib/api';
import { motion } from 'framer-motion';

export function StatesGrid() {
  const { data, isLoading } = useQuery({
    queryKey: ['states'],
    queryFn: api.getStates,
  });

  return (
    <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <div className="text-center mb-12">
        <h2 className="font-display text-4xl font-bold text-gray-800 mb-4">
          Shop by State
        </h2>
        <p className="text-gray-500 text-lg max-w-xl mx-auto">
          Every state of India has its unique art form. Explore and support local artisans.
        </p>
      </div>

      {isLoading ? (
        <div className="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-7 gap-4">
          {Array.from({ length: 28 }).map((_, i) => (
            <div key={i} className="h-36 bg-gray-200 rounded-2xl animate-pulse" />
          ))}
        </div>
      ) : (
        <motion.div
          className="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-7 gap-4"
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true }}
          variants={{ visible: { transition: { staggerChildren: 0.05 } } }}
        >
          {data?.map((state: any) => (
            <StateCard key={state.id} state={state} />
          ))}
        </motion.div>
      )}
    </section>
  );
}
```

---

## frontend/components/StateCard.tsx

```tsx
'use client';
import { motion } from 'framer-motion';
import Link from 'next/link';
import Image from 'next/image';

interface StateCardProps {
  state: {
    id: string;
    name: string;
    code: string;
    imageUrl?: string;
    _count: { vendors: number; products: number };
  };
}

const STATE_EMOJIS: Record<string, string> = {
  RJ: '🏜️', MH: '🏙️', UP: '🕌', WB: '🐅', KA: '🐘',
  TN: '🏛️', GJ: '🦁', PB: '🌾', KL: '🌴', OR: '⛪',
  AS: '🦏', HP: '⛰️', JK: '❄️', GA: '🏖️', MZ: '🦋',
  MN: '💃', TR: '🎋', SK: '🏔️', AR: '🌿', NL: '🎨',
  ML: '🌧️', BR: '📚', JH: '⛏️', CG: '🌳', MP: '🐆',
  HR: '🐄', UK: '🙏', DL: '🏛️',
};

export function StateCard({ state }: StateCardProps) {
  return (
    <motion.div
      variants={{ hidden: { opacity: 0, y: 20 }, visible: { opacity: 1, y: 0 } }}
      whileHover={{ scale: 1.05, y: -4 }}
    >
      <Link href={`/states/${state.code.toLowerCase()}`}>
        <div className="relative group rounded-2xl overflow-hidden bg-white shadow-md hover:shadow-xl transition-all cursor-pointer border border-gray-100">
          {state.imageUrl ? (
            <Image
              src={state.imageUrl}
              alt={state.name}
              width={200}
              height={140}
              className="w-full h-24 object-cover group-hover:scale-110 transition-transform duration-300"
            />
          ) : (
            <div className="h-24 bg-gradient-to-br from-primary-100 to-accent-100 flex items-center justify-center text-4xl">
              {STATE_EMOJIS[state.code] || '🏘️'}
            </div>
          )}
          <div className="p-3 text-center">
            <p className="font-semibold text-gray-800 text-sm truncate">{state.name}</p>
            <p className="text-xs text-gray-500 mt-1">{state._count.vendors} shops</p>
          </div>
        </div>
      </Link>
    </motion.div>
  );
}
```

---

## frontend/components/ProductCard.tsx

```tsx
'use client';
import { motion } from 'framer-motion';
import Image from 'next/image';
import Link from 'next/link';
import { ShoppingCart, ExternalLink, MapPin, Star } from 'lucide-react';
import { useCartStore } from '@/store/cartStore';
import toast from 'react-hot-toast';

interface Product {
  id: string;
  name: string;
  price: number;
  salePrice?: number;
  images: string[];
  isInApp: boolean;
  externalUrl?: string;
  stateName?: string;
  categoryName?: string;
  vendorName?: string;
  rating?: number;
}

export function ProductCard({ product }: { product: Product }) {
  const addItem = useCartStore((s) => s.addItem);

  const handleAddToCart = (e: React.MouseEvent) => {
    e.preventDefault();
    addItem({ id: product.id, name: product.name, price: product.salePrice || product.price, image: product.images[0] });
    toast.success('Added to cart!');
  };

  return (
    <motion.div whileHover={{ y: -4 }} className="bg-white rounded-2xl shadow-sm hover:shadow-lg transition-all border border-gray-100 overflow-hidden group">
      <Link href={product.isInApp ? `/products/${product.id}` : (product.externalUrl || '#')}
        target={!product.isInApp ? '_blank' : undefined}>
        <div className="relative overflow-hidden h-52">
          <Image
            src={product.images[0] || '/placeholder-product.jpg'}
            alt={product.name}
            fill
            className="object-cover group-hover:scale-105 transition-transform duration-300"
          />
          {product.salePrice && (
            <span className="absolute top-3 left-3 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              SALE
            </span>
          )}
          {!product.isInApp && (
            <span className="absolute top-3 right-3 bg-blue-500 text-white text-xs font-bold px-2 py-1 rounded-full flex items-center gap-1">
              <ExternalLink size={10} /> External
            </span>
          )}
        </div>

        <div className="p-4">
          {product.stateName && (
            <div className="flex items-center gap-1 text-xs text-primary-500 font-medium mb-1">
              <MapPin size={10} />
              {product.stateName}
            </div>
          )}
          <h3 className="font-semibold text-gray-800 text-sm leading-tight mb-1 line-clamp-2">
            {product.name}
          </h3>
          <p className="text-xs text-gray-500 mb-3">{product.vendorName}</p>

          <div className="flex items-center justify-between">
            <div>
              {product.salePrice ? (
                <div>
                  <span className="text-primary-600 font-bold text-lg">₹{product.salePrice.toLocaleString()}</span>
                  <span className="text-gray-400 text-sm line-through ml-2">₹{product.price.toLocaleString()}</span>
                </div>
              ) : (
                <span className="text-primary-600 font-bold text-lg">₹{product.price.toLocaleString()}</span>
              )}
            </div>

            {product.isInApp ? (
              <button
                onClick={handleAddToCart}
                className="bg-primary-500 hover:bg-primary-600 text-white p-2 rounded-xl transition-colors"
              >
                <ShoppingCart size={16} />
              </button>
            ) : (
              <a
                href={product.externalUrl || '#'}
                target="_blank"
                rel="noopener noreferrer"
                className="bg-blue-500 hover:bg-blue-600 text-white text-xs font-medium px-3 py-2 rounded-xl transition-colors flex items-center gap-1"
                onClick={(e) => e.stopPropagation()}
              >
                Visit Shop <ExternalLink size={10} />
              </a>
            )}
          </div>
        </div>
      </Link>
    </motion.div>
  );
}
```

---

## frontend/components/Navbar.tsx

```tsx
'use client';
import { useState, useRef, useEffect } from 'react';
import Link from 'next/link';
import { useRouter } from 'next/navigation';
import { Search, ShoppingCart, Menu, X, ChevronDown, User } from 'lucide-react';
import { useCartStore } from '@/store/cartStore';
import { useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';

export function Navbar() {
  const router = useRouter();
  const [query, setQuery] = useState('');
  const [mobileOpen, setMobileOpen] = useState(false);
  const [stateDropdown, setStateDropdown] = useState(false);
  const cartCount = useCartStore((s) => s.items.reduce((sum, i) => sum + i.quantity, 0));
  const dropdownRef = useRef<HTMLDivElement>(null);

  const { data: states } = useQuery({ queryKey: ['states'], queryFn: api.getStates });

  useEffect(() => {
    const handler = (e: MouseEvent) => {
      if (dropdownRef.current && !dropdownRef.current.contains(e.target as Node)) {
        setStateDropdown(false);
      }
    };
    document.addEventListener('mousedown', handler);
    return () => document.removeEventListener('mousedown', handler);
  }, []);

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault();
    if (query.trim()) {
      router.push(`/search?q=${encodeURIComponent(query)}`);
      setQuery('');
    }
  };

  return (
    <nav className="sticky top-0 z-50 bg-white border-b border-gray-200 shadow-sm">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center gap-4 h-16">
          {/* Logo */}
          <Link href="/" className="font-display font-bold text-2xl text-primary-600 shrink-0">
            🪔 KalaHaat
          </Link>

          {/* State Dropdown */}
          <div className="relative hidden md:block" ref={dropdownRef}>
            <button
              onClick={() => setStateDropdown(!stateDropdown)}
              className="flex items-center gap-1 text-gray-600 hover:text-primary-600 font-medium text-sm transition-colors"
            >
              Browse States <ChevronDown size={16} />
            </button>
            {stateDropdown && (
              <div className="absolute top-full left-0 mt-2 w-72 bg-white rounded-2xl shadow-xl border border-gray-100 p-4 grid grid-cols-2 gap-1 max-h-80 overflow-y-auto">
                {states?.map((state: any) => (
                  <Link
                    key={state.id}
                    href={`/states/${state.code.toLowerCase()}`}
                    onClick={() => setStateDropdown(false)}
                    className="text-sm text-gray-700 hover:text-primary-600 hover:bg-primary-50 px-2 py-1 rounded-lg transition-colors"
                  >
                    {state.name}
                  </Link>
                ))}
              </div>
            )}
          </div>

          {/* Search */}
          <form onSubmit={handleSearch} className="flex-1 hidden sm:flex max-w-xl">
            <div className="flex w-full bg-gray-100 rounded-xl px-3 py-2 gap-2">
              <Search size={18} className="text-gray-400 my-auto shrink-0" />
              <input
                type="text"
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Search artisan products..."
                className="flex-1 bg-transparent text-sm text-gray-700 outline-none"
              />
            </div>
          </form>

          {/* Actions */}
          <div className="flex items-center gap-3 ml-auto">
            <Link href="/cart" className="relative p-2 hover:bg-gray-100 rounded-xl transition-colors">
              <ShoppingCart size={22} className="text-gray-700" />
              {cartCount > 0 && (
                <span className="absolute -top-1 -right-1 bg-primary-500 text-white text-xs w-5 h-5 rounded-full flex items-center justify-center font-bold">
                  {cartCount}
                </span>
              )}
            </Link>
            <Link href="/auth/login" className="hidden sm:flex items-center gap-1 text-sm font-medium text-gray-700 hover:text-primary-600 transition-colors">
              <User size={18} /> Sign In
            </Link>
            <Link href="/vendor/register" className="hidden sm:block bg-primary-500 hover:bg-primary-600 text-white text-sm font-semibold px-4 py-2 rounded-xl transition-colors">
              Sell Here
            </Link>
            <button onClick={() => setMobileOpen(!mobileOpen)} className="sm:hidden p-2 hover:bg-gray-100 rounded-xl">
              {mobileOpen ? <X size={22} /> : <Menu size={22} />}
            </button>
          </div>
        </div>
      </div>
    </nav>
  );
}
```

---

## frontend/app/search/page.tsx

```tsx
'use client';
import { useSearchParams } from 'next/navigation';
import { useQuery } from '@tanstack/react-query';
import { useState, useEffect } from 'react';
import { ProductCard } from '@/components/ProductCard';
import { api } from '@/lib/api';
import { Search, Filter, SlidersHorizontal } from 'lucide-react';

const CATEGORIES = [
  { label: 'All', value: '' },
  { label: '👗 Clothes', value: 'clothes' },
  { label: '💍 Jewellery', value: 'jewellery' },
  { label: '🏠 Home Decor', value: 'home-decor' },
  { label: '🌿 Organic', value: 'organic' },
];

const SORT_OPTIONS = [
  { label: 'Relevance', value: '' },
  { label: 'Price: Low to High', value: 'price_asc' },
  { label: 'Price: High to Low', value: 'price_desc' },
  { label: 'Newest First', value: 'newest' },
];

export default function SearchPage() {
  const searchParams = useSearchParams();
  const [query, setQuery] = useState(searchParams.get('q') || '');
  const [stateCode, setStateCode] = useState('');
  const [category, setCategory] = useState('');
  const [minPrice, setMinPrice] = useState('');
  const [maxPrice, setMaxPrice] = useState('');
  const [sort, setSort] = useState('');
  const [page, setPage] = useState(1);

  const { data: states } = useQuery({ queryKey: ['states'], queryFn: api.getStates });

  const { data, isLoading } = useQuery({
    queryKey: ['search', query, stateCode, category, minPrice, maxPrice, sort, page],
    queryFn: () => api.search({ q: query, stateCode, categoryId: category, minPrice, maxPrice, sort, page }),
    keepPreviousData: true,
  });

  return (
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      {/* Search Header */}
      <div className="mb-6">
        <div className="flex gap-3 bg-white border border-gray-200 rounded-2xl px-4 py-3 shadow-sm">
          <Search size={20} className="text-gray-400 my-auto" />
          <input
            type="text"
            value={query}
            onChange={(e) => { setQuery(e.target.value); setPage(1); }}
            placeholder="Search for artisan products..."
            className="flex-1 text-gray-700 outline-none text-base"
          />
        </div>
        {data && (
          <p className="text-sm text-gray-500 mt-2">
            {data.total?.toLocaleString()} results {query && `for "${query}"`}
          </p>
        )}
      </div>

      <div className="flex gap-8">
        {/* Filters Sidebar */}
        <aside className="hidden lg:block w-64 shrink-0">
          <div className="bg-white rounded-2xl border border-gray-200 p-5 sticky top-24">
            <h3 className="font-semibold text-gray-800 mb-4 flex items-center gap-2">
              <SlidersHorizontal size={18} /> Filters
            </h3>

            {/* State Filter */}
            <div className="mb-5">
              <label className="text-sm font-medium text-gray-700 block mb-2">State</label>
              <select
                value={stateCode}
                onChange={(e) => { setStateCode(e.target.value); setPage(1); }}
                className="w-full border border-gray-200 rounded-xl px-3 py-2 text-sm text-gray-700 outline-none focus:border-primary-400"
              >
                <option value="">All States</option>
                {states?.map((s: any) => <option key={s.code} value={s.code}>{s.name}</option>)}
              </select>
            </div>

            {/* Category Filter */}
            <div className="mb-5">
              <label className="text-sm font-medium text-gray-700 block mb-2">Category</label>
              <div className="space-y-1">
                {CATEGORIES.map((cat) => (
                  <button
                    key={cat.value}
                    onClick={() => { setCategory(cat.value); setPage(1); }}
                    className={`w-full text-left text-sm px-3 py-2 rounded-xl transition-colors ${
                      category === cat.value
                        ? 'bg-primary-50 text-primary-600 font-medium'
                        : 'text-gray-600 hover:bg-gray-50'
                    }`}
                  >
                    {cat.label}
                  </button>
                ))}
              </div>
            </div>

            {/* Price Range */}
            <div className="mb-5">
              <label className="text-sm font-medium text-gray-700 block mb-2">Price Range (₹)</label>
              <div className="flex gap-2">
                <input
                  type="number"
                  placeholder="Min"
                  value={minPrice}
                  onChange={(e) => setMinPrice(e.target.value)}
                  className="w-full border border-gray-200 rounded-xl px-3 py-2 text-sm outline-none focus:border-primary-400"
                />
                <input
                  type="number"
                  placeholder="Max"
                  value={maxPrice}
                  onChange={(e) => setMaxPrice(e.target.value)}
                  className="w-full border border-gray-200 rounded-xl px-3 py-2 text-sm outline-none focus:border-primary-400"
                />
              </div>
            </div>

            {/* Sort */}
            <div>
              <label className="text-sm font-medium text-gray-700 block mb-2">Sort By</label>
              <select
                value={sort}
                onChange={(e) => setSort(e.target.value)}
                className="w-full border border-gray-200 rounded-xl px-3 py-2 text-sm text-gray-700 outline-none focus:border-primary-400"
              >
                {SORT_OPTIONS.map((opt) => <option key={opt.value} value={opt.value}>{opt.label}</option>)}
              </select>
            </div>
          </div>
        </aside>

        {/* Results */}
        <div className="flex-1">
          {isLoading ? (
            <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
              {Array.from({ length: 12 }).map((_, i) => (
                <div key={i} className="h-72 bg-gray-200 rounded-2xl animate-pulse" />
              ))}
            </div>
          ) : data?.data?.length === 0 ? (
            <div className="text-center py-20 text-gray-400">
              <Search size={48} className="mx-auto mb-4 opacity-30" />
              <p className="text-xl font-medium">No products found</p>
              <p className="text-sm mt-2">Try different keywords or filters</p>
            </div>
          ) : (
            <>
              <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
                {data?.data?.map((product: any) => (
                  <ProductCard key={product.id} product={product} />
                ))}
              </div>
              {/* Pagination */}
              {data?.total > 20 && (
                <div className="flex justify-center gap-2 mt-8">
                  {Array.from({ length: Math.ceil(data.total / 20) }, (_, i) => i + 1).slice(0, 10).map((p) => (
                    <button
                      key={p}
                      onClick={() => setPage(p)}
                      className={`w-10 h-10 rounded-xl font-medium text-sm transition-colors ${
                        p === page ? 'bg-primary-500 text-white' : 'bg-white text-gray-600 hover:bg-gray-100 border border-gray-200'
                      }`}
                    >
                      {p}
                    </button>
                  ))}
                </div>
              )}
            </>
          )}
        </div>
      </div>
    </div>
  );
}
```

---

## frontend/store/cartStore.ts

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface CartItem {
  id: string;
  name: string;
  price: number;
  image: string;
  quantity: number;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;
  total: () => number;
}

export const useCartStore = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],

      addItem: (item) => set((state) => {
        const existing = state.items.find((i) => i.id === item.id);
        if (existing) {
          return { items: state.items.map((i) => i.id === item.id ? { ...i, quantity: i.quantity + 1 } : i) };
        }
        return { items: [...state.items, { ...item, quantity: 1 }] };
      }),

      removeItem: (id) => set((state) => ({ items: state.items.filter((i) => i.id !== id) })),

      updateQuantity: (id, quantity) => set((state) => ({
        items: quantity <= 0
          ? state.items.filter((i) => i.id !== id)
          : state.items.map((i) => i.id === id ? { ...i, quantity } : i),
      })),

      clearCart: () => set({ items: [] }),

      total: () => get().items.reduce((sum, i) => sum + i.price * i.quantity, 0),
    }),
    { name: 'kalahaat-cart' }
  )
);
```

---

## frontend/lib/api.ts

```typescript
import axios from 'axios';

const client = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:4000/api/v1',
  timeout: 10000,
});

client.interceptors.request.use((config) => {
  if (typeof window !== 'undefined') {
    const token = localStorage.getItem('kh_token');
    if (token) config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

client.interceptors.response.use(
  (res) => res.data,
  (err) => Promise.reject(err.response?.data || err.message)
);

export const api = {
  // Auth
  register:    (data: any)    => client.post('/auth/register', data),
  login:       (data: any)    => client.post('/auth/login', data),
  getProfile:  ()             => client.get('/auth/profile'),

  // States
  getStates:   ()             => client.get('/states').then((r: any) => r.data),
  getState:    (code: string) => client.get(`/states/${code}`).then((r: any) => r.data),
  getStateProducts: (code: string, params: any) => client.get(`/states/${code}/products`, { params }).then((r: any) => r.data),
  getStateVendors:  (code: string, params: any) => client.get(`/states/${code}/vendors`, { params }).then((r: any) => r.data),

  // Search
  search: (params: {
    q?: string; stateCode?: string; categoryId?: string;
    minPrice?: string; maxPrice?: string; sort?: string; page?: number;
  }) => client.get('/search', { params }).then((r: any) => r),

  getSuggestions: (q: string) => client.get('/search/suggestions', { params: { q } }).then((r: any) => r.data),

  // Products
  getProduct:    (id: string)  => client.get(`/products/${id}`).then((r: any) => r.data),
  getProducts:   (params: any) => client.get('/products', { params }).then((r: any) => r.data),

  // Vendors
  getVendor:         (id: string) => client.get(`/vendors/${id}`).then((r: any) => r.data),
  registerVendor:    (data: any)  => client.post('/vendors/register', data),
  getMyVendorProfile: ()          => client.get('/vendors/me').then((r: any) => r.data),

  // Orders
  createOrder:    (data: any) => client.post('/orders', data),
  verifyPayment:  (data: any) => client.post('/orders/verify-payment', data),
  getMyOrders:    ()          => client.get('/orders/my').then((r: any) => r.data),
};
```

---

## frontend/app/vendor/register/page.tsx

```tsx
'use client';
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';
import toast from 'react-hot-toast';
import { useRouter } from 'next/navigation';
import { Store, Globe, MapPin, Tag, CreditCard } from 'lucide-react';

const CATEGORIES = ['Clothes', 'Jewellery', 'Home Decor', 'Organic & Natural'];

export default function VendorRegisterPage() {
  const router = useRouter();
  const [loading, setLoading] = useState(false);
  const [form, setForm] = useState({
    shopName: '', description: '', stateCode: '', category: '', websiteUrl: '',
    email: '', password: '', name: '', phone: '',
    bankName: '', accountNumber: '', ifsc: '',
  });

  const { data: states } = useQuery({ queryKey: ['states'], queryFn: api.getStates });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    try {
      // 1. Register user as VENDOR
      const authRes: any = await api.register({ email: form.email, password: form.password, name: form.name, phone: form.phone, role: 'VENDOR' });
      localStorage.setItem('kh_token', authRes.token);

      // 2. Register vendor profile
      await api.registerVendor({
        shopName: form.shopName, description: form.description,
        stateCode: form.stateCode, websiteUrl: form.websiteUrl,
        bankDetails: { bankName: form.bankName, accountNumber: form.accountNumber, ifsc: form.ifsc },
      });

      toast.success('Registration submitted! We will review and approve your shop within 24 hours.');
      router.push('/vendor/dashboard');
    } catch (err: any) {
      toast.error(err.error || 'Registration failed');
    } finally {
      setLoading(false);
    }
  };

  const update = (field: string, value: string) => setForm((f) => ({ ...f, [field]: value }));

  return (
    <div className="max-w-2xl mx-auto px-4 py-12">
      <div className="text-center mb-10">
        <div className="w-16 h-16 bg-primary-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
          <Store size={32} className="text-primary-600" />
        </div>
        <h1 className="font-display text-3xl font-bold text-gray-800">Join KalaHaat</h1>
        <p className="text-gray-500 mt-2">Bring your artisan products to thousands of shoppers across India</p>
      </div>

      <form onSubmit={handleSubmit} className="space-y-6">
        {/* Account Details */}
        <div className="bg-white rounded-2xl border border-gray-200 p-6">
          <h2 className="font-semibold text-gray-700 mb-4 flex items-center gap-2"><Tag size={18}/> Account Details</h2>
          <div className="grid grid-cols-2 gap-4">
            <input type="text" placeholder="Full Name *" required value={form.name} onChange={(e) => update('name', e.target.value)} className="col-span-2 border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
            <input type="email" placeholder="Email *" required value={form.email} onChange={(e) => update('email', e.target.value)} className="border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
            <input type="tel" placeholder="Phone *" required value={form.phone} onChange={(e) => update('phone', e.target.value)} className="border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
            <input type="password" placeholder="Password *" required value={form.password} onChange={(e) => update('password', e.target.value)} className="col-span-2 border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
          </div>
        </div>

        {/* Shop Details */}
        <div className="bg-white rounded-2xl border border-gray-200 p-6">
          <h2 className="font-semibold text-gray-700 mb-4 flex items-center gap-2"><Store size={18}/> Shop Details</h2>
          <div className="space-y-4">
            <input type="text" placeholder="Shop Name *" required value={form.shopName} onChange={(e) => update('shopName', e.target.value)} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
            <textarea placeholder="Describe your shop and products *" required value={form.description} onChange={(e) => update('description', e.target.value)} rows={3} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400 resize-none" />
            <select required value={form.stateCode} onChange={(e) => update('stateCode', e.target.value)} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm text-gray-700 outline-none focus:border-primary-400">
              <option value="">Select your State *</option>
              {states?.map((s: any) => <option key={s.code} value={s.code}>{s.name}</option>)}
            </select>
            <input type="url" placeholder="Your existing website URL (optional)" value={form.websiteUrl} onChange={(e) => update('websiteUrl', e.target.value)} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
          </div>
        </div>

        {/* Bank Details */}
        <div className="bg-white rounded-2xl border border-gray-200 p-6">
          <h2 className="font-semibold text-gray-700 mb-4 flex items-center gap-2"><CreditCard size={18}/> Bank Details (for payouts)</h2>
          <div className="space-y-4">
            <input type="text" placeholder="Bank Name *" required value={form.bankName} onChange={(e) => update('bankName', e.target.value)} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
            <input type="text" placeholder="Account Number *" required value={form.accountNumber} onChange={(e) => update('accountNumber', e.target.value)} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
            <input type="text" placeholder="IFSC Code *" required value={form.ifsc} onChange={(e) => update('ifsc', e.target.value)} className="w-full border border-gray-200 rounded-xl px-4 py-3 text-sm outline-none focus:border-primary-400" />
          </div>
        </div>

        <div className="bg-amber-50 border border-amber-200 rounded-xl p-4 text-sm text-amber-700">
          🔍 Your shop will be reviewed by our team within 24 hours. You'll receive an email once approved.
          A <strong>10% commission</strong> per sale will be charged by KalaHaat.
        </div>

        <button
          type="submit"
          disabled={loading}
          className="w-full bg-primary-500 hover:bg-primary-600 disabled:opacity-50 text-white font-semibold py-4 rounded-2xl text-lg transition-colors"
        >
          {loading ? 'Submitting...' : '🚀 Register My Shop'}
        </button>
      </form>
    </div>
  );
}
```

---

## frontend/app/cart/page.tsx

```tsx
'use client';
import { useCartStore } from '@/store/cartStore';
import Image from 'next/image';
import { Minus, Plus, Trash2, ShoppingBag } from 'lucide-react';
import Link from 'next/link';
import { api } from '@/lib/api';
import toast from 'react-hot-toast';
import { useState } from 'react';

declare global { interface Window { Razorpay: any; } }

export default function CartPage() {
  const { items, removeItem, updateQuantity, clearCart, total } = useCartStore();
  const [loading, setLoading] = useState(false);

  const handleCheckout = async () => {
    if (items.length === 0) return;
    setLoading(true);
    try {
      const orderRes: any = await api.createOrder({
        items: items.map((i) => ({ productId: i.id, quantity: i.quantity })),
        shippingAddress: {}, // In real app: show address form first
      });

      const options = {
        key: process.env.NEXT_PUBLIC_RAZORPAY_KEY_ID,
        amount: orderRes.razorpay.amount,
        currency: orderRes.razorpay.currency,
        name: 'KalaHaat',
        description: 'Artisan Products Purchase',
        order_id: orderRes.razorpay.orderId,
        handler: async (response: any) => {
          await api.verifyPayment({
            razorpayOrderId: response.razorpay_order_id,
            razorpayPaymentId: response.razorpay_payment_id,
            razorpaySignature: response.razorpay_signature,
          });
          clearCart();
          toast.success('Order placed successfully! 🎉');
        },
        theme: { color: '#FF6B35' },
      };

      const rzp = new window.Razorpay(options);
      rzp.open();
    } catch (err: any) {
      toast.error(err.error || 'Checkout failed');
    } finally {
      setLoading(false);
    }
  };

  if (items.length === 0) {
    return (
      <div className="max-w-2xl mx-auto px-4 py-20 text-center">
        <ShoppingBag size={64} className="mx-auto text-gray-300 mb-6" />
        <h2 className="text-2xl font-bold text-gray-700 mb-3">Your cart is empty</h2>
        <p className="text-gray-500 mb-8">Discover beautiful artisan products from across India</p>
        <Link href="/" className="bg-primary-500 hover:bg-primary-600 text-white font-semibold px-8 py-3 rounded-2xl transition-colors">
          Start Shopping
        </Link>
      </div>
    );
  }

  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <h1 className="font-display text-3xl font-bold text-gray-800 mb-8">Shopping Cart</h1>
      <div className="grid md:grid-cols-3 gap-8">
        <div className="md:col-span-2 space-y-4">
          {items.map((item) => (
            <div key={item.id} className="bg-white rounded-2xl border border-gray-200 p-4 flex gap-4">
              <div className="relative w-20 h-20 rounded-xl overflow-hidden shrink-0">
                <Image src={item.image || '/placeholder-product.jpg'} alt={item.name} fill className="object-cover" />
              </div>
              <div className="flex-1">
                <h3 className="font-semibold text-gray-800 text-sm">{item.name}</h3>
                <p className="text-primary-600 font-bold mt-1">₹{item.price.toLocaleString()}</p>
                <div className="flex items-center gap-3 mt-3">
                  <button onClick={() => updateQuantity(item.id, item.quantity - 1)} className="w-8 h-8 rounded-full border border-gray-200 flex items-center justify-center hover:bg-gray-50 transition-colors">
                    <Minus size={14} />
                  </button>
                  <span className="font-medium text-gray-700 w-6 text-center">{item.quantity}</span>
                  <button onClick={() => updateQuantity(item.id, item.quantity + 1)} className="w-8 h-8 rounded-full border border-gray-200 flex items-center justify-center hover:bg-gray-50 transition-colors">
                    <Plus size={14} />
                  </button>
                  <button onClick={() => removeItem(item.id)} className="ml-auto text-red-400 hover:text-red-600 transition-colors">
                    <Trash2 size={16} />
                  </button>
                </div>
              </div>
            </div>
          ))}
        </div>

        <div className="md:col-span-1">
          <div className="bg-white rounded-2xl border border-gray-200 p-6 sticky top-24">
            <h2 className="font-semibold text-gray-800 mb-4">Order Summary</h2>
            <div className="space-y-3 text-sm">
              <div className="flex justify-between text-gray-600">
                <span>Subtotal ({items.reduce((s, i) => s + i.quantity, 0)} items)</span>
                <span>₹{total().toLocaleString()}</span>
              </div>
              <div className="flex justify-between text-gray-600">
                <span>Shipping</span>
                <span className="text-secondary-600 font-medium">FREE</span>
              </div>
              <div className="border-t border-gray-100 pt-3 flex justify-between font-bold text-gray-800 text-base">
                <span>Total</span>
                <span>₹{total().toLocaleString()}</span>
              </div>
            </div>
            <button
              onClick={handleCheckout}
              disabled={loading}
              className="w-full mt-6 bg-primary-500 hover:bg-primary-600 disabled:opacity-50 text-white font-semibold py-4 rounded-2xl transition-colors"
            >
              {loading ? 'Processing...' : `Pay ₹${total().toLocaleString()}`}
            </button>
            <p className="text-xs text-gray-400 text-center mt-3">Secured by Razorpay 🔒</p>
          </div>
        </div>
      </div>
    </div>
  );
}
```

---

## Referenced Paths

The following files and paths were analyzed to create this document:

### High Relevance
- `kalahaat/frontend/app/` - Next.js 14 app directory (pages, layouts, routes)
- `kalahaat/frontend/components/` - Reusable UI components (Navbar, ProductCard, StateCard, HeroSection)
- `kalahaat/frontend/store/cartStore.ts` - Zustand cart state management
- `kalahaat/frontend/lib/api.ts` - Axios API client with all endpoints

### Medium Relevance
- `kalahaat/frontend/tailwind.config.ts` - Custom theme (saffron orange, deep green, golden yellow)
- `kalahaat/frontend/package.json` - Frontend dependencies
- `kalahaat/frontend/app/providers.tsx` - React Query provider

### Low Relevance
- `kalahaat/frontend/app/globals.css` - Global CSS
