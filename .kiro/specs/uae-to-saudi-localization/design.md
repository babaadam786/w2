# Design Document

## Overview

This design document outlines the technical approach for transforming the WISAL e-commerce marketplace into a complete, production-ready platform for the Saudi Arabian market. The project is divided into two major phases:

**Phase 1: Localization** - Adapt all UAE-specific content, currency, regulations, and branding to Saudi Arabia
**Phase 2: Feature Completion** - Implement missing critical e-commerce features to match industry standards

The existing system is built with:
- **Frontend**: React 18.2 with Redux for state management, React Router for navigation, i18next for internationalization
- **Backend**: Node.js with Express 4.18, MongoDB with Mongoose 7.0
- **Payment**: Stripe and PayPal integration
- **File Storage**: Cloudinary for images and videos
- **Real-time**: Socket.io for messaging
- **Authentication**: JWT-based authentication with bcrypt password hashing

**Recommended Stack Upgrades:**
- **Video Player**: react-player or video.js for video playback
- **Search**: Elasticsearch or Algolia for advanced search capabilities
- **Caching**: Redis for session management and frequently accessed data
- **Testing**: fast-check for property-based testing, Supertest for API testing
- **Security**: helmet, express-rate-limit, express-validator
- **Video Processing**: Cloudinary video transformation API with adaptive streaming

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer (React)                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  User    │  │  Seller  │  │  Admin   │  │  Guest   │   │
│  │  Portal  │  │  Portal  │  │  Portal  │  │  Browse  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   API Gateway (Express)                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Authentication Middleware │ Authorization Middleware │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  User    │  │  Product │  │  Order   │  │  Payment │   │
│  │  Service │  │  Service │  │  Service │  │  Service │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Shop    │  │  Review  │  │  Search  │  │  Notif.  │   │
│  │  Service │  │  Service │  │  Service │  │  Service │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer (MongoDB)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Users   │  │ Products │  │  Orders  │  │  Shops   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Reviews  │  │ Wishlist │  │ Messages │  │Analytics │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Stripe  │  │ Cloudinary│  │  Email   │  │  SMS     │   │
│  │  PayPal  │  │  Storage │  │  Service │  │  Service │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Localization Architecture

The localization strategy uses a multi-layered approach:

1. **Translation Layer**: i18next with separate JSON files for English and Arabic
2. **Currency Layer**: Centralized currency formatting utility
3. **Regional Configuration**: Environment-based configuration for region-specific settings
4. **Content Management**: Structured approach to updating static content

## Components and Interfaces

### Phase 1: Localization Components

#### 1.1 Currency Conversion Utility

```javascript
// utils/currency.js
export const formatCurrency = (amount, locale = 'ar-SA') => {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency: 'SAR',
    minimumFractionDigits: 2
  }).format(amount);
};

export const CURRENCY_SYMBOL = 'SAR';
export const CURRENCY_CODE = 'SAR';
```

#### 1.2 Regional Configuration

```javascript
// config/regional.js
export const REGIONAL_CONFIG = {
  country: 'Saudi Arabia',
  countryCode: 'SA',
  currency: 'SAR',
  currencySymbol: 'ر.س',
  language: {
    default: 'ar',
    supported: ['ar', 'en']
  },
  contact: {
    email: 'support@wisal.sa',
    phone: '+966-XXX-XXXX',
    office: 'Riyadh, Saudi Arabia'
  },
  business: {
    vatRate: 0.15, // 15% VAT in Saudi Arabia
    tradeLicenseFormat: /^[0-9]{10}$/,
    ibanFormat: /^SA[0-9]{22}$/
  }
};
```

#### 1.3 Translation Updates

Update translation files to include Saudi-specific terminology:

```json
// frontend/public/locales/en/translation.json
{
  "currency": "SAR",
  "country": "Saudi Arabia",
  "office_location": "Riyadh, Saudi Arabia",
  "contact_email": "support@wisal.sa",
  "contact_phone": "+966-XXX-XXXX",
  "trade_license": "Commercial Registration",
  "vat_number": "VAT Registration Number"
}
```

