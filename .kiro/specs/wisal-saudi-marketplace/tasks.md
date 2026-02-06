# Implementation Plan

This implementation plan outlines the step-by-step process for building WISAL as a complete e-commerce marketplace for Saudi Arabia using Next.js 14+ and PostgreSQL. Tasks are organized to build incrementally with regular testing checkpoints.

## Phase 1: Project Setup and Infrastructure

- [x] 1. Initialize Next.js project with TypeScript





- [x] 1.1 Create Next.js 14+ project with App Router


  - Run `npx create-next-app@latest wisal-saudi --typescript --tailwind --app --src-dir`
  - Configure TypeScript with strict mode
  - Set up ESLint and Prettier
  - _Requirements: 4.1, 30.1, 30.2_

- [x] 1.2 Set up project structure


  - Create directory structure (app, components, lib, services, actions, types, validations, utils)
  - Configure path aliases in tsconfig.json (@/, @/components, @/lib, etc.)
  - Set up environment variables template (.env.example)
  - _Requirements: 4.1, 30.1_

- [x] 1.3 Configure Tailwind CSS for RTL support


  - Install and configure tailwindcss-rtl plugin
  - Set up Arabic font (Cairo or Tajawal)
  - Configure direction utilities for Arabic/English
  - _Requirements: 2.4_

- [x] 2. Set up PostgreSQL and Prisma







- [x] 2.1 Install and configure Prisma


  - Install Prisma CLI and client
  - Initialize Prisma with PostgreSQL
  - Configure database connection in .env
  - _Requirements: 5.1, 5.2_

- [x] 2.2 Create Prisma schema - Core models


  - Define User model with enums
  - Define Address model with Saudi fields
  - Define Shop model with Saudi business fields
  - Define Product model with media and variants
  - _Requirements: 1.3, 2.1, 3.1, 3.2, 3.3, 3.4, 3.5_

- [x] 2.3 Create Prisma schema - Order and payment models


  - Define Order model with status tracking
  - Define OrderItem model
  - Define Payment model with Stripe integration
  - Define CartItem model
  - _Requirements: 1.3, 13.1, 13.2, 28.1, 28.3_

- [x] 2.4 Create Prisma schema - Feature models


  - Define Review model with verified purchase
  - Define WishlistItem model
  - Define Notification model
  - Define Promotion model
  - Define Return model
  - Define Conversation and Message models
  - Define ShopAnalytics model
  - Define PlatformSettings model
  - Define ModerationLog model
  - _Requirements: 9.1, 10.1, 11.1, 14.1, 20.1, 21.1, 22.1_

- [x] 2.5 Create Prisma schema - Media and variant models


  - Define ProductMedia model for images and videos
  - Define ProductVariant model
  - Define PricingTier model for bulk pricing
  - _Requirements: 15.1, 25.1, 26.1_

- [x] 2.6 Run initial migration


  - Generate Prisma client
  - Run database migration
  - Create seed script for initial data
  - _Requirements: 5.4_

- [x] 3. Set up authentication with NextAuth.js





- [x] 3.1 Install and configure NextAuth.js


  - Install next-auth
  - Create auth configuration file
  - Set up JWT strategy
  - Configure session handling
  - _Requirements: 23.1, 23.4_

- [x] 3.2 Create authentication API routes


  - Create /api/auth/[...nextauth]/route.ts
  - Implement credentials provider for users
  - Implement credentials provider for shops
  - Add password hashing with bcrypt
  - _Requirements: 23.1, 23.4_

- [x] 3.3 Create authentication utilities


  - Create getServerSession helper
  - Create requireAuth middleware
  - Create role-based authorization helpers
  - _Requirements: 23.1_

- [x] 4. Set up external services





- [x] 4.1 Configure Stripe for payments


  - Install Stripe SDK
  - Create Stripe client configuration
  - Set up webhook endpoint for payment events
  - Configure SAR currency support
  - _Requirements: 1.2, 20.5_

- [x] 4.2 Configure Cloudinary for media


  - Install Cloudinary SDK
  - Create Cloudinary client configuration
  - Set up video transformation presets
  - Configure upload folders structure
  - _Requirements: 26.2, 27.1_

- [x] 4.3 Configure email service (Resend)


  - Install Resend SDK
  - Create email client configuration
  - Create email templates (order confirmation, seller approval, etc.)
  - Set up Saudi Arabian sender information
  - _Requirements: 2.3, 17.3, 29.4_

- [x] 4.4 Set up Redis for caching


  - Install Redis client (ioredis)
  - Create Redis client configuration
  - Implement caching utilities
  - _Requirements: Performance optimization_

- [x] 5. Checkpoint - Verify infrastructure setup




  - Ensure all tests pass, ask the user if questions arise.


## Phase 2: Core Business Logic and Services

- [x] 6. Create validation schemas with Zod





- [x] 6.1 Create user and address validation schemas


  - Create user registration schema
  - Create address schema with Saudi fields
  - Create login schema
  - _Requirements: 3.2, 3.3, 30.4_

- [x] 6.2 Create shop validation schemas


  - Create shop registration schema with Saudi business fields
  - Validate Commercial Registration (10 digits)
  - Validate Saudi IBAN (SA + 22 digits)
  - Validate VAT number format
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 30.4_

- [x] 6.3 Create product validation schemas


  - Create product creation schema
  - Create product update schema
  - Create variant schema
  - Create pricing tier schema
  - _Requirements: 15.1, 25.1, 30.4_

- [x] 6.4 Create order validation schemas


  - Create order creation schema
  - Create order item schema
  - Validate decimal precision for prices
  - _Requirements: 1.3, 30.4_

- [x] 7. Implement utility functions





