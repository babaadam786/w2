# Design Document

## Overview

This design document outlines the technical architecture for building WISAL as a modern, scalable e-commerce marketplace for Saudi Arabia using Next.js 14+ and PostgreSQL. The system will leverage server-side rendering for SEO, ACID transactions for data integrity, and type-safe development practices.

**Technology Stack:**
- **Frontend/Backend**: Next.js 14+ (App Router) with TypeScript
- **Database**: PostgreSQL 15+ with Prisma ORM
- **Authentication**: NextAuth.js with JWT
- **Payment**: Stripe (SAR support)
- **Media Storage**: Cloudinary for images and videos
- **Real-time**: Pusher or Socket.io for messaging
- **Email**: Resend or SendGrid
- **Validation**: Zod for schema validation
- **Styling**: Tailwind CSS
- **State Management**: React Context + Server Components
- **Caching**: Redis for sessions and frequently accessed data
- **Search**: PostgreSQL full-text search with pg_trgm extension
- **Testing**: Vitest + React Testing Library + fast-check for property-based testing

**Key Architectural Decisions:**

1. **Next.js App Router**: Server components by default, client components only when needed
2. **Server Actions**: For mutations instead of API routes where possible
3. **Database-First**: Prisma schema as source of truth
4. **Type Safety**: End-to-end TypeScript with Zod validation
5. **Transaction Safety**: All critical operations wrapped in database transactions
6. **SEO Optimization**: SSR for product pages, SSG for static content
7. **Performance**: ISR for product pages, Redis caching for hot data

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Next.js Application                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Client Components (Browser)                 │  │
│  │  - Interactive UI elements                            │  │
│  │  - Form handling                                      │  │
│  │  - Client-side state                                  │  │
│  └──────────────────────────────────────────────────────┘  │
│                            │                                 │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Server Components (Node.js)                  │  │
│  │  - Data fetching                                      │  │
│  │  - SEO-optimized rendering                            │  │
│  │  - Direct database access                             │  │
│  └──────────────────────────────────────────────────────┘  │
│                            │                                 │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Server Actions & API Routes                   │  │
│  │  - Mutations (Server Actions)                         │  │
│  │  - External API endpoints                             │  │
│  │  - Webhooks                                           │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  Data Access Layer (Prisma)                  │
│  - Type-safe queries                                         │
│  - Transaction management                                    │
│  - Connection pooling                                        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    PostgreSQL Database                       │
│  - ACID transactions                                         │
│  - Foreign key constraints                                   │
│  - Full-text search                                          │
│  - JSONB for flexible data                                   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Stripe  │  │Cloudinary│  │  Resend  │  │  Redis   │   │
│  │ Payments │  │  Media   │  │  Email   │  │  Cache   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```


### Directory Structure

```
wisal-saudi/
├── prisma/
│   ├── schema.prisma          # Database schema
│   ├── migrations/            # Database migrations
│   └── seed.ts                # Seed data
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── (auth)/           # Auth routes group
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── (shop)/           # Shop routes group
│   │   │   ├── dashboard/
│   │   │   ├── products/
│   │   │   └── orders/
│   │   ├── (customer)/       # Customer routes group
│   │   │   ├── products/
│   │   │   ├── cart/
│   │   │   └── profile/
│   │   ├── (admin)/          # Admin routes group
│   │   │   ├── dashboard/
│   │   │   ├── sellers/
│   │   │   └── settings/
│   │   ├── api/              # API routes
│   │   │   ├── webhooks/
│   │   │   └── auth/
│   │   ├── layout.tsx        # Root layout
│   │   └── page.tsx          # Homepage
│   ├── components/           # React components
│   │   ├── ui/              # Reusable UI components
│   │   ├── products/        # Product-related components
│   │   ├── cart/            # Cart components
│   │   └── shared/          # Shared components
│   ├── lib/                  # Utility libraries
│   │   ├── prisma.ts        # Prisma client
│   │   ├── auth.ts          # Auth configuration
│   │   ├── stripe.ts        # Stripe client
│   │   ├── cloudinary.ts    # Cloudinary client
│   │   └── redis.ts         # Redis client
│   ├── actions/              # Server Actions
│   │   ├── products.ts
│   │   ├── orders.ts
│   │   ├── cart.ts
│   │   └── reviews.ts
│   ├── services/             # Business logic
│   │   ├── product-service.ts
│   │   ├── order-service.ts
│   │   ├── inventory-service.ts
│   │   └── notification-service.ts
│   ├── types/                # TypeScript types
│   │   └── index.ts
│   ├── validations/          # Zod schemas
│   │   ├── product.ts
│   │   ├── order.ts
│   │   └── user.ts
│   └── utils/                # Utility functions
│       ├── currency.ts
│       ├── date.ts
│       └── validation.ts
├── public/                   # Static assets
│   ├── locales/             # i18n translations
│   │   ├── ar/
│   │   └── en/
│   └── images/
├── tests/                    # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.local               # Environment variables
├── next.config.js           # Next.js configuration
├── tailwind.config.js       # Tailwind configuration
├── tsconfig.json            # TypeScript configuration
└── package.json             # Dependencies
```

## Data Models (Prisma Schema)

### Core Models

```prisma
// User Model
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  password      String
  name          String
  phone         String?
  avatar        String?
  role          UserRole  @default(CUSTOMER)
  emailVerified DateTime?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  
  addresses     Address[]
  orders        Order[]
  reviews       Review[]
  wishlist      WishlistItem[]
  cart          CartItem[]
  notifications Notification[]
  conversations Conversation[]
  messages      Message[]
  
  @@index([email])
  @@map("users")
}