### Phase 2: New Feature Components

#### 2.1 Search and Filter System

**Search Service Interface:**

```javascript
// services/searchService.js
class SearchService {
  async searchProducts(query, filters, pagination) {
    // Returns: { products, totalCount, facets }
  }
  
  async getSearchSuggestions(query) {
    // Returns: { suggestions: string[] }
  }
  
  async indexProduct(product) {
    // Indexes product for search
  }
}
```

**Filter Component:**

```javascript
// components/ProductFilter.jsx
const ProductFilter = ({ 
  onFilterChange, 
  categories, 
  priceRange, 
  ratings 
}) => {
  // Renders filter UI with:
  // - Category checkboxes
  // - Price range slider
  // - Rating filter
  // - Brand filter
  // - Availability filter
};
```

#### 2.2 Review System

**Review Model:**

```javascript
// models/review.js
const reviewSchema = new mongoose.Schema({
  product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product', required: true },
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  order: { type: mongoose.Schema.Types.ObjectId, ref: 'Order', required: true },
  rating: { type: Number, required: true, min: 1, max: 5 },
  comment: { type: String, required: true, minLength: 10, maxLength: 1000 },
  images: [{ public_id: String, url: String }],
  helpful: { type: Number, default: 0 },
  verified: { type: Boolean, default: true },
  createdAt: { type: Date, default: Date.now }
});
```

**Review Service Interface:**

```javascript
// services/reviewService.js
class ReviewService {
  async createReview(userId, productId, orderId, reviewData) {
    // Validates purchase, creates review
  }
  
  async getProductReviews(productId, pagination, sortBy) {
    // Returns paginated reviews
  }
  
  async updateProductRating(productId) {
    // Recalculates average rating
  }
  
  async markHelpful(reviewId, userId) {
    // Increments helpful count
  }
}
```

#### 2.3 Wishlist System

**Wishlist Model:**

```javascript
// models/wishlist.js
const wishlistSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true, unique: true },
  items: [{
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product' },
    addedAt: { type: Date, default: Date.now }
  }]
});
```

**Wishlist Service Interface:**

```javascript
// services/wishlistService.js
class WishlistService {
  async addToWishlist(userId, productId) {
    // Adds product to wishlist
  }
  
  async removeFromWishlist(userId, productId) {
    // Removes product from wishlist
  }
  
  async getWishlist(userId) {
    // Returns user's wishlist with product details
  }
  
  async moveToCart(userId, productId) {
    // Moves item from wishlist to cart
  }
}
```

#### 2.4 Notification System

**Notification Model:**

```javascript
// models/notification.js
const notificationSchema = new mongoose.Schema({
  recipient: { type: mongoose.Schema.Types.ObjectId, required: true },
  recipientType: { type: String, enum: ['User', 'Shop'], required: true },
  type: { 
    type: String, 
    enum: ['order_status', 'message', 'promotion', 'low_stock', 'review', 'system'],
    required: true 
  },
  title: { type: String, required: true },
  message: { type: String, required: true },
  data: { type: mongoose.Schema.Types.Mixed },
  read: { type: Boolean, default: false },
  createdAt: { type: Date, default: Date.now }
});
```

**Notification Service Interface:**

```javascript
// services/notificationService.js
class NotificationService {
  async createNotification(recipientId, recipientType, notificationData) {
    // Creates notification
  }
  
  async sendEmail(recipientEmail, subject, body) {
    // Sends email notification
  }
  
  async getNotifications(userId, pagination) {
    // Returns user notifications
  }
  
  async markAsRead(notificationId) {
    // Marks notification as read
  }
  
  async sendBulkNotification(recipientIds, notificationData) {
    // Sends notification to multiple users
  }
}
```

#### 2.5 Analytics Dashboard

**Analytics Service Interface:**