- [x] 7.1 Create currency utilities


  - Create formatCurrency function for SAR
  - Create currency conversion utilities
  - Support both Arabic and English number formatting
  - _Requirements: 1.1, 1.4, 1.5_

- [x] 7.2 Create date and time utilities


  - Create date formatting for Saudi timezone (UTC+3)
  - Create relative time utilities (Arabic/English)
  - Create date range utilities for analytics
  - _Requirements: 2.5_

- [x] 7.3 Create validation utilities


  - Create Saudi phone number validator (+966)
  - Create IBAN validator
  - Create Commercial Registration validator
  - _Requirements: 3.1, 3.2, 3.3_

- [x] 8. Implement Product Service





- [x] 8.1 Create ProductService class


  - Implement createProduct method
  - Implement updateProduct method
  - Implement deleteProduct method
  - Implement getProduct method with caching
  - _Requirements: 4.5, 15.1_

- [x] 8.2 Implement product search functionality

  - Create searchProducts method with full-text search
  - Implement category filtering
  - Implement price range filtering
  - Implement rating filtering
  - Implement sorting (price, popularity, rating, newest)
  - _Requirements: 6.1, 6.2, 6.3, 7.1, 7.2, 7.3, 7.4, 8.1, 8.2, 8.3, 8.4, 8.5_

- [x] 8.3 Implement product variant management

  - Create addVariant method
  - Create updateVariant method
  - Create deleteVariant method
  - Validate variant stock independently
  - _Requirements: 15.1, 15.2, 15.3, 15.4, 15.5_

- [-] 9. Implement Inventory Service


- [x] 9.1 Create InventoryService class


  - Implement checkStock method
  - Implement reserveStock method with transaction
  - Implement releaseStock method with transaction
  - Implement updateStock method with row locking
  - _Requirements: 13.1, 13.2, 13.5, 28.1, 28.2, 28.3_

- [x] 9.2 Implement low stock monitoring


  - Create checkLowStock method
  - Create notification trigger for low stock
  - Implement out-of-stock status update
  - _Requirements: 13.3, 13.4_

- [x] 9.3 Implement stock history tracking



  - Create stock movement log
  - Track stock changes with reasons
  - Implement stock audit trail
  - _Requirements: 13.1_

- [x] 10. Implement Order Service





- [x] 10.1 Create OrderService class


  - Implement createOrder method with transaction
  - Validate stock availability before order creation
  - Reserve stock atomically
  - Create order items
  - Clear cart after order creation
  - _Requirements: 13.2, 28.1, 28.3_

- [x] 10.2 Implement payment confirmation


  - Create confirmPayment method with transaction
  - Update order status to CONFIRMED
  - Deduct reserved stock
  - Increment sold count
  - Create payment record
  - Create order confirmation notification
  - _Requirements: 1.2, 13.2, 28.3, 28.4_

- [x] 10.3 Implement order cancellation


  - Create cancelOrder method with transaction
  - Release reserved stock
  - Update order status to CANCELLED
  - Process refund if payment was made
  - Create cancellation notification
  - _Requirements: 13.5, 20.5, 28.3_


- [x] 10.4 Implement order tracking

  - Create updateTracking method
  - Update shipment status
  - Create tracking notification
  - Update estimated delivery date
  - _Requirements: 19.1, 19.2, 19.3, 19.4, 19.5_

- [x] 11. Implement Video Service




- [x] 11.1 Create VideoService class


  - Implement uploadProductVideo method
  - Validate video duration (max 60 seconds)
  - Upload to Cloudinary with transformations
  - Generate thumbnail from video
  - Generate multiple quality versions (720p, 480p, 360p)
  - _Requirements: 26.1, 26.2, 26.3, 27.1, 27.2_

- [x] 11.2 Implement video management


  - Create deleteVideo method
  - Create updateVideoMetadata method
  - Implement video view tracking
  - _Requirements: 26.5, 27.5_

- [x] 12. Implement Notification Service





- [x] 12.1 Create NotificationService class


  - Implement createNotification method
  - Implement sendEmail method
  - Implement markAsRead method
  - Implement getNotifications method with pagination
  - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_

- [x] 12.2 Implement notification triggers


  - Create order status change notifications
  - Create message received notifications
  - Create low stock notifications
  - Create wishlist price drop notifications
  - _Requirements: 11.1, 11.2, 11.3_

- [x] 13. Checkpoint - Verify core services




  - Ensure all tests pass, ask the user if questions arise.


## Phase 3: Server Actions and API Routes

- [x] 14. Create product server actions





- [x] 14.1 Create product CRUD actions


  - Create createProduct server action
  - Create updateProduct server action
  - Create deleteProduct server action
  - Implement revalidatePath for product pages
  - _Requirements: 4.3, 4.4_

- [x] 14.2 Create product search actions


  - Create searchProducts server action
  - Create getProductsByCategory server action
  - Create getProductDetails server action with ISR
  - _Requirements: 4.4, 4.5, 6.1, 6.2_

- [x] 14.3 Create product media actions


  - Create uploadProductImage server action
  - Create uploadProductVideo server action
  - Create deleteProductMedia server action
  - _Requirements: 26.1, 26.2_

- [x] 15. Create order server actions





- [x] 15.1 Create order management actions


  - Create createOrder server action with transaction
  - Create cancelOrder server action
  - Create updateOrderTracking server action
  - _Requirements: 13.2, 13.5, 19.2, 28.3_

- [x] 15.2 Create cart actions


  - Create addToCart server action
  - Create updateCartItem server action
  - Create removeFromCart server action
  - Create clearCart server action
  - _Requirements: 10.1_

- [x] 16. Create review server actions





- [x] 16.1 Create review CRUD actions


  - Create createReview server action with purchase verification
  - Create updateReview server action
  - Create deleteReview server action
  - Create markReviewHelpful server action
  - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_

