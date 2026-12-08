# ⌚️ WatchHub – Premium Watch Shopping App

**WatchHub** is a luxurious, cross-platform shopping app for premium watches, built using **Flutter** and **Firebase**. With an elegant UI, real-time Firestore backend, and full e-commerce functionality, WatchHub offers a complete solution—from product browsing to order management and invoicing. It's responsive, scalable, and crafted with premium design elements to reflect the sophistication of top global watch brands.

---

## 🚀 Features

### ✅ Fully Completed & Production Ready

#### 🔐 Authentication

- **Email/Password sign up & login** – Full registration with form validation, term acceptance, and Firebase Auth integration.
- **Google Sign-In (OAuth)** – Cross-platform sign-in using `google_sign_in` and `FirebaseAuth.instance.signInWithPopup` (web) or native flow (mobile).
- **Password recovery** – Password reset email flow via `FirebaseAuth.instance.sendPasswordResetEmail`.
- **Dynamic auth-aware AppHeader** – Navigation dynamically shows login/logout, cart count, and notification count based on auth state.
- **Auto-created Firestore user profile** – On sign up, a profile document is created under `usersProfile/{uid}` with `fullName`, `email`, and `createdAt`.

#### 🏠 Home & UI Layout

- **100% responsive layout** – Adapts seamlessly to mobile, tablet, and desktop (Web) layouts using `LayoutBuilder`, `MediaQuery`, and adaptive grids/lists.
- **Shared components** – `AppHeader`, `NavDrawer`, and `MainScaffold` used consistently across all screens.
- **Carousel banners** – Dynamic video/banner component fetching from Firestore `siteSettings` collection with fallback images and gradient overlay.
- **Promo sections** – Discounted product highlights with strike-through pricing.
- **Looping brand scroller** – Infinite horizontal scroll of brand logos fetched from Firestore `categories` collection (type=1).
- **Search bar with live suggestions** – Real-time product filtering as you type, powered by Firestore, with image thumbnails and tappable suggestions.

#### 🛍️ Product Catalog

- **Real-time catalog from Firestore** – Products stored in `products` collection with full CRUD operations.
- **Grid/List view toggles** – Users can switch between grid and list layouts using `ViewToggle` widget.
- **Sorting** – Sort by Price (ascending/descending), Average Rating, or Newest (by `createdAt`).
- **Filters** – Filter by Brand, Category, Price Range, Stock Status, and Discount Flag.
- **Pagination** – Infinite scroll with cursor-based pagination using `lastDoc` document reference.
- **Skeleton loaders** – `Shimmer`-based skeleton widgets during data fetching.

#### 📄 Product Detail Page

- **Dynamic routing** – `/product/:id` via GoRouter with `pathParameters`.
- **Firestore-based fetch with loading shimmer** – Product data loaded on init with proper error handling.
- **Multi-image gallery** – Main image with thumbnail strip, powered by `Image.network` and `CachedNetworkImage`.
- **Pricing UI** – Final price, strikethrough original price, and discount badge (`% off`).
- **Detailed specs** – Dynamic specification table from `specs` map.
- **Average rating** – Star display based on `averageRating`.
- **FAQ section** – Collapsible frequently asked questions.
- **Reviews section** – Customer reviews display.
- **Related products** – Smart recommendations by brand/category via `getRelatedProducts` service method.
- **Interactive actions:**
  - **Add to Cart** – Stock-aware; disables when out of stock; shows checkmark when already in cart.
  - **Add to Wishlist** – Requires login; toggles favorite icon; persists to `usersProfile/{uid}/wishlist`.

#### 🛒 Cart System

- **Firestore-based cart** – Stored under `usersProfile/{uid}/cart/{productId}` with `productRef`, `quantity`, and `addedAt`.
- **Quantity selector** – Increment/decrement with instant sync; auto-removes items when stock reaches 0.
- **Responsive cart layout** – Mobile: vertical stack; Desktop: side-by-side items + summary.
- **Cart summary** – Subtotal, 15% tax, fixed $25 shipping, and total.
- **Skeleton loader** – While fetching cart items.
- **'Proceed to Checkout' button** – Navigates to checkout with cart data passed via GoRouter extras.