```javascript
// services/analyticsService.js
class AnalyticsService {
  async getSellerDashboard(sellerId, dateRange) {
    // Returns: {
    //   totalSales, totalRevenue, totalOrders,
    //   salesTrend, topProducts, customerInsights
    // }
  }
  
  async getProductPerformance(sellerId, productId, dateRange) {
    // Returns product-specific metrics
  }
  
  async getAdminDashboard(dateRange) {
    // Returns platform-wide metrics
  }
  
  async exportReport(sellerId, reportType, dateRange) {
    // Generates CSV/PDF report
  }
}
```

#### 2.6 Inventory Management

**Inventory Service Interface:**

```javascript
// services/inventoryService.js
class InventoryService {
  async updateStock(productId, quantity, operation) {
    // Updates stock (add/subtract)
  }
  
  async checkStock(productId, quantity) {
    // Validates stock availability
  }
  
  async getLowStockProducts(sellerId, threshold) {
    // Returns products below threshold
  }
  
  async reserveStock(productId, quantity, orderId) {
    // Reserves stock for pending order
  }
  
  async releaseStock(orderId) {
    // Releases reserved stock if order cancelled
  }
}
```

#### 2.7 Product Variants

**Product Model Update:**

```javascript
// models/product.js - Add variants field
variants: [{
  name: { type: String, required: true }, // e.g., "Size", "Color"
  options: [{
    value: { type: String, required: true }, // e.g., "Large", "Red"
    priceAdjustment: { type: Number, default: 0 },
    stock: { type: Number, required: true },
    sku: { type: String }
  }]
}],

// Update media field to support videos
media: [{
  type: { type: String, enum: ['image', 'video'], required: true },
  public_id: { type: String, required: true },
  url: { type: String, required: true },
  thumbnail: { type: String }, // For videos
  duration: { type: Number }, // For videos in seconds
  qualities: [{ // For videos - adaptive streaming
    quality: String, // '720p', '480p', '360p'
    url: String
  }],
  order: { type: Number, default: 0 } // Display order
}],
videoViews: { type: Number, default: 0 } // Track video engagement
```

#### 2.8 Promotion System

**Promotion Model:**

```javascript
// models/promotion.js
const promotionSchema = new mongoose.Schema({
  shop: { type: mongoose.Schema.Types.ObjectId, ref: 'Shop', required: true },
  name: { type: String, required: true },
  type: { type: String, enum: ['percentage', 'fixed', 'buy_x_get_y'], required: true },
  value: { type: Number, required: true },
  applicableProducts: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Product' }],
  minPurchase: { type: Number, default: 0 },
  maxDiscount: { type: Number },
  startDate: { type: Date, required: true },
  endDate: { type: Date, required: true },
  usageLimit: { type: Number },
  usageCount: { type: Number, default: 0 },
  active: { type: Boolean, default: true }
});
```

#### 2.9 Video Product Preview System

**Video Service Interface:**

```javascript
// services/videoService.js
class VideoService {
  async uploadVideo(file, productId) {
    // Uploads video to Cloudinary
    // Returns: { public_id, url, duration, thumbnail }
  }
  
  async optimizeVideo(publicId) {
    // Applies video transformations
    // Generates multiple quality versions
    // Returns: { qualities: ['720p', '480p', '360p'], urls }
  }
  
  async generateThumbnail(publicId, timestamp) {
    // Generates thumbnail from video frame
    // Returns: { thumbnail_url }
  }
  
  async getVideoMetadata(publicId) {
    // Returns: { duration, format, size, dimensions }
  }
  
  async deleteVideo(publicId) {
    // Removes video from Cloudinary
  }
}
```

**Video Player Component:**

```javascript
// components/Products/VideoPlayer.jsx
const VideoPlayer = ({ 
  videoUrl, 
  thumbnail, 
  autoplay = false,
  controls = true,
  onView 
}) => {
  // Renders video player with:
  // - Adaptive quality selection
  // - Play/pause controls
  // - Volume control
  // - Fullscreen option
  // - View tracking
};
```

