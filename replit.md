# ShopHub E-commerce Platform

## Overview

ShopHub is a modern, full-stack e-commerce platform designed for selling premium quality products across multiple categories (Electronics, Accessories, Lifestyle, Clothing). The application features a complete shopping experience with product browsing, cart management, secure checkout, and order tracking. Built with a product-first design philosophy inspired by modern e-commerce leaders like Shopify and Etsy, the platform emphasizes clean product presentation, trust-building elements, and frictionless conversion paths.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System:**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server for fast HMR (Hot Module Replacement)
- Wouter for lightweight client-side routing instead of React Router

**UI Component System:**
- shadcn/ui component library (New York style variant) built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- CSS variables for theming (supports light/dark modes)
- Path aliases configured for clean imports (@/, @shared/, @assets/)

**State Management:**
- TanStack Query (React Query) for server state management, caching, and API synchronization
- React Context API for authentication state (AuthContext)
- Local component state using React hooks

**Form Handling:**
- React Hook Form with Zod schema validation for type-safe form management
- Integration with shadcn/ui form components

**Design System Decisions:**
The application follows strict design guidelines with a focus on:
- Product-first visual hierarchy with large product images (4:5 aspect ratio)
- Trust indicators prominently displayed (shipping, returns, security, support)
- Consistent spacing using Tailwind's 2-16 unit scale
- Typography hierarchy optimized for e-commerce (large price displays, readable descriptions)

### Backend Architecture

**Server Framework:**
- Express.js with TypeScript for the REST API
- Session-based authentication using express-session with connect-pg-simple for session storage
- Custom middleware for request logging and JSON body parsing with raw body capture (for webhook verification)

**API Design Pattern:**
REST endpoints organized by domain:
- `/api/auth/*` - Authentication (register, login, logout, session management)
- `/api/products/*` - Product catalog (listing, details, featured products)
- `/api/cart/*` - Shopping cart operations (add, update, remove, clear)
- `/api/orders/*` - Order management (create, view order history)

**Authentication Strategy:**
- BCrypt for password hashing (10 salt rounds)
- Session-based authentication stored in PostgreSQL
- Customer model separates from user authentication for future extensibility
- Password excluded from all API responses for security

**Database Layer:**
- Drizzle ORM for type-safe database operations with PostgreSQL
- Schema-first approach with shared TypeScript types between client/server
- Storage abstraction layer (IStorage interface) for database operations, enabling future flexibility

### Data Storage

**Database: PostgreSQL via Neon Serverless**
- Neon's serverless PostgreSQL with WebSocket support for connection pooling
- Connection pooling configured through @neondatabase/serverless

**Schema Design:**

**Customers Table:**
- UUID primary keys for all entities
- Email-based authentication with unique constraint
- Customer profile information (firstName, lastName)
- Created timestamp for account tracking

**Products Table:**
- SKU-based product identification with unique constraint
- Categorization system (Electronics, Accessories, Lifestyle, Clothing)
- Dual description fields (short for listings, long for detail pages)
- Featured product flag for homepage curation
- Single imageUrl per product (variants inherit images)

**Product Variants Table:**
- Enables size/color variations of base products
- Independent SKU, price, and stock tracking per variant
- Cascade delete when parent product is removed
- Nullable size/color fields for flexibility

**Orders Table:**
- Comprehensive shipping and billing information
- Status tracking (pending, shipped, delivered)
- Itemized pricing breakdown (subtotal, tax, shipping, total)
- Foreign key to customers with referential integrity

**Order Items Table:**
- Junction table linking orders to product variants
- Captures price and quantity at time of purchase (historical record)
- Prevents data inconsistency if product prices change

**Cart Items Table:**
- Temporary storage for customer shopping sessions
- Links customer to specific product variants with quantity
- Cascade delete on customer or variant removal

**Migration Strategy:**
- Drizzle Kit for schema migrations stored in `/migrations` directory
- Manual schema push via `npm run db:push` command

### External Dependencies

**Payment Processing:**
- PayPal Server SDK (@paypal/paypal-server-sdk) integrated for payment processing
- Configured for order capture workflows

**UI Component Libraries:**
- Radix UI primitives for accessible, unstyled component foundations
- Extensive component set (dialogs, dropdowns, forms, navigation, tooltips, etc.)

**Authentication & Security:**
- bcrypt for password hashing
- connect-pg-simple for PostgreSQL-backed session storage
- Express session middleware for authentication state

**Validation & Type Safety:**
- Zod for runtime schema validation
- drizzle-zod for automatic Zod schema generation from Drizzle schemas
- @hookform/resolvers for form validation integration

**Developer Experience:**
- Replit-specific plugins for runtime error overlay, dev banner, and cartographer
- TypeScript strict mode for maximum type safety
- ESLint-ready configuration

**Build & Development Tools:**
- esbuild for server-side bundling in production
- tsx for TypeScript execution in development
- PostCSS with Autoprefixer for CSS processing

**Database:**
- Neon Serverless PostgreSQL with WebSocket support (requires DATABASE_URL environment variable)
- Drizzle ORM with PostgreSQL dialect

**Styling:**
- Tailwind CSS with custom configuration
- class-variance-authority for variant-based component styling
- clsx and tailwind-merge for conditional class composition

**Fonts (via Google Fonts):**
- DM Sans (primary sans-serif)
- Architects Daughter (decorative)
- Fira Code & Geist Mono (monospace)