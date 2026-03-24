<div align="center">

# ✨ NoorVoga — نورفوغا ✨

### **Where The Beauty Beats**  
A premium luxury fashion e-commerce platform crafted for the modern Arabic-speaking woman — featuring a fully responsive RTL design, a powerful admin dashboard, real-time analytics, and a seamless shopping experience from browsing to checkout.

**Arabic (RTL) First · Mobile Optimized · Firebase Powered**

---

</div>

## 🌟 Overview

**NoorVoga** is a full-featured luxury fashion online store built with React and Firebase. The platform offers customers a polished, elegant shopping experience while giving administrators powerful tools to manage every aspect of the store — from products and orders to discounts, coupons, and real-time visitor analytics.

---

## 🛍️ Customer Experience

### Homepage

- **Dynamic Hero Slider** — Auto-rotating, fully configurable hero banners showcasing featured campaigns and collections
- **Promotional Banner** — Eye-catching promotional section with customizable headlines, badges, and call-to-action buttons
- **Brand Carousel** — Smooth infinite-scrolling marquee displaying all available brands
- **Featured Products** — Handpicked highlighted products displayed front and center
- **Most Ordered** — Automatically curated section showing top-selling products
- **Browse by Category** — Visual category cards for quick navigation

### Product Browsing

- **Advanced Filtering** — Filter products by category, subcategory, brand, price range, and on-sale status
- **Search** — Instant search across the entire product catalog
- **Smart Sorting** — Sort by price, newest arrivals, and more
- **Collapsible Category Tree** — Organized category navigation that expands and collapses
- **Product Badges** — Visual indicators for New, On Demand, Sold Out, and active discounts
- **Stock Indicators** — Real-time stock availability shown on every product
- **Discount Countdown Timers** — Live day/hour/minute/second countdown on discounted products
- **Pagination** — Clean, paginated product listings

### Product Details

- **Image Gallery** — Multiple product images with swipe support on mobile
- **Image Zoom** — Tap or hover to zoom into product images
- **Variant Selection** — Choose from size and color combinations with dynamic pricing per variant
- **Discount Timer** — Full countdown display for limited-time offers
- **Product Specifications** — Detailed spec and "How to Use" sections
- **Customer Reviews** — Read approved reviews and ratings from other customers
- **Similar Products** — Automatically suggested related items
- **Add to Cart** — Smart cart integration with variant validation and quantity selection

### Shopping Cart & Checkout

- **Persistent Cart** — Cart data saved locally so it survives page refreshes and browser restarts
- **Variant Tracking** — Each size/color combination tracked as a separate cart entry
- **Quantity Management** — Easily adjust quantities with increment/decrement controls
- **Coupon Codes** — Apply discount codes at checkout with real-time validation
- **Delivery Area Selection** — Choose a delivery zone with dynamic shipping fee calculation
- **Live Order Summary** — Real-time subtotal, discount, delivery fee, and final total
- **Customer Info Form** — Name, phone (with validation), and address collection
- **Stock Verification** — Automatic stock check before order is placed
- **Order Confirmation** — Success modal with order ID and copy-to-clipboard
- **Invoice Preview** — View a formatted invoice before completing the order
- **WhatsApp Integration** — Quick link to inquire about orders via WhatsApp
- **Email Confirmation** — Automated order confirmation email sent to the customer

### Contact & About

- **Quick Actions** — One-tap buttons for WhatsApp, phone call, and product browsing
- **Social Media Links** — Direct links to Instagram and Facebook
- **Brand Story** — About page highlighting the store's values: Quality, Passion, Style, and Fast Shipping

### Reviews & Feedback

- **Rate Products** — Submit star ratings and written feedback
- **Upload Images** — Attach photos to reviews
- **Moderated Display** — Only approved reviews appear on product pages

---

## 🔐 Admin Dashboard

A comprehensive control panel for full store management, accessible via secure Firebase authentication.

### Dashboard Overview

- Quick stats: total orders, products, brands, and categories at a glance
- Order status breakdown: pending, preparing, delivering, completed, rejected
- Recent orders feed
- Product stock status overview
- Push notification testing
- Real-time data refresh

### Product Management

- Full **CRUD** operations for products
- **Variant System** — Define size × color combinations with individual pricing and stock
- **Multi-Image Upload** — Drag-and-drop with automatic WebP conversion
- Image reordering, preview, and deletion
- Assign categories, subcategories, and brands
- Badge system: New, On Demand, Featured
- Search, filter, sort, and paginate the product catalog
- Automatic cache invalidation on updates

### Category Management

- Create and manage categories with subcategories
- Upload category images (auto-converted to WebP)
- Search, reorder, and paginate categories

### Brand Management

- Add, edit, and remove brands
- Upload brand logos with descriptions
- Search and paginate brands

### Hero Slides Management

- Add, edit, delete, enable, or disable homepage hero slides
- **Drag-and-drop reordering** for slide sequence
- Slide image management with active/inactive toggling

### Promotional Banner

