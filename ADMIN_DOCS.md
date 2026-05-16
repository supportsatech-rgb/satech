# Admin Dashboard Documentation

## Overview
Complete admin dashboard for managing SA Tech products and customer quotes. All frontend/visual - ready for backend integration.

## Structure

### Admin Pages Location
All admin pages are located under `/src/app/admin/`

```
admin/
├── login/page.tsx          # Admin login page
├── dashboard/page.tsx      # Main dashboard (renders different components)
└── api/
    ├── logout/route.ts
    ├── session/route.ts
    └── verify/route.ts
```

### Admin Components
Located in `/src/components/admin/`

```
admin/
├── Sidebar.tsx             # Navigation sidebar
└── pages/
    ├── AdminOverview.tsx   # Dashboard overview with stats
    ├── AdminAnalytics.tsx  # Quote analytics page
    ├── AdminProducts.tsx   # Products list
    ├── AddProductForm.tsx  # Add/edit product form
    └── AdminQuotes.tsx     # Quote management
```

## Features

### 1. Admin Dashboard
**Route:** `/admin/dashboard`

Tabs/Pages:
- **Overview** - Dashboard stats and quick actions
- **Analytics** - Quote tracking and statistics
- **Products** - View and manage products
- **Add Product** - Create new products with full details
- **Quotes** - Manage customer quote enquiries

### 2. Product Management

#### Add Product Form
Features:
- Product name (required)
- Category dropdown (6 main categories)
- Sub-category dropdown (cascading)
- Description (required)
- **Dimensions with Pricing** - Multiple size/price combinations
  - Example: 2ft×4ft @20000, 2ft×6ft @28000, etc.
  - Up to 10 dimensions per product
- **Main Product Image** - Single primary image (up to 5MB)
- **Sub-Images** - Up to 4 additional images (up to 5MB each)

#### Product Model
```typescript
{
  id: string;
  name: string;
  category: string;
  subCategory?: string;
  description: string;
  dimensions: [
    { size: "2ft×4ft", price: 20000 },
    { size: "2ft×6ft", price: 28000 }
  ];
  mainImage: { id, url, altText };
  subImages: [{ id, url, altText }, ...]; // Max 4
}
```

### 3. Category Structure
6 Main Categories with Subcategories:

#### 1. Pure Water Plants
- High Fluoride (250ltrs/hr to 1250ltrs/hr)
- Low Fluoride (250ltrs/hr to 1250ltrs/hr)
- Domestic RO Water Purifiers

#### 2. Water Vending Machines
- Automated Machines
- Cabinet Vending Machine (1tap up to 2taps)
- Bench Vending Machine (1tap up to 3taps)
- Manual Water Vending Machines
- Bench Vending Machines (1tap up to 6taps)
- Bench with Holding Tank

#### 3. Salad ATMs
- 20 Litres
- 70 Litres
- 120 Litres

#### 4. Milk ATMs
- 100 Litres
- 200 Litres
- 500 Litres

#### 5. Packaging Tables
- 2ft × 4ft
- 2ft × 6ft
- 4ft × 6ft
- 4ft × 8ft

#### 6. Stainless Steel Holding Tanks
- 1000 Litres
- 2000 Litres
- 5000 Litres
- 10000 Litres

### 4. Quote Management

#### Quote Form (Frontend)
**Route:** `/quotes`

Fields:
- Full Name (required)
- Location (required)
- Phone Number (required)
- Additional Notes (optional)

When accessed from product detail page, form pre-fills:
- Product Name
- Sub-Category
- Dimension/Variant

#### Quote Model
```typescript
{
  id: string;
  name: string;
  location: string;
  phone: string;
  productId?: string;
  productName?: string;
  subCategory?: string;
  dimension?: string;
  status: 'new' | 'contacted' | 'quoted' | 'completed';
  createdAt: string;
  notes?: string;
}
```

#### Admin Quotes Page
Features:
- View all customer quotes
- Filter by status: All, New, Contacted, Quoted, Completed
- Update quote status
- View quote details (name, location, phone, product info)

### 5. Analytics Page

Displays:
- Total quotes received
- Quotes this month
- Quotes this week
- Quotes by category breakdown
- Quotes by product breakdown

## Frontend Integration

### Product Detail Page
**Route:** `/products/[id]`

Features:
- Display product information
- Show all dimensions and pricing
- Image gallery (main + sub-images)
- "Request a Quote" button opens QuoteModal
- Quote form pre-filled with product info

### Quote Modal
Reusable modal component that:
- Opens when "Request a Quote" is clicked
- Pre-fills product info if accessed from product page
- Submits quote to backend
- Shows success message on completion

## API Routes

### Quotes API
**POST `/api/quotes`**
- Submit new quote from frontend
- Required fields: name, location, phone
- Optional: productId, productName, subCategory, dimension, notes

**GET `/api/quotes`**
- Fetch all quotes (filtered for admin dashboard)
- Returns: Array of Quote objects

### Products API
**POST `/api/products`**
- Create new product
- Required: name, category, subCategory, description, mainImage, dimensions
- Optional: subImages (max 4)

**GET `/api/products`**
- Fetch all products
- Returns: Array of Product objects

### Analytics API
**GET `/api/analytics`**
- Fetch analytics data
- Returns: AnalyticsData with quote counts and breakdowns

## Design System
Uses SA Tech custom colors:
- **Void** (#0a0a0a) - Background
- **Indigo** (#1a1a3e) - Containers
- **Navy** (#0f1b3e) - Borders/Secondary
- **Elec** (#2f2fe4) - Primary/Accent
- **Offwhite** (#f0f0f0) - Text
- **Muted** (#a0a0a0) - Secondary text

## Setup Checklist

- [x] Admin login page (functional UI)
- [x] Admin dashboard with sidebar navigation
- [x] Product management pages
- [x] Quote management pages
- [x] Frontend quote form
- [x] Quote page at /quotes
- [x] Product detail integration
- [x] API route structure
- [ ] Database integration
- [ ] Image upload/storage implementation
- [ ] Authentication system
- [ ] Backend validation
- [ ] Email notifications

## Next Steps for Backend Integration

1. **Database Setup**
   - Connect to Firebase Firestore/Realtime DB or MongoDB
   - Create collections: products, quotes, categories

2. **File Storage**
   - Set up Firebase Storage or AWS S3 for images
   - Update AddProductForm to upload images

3. **Authentication**
   - Implement admin login with Firebase Auth
   - Protect admin routes with middleware

4. **API Implementation**
   - Update API routes to read/write from database
   - Add error handling and validation

5. **Email Notifications**
   - Send confirmation when quote submitted
   - Notify admin of new quotes

## File Locations Reference

```
src/
├── app/
│   ├── admin/
│   │   ├── login/page.tsx
│   │   └── dashboard/page.tsx
│   ├── api/
│   │   ├── products/route.ts
│   │   ├── quotes/route.ts
│   │   └── analytics/route.ts
│   ├── quotes/page.tsx
│   └── products/[id]/page.tsx
├── components/
│   ├── admin/
│   │   ├── Sidebar.tsx
│   │   └── pages/
│   │       ├── AdminOverview.tsx
│   │       ├── AdminAnalytics.tsx
│   │       ├── AdminProducts.tsx
│   │       ├── AddProductForm.tsx
│   │       └── AdminQuotes.tsx
│   ├── Navbar.tsx (updated with /quotes link)
│   ├── Footer.tsx
│   ├── QuoteForm.tsx
│   ├── QuoteModal.tsx
│   └── ProductDetailClient.tsx
└── lib/
    ├── types.ts (updated)
    └── categories.ts (new)
```