- [x] 16.2 Update product rating calculation


  - Create updateProductRating utility
  - Trigger on review create/update/delete
  - Calculate average rating and total reviews
  - _Requirements: 9.4_

- [x] 17. Create wishlist server actions




- [x] 17.1 Create wishlist management actions


  - Create addToWishlist server action
  - Create removeFromWishlist server action
  - Create moveToCart server action
  - _Requirements: 10.1, 10.2, 10.3, 10.5_

- [x] 18. Create authentication actions





- [x] 18.1 Create user authentication actions


  - Create registerUser server action
  - Create loginUser server action
  - Create updateProfile server action
  - Create changePassword server action with strength validation
  - _Requirements: 23.1, 23.4_


- [x] 18.2 Create shop authentication actions


  - Create registerShop server action with Saudi validation
  - Create loginShop server action
  - Create updateShopProfile server action
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [x] 19. Create API routes




- [x] 19.1 Create Stripe webhook route

  - Create /api/webhooks/stripe/route.ts
  - Handle payment_intent.succeeded event
  - Handle payment_intent.failed event
  - Handle refund events
  - Verify webhook signature
  - _Requirements: 1.2, 20.5, 28.3_

- [x] 19.2 Create Cloudinary webhook route

  - Create /api/webhooks/cloudinary/route.ts
  - Handle video processing completion
  - Update product media with processed URLs
  - _Requirements: 26.2, 27.1_


- [x] 19.3 Create public API routes

  - Create /api/products/route.ts for external access
  - Create /api/categories/route.ts
  - Implement rate limiting
  - _Requirements: 23.2_

- [x] 20. Checkpoint - Verify actions and API routes




  - Ensure all tests pass, ask the user if questions arise.


## Phase 4: UI Components and Pages

- [x] 21. Create reusable UI components






- [x] 21.1 Create base UI components

  - Create Button component with loading states
  - Create Input component with validation
  - Create Select component
  - Create Textarea component
  - Create Modal component
  - Create Toast notification component
  - _Requirements: 4.1_


- [x] 21.2 Create form components

  - Create FormField component with error display
  - Create FormLabel component (RTL support)
  - Create FormError component
  - Create FormSuccess component
  - _Requirements: 2.4, 30.3_

- [x] 21.3 Create layout components


  - Create Header component with navigation
  - Create Footer component
  - Create Sidebar component
  - Create Container component
  - _Requirements: 2.4_

- [x] 21.4 Create loading and error components


  - Create LoadingSpinner component
  - Create LoadingSkeleton component
  - Create ErrorBoundary component
  - Create NotFound component
  - _Requirements: 29.1, 29.2_

- [x] 22. Create product components





- [x] 22.1 Create product display components


  - Create ProductCard component with video preview
  - Create ProductGrid component
  - Create ProductList component
  - Create ProductImage component with lazy loading
  - _Requirements: 4.4, 26.3, 27.4_

- [x] 22.2 Create product video player component


  - Create VideoPlayer component with controls
  - Implement play/pause functionality
  - Implement volume control
  - Implement quality selector
  - Add fallback to thumbnail on error
  - Track video views
  - _Requirements: 26.3, 26.4, 26.5, 27.1, 27.2, 27.5_

- [x] 22.3 Create product variant selector


  - Create VariantSelector component
  - Display variant options (size, color, etc.)
  - Update price based on selection
  - Show stock availability per variant
  - Disable out-of-stock variants
  - _Requirements: 15.3, 15.4, 15.5_

- [x] 22.4 Create product pricing display


  - Create PriceDisplay component with SAR formatting
  - Create TierPricing component for bulk discounts
  - Show original and discounted prices
  - Display savings amount
  - _Requirements: 1.1, 14.3, 25.3, 25.4_

- [x] 23. Create search and filter components






- [x] 23.1 Create search components

  - Create SearchBar component with autocomplete
  - Create SearchResults component
  - Create SearchSuggestions component
  - Implement debounced search
  - _Requirements: 6.1, 6.3_


- [x] 23.2 Create filter components

  - Create ProductFilter component
  - Create PriceRangeFilter component
  - Create CategoryFilter component
  - Create RatingFilter component
  - Create FilterChips component to show active filters
  - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

- [x] 23.3 Create sort component


  - Create ProductSort component
  - Add sort options (price, popularity, rating, newest)
  - Integrate with product listing
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_

- [x] 24. Create review components




- [x] 24.1 Create review display components


  - Create ReviewList component
  - Create ReviewCard component
  - Create ReviewRating component (star display)
  - Create ReviewHelpful component
  - _Requirements: 9.4_

- [x] 24.2 Create review form component


  - Create ReviewForm component
  - Add star rating selector
  - Add comment textarea
  - Add image upload
  - Validate purchase before showing form
  - _Requirements: 9.1, 9.2_

- [x] 25. Create cart and checkout components




- [x] 25.1 Create cart components


  - Create CartItem component
  - Create CartSummary component with SAR formatting
  - Create CartEmpty component
  - _Requirements: 1.1, 10.1_

- [x] 25.2 Create checkout components


  - Create CheckoutForm component
  - Create AddressSelector component
  - Create PaymentMethodSelector component
  - Create OrderSummary component
  - _Requirements: 1.1, 1.2, 3.2_

- [x] 26. Create wishlist components




- [x] 26.1 Create wishlist display components


  - Create WishlistItem component
  - Create WishlistGrid component
  - Create WishlistEmpty component
  - Add stock status indicator
  - _Requirements: 10.2, 10.3, 10.4_


- [x] 26.2 Add wishlist button to product card

  - Create WishlistButton component
  - Add heart icon with toggle state
  - Show loading state during action
  - _Requirements: 10.1_

- [x] 27. Create notification components