- Configure the homepage promotional banner
- Set background image, headline, subheading, and badge text
- Configure primary and secondary CTA buttons with custom routing
- Toggle banner visibility on/off

### Shipping Management

- Define delivery areas with custom shipping fees
- Enable or disable areas
- Delivery zones appear in cart checkout dropdown

### Order Management

- View all orders with full customer and item details
- **Status Workflow:** Pending → Preparing → Delivering → Completed / Rejected
- Search by customer name, email, or phone
- Filter by date range and order status
- Expandable order item details
- Revenue and order count statistics
- Pagination for large order volumes

### Discount Manager

- Apply discounts at the **product**, **category**, or **brand** level
- Choose percentage or fixed-amount discounts
- Set discount names, validity periods, and auto-expiry
- View and manage all active discounts
- Expired discounts are automatically cleaned up every minute

### Coupon Manager

- Create redeemable coupon codes
- Set discount type (percentage or fixed), minimum purchase, and max discount cap
- Define usage limits and expiry dates
- Option to exclude already-discounted items
- Track coupon usage in real-time
- Enable/disable coupons instantly

### Feedback Moderation

- Review all customer-submitted product feedback
- Filter by status: pending, approved, or rejected
- Approve or reject reviews with one click
- View attached images, ratings, and review text
- Direct links to reviewed products

---

## 📊 Analytics & Statistics

### Business Statistics

- **Revenue Tracking** — Total revenue with and without delivery fees
- **Order Analytics** — Total orders, monthly trends, month-over-month comparison
- **Top Sellers** — Product-level sales performance
- **Customer Count** — Unique customer estimation
- **Stock Alerts** — Out-of-stock product count
- **Activity Log** — Filterable log: today, this week, this month, or custom range
- **Date Range Reports** — Custom date filtering for all metrics

### Visitor Statistics

- **Total Visitors** — All-time visitor count
- **Active Visitors** — Real-time count of currently active users
- **Peak Traffic** — Daily peak visitor tracking
- **Date Range Analysis** — Today, this week, this month, or custom date range
- **Order Correlation** — Compare visitor traffic with order volume
- **Session Tracking** — Visitor metadata: user agent, language, screen resolution, referrer

---

## ⚡ Performance & Optimization

- **WebP Image Conversion** — All uploaded images are automatically converted to WebP for optimal loading
- **Lazy Loading** — Images load on-demand using Intersection Observer
- **Smart Caching** — LocalStorage-based cache with configurable TTL per data type (30s for orders, 5min for products, 10min for categories/brands)
- **Stale Cache Detection** — Automatic refresh when cache exceeds 50% of its TTL
- **Resource Hints** — DNS prefetch and preconnect for Firebase, Google Fonts, and Cloudflare
- **Font Preloading** — Critical fonts loaded ahead of time
- **Web Vitals Monitoring** — LCP and CLS performance tracking built in

---

## 🔔 Notifications

- **Push Notifications** — Firebase Cloud Messaging (FCM) with service worker integration and browser permission handling
- **Email Notifications** — Automated order confirmation emails via EmailJS
- **Toast Messages** — Branded in-app toast notifications for success, error, and info states
- **iOS PWA Support** — Standalone mode detection for iOS home-screen installs

---

## 🎨 Design & UI

### Visual Identity

- **Color Palette** — Elegant pink (#e84393) as the primary accent, plum tones for text, soft pink backgrounds
- **Typography** — Tajawal (Arabic) and Playfair Display (English) font pairing
- **RTL Layout** — Fully right-to-left optimized for native Arabic reading

### Animations & Effects

- **Particle Effects** — Sparkle particles on select sections
- **Framer Motion** — Smooth page and element transitions
- **Wave Dividers** — Animated wave separators between sections
- **Hero Transitions** — Seamless slide transitions on the homepage
- **Hover Effects** — Product card interactions and button animations
- **Countdown Animations** — Animated discount timer displays

### Responsive Design

- **Mobile-First** — Designed for phones first, scales up beautifully
- **Adaptive Navbar** — Full desktop navigation that transforms into a floating pill on scroll, and a drawer menu on mobile
- **Bottom Navigation** — Mobile-friendly bottom nav bar
- **Touch Gestures** — Swipeable image galleries and touch-friendly interactions
- **Optimized Layouts** — Breakpoints for mobile, tablet, and desktop

---

## 🛠️ Built With

| Layer           | Technology                                              |
| --------------- | ------------------------------------------------------- |
| **Frontend**    | React 18 · React Router v6                              |
| **Backend**     | Firebase (Firestore · Auth · Storage · Cloud Messaging) |
| **Animations**  | Framer Motion · tsParticles                             |
| **Drag & Drop** | @dnd-kit                                                |
| **Email**       | EmailJS                                                 |
| **UI Feedback** | React Hot Toast                                         |
| **Carousel**    | React Fast Marquee                                      |
| **Styling**     | CSS3 with CSS Variables · RTL Optimized                 |
| **Deployment**  | Vercel + Firebase                                       |

---

<div align="center">

**NoorVoga** — Where The Beauty Beats.

Built with ❤️ for elegance.

</div>
