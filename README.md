# ☕ BEAU CAFÉ — Specialty Coffee & Gastronomy Platform

<div align="center">

[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Motion](https://img.shields.io/badge/Motion-React-FF4154?style=for-the-badge)](https://motion.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-C9A86A?style=for-the-badge)](LICENSE)

<p align="center">
  <strong>An editorial-grade digital sanctuary for specialty coffee, slow living, artisanal dining, and seamless guest hospitality.</strong>
</p>

[Explore Menu](#-menu--beverage-program) • [Book a Table](#-table-reservation-engine) • [Live Order Flow](#-multi-fulfillment-ordering--checkout) • [Manager Dashboard](#-manager-operations-command-center) • [Setup Guide](#-getting-started)

---

</div>

## 📖 Overview

**BEAU CAFÉ** is an artisanal café web platform and digital hospitality management system. Designed around the philosophy of *"Coffee, food & beautiful moments"*, it bridges the physical café experience with a digital interface.

Built with **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Motion**, BEAU CAFÉ delivers sub-second client navigation, persistent order and booking states, interactive item customization, and a comprehensive real-time management dashboard for front-of-house and kitchen staff.

---

## 📑 Table of Contents

- [Key Features & User Experiences](#-key-features--user-experiences)
  - [1. Artisanal Menu & Customizer](#1-curated-artisanal-menu--beverage-program)
  - [2. Table Reservation Engine](#2-real-time-table-reservation-engine)
  - [3. Multi-Fulfillment Ordering](#3-multi-fulfillment-ordering--checkout)
  - [4. Sanctuaries & Flagship Locations](#4-flagship-locations--sanctuaries)
  - [5. Private Events & High Tea Salons](#5-private-events--high-tea-salons)
  - [6. Guest Account Portal](#6-guest-account-portal)
  - [7. Manager Operations Command Center](#7-manager-operations-command-center)
- [Design System & Aesthetics](#-design-system--aesthetics)
- [Tech Stack & Libraries](#-tech-stack--libraries)
- [Project Architecture](#-project-directory-structure)
- [State Management & Persistence](#-state-management--data-flow)
- [Getting Started](#-getting-started)
- [Available Scripts](#-available-scripts)
- [Promo Codes for Testing](#-sample-promo-codes)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Key Features & User Experiences

### 1. Curated Artisanal Menu & Beverage Program
- **12 Gastronomic Categories**: Specialty Coffee, Artisanal Tea, Breakfast, Brunch, Sourdough Sandwiches, Seasonal Salads, Handmade Pasta, Desserts, French Viennoiserie, Cold Drinks, and Signature Elixirs.
- **Deep Item Customizer Modal**:
  - Milk alternatives (*Oat Milk, Almond Milk, Soy Milk, Whole Farm Dairy*).
  - Sweetness selector (*Unsweetened, 25%, 50%, 100%*).
  - Temperature toggles (*Hot / Iced*).
  - Extra espresso shots and gourmet syrups (*Madagascar Vanilla, Salted Caramel, Hazelnut*).
  - Custom barista kitchen instructions input.
- **Instant Search & Multi-Tag Filtering**:
  - Filter by dietary flags: **Vegetarian**, **Plant Vegan**, or **Chef's Bestseller**.
  - Sort by: *Popularity*, *Price: Low to High*, *Price: High to Low*, or *Alphabetical*.

### 2. Real-Time Table Reservation Engine
- **Multi-Location Sanctuary Selector**: Choose between *Colaba Flagship*, *Riverside Promenade*, or *Garden Glasshouse*.
- **Party Size & Seating Zone Flexibility**: Accommodates 1 to 16 guests with preference selection:
  - 🌿 *Outdoor Garden Terrace*
  - 🛋️ *Indoor Heritage Salon*
  - 🪟 *Sunlit Window Alcove*
  - 📚 *Quiet Corner Pod*
- **Availability Engine**: Time-slot generation with capacity validations.
- **Instant Management**: One-click Google Calendar integration (`.ics`), booking modification dialog, and instant cancellations.

### 3. Multi-Fulfillment Ordering & Checkout
- **Three Fulfillment Modes**:
  1. **Dine-in**: Table number input with instant kitchen routing.
  2. **Pickup / Takeaway**: Time-slotted pickup scheduling.
  3. **Home Delivery**: Full address form with pin-code verification and delivery fee calculations.
- **Dynamic Promo Engine**: Real-time validation for codes (`BEAU10`, `WELCOME`, `BEAU20`) with instant recalculation of subtotal, tax (5% GST), and delivery fees.
- **Live Kitchen Order Tracker**: Visual milestone progression (*Received ➔ Preparing ➔ Ready ➔ Completed*) with digital receipt generator and re-order shortcuts.

### 4. Flagship Locations & Sanctuaries
- Interactive location profiles with operating hours, contact telephone lines, physical addresses, and interactive directions.
- Amenity badges: *High-Speed Fiber Wi-Fi, Pet-Friendly Verandas, Valet Parking, Outdoor Terraces, Acoustic Quiet Booths*.

### 5. Private Events & High Tea Salons
- Curated venue spaces (*The Botanical Glasshouse, Riverside Promenade Veranda, The Private Oak Salon*).
- Tiered event packages (*The Botanical Soirée, Artisanal High Tea, The Coffee Cupping Masterclass*).
- Integrated inquiry dispatch system for bespoke events, bridal showers, and corporate retreats.

### 6. Guest Account Portal
- **Active & Historical Orders**: View complete digital receipts, order breakdowns, fulfillment types, and single-click tray re-orders.
- **Active Table Bookings**: Check upcoming reservation dates, guest counts, and modify party size or time.
- **Saved Favourites**: Instant access to your bookmarked drinks and dishes.
- **Profile Preferences**: Saved guest contact details and default preferred café location.

### 7. Manager Operations Command Center
- **Live Business Metrics**: Today's gross sales volume, active kitchen tickets, booked table count, and guest satisfaction ratings.
- **Real-Time Kitchen Queue**: Live ticket stream with one-click status transitions (*Received ➔ Preparing ➔ Ready ➔ Completed ➔ Cancelled*).
- **Floor Seating Manager**: Check-in guests and mark tables as *Seated* or *Completed*.
- **Live Menu & Stock Inventory**: Real-time toggle to 86 / mark items as *Sold Out* or toggle *Chef's Bestseller* status across the entire app instantly.

---

## 🎨 Design System & Aesthetics

The design follows an **anti-slop, editorial philosophy** tailored to luxury gastronomy:

| Token | Hex / Value | Purpose |
| :--- | :--- | :--- |
| **Canvas Background** | `#FAF7F2` | Warm porcelain neutral for soft, glare-free readability |
| **Deep Espresso** | `#2C1D14` | High-contrast dark charcoal for typography & primary accents |
| **Heritage Brass Gold** | `#C9A86A` | Premium accent color for badges, star ratings, and highlights |
| **Soft Sand / Linen** | `#EDE6DC` | Card borders, secondary containers, and neutral tag fills |
| **Warm Stone** | `#8C7A6B` | Secondary body text, timestamps, and subtle UI labels |
| **Display Font** | `Playfair Display / Serif` | High-contrast editorial display font for headers and hero text |
| **Body Font** | `Plus Jakarta Sans / Inter` | High-legibility modern sans-serif for UI density |

---

## 🛠️ Tech Stack & Libraries

- **Core Framework**: [React 19](https://react.dev/)
- **Language**: [TypeScript 5.5+](https://www.typescriptlang.org/)
- **Bundler & Dev Server**: [Vite 6.0](https://vitejs.dev/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **Animations**: [Motion](https://motion.dev/)
- **Iconography**: [Lucide React](https://lucide.dev/)
- **Storage**: Client-Side Persistent LocalStorage State

---

## 📁 Project Directory Structure

```text
beau-cafe/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── cards/
│   │   │   └── MenuCard.tsx              # Interactive item card with customization & favorites
│   │   ├── layout/
│   │   │   ├── Navbar.tsx                # Navigation header with cart badge & route drawer
│   │   │   ├── Footer.tsx                # Brand footer, newsletter, and opening schedules
│   │   │   └── ToastContainer.tsx        # Animated floating toast notifications
│   │   └── modals/
│   │       ├── ItemDetailModal.tsx       # Milk, sweetness, extra shots customizer modal
│   │       ├── ModifyReservationModal.tsx # Guest booking editor modal
│   │       ├── SearchModal.tsx           # Global search with instant menu filtering
│   │       └── LightboxModal.tsx         # Fullscreen visual gallery lightbox
│   ├── context/
│   │   └── AppContext.tsx                # Global React Context (Cart, Orders, Bookings, Menu, Toasts)
│   ├── data/
│   │   ├── menuData.ts                   # 12-category artisanal menu catalog with dietary attributes
│   │   ├── locationsData.ts              # Flagship café locations, amenities, and addresses
│   │   ├── galleryData.ts                # High-resolution gallery & atmosphere photography
│   │   └── reviewsData.ts                # Verified guest reviews & specialty coffee origin specs
│   ├── pages/
│   │   ├── HomePage.tsx                  # Hero, roastery manifesto, bestsellers, reviews
│   │   ├── MenuPage.tsx                  # Searchable, filterable menu with live dietary tags
│   │   ├── AboutPage.tsx                 # Coffee sourcing, farm ethics, and founding history
│   │   ├── GalleryPage.tsx               # Curated atmospheric photography mosaic
│   │   ├── ReservationsPage.tsx          # Real-time multi-step table booking workflow
│   │   ├── LocationsPage.tsx             # Flagship directory, hours, and navigation details
│   │   ├── EventsPage.tsx                # Private events, salon rentals, and inquiry dispatcher
│   │   ├── ContactPage.tsx               # Direct contacts, inquiries form, and FAQ accordion
│   │   ├── CartPage.tsx                  # Shopping tray, item breakdown, and promo codes
│   │   ├── CheckoutPage.tsx              # Multi-fulfillment checkout & payment simulator
│   │   ├── OrderConfirmationPage.tsx     # Order status timeline, live tracking, and digital receipt
│   │   ├── AccountPage.tsx               # Guest history, active bookings, and saved items
│   │   └── AdminDashboardPage.tsx        # Staff command center (Live orders, floor, inventory)
│   ├── types.ts                          # Unified TypeScript types, interfaces, and enums
│   ├── App.tsx                           # Root application component with hash router
│   ├── main.tsx                          # React 19 DOM bootstrap
│   └── index.css                         # Tailwind CSS v4 styling rules
├── metadata.json                         # Project metadata configuration
├── package.json                          # Dependencies and NPM scripts
├── tsconfig.json                         # TypeScript configuration
└── vite.config.ts                        # Vite configuration
```

---

## 🔄 State Management & Data Flow

BEAU CAFÉ uses a centralized `AppContext` providing reactive state across the application:
1. **Cart & Item Customization**: Stores selected options (milk type, sweetness, temperature, extra shots, kitchen notes) per item.
2. **Orders Pipeline**: Simulates the full lifecycle from placement through kitchen preparation and fulfillment with persistent localStorage.
3. **Table Bookings**: Supports creation, modification, status progression (*Confirmed ➔ Seated ➔ Completed*), and cancellation.
4. **Menu Stock State**: Real-time toggling of out-of-stock items (86'd) and bestseller badges reflected instantly across the UI.
5. **Guest Profile & Favorites**: Persists user contact details, favorite location, and bookmarked dishes.

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js** (v18.0.0 or higher recommended)
- **npm** (v9.0.0 or higher) or **yarn** / **pnpm**

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/beau-cafe.git
   cd beau-cafe
   ```

2. **Install project dependencies**:
   ```bash
   npm install
   ```

3. **Start the local development server**:
   ```bash
   npm run dev
   ```

4. **Open in your browser**:
   Navigate to `http://localhost:3000` to view the application.

---

## 💻 Available Scripts

In the project directory, you can run:

| Command | Action |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server on port `3000` with instant preview |
| `npm run build` | Compiles TypeScript and creates an optimized production bundle in `/dist` |
| `npm run preview` | Locally serves the production build for testing |
| `npm run lint` | Runs `tsc --noEmit` to validate all TypeScript types and imports |

---

## 🏷️ Sample Promo Codes

Test the shopping cart promo validation with these codes at checkout:

| Promo Code | Discount | Terms |
| :--- | :--- | :--- |
| `BEAU10` | **10% OFF** | Valid on any order |
| `WELCOME` | **15% OFF** | Welcome gift for new guests |
| `BEAU20` | **20% OFF** | Special connoisseur discount |

---

## 🤝 Contributing

Contributions, feature suggestions, and pull requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/SignatureDrink`)
3. Commit your changes (`git commit -m "feat: add Nitro Cold Brew to menu"`)
4. Push to the branch (`git push origin feature/SignatureDrink`)
5. Open a **Pull Request**

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use and adapt this project for personal and commercial applications.

---

<div align="center">
  <sub>Crafted with passion for specialty coffee, slow mornings, and fine food.</sub>
</div>