- [x] 27.1 Create notification display components


  - Create NotificationDropdown component
  - Create NotificationItem component
  - Create NotificationBadge component with unread count
  - _Requirements: 11.4, 11.5_

- [x] 27.2 Integrate notifications in header


  - Add notification bell icon to header
  - Show dropdown on click
  - Mark as read on view
  - _Requirements: 11.5_

- [x] 28. Checkpoint - Verify UI components





  - Ensure all tests pass, ask the user if questions arise.


## Phase 5: Customer-Facing Pages

- [x] 29. Create authentication pages






- [x] 29.1 Create user authentication pages

  - Create /app/(auth)/login/page.tsx
  - Create /app/(auth)/register/page.tsx
  - Create /app/(auth)/forgot-password/page.tsx
  - Implement form validation with Zod
  - Add loading and error states
  - _Requirements: 23.1, 30.4_


- [x] 29.2 Create shop authentication pages

  - Create /app/(auth)/shop/login/page.tsx
  - Create /app/(auth)/shop/register/page.tsx with Saudi fields
  - Validate Commercial Registration and IBAN
  - Show pending approval message after registration
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 17.1_



- [x] 30. Create homepage


- [x] 30.1 Create homepage layout


  - Create /app/page.tsx
  - Add hero section
  - Add featured categories
  - Add trending products section
  - Add recommended products section
  - Implement SSG for static content
  - _Requirements: 4.4, 24.2, 24.4_


- [x] 30.2 Optimize homepage for SEO

  - Add meta tags (title, description, keywords)
  - Add Open Graph tags
  - Add structured data (JSON-LD)
  - Optimize images with Next.js Image
  - _Requirements: 4.2_

- [x] 31. Create product pages




- [x] 31.1 Create product listing page


  - Create /app/(customer)/products/page.tsx
  - Integrate search, filter, and sort components
  - Implement pagination
  - Add loading states with Suspense
  - _Requirements: 6.1, 7.1, 8.1_


- [x] 31.2 Create product details page

  - Create /app/(customer)/products/[id]/page.tsx
  - Display product information with video player
  - Show variant selector
  - Show pricing tiers
  - Display reviews
  - Add to cart functionality
  - Add to wishlist functionality
  - Implement ISR for product pages
  - _Requirements: 4.4, 4.5, 9.4, 10.1, 15.3, 25.3, 26.3_


- [x] 31.3 Optimize product pages for SEO

  - Generate dynamic meta tags from product data
  - Add product schema (JSON-LD)
  - Add breadcrumbs
  - Optimize images and videos
  - _Requirements: 4.2_

- [x] 32. Create cart and checkout pages




- [x] 32.1 Create cart page


  - Create /app/(customer)/cart/page.tsx
  - Display cart items with quantities
  - Show cart summary with SAR formatting
  - Allow quantity updates
  - Allow item removal
  - Show tier pricing discounts
  - _Requirements: 1.1, 10.1, 25.4_


- [x] 32.2 Create checkout page

  - Create /app/(customer)/checkout/page.tsx
  - Show address selection/creation
  - Show payment method selection
  - Show order summary
  - Integrate Stripe payment
  - Handle payment success/failure
  - _Requirements: 1.2, 3.2, 28.3_


- [x] 32.3 Create order confirmation page

  - Create /app/(customer)/orders/[id]/confirmation/page.tsx
  - Display order details
  - Show payment confirmation
  - Show estimated delivery
  - Provide order tracking link
  - _Requirements: 19.4_

- [x] 33. Create user profile pages





- [x] 33.1 Create profile dashboard


  - Create /app/(customer)/profile/page.tsx
  - Display user information
  - Show recent orders
  - Show wishlist summary
  - _Requirements: 10.2, 22.1_

- [x] 33.2 Create order history page


  - Create /app/(customer)/profile/orders/page.tsx
  - Display all orders with status
  - Add date range filter
  - Add status filter
  - Add reorder button
  - Add download invoice button
  - _Requirements: 22.1, 22.2, 22.3, 22.4, 22.5_


- [x] 33.3 Create order tracking page

  - Create /app/(customer)/orders/[id]/track/page.tsx
  - Display tracking number and status
  - Show shipment timeline
  - Show estimated delivery date
  - _Requirements: 19.2, 19.3, 19.4, 19.5_

- [x] 33.4 Create wishlist page


  - Create /app/(customer)/wishlist/page.tsx
  - Display wishlist items
  - Show current prices
  - Show stock status
  - Add move to cart functionality
  - Add remove functionality
  - _Requirements: 10.2, 10.3, 10.4, 10.5_


- [x] 33.5 Create return request page

  - Create /app/(customer)/orders/[id]/return/page.tsx
  - Show return form with reason selector
  - Add description textarea
  - Add image upload for proof
  - Validate return eligibility (time window)
  - _Requirements: 20.1, 20.2_

- [x] 34. Create messaging pages




- [x] 34.1 Create conversations list page


  - Create /app/(customer)/messages/page.tsx
  - Display all conversations
  - Show last message preview
  - Show unread indicator
  - _Requirements: 21.1, 21.4_


- [x] 34.2 Create conversation detail page

  - Create /app/(customer)/messages/[id]/page.tsx
  - Display message history
  - Add message input
  - Show typing indicator
  - Mark messages as read
  - _Requirements: 21.3, 21.4_

- [x] 35. Checkpoint - Verify customer pages





  - Ensure all tests pass, ask the user if questions arise.


## Phase 6: Seller Dashboard

- [ ] 36. Create seller dashboard layout




- [x] 36.1 Create seller layout


  - Create /app/(shop)/layout.tsx
  - Add seller navigation sidebar
  - Add seller header
  - Protect routes with authentication
  - _Requirements: 23.1_