## Data Models

### Updated Models for Localization

#### Shop Model Updates

```javascript
// Add Saudi-specific fields
businessType: { type: String }, // Already exists
commercialRegistration: { type: String, required: true }, // Renamed from tradelicenseNumber
vatNumber: { type: String }, // Optional VAT registration
ibanNumber: { type: String, required: true }, // Saudi IBAN format
```

#### User Model Updates

```javascript
// Add Saudi address format
addresses: [{
  country: { type: String, default: 'Saudi Arabia' },
  city: { type: String, required: true },
  district: { type: String }, // Saudi-specific
  street: { type: String, required: true },
  buildingNumber: { type: String },
  postalCode: { type: String },
  addressType: { type: String, enum: ['home', 'work', 'other'] }
}]
```

### New Models for Feature Completion

#### Review Model

```javascript
const reviewSchema = new mongoose.Schema({
  product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product', required: true, index: true },
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  order: { type: mongoose.Schema.Types.ObjectId, ref: 'Order', required: true },
  rating: { type: Number, required: true, min: 1, max: 5 },
  comment: { type: String, required: true, minLength: 10, maxLength: 1000 },
  images: [{ public_id: String, url: String }],
  helpful: { type: Number, default: 0 },
  helpfulBy: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  verified: { type: Boolean, default: true },
  sellerResponse: {
    comment: String,
    respondedAt: Date
  },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
});

// Compound index for efficient queries
reviewSchema.index({ product: 1, createdAt: -1 });
reviewSchema.index({ user: 1, product: 1 }, { unique: true });
```

#### Wishlist Model

```javascript
const wishlistSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true, unique: true },
  items: [{
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product', required: true },
    addedAt: { type: Date, default: Date.now }
  }]
});

wishlistSchema.index({ user: 1 });
wishlistSchema.index({ 'items.product': 1 });
```

#### Notification Model

```javascript
const notificationSchema = new mongoose.Schema({
  recipient: { type: mongoose.Schema.Types.ObjectId, required: true, index: true },
  recipientType: { type: String, enum: ['User', 'Shop', 'Admin'], required: true },
  type: { 
    type: String, 
    enum: [
      'order_placed', 'order_shipped', 'order_delivered', 'order_cancelled',
      'message_received', 'review_received', 'promotion_active',
      'low_stock', 'stock_out', 'wishlist_price_drop', 'system_alert'
    ],
    required: true 
  },
  title: { type: String, required: true },
  message: { type: String, required: true },
  data: { type: mongoose.Schema.Types.Mixed }, // Additional context data
  link: { type: String }, // Deep link to relevant page
  read: { type: Boolean, default: false },
  emailSent: { type: Boolean, default: false },
  createdAt: { type: Date, default: Date.now, expires: 2592000 } // Auto-delete after 30 days
});

notificationSchema.index({ recipient: 1, read: 1, createdAt: -1 });
```

#### Analytics Model

```javascript
const analyticsSchema = new mongoose.Schema({
  shop: { type: mongoose.Schema.Types.ObjectId, ref: 'Shop', required: true, index: true },
  date: { type: Date, required: true, index: true },
  metrics: {
    totalSales: { type: Number, default: 0 },
    totalRevenue: { type: Number, default: 0 },
    totalOrders: { type: Number, default: 0 },
    averageOrderValue: { type: Number, default: 0 },
    newCustomers: { type: Number, default: 0 },
    returningCustomers: { type: Number, default: 0 },
    conversionRate: { type: Number, default: 0 },
    productViews: { type: Number, default: 0 }
  },
  topProducts: [{
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product' },
    sales: Number,
    revenue: Number
  }]
});

analyticsSchema.index({ shop: 1, date: -1 });
```

#### Product Comparison Model

