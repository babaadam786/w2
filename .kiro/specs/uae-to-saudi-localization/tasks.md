# Implementation Plan

This implementation plan is organized into two major phases: Phase 1 focuses on localization from UAE to Saudi Arabia, and Phase 2 focuses on completing missing e-commerce features. Tasks are designed to be executed incrementally with regular checkpoints.

## Phase 1: Localization (UAE to Saudi Arabia)

- [ ] 1. Set up regional configuration infrastructure
- [ ] 1.1 Create regional configuration file with Saudi Arabian settings
  - Create `backend/config/regional.js` with country, currency, contact, and business settings
  - _Requirements: 2.1, 2.2, 5.1, 5.2, 5.3_

- [ ] 1.2 Create currency formatting utility
  - Create `backend/utils/currency.js` with SAR formatting functions
  - Create `frontend/src/utils/currency.js` with SAR formatting functions
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 1.3 Create validation utilities for Saudi formats
  - Add IBAN validation function for Saudi format (SA + 22 digits)
  - Add commercial registration validation function
  - Add phone number validation for Saudi format (+966)
  - _Requirements: 3.1, 3.2, 3.3_

- [ ] 2. Update translation files for Saudi Arabia
- [ ] 2.1 Update English translation file
  - Update `frontend/public/locales/en/translation.json` with all Saudi-specific terms
  - Replace all "UAE" references with "Saudi Arabia"
  - Replace all "AED" references with "SAR"
  - Update contact information (email, phone, office)
  - Update business terminology (trade license → commercial registration)
  - _Requirements: 4.1, 4.3, 4.4, 4.5_

- [ ] 2.2 Update Arabic translation file
  - Update `frontend/public/locales/ar/translation.json` with all Saudi-specific terms
  - Replace all UAE references with Saudi Arabia in Arabic
  - Replace all AED references with SAR/Riyal in Arabic
  - Update contact information in Arabic
  - Update business terminology in Arabic
  - _Requirements: 4.2, 4.3, 4.4, 4.5_


- [ ] 3. Update database models for Saudi Arabia
- [ ] 3.1 Update Shop model with Saudi fields
  - Rename `tradelicenseNumber` to `commercialRegistration`
  - Add `vatNumber` field (optional)
  - Update `accountNumber` field to `ibanNumber` with Saudi validation
  - Update model in `backend/model/shop.js`
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 3.2 Update User model address structure
  - Add `district` field to addresses array
  - Add `buildingNumber` field to addresses array
  - Update `zipCode` to `postalCode`
  - Set default country to "Saudi Arabia"
  - Update model in `backend/model/user.js`
  - _Requirements: 10.2_

- [ ] 3.3 Update Order model for SAR currency
  - Ensure all price fields use SAR
  - Update any currency-related fields
  - Update model in `backend/model/order.js`
  - _Requirements: 1.4_

- [ ] 4. Update backend controllers and routes
- [ ] 4.1 Update shop controller for Saudi validation
  - Update shop registration endpoint to use new field names
  - Add validation for Saudi commercial registration format
  - Add validation for Saudi IBAN format
  - Update `backend/controller/shop.js`
  - _Requirements: 3.1, 3.2, 3.3_

- [ ] 4.2 Update email templates with Saudi information
  - Update activation email URLs to Saudi domain
  - Update email sender information
  - Update contact information in email footers
  - Update files in `backend/utils/sendMail.js`
  - _Requirements: 5.1, 5.2, 5.3, 9.1, 9.2, 9.3_

- [ ] 4.3 Update payment controller for SAR
  - Update Stripe integration to use SAR currency
  - Update PayPal integration to use SAR currency
  - Update `backend/controller/payment.js`
  - _Requirements: 1.2, 8.1, 8.2_


- [ ] 5. Update frontend components for Saudi Arabia
- [ ] 5.1 Update shop registration form
  - Update field labels to use Saudi terminology
  - Update validation for commercial registration
  - Update validation for Saudi IBAN
  - Update `frontend/src/components/Shop/ShopCreate.jsx`
  - _Requirements: 3.1, 3.2, 3.3, 7.1, 7.2_

- [ ] 5.2 Update seller registration page
  - Replace all UAE references with Saudi Arabia
  - Update pricing examples to use SAR
  - Update commission comparison to Saudi competitors
  - Update contact information
  - Update `frontend/src/components/Shop/RegisterrPage.jsx`
  - _Requirements: 2.1, 2.2, 2.3, 5.1, 5.2, 5.3, 6.1, 6.2, 6.3, 7.1_