- [x] 36.2 Create seller dashboard home

  - Create /app/(shop)/dashboard/page.tsx
  - Display key metrics (sales, revenue, orders)
  - Show recent orders
  - Show low stock alerts
  - Show pending notifications
  - _Requirements: 12.1, 13.3_

- [x] 37. Create product management pages




- [x] 37.1 Create products list page


  - Create /app/(shop)/products/page.tsx
  - Display all seller products
  - Add search and filter
  - Show stock levels
  - Add quick actions (edit, delete, duplicate)
  - _Requirements: 13.1_


- [x] 37.2 Create product creation page

  - Create /app/(shop)/products/new/page.tsx
  - Add product form with all fields
  - Add image upload
  - Add video upload with duration validation
  - Add variant management
  - Add pricing tier management
  - _Requirements: 15.1, 25.1, 26.1_


- [x] 37.3 Create product edit page

  - Create /app/(shop)/products/[id]/edit/page.tsx
  - Pre-fill form with existing data
  - Allow updating all fields
  - Allow managing media
  - Allow managing variants
  - _Requirements: 15.2, 26.2_

- [x] 38. Create order management pages




- [x] 38.1 Create orders list page


  - Create /app/(shop)/orders/page.tsx
  - Display all shop orders
  - Add status filter
  - Add date range filter
  - Show order summary
  - _Requirements: 19.1_


- [x] 38.2 Create order details page

  - Create /app/(shop)/orders/[id]/page.tsx
  - Display full order information
  - Show customer details
  - Show order items
  - Add update tracking button
  - Add cancel order button
  - _Requirements: 19.2, 19.3_

- [x] 38.3 Create order tracking update page


  - Create /app/(shop)/orders/[id]/tracking/page.tsx
  - Add tracking number input
  - Add tracking URL input
  - Add shipment status selector
  - Add estimated delivery date picker
  - _Requirements: 19.2, 19.3_

- [x] 39. Create inventory management pages






- [x] 39.1 Create inventory dashboard

  - Create /app/(shop)/inventory/page.tsx
  - Display all products with stock levels
  - Show low stock indicators
  - Show out of stock products
  - Add bulk stock update
  - _Requirements: 13.1, 13.3, 13.4_


- [x] 39.2 Create stock history page

  - Create /app/(shop)/inventory/[id]/history/page.tsx
  - Display stock movement log
  - Show stock changes with reasons
  - Add date range filter
  - _Requirements: 13.1_

- [x] 40. Create promotion management pages







- [x] 40.1 Create promotions list page

  - Create /app/(shop)/promotions/page.tsx
  - Display all promotions
  - Show active/scheduled/expired status
  - Show usage statistics
  - Add quick actions (edit, delete, duplicate)
  - _Requirements: 14.2, 14.5_



- [x] 40.2 Create promotion creation page

  - Create /app/(shop)/promotions/new/page.tsx
  - Add promotion form
  - Add discount type selector (percentage, fixed)
  - Add applicable products selector
  - Add date range picker
  - Add usage limit input
  - _Requirements: 14.1, 14.2_


- [x] 40.3 Create promotion edit page

  - Create /app/(shop)/promotions/[id]/edit/page.tsx
  - Pre-fill form with existing data
  - Allow updating all fields
  - Show current usage statistics
  - _Requirements: 14.5_

- [ ] 41. Create analytics pages


- [x] 41.1 Create analytics dashboard


  - Create /app/(shop)/analytics/page.tsx
  - Display sales trends chart
  - Show revenue over time
  - Display top products table
  - Show customer insights
  - Add date range selector
  - _Requirements: 12.1, 12.2, 12.3, 12.4_

- [ ] 41.2 Create product performance page


  - Create /app/(shop)/analytics/products/[id]/page.tsx
  - Display product-specific metrics
  - Show sales trend for product
  - Show customer reviews summary
  - Show video view statistics
  - _Requirements: 12.3, 27.5_

- [ ] 41.3 Add export functionality
  - Add export to CSV button
  - Add export to PDF button
  - Generate reports with date range
  - _Requirements: 12.5_

- [ ] 42. Create return management pages
- [ ] 42.1 Create returns list page
  - Create /app/(shop)/returns/page.tsx
  - Display all return requests
  - Show pending/approved/rejected status
  - Add quick actions (approve, reject)
  - _Requirements: 20.3_

- [ ] 42.2 Create return details page
  - Create /app/(shop)/returns/[id]/page.tsx
  - Display return request details
  - Show customer reason and images
  - Add approve button
  - Add reject button with reason input
  - _Requirements: 20.3, 20.4_

- [ ] 43. Create messaging pages for sellers
- [ ] 43.1 Create seller conversations page
  - Create /app/(shop)/messages/page.tsx
  - Display all customer conversations
  - Show unread count
  - Add conversation status filter
  - _Requirements: 21.1, 21.2, 21.4, 21.5_

- [ ] 43.2 Create seller conversation detail page
  - Create /app/(shop)/messages/[id]/page.tsx
  - Display message history
  - Add reply functionality
  - Add mark as resolved button
  - _Requirements: 21.3, 21.4, 21.5_

- [ ] 44. Checkpoint - Verify seller dashboard
  - Ensure all tests pass, ask the user if questions arise.


## Phase 7: Admin Panel

- [ ] 45. Create admin dashboard layout
- [ ] 45.1 Create admin layout
  - Create /app/(admin)/layout.tsx
  - Add admin navigation sidebar
  - Add admin header
  - Protect routes with admin role check
  - _Requirements: 23.1_

- [ ] 45.2 Create admin dashboard home
  - Create /app/(admin)/dashboard/page.tsx
  - Display platform-wide metrics
  - Show total sales, revenue, orders
  - Show active users and sellers
  - Show pending seller applications
  - Show flagged products
  - _Requirements: 12.4, 17.1, 17.2_

