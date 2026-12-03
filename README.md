<div align="center">

<!-- Hero Banner & Header Logo -->
<a href="https://github.com/TAIJULAMAN/EcommerceWeb-customerSide">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./public/logo-white.png" />
    <source media="(prefers-color-scheme: light)" srcset="./public/logo-dark.png" />
    <img src="./public/logo-white.png" alt="Global Path Liquidators Logo" width="280" />
  </picture>
</a>

<br />
<br />

<a id="overview"></a>

# Global Path Liquidators — Liquidation, Auction & Bin Store Platform

**A full-featured customer-side e-commerce and liquidation marketplace engineered with React 18, TypeScript, Redux Toolkit, and Tailwind CSS — delivering day-wise Bin Store drops, real-time competitive auctions, wholesale pallet/case/truckload manifests, and an integrated customer portal.**

<br />

<a id="tech-stack"></a>

<!-- Tech Stack Badges (for-the-badge style) -->

[![React 18](https://img.shields.io/badge/React%2018-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript 4.9](https://img.shields.io/badge/TypeScript%204.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)](https://redux-toolkit.js.org/)
[![Tailwind CSS 3](https://img.shields.io/badge/Tailwind%20CSS%203-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![React Router 6](https://img.shields.io/badge/React%20Router%206-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![ApexCharts](https://img.shields.io/badge/ApexCharts-008FFB?style=for-the-badge)](https://apexcharts.com/)
[![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
[![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

<br />

<a id="cta-links"></a>

<!-- Live Demo & CTA Links -->
<p align="center">
  <a href="https://www.globalpathliquidators.com/"><b>Explore Live</b></a> &nbsp;•&nbsp;
  <a href="#core-features"><b>Core Features</b></a> &nbsp;•&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#project-structure"><b>Project Structure</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/EcommerceWeb-customerSide/issues"><b>Report Bug</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/EcommerceWeb-customerSide/issues"><b>Request Feature</b></a>
</p>

<br />

<!-- Hero Banner Graphic -->
<img src="./public/hero.jpg" alt="Global Path Liquidators Platform Overview" width="100%" />

</div>

---

## Table of Contents

- [ Title & Value Proposition](#overview)
- [ Tech Stack Badges](#tech-stack)
- [ Live Demo & CTA Links](#cta-links)
- [ Core Features & Storefronts](#core-features)
  - [ Day-Wise Bin Store & Flat-Rate Drops](#bin-store)
  - [ Real-Time Auctions & Competitive Bidding](#real-time-auctions)
  - [ Pallets, Cases & Truckload Manifests](#wholesale-liquidation)
  - [ Customer Dashboard, Orders & Support Hub](#customer-dashboard)
  - [ Cart, Checkout, Subscriptions & Referrals](#checkout-subscriptions)
- [ Engineering Highlights & Architecture](#architecture)
  - [ System Architecture Overview](#system-architecture)
  - [ Storefront & Buyer Capability Matrix](#capability-matrix)
- [ Project Directory Structure](#project-structure)
- [ Developer Info & Socials](#developer-info)
- [ License & Proprietary Notice](#license)

---

<a id="core-features"></a>

## Core Features & Storefronts

Global Path Liquidators unifies retail bin-store shopping, live competitive auctions, and bulk wholesale liquidation into a responsive multi-storefront experience.

<a id="bin-store"></a>

### **Day-Wise Bin Store & Flat-Rate Drops**

- **Weekday Product Schedules (`/bin-store`)**: Organizes inventory across daily bin drops (`BinStoreDayCard`) with active weekday filtering and flat-rate pricing.
- **Category & Price Filtering (`/bin-store/products/:dayName`)**: Dedicated filter controls (`FilterComponent`, `PriceRangeComponent`), product condition badges, and offer eligibility indicators.
- **Detailed Product Views (`/bin-store/product/details/:id`)**: High-resolution photo galleries (`react-photo-view`), store availability checks, and direct cart additions.

<a id="real-time-auctions"></a>

### **Real-Time Auctions & Competitive Bidding**

- **Live Auction Catalog (`/auction-page`)**: Browse active auction listings with real-time countdown timers (`TimeCountDown`), current highest bids, and instant status updates.
- **Bidding History & Management (`/account-my-bidding`)**: Track active bids, inspect single bid breakdowns (`/my-bidding-details/:id`), and complete winning bid payments (`/bid-checkout/:id/:amount`).
- **Automated Bid Checkout**: Seamless transition from winning auction lots to payment confirmation (`BidPaymentPop`, `CheckoutPageBid`).

<a id="wholesale-liquidation"></a>

### **Pallets, Cases & Truckload Manifests**

- **Pallet Storefront (`/pallet-page`)**: Filter liquidation pallets by category and condition, inspect itemized manifest tables (`/manifest-data/:id`), and browse similar lots.
- **Case Lots (`/case-page`)**: Browse case-level wholesale inventory with dedicated filtering (`CaseFilter`), manifest previews (`CaseManifest`), and detail views (`/case/product/details/:id`).
- **Truckload Deals & XLS Viewer (`/truckload-page`)**: Full-truckload wholesale listings complete with an integrated spreadsheet manifest viewer (`/truckload/xls/viewer`).

<a id="customer-dashboard"></a>

### **Customer Dashboard, Orders & Support Hub**

- **Executive Buyer Dashboard (`/dashboard`)**: KPI counters (`DashboardCounter`), visual analytics powered by ApexCharts, active order summaries, and quick account navigation.
- **Order History & Shipment Tracking (`/order-history`, `/shipment-status`)**: End-to-end order lifecycle visibility with granular order detail views (`/order-details/:id`).
- **Support Tickets & Live Messaging (`/ticket`, `/messaging`, `/support-chat`)**: Integrated support ticket creation, threaded replies (`/replyTicket/:ticketId`), real-time messaging, and notification feeds (`/notifications`).

<a id="checkout-subscriptions"></a>

### **Cart, Checkout, Subscriptions & Referrals**

- **Protected Cart & Checkout (`/cart`, `/checkout`)**: Authenticated routes guarded by `RequireAuth` with contact info, shipping address, and payment method steps.
- **Membership Subscriptions (`/subscription`, `/subscriptions`)**: Tiered buyer membership plans and recurring subscription management.
- **Referral Tracking & Resource Center (`/my-reffer-list`, `/resources`)**: Referral tracking lists alongside buyer resources covering Industry Terms (`/industry-terms-definitions`), Product Conditions (`/product-conditions`), Shipping Info (`/shipping-information`), Facility Visits (`/facility-visits`), and FAQs (`/faqs`).

---

<a id="architecture"></a>

## Engineering Highlights & Architecture

<a id="system-architecture"></a>

### System Architecture Overview

The customer-side application leverages React 18 with TypeScript, modular RTK Query API slices under `src/features/api/`, and route-level authentication guards.

```
+-----------------------------------------------------------------------------------+
|                        Client Presentation Layer (React 18 + TS)                  |
|   React Router v6 | Tailwind CSS 3 | Headless UI | Heroicons | ApexCharts         |
+-----------------------------------------------------------------------------------+
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    ▼ (Protected Route Guards)                  ▼ (Modular RTK Query)
+---------------------------------------------+   +---------------------------------+
|          Auth & Navigation Layer            |   |     Redux Store & API Slices    |
|   RequireAuth | ScrollToTop | SiteHeader    |   |   auctionApi | binStore | cart  |
|   Account, Cart & Bid Checkout Flows        |   |   palletApi | caseApi | order   |
+---------------------------------------------+   +---------------------------------+
                                          │
                                          ▼ (REST / JSON via Axios & Fetch Base)
+-----------------------------------------------------------------------------------+
|                           Backend E-Commerce & Liquidation API                    |
|   Auction Engine | Bin Drops | Manifests & Truckloads | Orders | Tickets & Chat   |
+-----------------------------------------------------------------------------------+
```

<a id="capability-matrix"></a>

### Storefront & Buyer Capability Matrix

| Storefront & Platform Domain    | Guest Visitor | Registered Buyer | Auction Bidder | Member Subscriber |
| :------------------------------ | :-----------: | :--------------: | :------------: | :---------------: |
| **Bin Store & Daily Drops**     |  Browse Only  |   Full Access    |  Full Access   |    Full Access    |
| **Pallets, Cases & Truckloads** | View Listings |   Full Access    |  Full Access   |    Full Access    |
| **Manifest & XLS Inspection**   | View Summary  |   Full Access    |  Full Access   |    Full Access    |
| **Live Auctions & Bidding**     |   View Only   |    Place Bids    |  Track & Win   |  Priority Access  |
| **Cart, Orders & Checkout**     |      ❌       |   Full Access    |  Bid Checkout  |    Full Access    |
| **Dashboard, Tickets & Chat**   |      ❌       |   Full Access    |  Full Access   |    Full Access    |
| **Referrals & Subscriptions**   |  View Plans   |   Manage Plan    |  Manage Plan   |   Full Benefits   |

---

<a id="project-structure"></a>

## Project Directory Structure

```plaintext
EcommerceWeb-customerSide/
├── public/                             # Static assets, manifests, logo variants & SPA redirects
│   ├── hero.jpg                        # Storefront landing showcase banner
│   ├── logo-dark.png                   # Transparent dark logo for light mode README
│   ├── logo-white.png                  # Transparent white logo for dark mode README
│   ├── index.html                      # Application HTML shell (Global Path Liquidators)
│   └── _redirects                      # Client-side SPA rewrite configuration
├── src/                                # TypeScript & React application source
│   ├── components/                     # Reusable UI cards, modals, sliders, headers & filters
│   ├── containers/                     # Page & storefront feature modules
│   │   ├── AccountPage/                # Profile, password, billing, saved lists & orders
│   │   ├── AuctionPage/                # Live auction catalog, cards & bid product details
│   │   ├── BinStore/                   # Day-wise bin store drops, filters & item details
│   │   ├── CasesPage/                  # Case lots, filters & manifest inspection
│   │   ├── Chat/                       # Customer support live chat interface
│   │   ├── DashboardPage/              # Buyer dashboard, orders, shipments, tickets & alerts
│   │   ├── MyBidding/                  # Active bids, bid payment modal & referral list
│   │   ├── PageCheckout/               # Standard & winning-bid checkout workflows
│   │   ├── PageHome/                   # Storefront landing pages & featured deal sections
│   │   ├── PalletPage/                 # Pallet listings, filters & manifest tables
│   │   ├── ProductDetailPage/          # Product detail views, countdowns & shopping cart
│   │   ├── Resources/                  # FAQs, shipping info, facility visits & industry terms
│   │   └── TruckloadPage/              # Truckload lots & XLS manifest viewer
│   ├── features/                       # Redux Toolkit store & modular RTK Query API slices
│   │   ├── api/                        # 16 domain APIs (auction, binStore, pallet, case, cart, etc.)
│   │   └── store.ts                    # Central Redux store configuration
│   ├── images/                         # Brand SVGs, product previews, icons & illustrations
│   ├── privateroute/                   # Route authentication guard (`Requireauth.tsx`)
│   ├── routers/                        # Central React Router v6 route definitions
│   ├── shared/                         # Shared primitives (Button, Input, Modal, Header, Footer)
│   ├── styles/                         # SCSS theme colors, custom utilities & typography
│   ├── utils/                          # API configuration (`config.ts`) & helper utilities
│   ├── App.tsx                         # Root application component
│   └── index.tsx                       # React DOM entrypoint
├── package.json                        # Dependencies, scripts & ESLint configuration
├── postcss.config.js                   # PostCSS configuration with Tailwind & Autoprefixer
├── README.md                           # Comprehensive documentation
├── tailwind.config.js                  # Custom Tailwind CSS color & theme configuration
├── tsconfig.json                       # TypeScript compiler configuration
└── vercel.json                         # Vercel SPA rewrite rules
```

---

<a id="developer-info"></a>

## Developer Info & Socials

EcommerceWeb (Global Path Liquidators — Customer Side) is engineered and maintained by:

- **Md Shah Aman Patwary** — _Frontend & Full-Stack Software Engineer_
  - 🌐 GitHub: [@TAIJULAMAN](https://github.com/TAIJULAMAN)
  - 💼 LinkedIn: [shahamanpatwary](https://www.linkedin.com/in/shahamanpatwary/)
  - 📧 Email: [mdshahamanpatwary@gmail.com](mailto:mdshahamanpatwary@gmail.com)

---

<a id="license"></a>

## License & Proprietary Notice

Copyright © 2026 Global Path Liquidators. All rights reserved.

This software and its storefront modules, auction interfaces, and manifest viewers are proprietary. Unauthorized copying, distribution, or commercial exploitation without prior written consent is strictly prohibited.

<div align="center">
  <b>Built with ❤️ to power seamless liquidation shopping, live auctions, and wholesale deals</b>
</div>