- [ ] 5.3 Update premium membership page
  - Update all pricing to SAR
  - Update subscription costs to SAR
  - Update `frontend/src/components/Shop/Premium.jsx`
  - _Requirements: 8.2, 8.3_

- [ ] 5.4 Update terms and conditions page
  - Replace all UAE legal references with Saudi regulations
  - Update commission tables to SAR
  - Update logistics costs to SAR
  - Update advertising costs to SAR
  - Update contact information
  - Update `frontend/src/components/Shop/Terms.jsx`
  - _Requirements: 6.5, 7.3, 7.4, 8.1, 8.2, 8.3, 8.4_

- [ ] 5.5 Update product display components
  - Integrate currency utility for price display
  - Ensure all prices show SAR
  - Update `frontend/src/components/Products/ProductDetails.jsx`
  - Update `frontend/src/components/Route/ProductCard/ProductCard.jsx`
  - _Requirements: 1.1, 1.3_

- [ ] 5.6 Update checkout and payment components
  - Update currency display to SAR
  - Update shipping cost display to SAR
  - Update `frontend/src/components/Checkout/Checkout.jsx`
  - Update `frontend/src/components/Payment/Payment.jsx`
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 5.7 Update dashboard components
  - Update all monetary displays to SAR
  - Update `frontend/src/components/Shop/DashboardHero.jsx`
  - Update admin dashboard components
  - _Requirements: 1.1, 1.3_

- [ ] 6. Update static data files
- [ ] 6.1 Update data.js with Saudi context
  - Update any hardcoded UAE references
  - Update currency symbols
  - Update `frontend/src/static/data.js`
  - _Requirements: 7.2_

- [ ] 7. Checkpoint - Verify localization completeness
  - Ensure all tests pass, ask the user if questions arise.


## Phase 2: Feature Completion

- [ ] 8. Implement search and filter system
- [ ] 8.1 Create search service backend
  - Create `backend/services/searchService.js` with search logic
  - Implement text search across product name, description, tags
  - Implement category filtering
  - Implement pagination for search results
  - _Requirements: 11.1, 11.2, 11.3_

- [ ] 8.2 Create search API endpoints
  - Add POST `/api/v2/product/search` endpoint
  - Add GET `/api/v2/product/suggestions` endpoint
  - Update `backend/controller/product.js`
  - _Requirements: 11.1, 11.2, 11.3_

- [ ] 8.3 Create filter service backend
  - Add price range filtering logic
  - Add rating filtering logic
  - Add multi-filter combination logic
  - Update `backend/services/searchService.js`
  - _Requirements: 12.1, 12.2, 12.3, 12.4_

- [ ] 8.4 Create sort functionality
  - Add sort by price (ascending/descending)
  - Add sort by popularity (total sales)
  - Add sort by rating
  - Add sort by newest
  - Update `backend/services/searchService.js`
  - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5_

- [ ] 8.5 Create search UI component
  - Create `frontend/src/components/Search/SearchBar.jsx`
  - Add search input with autocomplete
  - Add search suggestions dropdown
  - Integrate with search API
  - _Requirements: 11.1, 11.4, 11.5_

- [ ] 8.6 Create filter UI component
  - Create `frontend/src/components/Products/ProductFilter.jsx`
  - Add price range slider
  - Add category checkboxes
  - Add rating filter
  - Add filter clear functionality
  - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5_

- [ ] 8.7 Create sort UI component
  - Create `frontend/src/components/Products/ProductSort.jsx`
  - Add sort dropdown with all options
  - Integrate with product listing
  - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5_

- [ ] 8.8 Integrate search, filter, and sort in products page
  - Update `frontend/src/pages/ProductsPage.jsx`
  - Connect all components with Redux state
  - Add loading states and error handling
  - _Requirements: 11.1, 12.1, 13.1_


- [ ] 9. Implement review and rating system
- [ ] 9.1 Create review database model
  - Create `backend/model/review.js` with schema
  - Add indexes for efficient queries
  - Add validation rules
  - _Requirements: 14.2, 14.3_

- [ ] 9.2 Create review service
  - Create `backend/services/reviewService.js`
  - Implement createReview with purchase verification
  - Implement getProductReviews with pagination
  - Implement updateProductRating calculation
  - Implement markHelpful functionality
  - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5_

- [ ] 9.3 Create review API endpoints
  - Add POST `/api/v2/review/create` endpoint
  - Add GET `/api/v2/review/product/:id` endpoint
  - Add PUT `/api/v2/review/helpful/:id` endpoint
  - Add PUT `/api/v2/review/update/:id` endpoint
  - Add DELETE `/api/v2/review/delete/:id` endpoint
  - Create `backend/controller/review.js`
  - _Requirements: 14.1, 14.2, 14.4, 14.5_