```javascript
const comparisonSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  products: [{ 
    type: mongoose.Schema.Types.ObjectId, 
    ref: 'Product',
    validate: [arrayLimit, '{PATH} exceeds the limit of 4']
  }],
  category: { type: String, required: true },
  createdAt: { type: Date, default: Date.now, expires: 86400 } // Auto-delete after 24 hours
});

function arrayLimit(val) {
  return val.length <= 4;
}
```

## Error Handling

### Localization Error Handling

1. **Currency Conversion Errors**: Fallback to displaying raw numbers with SAR label
2. **Translation Missing**: Fallback to English if Arabic translation not found
3. **Regional Config Errors**: Use default values and log errors for monitoring

### Feature Error Handling

1. **Search Failures**: Return empty results with error message, suggest popular products
2. **Review Submission**: Validate purchase before allowing review, return specific error messages
3. **Inventory Issues**: Prevent overselling with stock reservation system
4. **Payment Failures**: Provide clear error messages and alternative payment methods
5. **Notification Failures**: Queue failed notifications for retry, log errors

### Error Response Format

```javascript
{
  success: false,
  error: {
    code: 'ERROR_CODE',
    message: 'User-friendly error message',
    details: {}, // Additional context for debugging
    timestamp: '2024-01-29T10:00:00Z'
  }
}
```

## Testing Strategy

### Unit Testing

**Localization Tests:**
- Currency formatting with SAR
- Translation key resolution
- Regional configuration loading
- IBAN and commercial registration validation

**Feature Tests:**
- Search query parsing and filtering
- Review creation and validation
- Wishlist operations
- Notification creation and delivery
- Inventory stock management
- Analytics calculation

**Testing Framework**: Jest for both frontend and backend

### Integration Testing

**Localization Integration:**
- End-to-end currency display across all pages
- Language switching functionality
- Regional settings application

**Feature Integration:**
- Search with filters and sorting
- Review submission workflow
- Order placement with inventory updates
- Notification triggering on events
- Analytics data aggregation

**Testing Framework**: Supertest for API testing, React Testing Library for component testing

### Property-Based Testing

Property-based tests will be written using fast-check library for JavaScript to verify universal properties across the system.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Localization Properties

**Property 1: Currency consistency**
*For any* monetary value displayed in the system, the currency should always be SAR with proper formatting
**Validates: Requirements 1.1, 1.2, 1.3**

**Property 2: Translation completeness**
*For any* UI element with text, both English and Arabic translations should exist and be non-empty
**Validates: Requirements 4.1, 4.2**

**Property 3: Regional configuration consistency**
*For any* regional setting (country, currency, contact info), the value should match Saudi Arabian context
**Validates: Requirements 2.1, 2.2, 2.3, 5.1, 5.2, 5.3**

**Property 4: Business validation format**
*For any* seller registration, commercial registration and IBAN should match Saudi Arabian formats
**Validates: Requirements 3.1, 3.2, 3.3**

### Search and Filter Properties

**Property 5: Search result relevance**
*For any* search query, all returned products should contain the search term in name, description, or tags
**Validates: Requirements 11.1, 11.2, 11.3**

**Property 6: Filter application correctness**
*For any* applied filter (price, category, rating), all returned products should satisfy the filter criteria
**Validates: Requirements 12.1, 12.2, 12.3, 12.4**

**Property 7: Sort order consistency**
*For any* sort option selected, products should be ordered according to the specified criterion
**Validates: Requirements 13.1, 13.2, 13.3, 13.4, 13.5**

### Review System Properties

**Property 8: Verified purchase requirement**
*For any* review submission, the user must have a completed order containing the product
**Validates: Requirements 14.1, 14.3**

**Property 9: Review uniqueness**
*For any* user and product combination, at most one review should exist
**Validates: Requirements 14.5**

**Property 10: Rating bounds**
*For any* review, the rating value should be between 1 and 5 inclusive
**Validates: Requirements 14.2**

**Property 11: Average rating calculation**
*For any* product, the average rating should equal the sum of all ratings divided by the count
**Validates: Requirements 14.4**

### Wishlist Properties

