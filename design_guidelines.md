# Ecommerce Platform Design Guidelines

## Design Approach
**Reference-Based**: Drawing inspiration from modern ecommerce leaders (Shopify, Etsy, Amazon) with emphasis on clean product presentation, trust-building, and conversion optimization.

## Core Design Principles
1. **Product-First Hierarchy**: Visual emphasis on merchandise with clear pricing and CTAs
2. **Trust & Transparency**: Visible security indicators, clear policies, professional presentation
3. **Frictionless Conversion**: Streamlined cart and checkout with minimal steps

## Typography System
- **Headings**: Modern sans-serif, bold weights (600-700) for product names and section titles
- **Body Text**: Readable sans-serif at 16px base, line-height 1.6 for descriptions
- **Price Display**: Larger, bolder treatment (text-2xl to text-3xl) to highlight value
- **Hierarchy**: H1 (text-4xl), H2 (text-3xl), H3 (text-2xl), Body (text-base), Small (text-sm)

## Layout System
**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, and 16 for consistent rhythm
- Component padding: p-4 to p-8
- Section spacing: py-12 to py-20
- Grid gaps: gap-4 to gap-8
- Container max-width: max-w-7xl with px-4 horizontal padding

## Page Structures

### Homepage
- **Hero Section** (80vh): Large hero image showcasing featured products/collection with overlay CTA buttons (blurred backgrounds)
- **Featured Categories**: 3-4 column grid (grid-cols-2 lg:grid-cols-4) with category images and labels
- **Bestselling Products**: 4-column product grid on desktop, 2 on tablet, 1 on mobile
- **Trust Indicators**: Single row with icons for shipping, returns, secure payment, support (grid-cols-2 md:grid-cols-4)
- **Newsletter Signup**: Simple email capture with benefit statement
- **Footer**: Multi-column layout with navigation, policies, contact info, social links

### Product Listing Page
- **Sidebar Filters** (desktop only, drawer on mobile): Categories, price range, ratings, variants
- **Product Grid**: 3-4 columns desktop, responsive down to 1 column mobile
- **Product Cards**: Image (4:5 ratio), name, price, quick-view button, add-to-cart
- **Sorting Controls**: Dropdown for price, popularity, newest
- **Pagination**: Numbers with prev/next arrows

### Product Detail Page
- **Two-Column Layout**: Image gallery (60%) + Product info (40%)
- **Image Gallery**: Main image with thumbnail strip below, zoom on hover
- **Product Info Panel**: 
  - Product name (text-3xl font-bold)
  - Price display (text-4xl) with strikethrough for sale prices
  - Variant selectors (Size/Color as button groups)
  - Quantity selector
  - Add to Cart CTA (large, prominent)
  - Product description with tabs (Details, Shipping, Reviews)
  - Trust badges below CTA

### Shopping Cart
- **Side Drawer** (desktop) or full page (mobile)
- **Line Items**: Product thumbnail, name, variant, quantity adjuster, price, remove button
- **Cart Summary**: Sticky sidebar with subtotal, estimated tax, shipping, total
- **CTA**: Prominent "Proceed to Checkout" button
- **Upsells**: "You might also like" carousel below cart items

### Checkout Flow
- **Single-Page Checkout** with progressive disclosure
- **Three Sections**: Shipping Address → Payment Method → Review Order
- **Left Column**: Form fields with clear labels and validation
- **Right Column**: Sticky order summary with line items and pricing
- **Payment Section**: PayPal button prominent, card option below
- **Security Indicators**: SSL badge, secure payment icons

### Account Dashboard
- **Sidebar Navigation**: Orders, Profile, Addresses, Wishlist
- **Order History Table**: Order #, Date, Total, Status, Actions
- **Order Detail View**: Full order breakdown, tracking info, reorder button

## Component Library

### Navigation
- **Header**: Logo left, search bar center, account/cart icons right
- **Mobile**: Hamburger menu with slide-out drawer
- **Category Menu**: Horizontal on desktop, expandable on mobile

### Product Cards
- Image container with 4:5 aspect ratio
- Hover state reveals quick-view and wishlist icons
- Name (text-lg), price (text-xl font-bold)
- Rating stars with review count
- Add to cart button (full width on mobile)

### Form Elements
- Input fields with floating labels
- Clear error states with helper text
- Required field indicators
- Auto-complete for addresses
- Payment method radio buttons with card logos

### Trust Elements
- Security badges in footer and checkout
- Customer review stars throughout
- Shipping/return policy snippets
- Live chat widget (bottom right)

## Images
- **Hero Image**: Full-width lifestyle photography showcasing products in use or collection theme (people using products, styled product arrangements)
- **Category Images**: Clean product photography on white/neutral backgrounds
- **Product Images**: Multiple angles, detail shots, lifestyle context, 1200x1500px minimum
- **Trust/About**: Team photos, warehouse/studio shots to build authenticity

## Key Interactions
- Smooth add-to-cart animation with cart icon bounce
- Quantity selectors with +/- buttons
- Image zoom on product pages (hover magnifier)
- Loading states for all async actions
- Toast notifications for cart updates and errors
- Form validation in real-time

## Mobile Optimization
- Sticky "Add to Cart" bar on product pages
- Filters as bottom sheet/drawer
- Touch-friendly tap targets (min 44px)
- Swipeable product image galleries
- Simplified navigation with bottom tab bar option