- [ ] 46. Create seller moderation pages
- [ ] 46.1 Create pending sellers page
  - Create /app/(admin)/sellers/pending/page.tsx
  - Display all pending seller applications
  - Show submitted documents
  - Add approve button
  - Add reject button with reason input
  - _Requirements: 17.1, 17.2_

- [ ] 46.2 Create sellers list page
  - Create /app/(admin)/sellers/page.tsx
  - Display all sellers
  - Show approval status
  - Add search and filter
  - Add quick actions (view, suspend, delete)
  - _Requirements: 17.2_

- [ ] 46.3 Create seller details page
  - Create /app/(admin)/sellers/[id]/page.tsx
  - Display seller information
  - Show business documents
  - Show seller statistics
  - Add suspend/activate button
  - _Requirements: 17.2_

- [ ] 47. Create product moderation pages
- [ ] 47.1 Create flagged products page
  - Create /app/(admin)/products/flagged/page.tsx
  - Display all flagged products
  - Show flag reason
  - Add review button
  - Add remove button
  - _Requirements: 17.4_

- [ ] 47.2 Create all products page
  - Create /app/(admin)/products/page.tsx
  - Display all platform products
  - Add search and filter
  - Add flag button
  - Add remove button
  - _Requirements: 17.4_

- [ ] 48. Create platform settings pages
- [ ] 48.1 Create general settings page
  - Create /app/(admin)/settings/general/page.tsx
  - Add platform name input
  - Add contact information inputs
  - Add timezone selector
  - Add currency settings (SAR)
  - _Requirements: 1.1, 2.3, 2.5, 16.1, 16.2_

- [ ] 48.2 Create commission settings page
  - Create /app/(admin)/settings/commission/page.tsx
  - Add commission rate by category
  - Add minimum order value input
  - Add shipping fee configuration
  - _Requirements: 16.1, 16.2_

- [ ] 48.3 Create tax settings page
  - Create /app/(admin)/settings/tax/page.tsx
  - Add VAT rate input (15% for Saudi Arabia)
  - Add tax calculation rules
  - _Requirements: 16.4_

- [ ] 48.4 Create payment settings page
  - Create /app/(admin)/settings/payment/page.tsx
  - Add Stripe configuration
  - Enable/disable payment methods
  - Add payment gateway settings
  - _Requirements: 16.3, 16.5_

- [ ] 49. Create moderation log page
- [ ] 49.1 Create moderation history page
  - Create /app/(admin)/moderation/page.tsx
  - Display all moderation actions
  - Show admin who performed action
  - Show target (seller/product)
  - Show action type and reason
  - Add date range filter
  - _Requirements: 17.5_

- [ ] 50. Create admin analytics pages
- [ ] 50.1 Create platform analytics dashboard
  - Create /app/(admin)/analytics/page.tsx
  - Display platform-wide sales trends
  - Show revenue over time
  - Display top sellers
  - Display top products
  - Show customer growth
  - Add date range selector
  - _Requirements: 12.4_

- [ ] 50.2 Add admin export functionality
  - Add export platform reports to CSV
  - Add export platform reports to PDF
  - Generate comprehensive reports
  - _Requirements: 12.5_

- [ ] 51. Checkpoint - Verify admin panel
  - Ensure all tests pass, ask the user if questions arise.


## Phase 8: Internationalization and Localization

- [ ] 52. Set up i18n with next-intl
- [ ] 52.1 Install and configure next-intl
  - Install next-intl package
  - Create i18n configuration
  - Set up locale detection
  - Configure Arabic (ar) and English (en) locales
  - _Requirements: 2.4_

- [ ] 52.2 Create translation files
  - Create /public/locales/ar/common.json
  - Create /public/locales/en/common.json
  - Add common translations (navigation, buttons, labels)
  - _Requirements: 2.4_

- [ ] 52.3 Create domain-specific translation files
  - Create product translations (ar/en)
  - Create order translations (ar/en)
  - Create auth translations (ar/en)
  - Create error messages (ar/en)
  - _Requirements: 2.4_

- [ ] 52.4 Implement language switcher
  - Create LanguageSwitcher component
  - Add to header
  - Persist language preference
  - Update document direction (RTL/LTR)
  - _Requirements: 2.4_

- [ ] 53. Localize all UI text
- [ ] 53.1 Localize authentication pages
  - Replace hardcoded text with translation keys
  - Localize form labels and placeholders
  - Localize error messages
  - _Requirements: 2.4_

- [ ] 53.2 Localize product pages
  - Localize product listing page
  - Localize product details page
  - Localize search and filter labels
  - _Requirements: 2.4_

- [ ] 53.3 Localize checkout and cart
  - Localize cart page
  - Localize checkout page
  - Localize payment labels
  - _Requirements: 2.4_

- [ ] 53.4 Localize seller dashboard
  - Localize all seller pages
  - Localize form labels
  - Localize table headers
  - _Requirements: 2.4_

- [ ] 53.5 Localize admin panel
  - Localize all admin pages
  - Localize settings pages
  - Localize moderation pages
  - _Requirements: 2.4_

- [ ] 54. Implement RTL support
- [ ] 54.1 Configure Tailwind for RTL
  - Add RTL-specific utilities
  - Test layout in RTL mode
  - Fix any layout issues
  - _Requirements: 2.4_

- [ ] 54.2 Test all pages in Arabic
  - Verify text direction
  - Verify layout alignment
  - Verify form inputs
  - Verify navigation
  - _Requirements: 2.4_

- [ ] 55. Checkpoint - Verify internationalization
  - Ensure all tests pass, ask the user if questions arise.


## Phase 9: Testing and Quality Assurance

