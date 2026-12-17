# Apartex Frontend

Vue.js 3 + Vite + Tailwind CSS + PrimeVue frontend (PWA) for the Apartex multi-property booking and Front Office POS platform.

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or higher
- `npm`

### Installation & Running

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm run dev
   ```
   The app runs on `http://localhost:8080` and proxies `/api` requests to `http://127.0.0.1:8000` (configured in `vite.config.js`).

3. **Build for production**:
   ```bash
   npm run build
   ```

4. **Preview production build**:
   ```bash
   npm run preview
   ```

## 🏗️ Project Structure

```
apartex-frontend/
├── public/
│   ├── logo.svg
│   ├── manifest.json            # PWA web manifest
│   ├── placeholder-apartment.png
│   └── sw.js                    # Service Worker
├── src/
│   ├── api/                     # Axios API modules
│   │   ├── index.js             # Axios client & JWT refresh interceptors
│   │   ├── auth.js
│   │   ├── apartments.js
│   │   ├── availability.js
│   │   ├── bookings.js
│   │   ├── dashboard.js
│   │   ├── loyalty.js
│   │   ├── reviews.js
│   │   ├── uploads.js
│   │   └── wishlist.js
│   ├── components/
│   │   ├── apartments/
│   │   │   └── ApartmentList.vue
│   │   ├── common/
│   │   │   └── NavBar.vue
│   │   ├── dashboard/
│   │   │   ├── ApartmentManager.vue
│   │   │   ├── OwnerStatsCard.vue
│   │   │   ├── PayoutHistoryTable.vue
│   │   │   └── RevenueChart.vue
│   │   ├── ApartmentCard.vue
│   │   ├── AvailabilityCalendar.vue
│   │   ├── BookingForm.vue
│   │   ├── LocationPicker.vue   # Interactive Leaflet coordinate picker
│   │   ├── MapComponent.vue     # Interactive Leaflet discovery map
│   │   ├── OwnerSideNav.vue
│   │   ├── RoomCard.vue
│   │   └── WalkInBookingModal.vue  # Front Office POS modal + printable QR receipt
│   ├── composables/
│   │   └── useCountUp.js
│   ├── router/
│   │   └── index.js             # Vue Router with guest/renter/owner guards
│   ├── stores/                  # Pinia stores
│   │   ├── index.js
│   │   ├── auth.js
│   │   ├── apartments.js
│   │   ├── bookings.js
│   │   ├── currency.js          # USD / ZMW currency conversion & formatting
│   │   ├── dashboard.js
│   │   ├── loyalty.js
│   │   ├── theme.js
│   │   └── wishlist.js
│   ├── utils/
│   │   ├── errorHandler.js
│   │   └── toast.js
│   ├── views/
│   │   ├── HomeView.vue
│   │   ├── LandingView.vue
│   │   ├── HostLandingView.vue
│   │   ├── HelpView.vue
│   │   ├── ApartmentsView.vue
│   │   ├── ApartmentDetailView.vue
│   │   ├── CheckoutView.vue
│   │   ├── BookingsView.vue
│   │   ├── BookingVerifyView.vue   # Public QR receipt verification page
│   │   ├── LoyaltyView.vue
│   │   ├── WishlistView.vue
│   │   ├── ProfileView.vue
│   │   ├── LoginView.vue           # Shared renter (/login) & owner (/owner/login)
│   │   ├── RegisterView.vue        # Shared renter (/register) & owner (/owner/register)
│   │   ├── OwnerHomeView.vue
│   │   ├── OwnerTodayView.vue      # Daily check-ins, check-outs & current guests
│   │   ├── DashboardView.vue
│   │   ├── OwnerApartmentsView.vue
│   │   ├── OwnerBookingsView.vue
│   │   ├── OwnerPayoutsView.vue
│   │   └── NotFoundView.vue
│   ├── App.vue
│   └── main.js
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vercel.json
└── vite.config.js
```

## 🛠️ Tech Stack

- **Vue.js 3** (Composition API) & **Vite**
- **Vue Router 4** & **Pinia**
- **Tailwind CSS** + **PrimeVue 3** + **PrimeIcons** + **Sass**
- **Axios** — HTTP client with JWT request/refresh interceptors
- **Leaflet** (`@vue-leaflet/vue-leaflet`) — Interactive property maps & coordinate picker
- **Chart.js** — Owner revenue & trend charts
- **QRCode** — Printable walk-in receipt verification codes
- **@vueuse/motion** & **vue3-lottie** — Motion transitions and animations
- **date-fns** — Date formatting & calculations

## 🔌 API Configuration & Environment Variables

`src/api/index.js` defaults to `/api` (which Vite proxies to `http://127.0.0.1:8000` in development).

For production deployments (e.g., Vercel), set `VITE_API_BASE_URL` in your environment or `.env`:

```env
VITE_API_BASE_URL=https://your-api-domain.example.com/api
```

## 📦 Available Scripts

- `npm run dev` — Start Vite development server (`http://localhost:8080`)
- `npm run serve` — Alias for `vite`
- `npm run build` — Build production bundle to `dist/`
- `npm run preview` — Preview production build locally

## 🛣️ Routing Summary

- **Public**: `/`, `/landing`, `/host`, `/help`, `/apartments`, `/apartments/:id`, `/bookings/verify/:id`, `/login`, `/register`, `/owner/login`, `/owner/register`
- **Renter (Auth Required)**: `/checkout`, `/bookings`, `/loyalty`, `/wishlist`, `/profile`
- **Owner (Auth Required)**: `/owner`, `/owner/today`, `/dashboard`, `/owner/apartments`, `/owner/bookings`, `/owner/payouts`, `/profile`

## 🚀 Deployment

Configured for **Vercel** via `vercel.json` (SPA fallback rewrite to `/index.html`). Make sure `VITE_API_BASE_URL` is configured in Vercel project settings before deploying.

## 📄 License

MIT License — see [LICENSE](../../LICENSE).