- [ ] 9.4 Update product model to include ratings
  - Add `averageRating` field
  - Add `totalReviews` field
  - Update `backend/model/product.js`
  - _Requirements: 14.4_

- [ ] 9.5 Create review submission UI component
  - Create `frontend/src/components/Products/ReviewForm.jsx`
  - Add star rating selector
  - Add comment textarea
  - Add image upload for review
  - Add form validation
  - _Requirements: 14.2_

- [ ] 9.6 Create review display UI component
  - Create `frontend/src/components/Products/ReviewList.jsx`
  - Display reviews with ratings, comments, dates
  - Add helpful button functionality
  - Add pagination
  - _Requirements: 14.4_

- [ ] 9.7 Integrate reviews in product details page
  - Update `frontend/src/pages/ProductDetailsPage.jsx`
  - Add review form for verified purchases
  - Add review list display
  - Add average rating display
  - _Requirements: 14.1, 14.4_

- [ ] 9.8 Create Redux actions and reducers for reviews
  - Create `frontend/src/redux/actions/review.js`
  - Create `frontend/src/redux/reducers/review.js`
  - Update Redux store
  - _Requirements: 14.1, 14.2, 14.4_


- [ ] 10. Implement wishlist system
- [ ] 10.1 Create wishlist database model
  - Create `backend/model/wishlist.js` with schema
  - Add indexes for user queries
  - _Requirements: 15.1, 15.2_

- [ ] 10.2 Create wishlist service
  - Create `backend/services/wishlistService.js`
  - Implement addToWishlist
  - Implement removeFromWishlist
  - Implement getWishlist with product details
  - Implement moveToCart
  - _Requirements: 15.1, 15.2, 15.3, 15.5_

- [ ] 10.3 Create wishlist API endpoints
  - Add POST `/api/v2/wishlist/add` endpoint
  - Add DELETE `/api/v2/wishlist/remove/:productId` endpoint
  - Add GET `/api/v2/wishlist` endpoint
  - Add POST `/api/v2/wishlist/move-to-cart/:productId` endpoint
  - Create `backend/controller/wishlist.js`
  - _Requirements: 15.1, 15.2, 15.3, 15.5_

- [ ] 10.4 Create wishlist UI component
  - Create `frontend/src/components/Wishlist/WishlistPage.jsx`
  - Display wishlist items with current prices
  - Add remove button
  - Add move to cart button
  - Show stock availability
  - _Requirements: 15.2, 15.3, 15.4, 15.5_

- [ ] 10.5 Add wishlist button to product cards
  - Update `frontend/src/components/Route/ProductCard/ProductCard.jsx`
  - Add heart icon button
  - Toggle wishlist state
  - _Requirements: 15.1_

- [ ] 10.6 Create Redux actions and reducers for wishlist
  - Create `frontend/src/redux/actions/wishlist.js` (update existing)
  - Update `frontend/src/redux/reducers/wishlist.js` (update existing)
  - _Requirements: 15.1, 15.2, 15.3_

- [ ] 11. Checkpoint - Verify search, reviews, and wishlist
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 12. Implement notification system
- [ ] 12.1 Create notification database model
  - Create `backend/model/notification.js` with schema
  - Add indexes for recipient queries
  - Add TTL index for auto-deletion
  - _Requirements: 16.1, 16.2, 16.3_

- [ ] 12.2 Create notification service
  - Create `backend/services/notificationService.js`
  - Implement createNotification
  - Implement sendEmail integration
  - Implement getNotifications with pagination
  - Implement markAsRead
  - Implement sendBulkNotification
  - _Requirements: 16.1, 16.2, 16.3, 16.4, 16.5_

- [ ] 12.3 Create notification API endpoints
  - Add GET `/api/v2/notification/list` endpoint
  - Add PUT `/api/v2/notification/read/:id` endpoint
  - Add PUT `/api/v2/notification/read-all` endpoint
  - Add DELETE `/api/v2/notification/delete/:id` endpoint
  - Create `backend/controller/notification.js`
  - _Requirements: 16.5_

- [ ] 12.4 Integrate notifications with order events
  - Add notification triggers in order controller
  - Trigger on order placed, shipped, delivered, cancelled
  - Update `backend/controller/order.js`
  - _Requirements: 16.1_