#### ❤️ Wishlist

- **Per-user wishlist** – Stored under `usersProfile/{uid}/wishlist` as an array of `DocumentReference` to products.
- **Toggle favorite icon** – Shown on all product cards (`ProductGridItem`, `ProductListItem`).
- **Accessible via NavDrawer** and dedicated `WishlistScreen`.
- **Remove/ Move to Cart** – Actions available on wishlist item card.
- **Real-time Firestore sync** – Updates reflected instantly across screens.

#### 💳 Checkout

- **Pre-filled from saved Firestore addresses** – Addresses stored under `usersProfile/{uid}/addresses`.
- **Address form with validation** – Required fields with proper input validation.
- **Payment method** – Cash on Delivery (COD) only currently.
- **Promo code integration** – Validates against `promoCode` Firestore collection:
  - Checks `usedTimes` against `limit`.
  - Applies instant discount.
  - Increments `usedTimes` after successful order placement.
- **Order summary** – Full breakdown: subtotal, tax, shipping, discount, total.
- **Order saved** – Persisted under `usersProfile/{uid}/orders/{orderId}`.

#### ✅ Order Success Screen

- **Displayed after successful checkout** – Route `/order-success/:orderId`.
- **Shows summary** – Total amount, items, shipping address, and order ID.
- **Premium design** – Success animation, checkmark illustration, and CTA button to view orders.

#### 👤 Profile Tabs (Modular)

Profile screen is modular with four tabs:

- **Profile** – Editable fields: `fullName`, `phone`, `avatar` (live updates with image picker).
- **Addresses** – CRUD operations on `usersProfile/{uid}/addresses`:
  - Add new address with label, street, city, state, postal code, country, phone.
  - Remove saved addresses.
- **Wishlist** – View all wishlist products, remove from wishlist, or move to cart.
- **Orders** – Live feed of orders from Firestore:
  - Status indicators: Pending, Processing, Shipped, Delivered, Cancelled.
  - Cancel order if status is `pending`.
  - Order detail modal with item preview.
  - Real-time filtering by order ID search.

#### 🧾 PDF Invoice

- **Generated after each order** using the `printing` package (and `pdf` package for layout).
- **Includes** – Buyer info, product list with pricing/tax/shipping, total payable.
- **Downloadable** – Shown inline or saved to `Downloads/` directory (Web/Desktop supported).
- **Saved to Firestore** – Order document includes invoice metadata.

#### 🔔 Notifications

- **Firestore-powered** – Notifications stored under `usersProfile/{uid}/notifications`.
- **Types** – Order events (pending, shipped, delivered, cancelled), promo alerts, stock alerts (price drop, back in stock), system messages.
- **`isRead` state handling** – Mark notifications as read on tap; unread count badge in AppHeader and NavDrawer.
- **Shimmer loading** – During initial fetch.
- **Relative time formatting** – Using `timeago` package (`"2 hours ago"`, "Yesterday", etc.).

#### 🎨 Custom Theming & Design System

- **Centralized `ThemeProvider`** – Extends `ChangeNotifier`; manages dark/light mode toggle.
- **Auto-switching** – No manual `if` checks; theme switches based on system preference or user toggle.
- **Fonts** – `Playfair Display` (headings), `Lato` (body) via `google_fonts`.
- **Color scheme** – Luxury palette: Emerald (primary), Golden (secondary), Onyx (dark background).
- **Custom widgets** – `ProductGridItem`, `ProductListItem`, `CartItemTile`, `AddToCartButton`, `AddToWishlistButton`, `ViewToggle`, `SortPanel`, `FilterPanel`, `ViewToggle`, etc.

---

## 🔧 Tech Stack

