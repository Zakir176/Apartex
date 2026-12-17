# 🏨 Apartex

**Apartex** is a premium apartment booking ecosystem designed to bridge the gap between luxury property owners and globetrotting guests. Built with a high-performance FastAPI backend and a reactive Vue.js 3 frontend, it offers a seamless experience for both property management and vacation discovery.

---

## ✨ Project Showcase

### 🌟 Public Landing Page & Guest Discovery
![Apartex Public Landing Page Hero](docs/screenshots/hero.png)
*State-of-the-art public landing page featuring animated trust counters, destination search bar, and popular location tags.*

<div align="center">
  <img src="docs/screenshots/home_app.png" width="48%" />
  <img src="docs/screenshots/checkout.png" width="48%" />
</div>

*Left: Interactive apartment discovery engine & room filter grid. Right: Frictionless guest checkout with free-stay confirmation.*

### 🏢 Front Office POS Desk & Host Portal
<div align="center">
  <img src="docs/screenshots/owner_overview.png" width="48%" />
  <img src="docs/screenshots/owner_apartments.png" width="48%" />
</div>

*Left: Live Front Office POS Desk with real-time date availability checking & printable QR verification receipt generator. Right: Executive property portfolio management.*

<div align="center">
  <img src="docs/screenshots/profile_rewards.png" width="48%" />
  <img src="docs/screenshots/dashboard.png" width="48%" />
</div>

*Left: Account Dashboard with shareable referral code & points redemption. Right: Host RevPAR analytics & Mobile Money (MTN/Airtel) settlement portal.*

---

## 🚀 Vision & Key Features

### 💎 For Guests
- **🔍 Smart Search & Map Discovery**: Filter apartments, hotels, lodges, and guest houses by location, price, capacity, property type, amenities, and interactive Leaflet map bounds.
- **🛏️ Multi-Property & Room Selection**: Book entire apartments or specific room types (Standard, Deluxe, Suite, Chalet) with unit-level availability.
- **📅 Real-time Booking**: Instant confirmation with check-in/out date validation and multi-currency display (USD / ZMW).
- **🏆 Loyalty Rewards & Referrals**: Earn points across Bronze, Silver, Gold, and Platinum tiers, redeem points at checkout, and share referral codes.
- **⭐ Verified Reviews & Wishlist**: Leave verified reviews with photo attachments and curate a saved wishlist.

### 📊 For Property Owners
- **🏠 Multi-Property & Room Management**: Manage apartments, hotels, lodges, and guest houses with room inventory, map location picker, blocked dates, and photo uploads.
- **🛎️ Walk-in POS Desk**: Record instant offline walk-in or phone guest arrivals with real-time date availability checking & overlap prevention.
- **📄 Printable QR Receipts & Verification**: Generate official branded receipts featuring scannable QR verification codes (`/bookings/verify/:id`) for guest check-ins.
- **📈 Advanced Analytics & CSV Export**: Track revenue, ADR, RevPAR, occupancy rates, daily check-ins/check-outs (`Today at a Glance`), and export financial CSV reports.
- **💰 Payout Tracking**: Transparent history of earnings and Mobile Money (MTN/Airtel) or bank transfer payout requests.
- **🛡️ Secure Access**: Role-based JWT authentication separating guest and owner portals.

---

## 🛠️ Tech Stack & Architecture

### Backend (FastAPI)
- **FastAPI**: High-performance Python API framework with OpenAPI documentation.
- **SQLAlchemy 2.0 + Alembic**: Modern ORM and versioned database migrations.
- **JWT Auth**: Token-based authentication with access & refresh token cycles (`bcrypt` password hashing).
- **Pydantic v2**: Schema validation and serialization.

### Frontend (Vue 3)
- **Vue.js 3 + Vite**: Composition API SPA with fast HMR and production bundling.
- **Pinia**: Centralized state management (`auth`, `apartments`, `bookings`, `dashboard`, `loyalty`, `wishlist`, `currency`, `theme`).
- **Tailwind CSS + PrimeVue**: Utility-first styling paired with PrimeVue UI components and `@vueuse/motion` animations.
- **Leaflet + Chart.js + QRCode**: Interactive maps/location picker, host revenue charts, and scannable receipt QR codes.
- **PWA Support**: Web app manifest and Service Worker (`public/sw.js`).

---

## 📈 Project Health & Development
We maintain high standards for code quality and security. For a detailed breakdown of system design, technical debt, and our vision, please refer to:

- 🏗️ **[Architecture Overview](./docs/ARCHITECTURE.md)** - Deep dive into tech stack and data flow.
- 🗄️ **[Database Schema](./docs/DATABASE.md)** - Visual and technical breakdown of the data model.
- 🗺️ **[Project Roadmap](./docs/ROADMAP.md)** & **[V2 Roadmap](./docs/V2/ROADMAP.md)** - Product milestones and upcoming phases.
- 🤝 **[Contributing Guide](./CONTRIBUTING.md)** - How to get involved with the project.

---

## 🏗️ Getting Started

### Prerequisites
- **Python 3.10+**
- **Node.js 18+**
- **SQLite** (Default) or PostgreSQL

### Quick Setup

1. **Backend**:
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate # or venv\Scripts\activate
   pip install -r requirements.txt
   # Create backend/.env with SECRET_KEY=<strong-random-key>
   uvicorn main:app --reload
   ```

2. **Frontend**:
   ```bash
   cd frontend/apartex-frontend
   npm install
   npm run dev
   ```

---

## 🤝 Contributing & License
Contributions are welcome! Please feel free to submit a Pull Request.  
Distributed under the **MIT License**. Created by **Zakir Motala**.