- [ ] 12.5 Integrate notifications with messaging
  - Add notification trigger when message received
  - Update `backend/controller/message.js`
  - _Requirements: 16.2_

- [ ] 12.6 Create notification UI component
  - Create `frontend/src/components/Layout/NotificationDropdown.jsx`
  - Display notification list
  - Add mark as read functionality
  - Add notification badge with unread count
  - _Requirements: 16.5_

- [ ] 12.7 Integrate notifications in header
  - Update `frontend/src/components/Layout/Header.jsx`
  - Add notification bell icon
  - Add dropdown for notifications
  - _Requirements: 16.4, 16.5_

- [ ] 12.8 Create Redux actions and reducers for notifications
  - Create `frontend/src/redux/actions/notification.js`
  - Create `frontend/src/redux/reducers/notification.js`
  - Update Redux store
  - _Requirements: 16.1, 16.5_


- [ ] 13. Implement analytics dashboard
- [ ] 13.1 Create analytics database model
  - Create `backend/model/analytics.js` with schema
  - Add indexes for shop and date queries
  - _Requirements: 17.1, 17.2_

- [ ] 13.2 Create analytics service
  - Create `backend/services/analyticsService.js`
  - Implement getSellerDashboard with metrics calculation
  - Implement getProductPerformance
  - Implement getAdminDashboard
  - Implement exportReport (CSV/PDF generation)
  - _Requirements: 17.1, 17.2, 17.3, 17.4, 17.5_

- [ ] 13.3 Create analytics API endpoints
  - Add GET `/api/v2/analytics/seller/:id` endpoint
  - Add GET `/api/v2/analytics/product/:id` endpoint
  - Add GET `/api/v2/analytics/admin` endpoint
  - Add GET `/api/v2/analytics/export` endpoint
  - Create `backend/controller/analytics.js`
  - _Requirements: 17.1, 17.2, 17.3, 17.5_

- [ ] 13.4 Create analytics aggregation job
  - Create daily aggregation script
  - Calculate daily metrics for each shop
  - Store in analytics collection
  - Create `backend/jobs/analyticsAggregation.js`
  - _Requirements: 17.1, 17.2_

- [ ] 13.5 Create seller analytics dashboard UI
  - Create `frontend/src/components/Shop/AnalyticsDashboard.jsx`
  - Display total sales, revenue, orders
  - Add sales trend chart (using Chart.js or Recharts)
  - Display top products table
  - Add date range selector
  - _Requirements: 17.1, 17.2, 17.3_

- [ ] 13.6 Create admin analytics dashboard UI
  - Create `frontend/src/components/Admin/AnalyticsDashboard.jsx`
  - Display platform-wide metrics
  - Add charts for trends
  - Display top sellers and products
  - _Requirements: 17.1, 17.2, 17.4_

- [ ] 13.7 Add export functionality
  - Add export button to analytics dashboard
  - Implement CSV download
  - Implement PDF download
  - _Requirements: 17.5_


- [ ] 14. Implement inventory management
- [ ] 14.1 Create inventory service
  - Create `backend/services/inventoryService.js`
  - Implement updateStock (add/subtract)
  - Implement checkStock validation
  - Implement getLowStockProducts
  - Implement reserveStock for pending orders
  - Implement releaseStock for cancelled orders
  - _Requirements: 18.1, 18.2, 18.3, 18.4_

- [ ] 14.2 Update product model for inventory tracking
  - Add `reservedStock` field
  - Add `lowStockThreshold` field
  - Update `backend/model/product.js`
  - _Requirements: 18.1, 18.3_

- [ ] 14.3 Integrate inventory with order placement
  - Add stock reservation on order creation
  - Add stock deduction on order completion
  - Add stock release on order cancellation
  - Update `backend/controller/order.js`
  - _Requirements: 18.2, 18.4_

- [ ] 14.4 Create low stock notification trigger
  - Check stock levels after each update
  - Create notification when below threshold
  - Integrate with notification service
  - Update `backend/services/inventoryService.js`
  - _Requirements: 18.3, 18.5_

- [ ] 14.5 Create inventory management UI
  - Create `frontend/src/components/Shop/InventoryManagement.jsx`
  - Display products with stock levels
  - Add low stock indicators
  - Add restock functionality
  - Add stock history view
  - _Requirements: 18.1, 18.3, 18.5_

- [ ] 14.6 Add out of stock handling in product display
  - Update product cards to show "Out of Stock"
  - Disable add to cart button when out of stock
  - Update `frontend/src/components/Route/ProductCard/ProductCard.jsx`
  - _Requirements: 18.4_