| Tech | Purpose |
|------|---------|
| **Flutter** | Cross-platform app UI (mobile, web, desktop) |
| **Firebase Auth** | Email/Google Sign-In, password recovery |
| **Cloud Firestore** | Real-time database for all app data |
| **GoRouter** | Declarative routing with dynamic `/product/:id` |
| **Provider** | Lightweight state management (ChangeNotifier) |
| **pdf / printing** | PDF invoice generation |
| **Shimmer** | Skeleton loading animations |
| **Google Fonts** | Typography integration (Playfair Display, Lato) |
| **Flutter Native Splash** | Branded splash screen |
| **Video Player** | In-app video banner playback |
| **Cached Network Image** | Efficient image loading and caching |
| **Crypto / intl** | Localization and formatting |
| **Circular Countdown / Timeago** | Relative time display |

---

## 📁 Firestore Structure

```txt
products/
  {productId} → title, price, stock, discountPercentage, images[], specs, brandName, averageRating, totalRatings

categories/
  {categoryId} → name, type, iconUrl

promoCode/
  {code} → discountPercentage, usedTimes, limit

usersProfile/
  {uid}/
    cart/
      {productId} → productRef, quantity, addedAt
    wishlist/
      {wishlistDocId} → productRef
    addresses/
      {addressId} → name, street, city, zip, country, phone
    orders/
      {orderId} → items[], total, status, createdAt, paymentMethod, shippingInfo
    notifications/
      {notificationId} → title, message, type, isRead, createdAt
testimonials/
  {testimonialId} → message, rating, userRef
```

---

## 🛠️ How to Run Locally

```bash
# Clone the project
git clone https://github.com/Khurram-Devs/Watch-Hub-FlutterFire.git
cd Watch-Hub-FlutterFire

# Install dependencies
flutter pub get

# Run the app
flutter run
```

### Firebase Setup

**⚠️ Important: Never commit API keys or Firebase config files to version control.**

