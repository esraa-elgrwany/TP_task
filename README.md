# MaximFood Products App 🛒

A modular, clean-architecture Flutter application that showcases product catalogs, dynamic infinite pagination, full-text debounced API searches, and offline-persistent wishlists. [cite_start]This project was completed as a technical evaluation task within the required 48-hour delivery window[cite: 2, 3, 100].

---

## 📱 Features Implemented

### 1. Products Screen (Core Requirement)
* [cite_start]**Product Catalog:** Displays 20 products initially from the secure remote endpoint using clean grid configurations[cite: 6, 7, 15].
* [cite_start]**Detailed Product Cards:** Each catalog card item cleanly renders the product image, product name, price after discount, price before discount (if available), discount percentage badge, stock status (`In Stock` / `Sold Out`), and an interactive wishlist icon[cite: 16, 17, 18].
* [cite_start]**Visual Polish:** Designed with a clean, readable, and highly responsive UI layout using scalable design units[cite: 19].

### 2. Product Details Screen (Core Requirement)
* [cite_start]**Dynamic Routing:** Tapping any product card smoothly navigates to a detailed view, utilizing the product's unique `slug` to fetch specific backend data[cite: 9, 21, 22].
* [cite_start]**Rich Product Presentation:** Showcases an image gallery, product title name, formatted pricing tiers, percentage discount badges, HTML parsed short/long descriptions, user rating metrics, live stock quantities, and a carousel list of related products[cite: 23].
* [cite_start]**Constraint Compliance:** Explicitly excludes "Add to Cart" functionality to align strictly with the assignment criteria[cite: 24].

### 3. State Management & API Pipeline Handling
* [cite_start]**API Isolation:** Application business logic is completely isolated from UI rendering utilizing state management components[cite: 74, 90].
* [cite_start]**State Interceptors:** Features standalone UI representation flows to gracefully catch and handle **Loading**, **Error (with a working Retry button)**, and **Empty Search Results** states[cite: 69, 70, 71, 72].

### 🌟 Bonus Features Achieved
* [cite_start]**Dynamic Infinite Pagination:** Monitors viewport scroll boundaries to pull additional catalog pages on-demand, using locking techniques to block duplicate overlapping API requests, and stopping automatically when no pages remain[cite: 79, 80].
* [cite_start]**Debounced API Remote Search:** Integrates a custom 500ms debounce window to execute searches directly through the server's `name` query parameter, automatically clearing previous lists and resetting pagination indices upon input modifications[cite: 83, 84, 85, 86].
* [cite_start]**Pull-To-Refresh Interface:** Allows users to execute a pull-down gesture on the home feed to flush outdated local arrays and completely rebuild the current data pipeline[cite: 92].
* [cite_start]**Local Wishlist Syncing:** Uses `SharedPreferences` to add or remove favorite items locally[cite: 94]. The product states stay perfectly in sync between the List Screen and the Details Screen.
* [cite_start]**HTML Markup Parser:** Implements rich inline parsing to interpret, sanitize, and display clean text descriptions directly out of raw backend server HTML strings[cite: 96].

---

## ⚙️ Environment & Technical Specifications

This application is built and verified running under the following environment toolchain parameters:

* **Flutter SDK:** `3.38.4` (Channel stable)
* **Dart SDK:** `3.10.3`
* **DevTools:** `2.51.1`
* **Platform Target Support:** Android (API 21+) & iOS (iOS 13.0+)
* [cite_start]**State Management:** `Flutter_Bloc` / `Cubit` [cite: 90]

---

## 🛠️ Architecture & Project Organization

[cite_start]The repository strictly follows **Clean Architecture** conventions to keep the codebase testable, independent, and easily scalable[cite: 74]:

```text
lib/
config /
 route                            # Shared application configurations, routing engines, and themes
├── core/                    
│   ├── cache/                   # Local storage abstractions (CacheData SharedPreferences wrapper)
│   ├── api manager /                 # Network management clients (Dio implementation layer)
│   └── utils/                   # Shared utilities (Debouncer hooks, functional error configurations)
├── features/
│   └── products/                # Independent, self-contained functional feature block
│       ├── data/                # Remote API sources, payload parsers, and structural Data Models [cite: 74]
│       ├── domain/              # Pure business rules, UseCase definitions, and basic Entities [cite: 74]
│       └── presentation/        # State management (Cubits), Screens, and custom atomic UI widgets