- [ ] 15. Implement promotion and discount system
- [ ] 15.1 Create promotion database model
  - Create `backend/model/promotion.js` with schema
  - Add validation for dates and limits
  - _Requirements: 19.1, 19.2_

- [ ] 15.2 Create promotion service
  - Create `backend/services/promotionService.js`
  - Implement createPromotion
  - Implement validatePromotion (check dates, limits)
  - Implement applyPromotion (calculate discount)
  - Implement getActivePromotions
  - _Requirements: 19.1, 19.2, 19.3, 19.4_

- [ ] 15.3 Create promotion API endpoints
  - Add POST `/api/v2/promotion/create` endpoint
  - Add GET `/api/v2/promotion/list` endpoint
  - Add PUT `/api/v2/promotion/update/:id` endpoint
  - Add DELETE `/api/v2/promotion/delete/:id` endpoint
  - Add GET `/api/v2/promotion/active` endpoint
  - Create `backend/controller/promotion.js`
  - _Requirements: 19.1, 19.2, 19.5_

- [ ] 15.4 Integrate promotions with checkout
  - Add promotion validation in checkout
  - Calculate discounted prices
  - Update order total with discount
  - Update `backend/controller/order.js`
  - _Requirements: 19.3, 19.4_

- [ ] 15.5 Create promotion management UI
  - Create `frontend/src/components/Shop/PromotionManagement.jsx`
  - Add create promotion form
  - Display active and scheduled promotions
  - Add edit and delete functionality
  - Show promotion performance stats
  - _Requirements: 19.1, 19.2, 19.5_

- [ ] 15.6 Display promotions on product pages
  - Show discount badge on products
  - Display original and discounted prices
  - Show promotion end date
  - Update `frontend/src/components/Products/ProductDetails.jsx`
  - _Requirements: 19.3_

- [ ] 16. Checkpoint - Verify notifications, analytics, inventory, and promotions
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 17. Implement product variants system
- [ ] 17.1 Update product model for variants
  - Add `variants` array field with options
  - Add validation for variant structure
  - Update `backend/model/product.js`
  - _Requirements: 20.1, 20.2_

- [ ] 17.2 Update product creation to support variants
  - Modify create product endpoint to accept variants
  - Add variant validation logic
  - Update `backend/controller/product.js`
  - _Requirements: 20.1, 20.2_

- [ ] 17.3 Create variant selection UI
  - Create `frontend/src/components/Products/VariantSelector.jsx`
  - Display variant options (size, color, etc.)
  - Update price based on selection
  - Show stock availability per variant
  - _Requirements: 20.3, 20.4, 20.5_

- [ ] 17.4 Integrate variants in product details page
  - Add variant selector component
  - Update add to cart with selected variant
  - Update `frontend/src/pages/ProductDetailsPage.jsx`
  - _Requirements: 20.3, 20.4_

- [ ] 17.5 Update inventory management for variants
  - Track stock per variant
  - Update inventory service to handle variants
  - Update `backend/services/inventoryService.js`
  - _Requirements: 20.2, 20.5_

- [ ] 18. Implement admin moderation features
- [ ] 18.1 Create seller approval workflow
  - Add `approved` field to Shop model
  - Add `approvalStatus` enum (pending, approved, rejected)
  - Update `backend/model/shop.js`
  - _Requirements: 22.1_

- [ ] 18.2 Create admin seller review endpoints
  - Add GET `/api/v2/admin/sellers/pending` endpoint
  - Add PUT `/api/v2/admin/sellers/approve/:id` endpoint
  - Add PUT `/api/v2/admin/sellers/reject/:id` endpoint
  - Update `backend/controller/shop.js`
  - _Requirements: 22.2, 22.3_

- [ ] 18.3 Create admin seller review UI
  - Create `frontend/src/components/Admin/SellerApproval.jsx`
  - Display pending seller applications
  - Show submitted documents
  - Add approve/reject buttons
  - _Requirements: 22.2, 22.3_

- [ ] 18.4 Create product moderation endpoints
  - Add PUT `/api/v2/admin/product/flag/:id` endpoint
  - Add DELETE `/api/v2/admin/product/remove/:id` endpoint
  - Update `backend/controller/product.js`
  - _Requirements: 22.4_

- [ ] 18.5 Create moderation logging
  - Create `backend/model/moderationLog.js`
  - Log all moderation actions with reason
  - _Requirements: 22.5_


- [ ] 19. Implement product comparison feature
- [ ] 19.1 Create comparison database model
  - Create `backend/model/comparison.js` with schema
  - Add 4-product limit validation
  - Add TTL for auto-deletion
  - _Requirements: 23.1, 23.4_