1. Go to [Firebase Console](https://console.firebase.google.com/).
2. Create a new project.
3. Enable the following services:
   - **Firestore Database**
   - **Authentication** → Email/Password
   - **Authentication** → Google (configure OAuth client ID for your platform)
4. Download configuration files **locally only** (keep them off git):
   - **Android**: `google-services.json` → Place in `android/app/` on your local machine only
   - **iOS**: `GoogleService-Info.plist` → Place in `ios/Runner/` on your local machine only
5. **Do not add these files to git**. They are already listed in `.gitignore`.
6. Run `flutter pub get` or `flutterfire configure` to generate `lib/firebase_options.dart`.
7. (Optional) Add Firestore security rules to restrict unauthorized access.

The `lib/firebase_options.dart` file is auto-generated and contains only the project ID and platform-specific config values - no secret API keys are exposed in the source code.

### Web Support

For web deployment:

```bash
flutter build web
```

The app supports all major platforms: Android, iOS, Web, macOS, Windows, Linux.

---

## 📦 Environment Variables

No `.env` file is required. Firebase configuration is managed through:

- **Platform-specific config files** - `google-services.json` (Android) and `GoogleService-Info.plist` (iOS), kept local only via `.gitignore`
- **`firebase.json`** - Web/multi-platform config (already in repo, no secrets)
- **`lib/firebase_options.dart`** - Auto-generated via `flutterfire configure`, contains project ID and config values

If you need to add custom environment variables (e.g., API keys for third-party services), you can add them to `flutter.json` or use `flutter pub run envied` — but the current project does not require any remote API keys beyond Firebase.

| Screen | Route | Key Features |
|--------|-------|--------------|
| **Home** | `/home` | Video banner, new arrivals, discounts, brands, featured, testimonials, contact form |
| **Catalog** | `/catalog` | Product grid/list, filters, sorting, pagination, search |
| **Product Detail** | `/product/:id` | Image gallery, specs, related products, add to cart/wishlist |
| **Cart** | `/cart` | Items, quantity selector, summary, proceed to checkout |
| **Checkout** | `/checkout` | Address form, promo code, payment, order summary |
| **Order Success** | `/order-success/:orderId` | Order confirmation with summary |
| **Profile** | `/profile` | Edit profile, addresses, wishlist, orders |
| **Login** | `/auth/login` | Email/password + Google sign-in |
| **Signup** | `/auth/signup` | Register account + Google sign-up |
| **About Us** | `/about-us` | Company info, features, copyright |
| **Orders** | `/orders` | Order list with search, filter, cancel, detail modal |
| **Wishlist** | `/wishlist` | View wishlist, remove, move to cart |
| **Notifications** | `/notifications` | Notification list with read marking |

---

## 📸 Screenshots

WatchHub UI across different platforms and themes *(all screens are 9:16 aspect ratio, displayed at reduced size for readability)*:

<p align="center">
  <img src="screenshots/home.png" alt="Home Screen Light" height="200" />
  <img src="screenshots/home-logged.png" alt="Home Screen Dark" height="200" />
  <img src="screenshots/catalog-grid.png" alt="Catalog Grid" height="200" />
  <img src="screenshots/catalog-list.png" alt="Catalog List" height="200" />
  <img src="screenshots/cart.png" alt="Cart Screen" height="200" />
  <img src="screenshots/checkout.png" alt="Checkout Screen" height="200" />
  <img src="screenshots/profile.png" alt="Profile Screen" height="200" />
  <img src="screenshots/login.png" alt="Login Screen" height="200" />
  <img src="screenshots/signup.png" alt="Signup Screen" height="200" />
  <img src="screenshots/navigation-pane.png" alt="Navigation Drawer" height="200" />
  <img src="screenshots/navigation-pane-logged.png" alt="Navigation Drawer Logged" height="200" />
  <img src="screenshots/about.png" alt="About Us" height="200" />
  <img src="screenshots/light-theme.png" alt="Light Theme" height="200" />
  <img src="screenshots/splash-screen.png" alt="Splash Screen" height="200" />
</p>

*(Full screenshot gallery with original dimensions available in the `screenshots/` directory)*

---

## 📁 Firestore Structure

| Script | Description |
|--------|-------------|
| `flutter pub get` | Install all dependencies defined in `pubspec.yaml` |
| `flutter run` | Run the app on connected device/emulator |
| `flutter build web` | Build web release |
| `flutter build android` | Build Android APK/AAB |
| `flutter build ios` | Build iOS IPA |
| `flutter analyze` | Run Dart static analysis |
| `flutter test` | Run project tests |
| `flutter lint` | Run linter with `flutter_lints` |

---

## 🔐 Firebase Security Rules (Recommended)

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // Products - read-only for clients, admin can write
    match /products/{productId} {
      allow read: if true;
      allow write: if request.auth != null; // or admin check
    }

    // Categories - read-only
    match /categories/{categoryId} {
      allow read: if true;
    }

    // Users profile - only authenticated user can modify their own
    match /usersProfile/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId;

      // Cart items
      match /cart/{cartItemId} {
        allow read: if request.auth != null;
        allow write: if request.auth.uid == userId;
      }

      // Addresses
      match /addresses/{addressId} {
        allow read: if request.auth != null;
        allow write: if request.auth.uid == userId;
      }

      // Wishlist
      match /wishlist/{wishlistId} {
        allow read: if request.auth != null;
        allow write: if request.auth.uid == userId;
      }

      // Orders
      match /orders/{orderId} {
        allow read: if request.auth != null;
        allow write: if request.auth.uid == userId;
      }

      // Notifications
      match /notifications/{notificationId} {
        allow read: if request.auth != null;
        allow write: if request.auth.uid == userId;
      }
    }

    // Promo codes - read-only
    match /promoCode/{codeId} {
      allow read: if true;
    }

    // Testimonials
    match /testimonials/{testimonialId} {
      allow read: if true;
      allow create: if request.auth != null;
    }

    // Contact messages
    match /contactMessages/{messageId} {
      allow create: if true; // Public form submission
    }
  }
}
```

---

## 🌟 Show Your Support

If you found **WatchHub** helpful or inspiring:

- ⭐ **Star the repo** on [GitHub](https://github.com/Khurram-Devs/Watch-Hub-FlutterFire)
- 🛠️ **Suggest features** or improvements
- 🤝 **Contributions** are always welcome! Please follow the existing code style and run `flutter analyze` before submitting PRs.

---

> *This README was created from the actual repository codebase, documenting all implemented features, architecture, and usage patterns.*