- [ ] 56. Write unit tests
- [ ] 56.1 Test utility functions
  - Test currency formatting utilities
  - Test date formatting utilities
  - Test validation utilities (IBAN, phone, etc.)
  - _Requirements: 1.1, 2.5, 3.3, 30.1_

- [ ] 56.2 Test service classes
  - Test ProductService methods
  - Test OrderService methods with transactions
  - Test InventoryService methods
  - Test VideoService methods
  - Test NotificationService methods
  - _Requirements: 13.2, 26.2, 28.3, 30.1_

- [ ] 56.3 Test validation schemas
  - Test Zod schemas for all models
  - Test edge cases and error messages
  - _Requirements: 30.4_

- [ ] 57. Write integration tests
- [ ] 57.1 Test API routes
  - Test Stripe webhook handling
  - Test Cloudinary webhook handling
  - Test public API routes
  - _Requirements: 1.2, 26.2_

- [ ] 57.2 Test server actions
  - Test product CRUD actions
  - Test order creation with stock reservation
  - Test cart actions
  - Test review actions
  - _Requirements: 13.2, 28.3_

- [ ] 57.3 Test authentication flow
  - Test user registration and login
  - Test shop registration and login
  - Test password reset
  - Test session management
  - _Requirements: 23.1, 23.4_

- [ ] 58. Write property-based tests
- [ ] 58.1 Test inventory properties
  - Property 1: Stock never goes negative
  - Property 2: Stock reservation consistency
  - Property 3: Order atomicity
  - _Requirements: 13.1, 13.2, 13.5, 28.1, 28.3_

- [ ] 58.2 Test currency properties
  - Property 5: Currency consistency (all values in SAR)
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 58.3 Test search and filter properties
  - Property 8: Search result relevance
  - Property 9: Filter correctness
  - Property 10: Sort order consistency
  - _Requirements: 6.1, 7.1, 8.1_

- [ ] 58.4 Test review properties
  - Property 11: Verified purchase requirement
  - Property 12: Review uniqueness
  - Property 13: Rating bounds
  - Property 14: Average rating calculation
  - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_

- [ ] 58.5 Test type safety properties
  - Property 24: Database query type safety
  - Property 25: API response type safety
  - _Requirements: 5.1, 30.1, 30.2_

- [ ] 59. Write E2E tests
- [ ] 59.1 Test customer user flows
  - Test product search and purchase flow
  - Test cart to checkout flow
  - Test order tracking flow
  - Test review submission flow
  - _Requirements: 6.1, 9.1, 19.1_

- [ ] 59.2 Test seller user flows
  - Test seller registration and approval
  - Test product creation with video
  - Test order management flow
  - Test promotion creation flow
  - _Requirements: 3.1, 14.1, 17.1, 26.1_

- [ ] 59.3 Test admin user flows
  - Test seller approval flow
  - Test product moderation flow
  - Test platform settings update
  - _Requirements: 16.5, 17.2, 17.4_

- [ ] 60. Checkpoint - Verify all tests pass
  - Ensure all tests pass, ask the user if questions arise.


## Phase 10: Performance Optimization and Security

- [ ] 61. Implement caching strategies
- [ ] 61.1 Set up Redis caching
  - Cache product listings
  - Cache product details
  - Cache category data
  - Set appropriate TTL values
  - Implement cache invalidation on updates
  - _Requirements: 4.5_

- [ ] 61.2 Implement Next.js caching
  - Configure ISR for product pages
  - Configure SSG for static pages
  - Use React cache for data fetching
  - Implement revalidation strategies
  - _Requirements: 4.4, 4.5_

- [ ] 62. Optimize images and videos
- [ ] 62.1 Optimize images
  - Use Next.js Image component everywhere
  - Configure image optimization settings
  - Implement lazy loading
  - Add blur placeholders
  - _Requirements: 27.3, 27.4_

- [ ] 62.2 Optimize videos
  - Implement lazy loading for videos
  - Preload video thumbnails
  - Use adaptive streaming
  - Optimize video player performance
  - _Requirements: 27.1, 27.2, 27.3, 27.4_

- [ ] 63. Implement security measures
- [ ] 63.1 Add rate limiting
  - Install rate limiting middleware
  - Apply to login endpoints
  - Apply to API routes
  - Configure limits per endpoint
  - _Requirements: 23.2_

- [ ] 63.2 Implement CSRF protection
  - Add CSRF tokens to forms
  - Validate tokens on server actions
  - _Requirements: 23.3_

- [ ] 63.3 Add security headers
  - Configure Content Security Policy
  - Add X-Frame-Options
  - Add X-Content-Type-Options
  - Add Strict-Transport-Security
  - _Requirements: 23.3_

- [ ] 63.4 Implement input sanitization
  - Sanitize user inputs
  - Prevent XSS attacks
  - Prevent SQL injection (Prisma handles this)
  - _Requirements: 23.3_

- [ ] 64. Implement error logging and monitoring
- [ ] 64.1 Set up error logging
  - Create error logger utility
  - Log errors with context
  - Log slow queries
  - Log failed transactions
  - _Requirements: 29.1, 29.2, 29.3_

- [ ] 64.2 Set up performance monitoring
  - Monitor API response times
  - Monitor database query performance
  - Monitor page load times
  - Set up alerts for critical errors
  - _Requirements: 29.5_

- [ ] 65. Optimize database queries
- [ ] 65.1 Add database indexes
  - Review and optimize indexes
  - Add composite indexes where needed
  - Monitor query performance
  - _Requirements: 5.5_

- [ ] 65.2 Optimize N+1 queries
  - Use Prisma include for relations
  - Batch queries where possible
  - Use select to limit fields
  - _Requirements: 5.5_

- [ ] 66. Checkpoint - Verify performance and security
  - Ensure all tests pass, ask the user if questions arise.