- [ ] 19.2 Create comparison API endpoints
  - Add POST `/api/v2/comparison/add` endpoint
  - Add DELETE `/api/v2/comparison/remove/:productId` endpoint
  - Add GET `/api/v2/comparison` endpoint
  - Create `backend/controller/comparison.js`
  - _Requirements: 23.1, 23.5_

- [ ] 19.3 Create comparison UI component
  - Create `frontend/src/components/Products/ProductComparison.jsx`
  - Display products in side-by-side table
  - Highlight key differences
  - Add remove product functionality
  - _Requirements: 23.2, 23.3, 23.5_

- [ ] 19.4 Add compare button to product cards
  - Add compare checkbox to product cards
  - Show comparison bar when products selected
  - Update `frontend/src/components/Route/ProductCard/ProductCard.jsx`
  - _Requirements: 23.1_

- [ ] 20. Implement order tracking enhancement
- [ ] 20.1 Update order model for tracking
  - Add `trackingNumber` field
  - Add `trackingUrl` field
  - Add `shipmentStatus` field
  - Update `backend/model/order.js`
  - _Requirements: 24.1, 24.2_

- [ ] 20.2 Create tracking update endpoint
  - Add PUT `/api/v2/order/tracking/:id` endpoint
  - Update order with tracking information
  - Trigger notification on status update
  - Update `backend/controller/order.js`
  - _Requirements: 24.1, 24.3_

- [ ] 20.3 Enhance order tracking page UI
  - Update `frontend/src/pages/TrackOrderPage.jsx`
  - Display tracking number and status
  - Show estimated delivery date
  - Add shipment timeline visualization
  - _Requirements: 24.2, 24.4, 24.5_


- [ ] 21. Implement returns and refunds system
- [ ] 21.1 Create return database model
  - Create `backend/model/return.js` with schema
  - Add return reasons enum
  - Add return status tracking
  - _Requirements: 25.1, 25.2_

- [ ] 21.2 Create return service
  - Create `backend/services/returnService.js`
  - Implement createReturnRequest
  - Implement validateReturnEligibility (check time window)
  - Implement approveReturn
  - Implement processRefund
  - _Requirements: 25.1, 25.2, 25.3, 25.5_

- [ ] 21.3 Create return API endpoints
  - Add POST `/api/v2/return/create` endpoint
  - Add GET `/api/v2/return/list` endpoint
  - Add PUT `/api/v2/return/approve/:id` endpoint (seller)
  - Add PUT `/api/v2/return/reject/:id` endpoint (seller)
  - Create `backend/controller/return.js`
  - _Requirements: 25.2, 25.3_

- [ ] 21.4 Create return request UI
  - Create `frontend/src/components/Profile/ReturnRequest.jsx`
  - Add return reason selector
  - Add description textarea
  - Add image upload for proof
  - _Requirements: 25.2_

- [ ] 21.5 Create seller return management UI
  - Create `frontend/src/components/Shop/ReturnManagement.jsx`
  - Display pending return requests
  - Add approve/reject buttons
  - Show return details
  - _Requirements: 25.3_

- [ ] 21.6 Integrate refund processing
  - Connect with payment gateway for refunds
  - Update order status after refund
  - Send refund confirmation notification
  - Update `backend/services/returnService.js`
  - _Requirements: 25.5_

- [ ] 22. Implement enhanced messaging system
- [ ] 22.1 Update message model
  - Add `conversationStatus` field (open, closed)
  - Add `priority` field
  - Update `backend/model/messages.js`
  - _Requirements: 26.4, 26.5_

- [ ] 22.2 Enhance messaging endpoints
  - Add conversation status update endpoint
  - Add message search endpoint
  - Update `backend/controller/message.js`
  - _Requirements: 26.4, 26.5_

- [ ] 22.3 Enhance messaging UI
  - Update `frontend/src/pages/UserInbox.jsx`
  - Add conversation status indicator
  - Add mark as resolved button
  - Add message search
  - _Requirements: 26.4, 26.5_

- [ ] 22.4 Integrate messaging notifications
  - Trigger notification on new message
  - Trigger email notification
  - Update `backend/controller/message.js`
  - _Requirements: 26.1, 26.2, 26.3_


- [ ] 23. Implement order history and reorder
- [ ] 23.1 Create order history filtering
  - Add date range filter to order list endpoint
  - Add status filter to order list endpoint
  - Update `backend/controller/order.js`
  - _Requirements: 27.1, 27.5_

