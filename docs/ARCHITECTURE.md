# 🏗️ Apartex Architecture Overview

This document provides a high-level overview of the Apartex system architecture, data flow, and technical design decisions.

---

## 🛰️ System Context
Apartex is a decoupled full-stack web application consisting of a Vue 3 SPA/PWA frontend and a FastAPI REST API backend.

```mermaid
graph LR
    User((Guest / Owner)) --> Frontend[Vue 3 + Vite PWA]
    Frontend -- REST API /api/* + JWT --> Backend[FastAPI Backend]
    Backend --> DB[(SQLite Dev / PostgreSQL Prod)]
    Backend --> Static[Static Uploads /static]
```

---

## 📱 Frontend Architecture (Vue 3)

The frontend (`frontend/apartex-frontend/`) is built with **Vue 3** (Composition API), **Vite**, **Tailwind CSS**, and **PrimeVue**.

### 🧩 Core Modules
- **Views (`src/views/`)**: Page-level components for guests (`HomeView`, `LandingView`, `ApartmentsView`, `ApartmentDetailView`, `CheckoutView`, `BookingsView`, `LoyaltyView`, `WishlistView`, `ProfileView`, `BookingVerifyView`, `HostLandingView`, `HelpView`) and owners (`OwnerHomeView`, `OwnerTodayView`, `DashboardView`, `OwnerApartmentsView`, `OwnerBookingsView`, `OwnerPayoutsView`).
- **Components (`src/components/`)**: Reusable UI components including `ApartmentCard`, `RoomCard`, `BookingForm`, `AvailabilityCalendar`, `WalkInBookingModal` (Front Office POS desk & printable QR receipt), `MapComponent`, `LocationPicker`, `OwnerSideNav`, and dashboard widgets (`ApartmentManager`, `OwnerStatsCard`, `PayoutHistoryTable`, `RevenueChart`).
- **Stores (`src/stores/`)**: Pinia stores for `auth`, `apartments`, `bookings`, `dashboard`, `loyalty`, `wishlist`, `currency` (USD/ZMW), and `theme`.
- **API Client (`src/api/`)**: Axios instance (`src/api/index.js`) defaulting to `/api` (or `VITE_API_BASE_URL`) with request/response interceptors for Bearer token injection and automatic refresh queuing on `401 Unauthorized`.
- **Router (`src/router/index.js`)**: Role-based navigation guards distinguishing public guest routes, renter-only routes, owner-only routes, and the public QR verification route (`/bookings/verify/:id`).
- **PWA (`public/manifest.json`, `public/sw.js`)**: Installable web app shell and Service Worker.

### 🔐 Authentication Flow
1. User logs in via `LoginView` (renter at `/login`, owner at `/owner/login`).
2. Backend (`POST /api/auth-enhanced/simple-login` or `/login`) validates credentials and returns a JWT `access_token` and `refresh_token`.
3. `authStore` stores the access token in `localStorage` and loads the profile via `GET /api/auth-enhanced/me`.
4. Axios request interceptor attaches `Authorization: Bearer <token>` to API calls.
5. On `401 Unauthorized`, the response interceptor attempts token refresh via `POST /api/auth-enhanced/refresh` (if a refresh token is stored) or clears credentials and redirects to `/login` or `/owner/login`.

---

## ⚙️ Backend Architecture (FastAPI)

The backend (`backend/`) follows a layered architecture mounted under the `/api` prefix in `main.py`:

### 📁 Layered Structure
- **Routers (`app/routers/`)**:
  - `/api/auth-enhanced` — Registration (with referral codes), login, refresh, profile read/update, logout.
  - `/api/properties` (with hidden v1 alias `/api/apartments`) — Multi-property CRUD and search (city, price, capacity, property type, amenities, map bounding box).
  - `/api/rooms` — Room-type CRUD for hotels, lodges, and guest houses.
  - `/api/bookings` — Online bookings (with loyalty points redemption and `with_for_update()` locking), owner walk-in POS bookings, availability checks, booked-date calendar feed, and public QR verification (`/verify/{booking_id}`).
  - `/api/availability` — Owner date blocking/unblocking (`BlockedDate`).
  - `/api/loyalty` — Loyalty status, tiers, rewards list, reward redemption, and booking completion.
  - `/api/dashboard` — Owner revenue/ADR/RevPAR/occupancy analytics, payout history/requests, and financial CSV export.
  - `/api/reviews` — Verified guest reviews with optional image URLs.
  - `/api/wishlist` — Authenticated user saved properties.
  - `/api/upload` — Image upload endpoint (`POST /api/upload/images`), statically served at `/static`.
- **Services (`app/services/`)**: Business logic for analytics (`dashboard_service.py`) and loyalty tiers/points/rewards (`loyalty_service.py`).
- **Models (`app/models/`)**: SQLAlchemy 2.0 ORM models (`User`, `Property`, `Room`, `Booking`, `LoyaltyReward`, `Payout`, `Review`, `ReviewImage`, `Wishlist`, `ApartmentImage`, `BlockedDate`).
- **Schemas (`app/schemas/`)**: Pydantic v2 request/response models.
- **Core (`app/core/`)**: Environment-driven `Settings` (`config.py`) and password/JWT helpers (`security.py`).
- **Migrations (`alembic/`)**: Alembic revision scripts for V2 schema evolution (`properties`, walk-in columns, `rooms`).

### 🗄️ Database Design
The application uses **SQLAlchemy 2.0** with **Alembic** migrations. SQLite is currently hardcoded in `app/database.py` for local development, while `app/core/config.py` declares `DATABASE_URL` and `psycopg2-binary` is included for PostgreSQL deployment. See [DATABASE.md](./DATABASE.md) for the full schema.

---

## 🛠️ Key Technical Decisions

### 🎨 Tailwind CSS + PrimeVue Design System
The frontend combines **Tailwind CSS** utility classes with **PrimeVue** data/form components (`DataTable`, `Dialog`, `Tag`, `Skeleton`, `Password`), custom brand tokens (`src/assets/styles/global.css`), and `@vueuse/motion` transitions.

### 🏨 Multi-Property & Unit-Level Room Model (V2)
Apartex evolved from single-unit apartments to support four accommodation types (`apartment`, `hotel`, `lodge`, `guest_house`). Apartments are booked directly on `properties`, whereas multi-room properties attach `rooms` rows with `total_units` capacity tracking.

### 🔒 Concurrency Control on Bookings
`create_booking` and `create_walk_in_booking` use SQLAlchemy `.with_for_update()` row-level locks on `Property` (and `Room` when applicable) to serialize concurrent reservations in PostgreSQL and prevent double-bookings.

---

## 🚀 Deployment Strategy
- **Frontend**: Built with `npm run build` (`vite build`) and deployed to Vercel (`apartex.vercel.app`) with SPA rewrites in `vercel.json`.
- **Backend**: FastAPI app served via Uvicorn/Gunicorn. All API routes live under `/api`.
- **Proxy vs. Production**: Vite proxies `/api` → `http://127.0.0.1:8000` in development (`vite.config.js`), whereas production builds require setting `VITE_API_BASE_URL` to the deployed backend API URL.

## ✅ Current Status & Known Gaps (reviewed December 2026)
- Backend runs cleanly with SQLite auto-initialization, Alembic migrations, and demo seed helpers (`app/scripts/seed_demo_data.py`).
- `app/database.py` still hardcodes `sqlite:///./apartex.db` rather than reading `settings.DATABASE_URL` (wiring `settings.DATABASE_URL` is needed before switching to PostgreSQL).
- `backend/tests/` contains both pytest-style test suites (`test_room_model.py`, `test_rooms_router.py`, `test_phase2_bookings.py`, `test_api_authorization.py`) and older standalone scripts.
- Online checkout currently operates in free-booking mode (instant confirmation without an external payment gateway integration).