**Property 12: Wishlist item uniqueness**
*For any* user's wishlist, each product should appear at most once
**Validates: Requirements 15.1**

**Property 13: Wishlist persistence**
*For any* product added to wishlist, it should remain in the wishlist until explicitly removed
**Validates: Requirements 15.2, 15.3**

**Property 14: Stock status reflection**
*For any* wishlist item, the displayed stock status should match the current product stock
**Validates: Requirements 15.4**

### Inventory Properties

**Property 15: Stock non-negativity**
*For any* product, the stock quantity should never be negative
**Validates: Requirements 18.1, 18.2, 18.4**

**Property 16: Stock reservation consistency**
*For any* pending order, the reserved stock plus available stock should equal the total stock
**Validates: Requirements 18.1, 18.2**

**Property 17: Low stock alert threshold**
*For any* product with stock below threshold, a notification should be created for the seller
**Validates: Requirements 18.3**

### Notification Properties

**Property 18: Notification delivery**
*For any* triggered event (order status change, message, etc.), a corresponding notification should be created
**Validates: Requirements 16.1, 16.2, 16.3**

**Property 19: Notification read state**
*For any* notification viewed by the user, the read status should be updated to true
**Validates: Requirements 16.5**

### Analytics Properties

**Property 20: Revenue calculation accuracy**
*For any* date range, total revenue should equal the sum of all completed order totals in that range
**Validates: Requirements 17.1, 17.2**

**Property 21: Sales count consistency**
*For any* product, the sold_out count should equal the sum of quantities in all completed orders
**Validates: Requirements 17.3**

### Promotion Properties

**Property 22: Discount application correctness**
*For any* active promotion, the discounted price should equal original price minus the discount amount
**Validates: Requirements 19.1, 19.3**

**Property 23: Promotion date validity**
*For any* promotion, it should only be active if current date is between start and end dates
**Validates: Requirements 19.2**

**Property 24: Coupon usage limit**
*For any* coupon with usage limit, the usage count should never exceed the limit
**Validates: Requirements 19.4**

### Product Variant Properties

**Property 25: Variant price consistency**
*For any* product variant, the final price should equal base price plus variant price adjustment
**Validates: Requirements 20.2, 20.4**

**Property 26: Variant stock independence**
*For any* product with variants, each variant should maintain independent stock levels
**Validates: Requirements 20.2, 20.5**

### Order and Return Properties

**Property 27: Order total calculation**
*For any* order, the total should equal sum of (item price × quantity) plus shipping minus discounts
**Validates: Requirements 8.1, 8.2, 8.3, 8.4**

**Property 28: Return eligibility window**
*For any* return request, it should only be allowed within the specified days after delivery
**Validates: Requirements 25.1**

**Property 29: Refund amount accuracy**
*For any* approved return, the refund amount should equal the original payment amount for returned items
**Validates: Requirements 25.5**

### Security Properties

**Property 30: Password strength enforcement**
*For any* user registration or password change, the password should meet minimum strength requirements
**Validates: Requirements 28.1**

**Property 31: Authentication token validity**
*For any* authenticated request, the JWT token should be valid and not expired
**Validates: Requirements 28.2, 28.3**

**Property 32: Data encryption**
*For any* sensitive data stored, it should be encrypted using approved algorithms
**Validates: Requirements 28.4**

### Video Product Preview Properties

**Property 33: Video duration limit**
*For any* product video upload, the duration should not exceed 60 seconds
**Validates: Requirements 31.1**

**Property 34: Video format support**
*For any* uploaded video, the system should process and generate multiple quality versions
**Validates: Requirements 31.2, 32.1**

**Property 35: Video fallback**
*For any* product with video, a thumbnail image should exist as fallback
**Validates: Requirements 31.5**

**Property 36: Video view tracking**
*For any* video played, the view count should increment by exactly one
**Validates: Requirements 32.5**

This design provides a comprehensive foundation for both localizing the platform to Saudi Arabia and completing the missing features to create a full-featured e-commerce marketplace.