- [ ] 23.2 Create reorder functionality
  - Add POST `/api/v2/order/reorder/:id` endpoint
  - Copy items from previous order to cart
  - Validate product availability
  - Update `backend/controller/order.js`
  - _Requirements: 27.3_

- [ ] 23.3 Create invoice generation
  - Add GET `/api/v2/order/invoice/:id` endpoint
  - Generate PDF invoice with order details
  - Use PDF library (e.g., pdfkit)
  - Update `backend/controller/order.js`
  - _Requirements: 27.4_

- [ ] 23.4 Enhance order history UI
  - Update `frontend/src/components/Profile/ProfileContent.jsx`
  - Add date range filter
  - Add status filter
  - Add reorder button
  - Add download invoice button
  - _Requirements: 27.1, 27.2, 27.3, 27.4, 27.5_

- [ ] 24. Implement security enhancements
- [ ] 24.1 Implement password strength validation
  - Add password strength checker utility
  - Require minimum 8 characters, uppercase, lowercase, number, special char
  - Update user and shop registration
  - Update `backend/controller/user.js` and `backend/controller/shop.js`
  - _Requirements: 28.1_

- [ ] 24.2 Implement rate limiting
  - Add rate limiting middleware using express-rate-limit
  - Apply to login endpoints
  - Apply to sensitive endpoints
  - Create `backend/middleware/rateLimit.js`
  - _Requirements: 28.2_

- [ ] 24.3 Enhance data encryption
  - Verify SSL/TLS configuration
  - Add encryption for sensitive fields in database
  - Use crypto module for additional encryption
  - _Requirements: 28.3, 28.4_

- [ ] 24.4 Implement security logging
  - Create security event logger
  - Log failed login attempts
  - Log suspicious activities
  - Create `backend/utils/securityLogger.js`
  - _Requirements: 28.5_


- [ ] 25. Implement product recommendations
- [ ] 25.1 Create recommendation service
  - Create `backend/services/recommendationService.js`
  - Implement getRelatedProducts (same category)
  - Implement getRecommendedProducts (based on browsing history)
  - Implement getComplementaryProducts (frequently bought together)
  - Implement getTrendingProducts
  - _Requirements: 29.1, 29.2, 29.3, 29.4_

- [ ] 25.2 Create recommendation API endpoints
  - Add GET `/api/v2/recommendation/related/:productId` endpoint
  - Add GET `/api/v2/recommendation/for-you` endpoint
  - Add GET `/api/v2/recommendation/trending` endpoint
  - Create `backend/controller/recommendation.js`
  - _Requirements: 29.1, 29.2, 29.4_

- [ ] 25.3 Create recommendation UI components
  - Create `frontend/src/components/Products/RelatedProducts.jsx`
  - Create `frontend/src/components/Products/RecommendedProducts.jsx`
  - Display product cards in carousel
  - _Requirements: 29.1, 29.2, 29.5_

- [ ] 25.4 Integrate recommendations in product page
  - Add related products section
  - Add complementary products section
  - Update `frontend/src/pages/ProductDetailsPage.jsx`
  - _Requirements: 29.1, 29.3_

- [ ] 25.5 Integrate recommendations in homepage
  - Add recommended for you section
  - Add trending products section
  - Update `frontend/src/pages/HomePage.jsx`
  - _Requirements: 29.2, 29.4_

- [ ] 26. Implement bulk pricing and quantity discounts
- [ ] 26.1 Update product model for tier pricing
  - Add `pricingTiers` array field
  - Add validation for tier structure
  - Update `backend/model/product.js`
  - _Requirements: 30.1_

- [ ] 26.2 Create tier pricing calculation service
  - Create `backend/services/pricingService.js`
  - Implement calculateTierPrice
  - Implement getTierForQuantity
  - _Requirements: 30.2, 30.4_

- [ ] 26.3 Integrate tier pricing in cart
  - Calculate tier pricing when quantity changes
  - Update cart total with tier pricing
  - Update `backend/controller/order.js`
  - _Requirements: 30.2, 30.4_

- [ ] 26.4 Display tier pricing on product page
  - Create `frontend/src/components/Products/TierPricing.jsx`
  - Show pricing tiers table
  - Highlight applicable tier based on quantity
  - _Requirements: 30.3_

- [ ] 26.5 Update cart UI for tier pricing
  - Show tier discount applied
  - Display savings amount
  - Update `frontend/src/components/cart/Cart.jsx`
  - _Requirements: 30.2, 30.4_