enum UserRole {
  CUSTOMER
  SELLER
  ADMIN
}

// Address Model
model Address {
  id             String  @id @default(cuid())
  userId         String
  country        String  @default("Saudi Arabia")
  city           String
  district       String?
  street         String
  buildingNumber String?
  postalCode     String?
  addressType    AddressType @default(HOME)
  isDefault      Boolean @default(false)
  
  user   User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  orders Order[]
  
  @@index([userId])
  @@map("addresses")
}

enum AddressType {
  HOME
  WORK
  OTHER
}

// Shop Model
model Shop {
  id                     String     @id @default(cuid())
  email                  String     @unique
  password               String
  name                   String
  description            String?
  avatar                 String?
  phoneNumber            String
  commercialRegistration String     @unique
  vatNumber              String?
  ibanNumber             String
  businessType           String?
  approvalStatus         ApprovalStatus @default(PENDING)
  approvedAt             DateTime?
  rejectedAt             DateTime?
  rejectionReason        String?
  createdAt              DateTime   @default(now())
  updatedAt              DateTime   @updatedAt
  
  products      Product[]
  orders        Order[]
  promotions    Promotion[]
  notifications Notification[]
  conversations Conversation[]
  messages      Message[]
  analytics     ShopAnalytics[]
  
  @@index([email])
  @@index([approvalStatus])
  @@map("shops")
}

enum ApprovalStatus {
  PENDING
  APPROVED
  REJECTED
}

// Product Model
model Product {
  id                String   @id @default(cuid())
  shopId            String
  name              String
  description       String
  category          String
  tags              String[]
  price             Decimal  @db.Decimal(10, 2)
  originalPrice     Decimal? @db.Decimal(10, 2)
  stock             Int
  reservedStock     Int      @default(0)
  lowStockThreshold Int      @default(10)
  sold              Int      @default(0)
  averageRating     Decimal  @default(0) @db.Decimal(3, 2)
  totalReviews      Int      @default(0)
  videoViews        Int      @default(0)
  status            ProductStatus @default(ACTIVE)
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  shop          Shop           @relation(fields: [shopId], references: [id], onDelete: Cascade)
  media         ProductMedia[]
  variants      ProductVariant[]
  pricingTiers  PricingTier[]
  reviews       Review[]
  wishlistItems WishlistItem[]
  cartItems     CartItem[]
  orderItems    OrderItem[]
  
  @@index([shopId])
  @@index([category])
  @@index([status])
  @@fulltext([name, description])
  @@map("products")
}

enum ProductStatus {
  ACTIVE
  INACTIVE
  OUT_OF_STOCK
  FLAGGED
}

// Product Media Model
model ProductMedia {
  id        String    @id @default(cuid())
  productId String
  type      MediaType
  publicId  String
  url       String
  thumbnail String?
  duration  Int?
  qualities Json?
  order     Int       @default(0)
  
  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)
  
  @@index([productId])
  @@map("product_media")
}

enum MediaType {
  IMAGE
  VIDEO
}

// Product Variant Model
model ProductVariant {
  id              String  @id @default(cuid())
  productId       String
  name            String
  value           String
  priceAdjustment Decimal @default(0) @db.Decimal(10, 2)
  stock           Int
  sku             String?
  
  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)
  
  @@index([productId])
  @@map("product_variants")
}

// Pricing Tier Model
model PricingTier {
  id           String  @id @default(cuid())
  productId    String
  minQuantity  Int
  maxQuantity  Int?
  price        Decimal @db.Decimal(10, 2)
  discountPercentage Decimal? @db.Decimal(5, 2)
  
  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)
  
  @@index([productId])
  @@map("pricing_tiers")
}