## Phase 11: Data Migration and Deployment

- [ ] 67. Create data migration scripts
- [ ] 67.1 Create migration from MongoDB to PostgreSQL
  - Create script to export data from MongoDB
  - Transform data to match Prisma schema
  - Handle currency conversion (AED to SAR)
  - Handle field name changes (tradelicenseNumber → commercialRegistration)
  - Import data into PostgreSQL
  - _Requirements: 1.4, 3.1_

- [ ] 67.2 Verify data integrity after migration
  - Verify all users migrated correctly
  - Verify all products migrated correctly
  - Verify all orders migrated correctly
  - Verify relationships are intact
  - _Requirements: 5.3_

- [ ] 68. Set up production environment
- [ ] 68.1 Configure production database
  - Set up PostgreSQL on production server
  - Configure connection pooling
  - Set up database backups
  - Configure SSL connection
  - _Requirements: 5.2, 23.3_

- [ ] 68.2 Configure environment variables
  - Set up production .env file
  - Configure database URL
  - Configure Stripe keys (production)
  - Configure Cloudinary keys
  - Configure email service keys
  - Configure Redis URL
  - Configure NextAuth secret
  - _Requirements: 1.2, 26.2_

- [ ] 68.3 Set up CDN and caching
  - Configure CDN for static assets
  - Set up Redis for production
  - Configure cache headers
  - _Requirements: Performance_

- [ ] 69. Deploy application
- [ ] 69.1 Build and test production build
  - Run production build locally
  - Test all critical flows
  - Verify environment variables
  - Check for build errors
  - _Requirements: 30.5_

- [ ] 69.2 Deploy to production
  - Deploy Next.js application
  - Run database migrations
  - Verify deployment
  - Test production URLs
  - _Requirements: All_

- [ ] 69.3 Set up monitoring and alerts
  - Configure error tracking
  - Set up uptime monitoring
  - Configure performance monitoring
  - Set up alert notifications
  - _Requirements: 29.4, 29.5_

- [ ] 70. Create deployment documentation
- [ ] 70.1 Document deployment process
  - Document environment setup
  - Document database migration steps
  - Document deployment commands
  - Document rollback procedures
  - _Requirements: All_

- [ ] 70.2 Create operations runbook
  - Document common operations
  - Document troubleshooting steps
  - Document backup and restore procedures
  - Document scaling procedures
  - _Requirements: All_

- [ ] 71. Final checkpoint - Production verification
  - Ensure all tests pass, ask the user if questions arise.

## Phase 12: Post-Launch Tasks

- [ ] 72. User acceptance testing
- [ ] 72.1 Test customer flows in production
  - Test registration and login
  - Test product search and purchase
  - Test order tracking
  - Test reviews and wishlist
  - _Requirements: All customer requirements_

- [ ] 72.2 Test seller flows in production
  - Test seller registration and approval
  - Test product management
  - Test order management
  - Test analytics dashboard
  - _Requirements: All seller requirements_

- [ ] 72.3 Test admin flows in production
  - Test seller moderation
  - Test product moderation
  - Test platform settings
  - Test analytics
  - _Requirements: All admin requirements_

- [ ] 73. Performance testing
- [ ] 73.1 Load testing
  - Test concurrent user load
  - Test database performance under load
  - Test API response times
  - Identify bottlenecks
  - _Requirements: 28.1, 28.2_

- [ ] 73.2 Stress testing
  - Test system limits
  - Test failure scenarios
  - Test recovery procedures
  - _Requirements: 28.1, 28.2_

- [ ] 74. Security audit
- [ ] 74.1 Conduct security review
  - Review authentication implementation
  - Review authorization checks
  - Review input validation
  - Review SQL injection prevention
  - Review XSS prevention
  - _Requirements: 23.1, 23.2, 23.3, 23.4, 23.5_

- [ ] 74.2 Penetration testing
  - Test for common vulnerabilities
  - Test payment security
  - Test data encryption
  - _Requirements: 23.3, 23.4_

- [ ] 75. Documentation and training
- [ ] 75.1 Create user documentation
  - Create customer user guide
  - Create seller user guide
  - Create admin user guide
  - Create FAQ
  - _Requirements: All_

- [ ] 75.2 Create technical documentation
  - Document architecture
  - Document API endpoints
  - Document database schema
  - Document deployment process
  - _Requirements: All_

- [ ] 76. Final sign-off
  - Verify all requirements are met
  - Verify all tests pass
  - Verify performance meets targets
  - Verify security measures are in place
  - Get stakeholder approval
  - _Requirements: All_

---

## Summary

This implementation plan provides a comprehensive roadmap for building WISAL as a modern, scalable e-commerce marketplace for Saudi Arabia using Next.js 14+ and PostgreSQL. The plan is organized into 12 phases with 76 major tasks covering:

1. **Infrastructure Setup**: Next.js, PostgreSQL, Prisma, authentication, external services
2. **Core Business Logic**: Services for products, orders, inventory, videos, notifications
3. **Server Actions & APIs**: Type-safe mutations and API routes
4. **UI Components**: Reusable components for all features
5. **Customer Pages**: Product browsing, cart, checkout, profile, orders
6. **Seller Dashboard**: Product management, orders, inventory, analytics, promotions
7. **Admin Panel**: Seller moderation, product moderation, platform settings
8. **Internationalization**: Arabic/English support with RTL
9. **Testing**: Unit, integration, property-based, and E2E tests
10. **Performance & Security**: Caching, optimization, rate limiting, security headers
11. **Migration & Deployment**: Data migration, production setup, deployment
12. **Post-Launch**: UAT, performance testing, security audit, documentation

Each task includes specific requirements references and is designed to be executed incrementally with regular checkpoints to ensure quality and catch issues early.
