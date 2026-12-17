# 🗺️ Apartex Product Roadmap

This roadmap tracks completed milestones and future priorities for the Apartex platform. For V2-specific planning, see [docs/V2/ROADMAP.md](./V2/ROADMAP.md).

---

## 🟢 Phase 1: Foundation (Completed)
*Core booking functionality, loyalty, and owner management tools.*

- [x] **Core API**: FastAPI backend with JWT access/refresh authentication.
- [x] **Property Management**: Full CRUD for property owners with image uploads.
- [x] **Booking Engine**: Real-time availability checking, date blocking, and concurrency locks.
- [x] **Loyalty & Referrals**: Multi-tier points system (Bronze–Platinum), checkout point redemption, milestone rewards, and shareable referral codes.
- [x] **Owner Dashboard**: Revenue, ADR, RevPAR, occupancy trends, payout history, and financial CSV export.
- [x] **Modern UI**: Vue 3 + Tailwind CSS + PrimeVue interface with dark/light theme support.

---

## 🟢 Phase 2: Enhanced Experience & Multi-Property V2 (Mostly Completed)
*Expanding beyond apartments and improving guest/host workflows.*

- [x] **🏨 Multi-Property & Rooms**: Apartments, hotels, lodges, and guest houses with unit-level room types (`rooms` table).
- [x] **🛎️ Walk-in POS Desk & QR Receipts**: Offline walk-in booking modal with printable QR verification receipts (`/bookings/verify/:id`).
- [x] **⭐ Advanced Reviews**: Verified stay badges and review image attachments.
- [x] **🗺️ Interactive Map Integration**: Leaflet map discovery, bounding-box search, and owner `LocationPicker`.
- [x] **📱 PWA Support**: Web App Manifest and Service Worker (`public/sw.js`).
- [x] **💱 Multi-Currency Display**: USD and ZMW currency switching (`currencyStore`).
- [x] **🔄 Alembic Migrations**: Versioned database migration scripts in `backend/alembic/`.
- [ ] **🐘 PostgreSQL Production Wiring**: Wire `settings.DATABASE_URL` in `backend/app/database.py` (currently hardcoded to SQLite).
- [ ] **💳 Payment Integration**: Live Mobile Money (MTN/Airtel Zambia) and card payment verification.
- [ ] **📧 Notification System**: WhatsApp/SMS/email alerts for booking confirmations and reminders.

---

## 🟠 Phase 3: Security Hardening, Scaling & Connectivity (Next)
*Production readiness, real-time communication, and scale.*

- [ ] **🛡️ Security Hardening**: Auth/ownership enforcement on all mutation endpoints, strict payout balance validation, safe image upload validation, XSS sanitization, CORS lockdown, and rate limiting.
- [ ] **💬 Real-time Messaging**: In-app chat between guests and property owners.
- [ ] **🔐 Social Login**: Google and phone number sign-in.
- [ ] **🤖 AI Price Optimization**: Dynamic pricing suggestions based on seasonal trends.
- [ ] **🏢 Multi-Property Teams**: Staff roles and front-desk accounts for larger hotels/lodges.

---

## 🔴 Phase 4: Ecosystem Expansion (Long-term)
*Broadening the horizons of Apartex.*

- [ ] **📱 Native Mobile Apps**: Dedicated iOS and Android applications.
- [ ] **🛍️ Experiences Marketplace**: Tours, safaris, and activities alongside stays.
- [ ] **🔌 Developer API**: Public partner API for channel managers and integrations.

---

## 🛠️ Technical Debt & Quality Goals
- **Automated Testing**: Consolidate `backend/tests/` under `pytest` and add frontend unit/E2E coverage.
- **CI/CD**: Automate linting, tests, security audits, and deployments on pull requests.
- **Performance**: Remove per-request `init_db()` overhead in `get_db()` and optimize aggregate queries.
- **Accessibility**: Ensure WCAG 2.1 compliance across guest and owner views.