- [ ] 27. Implement admin platform settings
- [ ] 27.1 Create settings database model
  - Create `backend/model/settings.js` with schema
  - Add commission rates by category
  - Add minimum order value
  - Add shipping fees
  - Add VAT rate
  - _Requirements: 21.1, 21.2, 21.4_

- [ ] 27.2 Create settings API endpoints
  - Add GET `/api/v2/admin/settings` endpoint
  - Add PUT `/api/v2/admin/settings` endpoint
  - Create `backend/controller/settings.js`
  - _Requirements: 21.1, 21.2, 21.3, 21.4, 21.5_

- [ ] 27.3 Create admin settings UI
  - Create `frontend/src/components/Admin/PlatformSettings.jsx`
  - Add commission rate inputs by category
  - Add minimum order value input
  - Add shipping fee configuration
  - Add VAT rate input
  - Add payment method toggles
  - _Requirements: 21.1, 21.2, 21.3, 21.4_

- [ ] 27.4 Integrate settings in order processing
  - Apply commission rates from settings
  - Apply VAT from settings
  - Validate minimum order value
  - Update `backend/controller/order.js`
  - _Requirements: 21.1, 21.4, 21.5_

- [ ] 28. Implement video product preview system
- [ ] 28.1 Install video handling dependencies
  - Install `react-player` for frontend video playback
  - Configure Cloudinary video transformation settings
  - Update `package.json` files
  - _Requirements: 31.1, 31.3_

- [ ] 28.2 Update product model for video support
  - Replace `images` field with `media` array supporting both images and videos
  - Add video-specific fields (duration, qualities, thumbnail)
  - Add `videoViews` tracking field
  - Update `backend/model/product.js`
  - _Requirements: 31.1, 31.2, 32.5_

- [ ] 28.3 Create video service
  - Create `backend/services/videoService.js`
  - Implement uploadVideo with Cloudinary
  - Implement optimizeVideo for multiple qualities
  - Implement generateThumbnail
  - Implement getVideoMetadata
  - Implement deleteVideo
  - _Requirements: 31.2, 31.5, 32.1_

- [ ] 28.4 Update product controller for video uploads
  - Modify create/update product endpoints to handle video files
  - Add video duration validation (max 60 seconds)
  - Add video processing after upload
  - Update `backend/controller/product.js`
  - _Requirements: 31.1, 31.2_

- [ ] 28.5 Create video player component
  - Create `frontend/src/components/Products/VideoPlayer.jsx`
  - Implement play/pause controls
  - Implement volume control
  - Implement quality selector for adaptive streaming
  - Add fallback to thumbnail on error
  - Track video views
  - _Requirements: 31.3, 31.4, 31.5, 32.1, 32.5_

- [ ] 28.6 Update product upload form for videos
  - Add video file upload input
  - Add video preview before upload
  - Show upload progress
  - Validate video duration and size
  - Update `frontend/src/components/Shop/CreateProduct.jsx`
  - _Requirements: 31.1, 31.2_

- [ ] 28.7 Integrate video player in product display
  - Replace static image display with video player
  - Add thumbnail preloading
  - Implement lazy loading for videos
  - Update `frontend/src/components/Products/ProductDetails.jsx`
  - Update `frontend/src/components/Route/ProductCard/ProductCard.jsx`
  - _Requirements: 31.3, 32.3, 32.4_

- [ ] 28.8 Implement adaptive streaming
  - Configure Cloudinary for HLS/DASH streaming
  - Implement automatic quality adjustment based on network
  - Add quality indicators in player
  - Update `frontend/src/components/Products/VideoPlayer.jsx`
  - _Requirements: 32.1, 32.2_

- [ ] 29. Final checkpoint - Complete system testing
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 30. Deployment preparation
- [ ] 30.1 Update environment variables
  - Add Saudi-specific environment variables
  - Update API URLs
  - Update payment gateway credentials for SAR
  - _Requirements: 9.1, 9.2, 9.3_

- [ ] 30.2 Database migration script
  - Create migration script for existing data
  - Update currency values from AED to SAR
  - Update field names (tradelicenseNumber → commercialRegistration)
  - Create `backend/migrations/uae-to-saudi.js`
  - _Requirements: 1.4, 3.1, 10.1, 10.2_

- [ ] 30.3 Create deployment documentation
  - Document deployment steps
  - Document environment setup
  - Document database migration process
  - Create `DEPLOYMENT.md`
  - _Requirements: All_

- [ ] 31. User acceptance testing
  - Conduct end-to-end testing of all features
  - Verify localization completeness
  - Test all new features
  - Document any issues found
  - _Requirements: All_
