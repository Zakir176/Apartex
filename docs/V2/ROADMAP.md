# 🗺️ Apartex V2 Product Roadmap

This roadmap tracks the **V2 Multi-Property & Front Office POS** evolution of Apartex alongside subsequent phases.

---

## 🟢 Phase 1: Foundation (Completed)
*Core booking functionality and owner tools.*

- [x] **Core API**: FastAPI backend with JWT authentication (`auth_enhanced.py`).
- [x] **Listing Management**: CRUD operations for property owners.
- [x] **Booking Engine**: Real-time availability, blocked dates, and reservation logic.
- [x] **Loyalty & Referrals**: Tiered points earning, checkout redemption, milestone rewards, and referral codes.
- [x] **Owner Dashboard**: Revenue, ADR, RevPAR analytics, payout history, and CSV export.
- [x] **Responsive UI**: Vue 3 + Tailwind CSS + PrimeVue frontend with Leaflet maps and PWA support.

---

## 🟡 Phase 2: Multi-Property Expansion + Walk-in Booking (V2 — In Progress / Core Shipped)
*Expanding from apartments-only to all accommodation types, and adding offline-first front-desk booking support.*

- [x] **🏨 Multi-property type support**: Hotels, lodges, and guest houses alongside apartments (`properties.property_type`, `star_rating`).
- [x] **🛏️ Room model**: Multiple bookable room types per property (`rooms` table with `total_units` inventory tracking).
- [x] **🚶 Walk-in Booking (POS mode)**: Front Office POS modal (`WalkInBookingModal.vue`) recording guest name, phone, dates, room type, and payment method (`cash`, `mobile_money`, `card`, `bank_transfer`) with printable QR receipts and public verification (`/bookings/verify/:id`).
- [x] **🏷️ Property type filters**: Browse and filter by Apartment / Hotel / Lodge / Guest House, amenities, and map bounds.
- [x] **🔄 Alembic migrations**: Versioned migration scripts in `backend/alembic/` (`a45c016ae33d`, `b1c2d3e4f5a6`).
- [ ] **🐘 PostgreSQL**: Wire `settings.DATABASE_URL` in `app/database.py` and deploy PostgreSQL in production (currently hardcoded to SQLite).

---

## 🟠 Phase 3: Revenue, Security & Connectivity (Next)
*Payment processing, security hardening, notifications, and platform reach.*

- [ ] **🛡️ Security Hardening**: Lock down mutation endpoints, payout balance checks, file upload validation, receipt HTML escaping, CORS rules, and auth rate limiting.
- [ ] **💳 Payment Integration**: Live Mobile Money (MTN/Airtel Zambia) + card payment gateway verification.
- [ ] **📧 Notification System**: WhatsApp/SMS booking confirmations and check-in reminders.
- [ ] **💬 Real-time Messaging**: In-app chat between guests and property owners.
- [x] **⭐ Advanced Reviews**: Image uploads in reviews (`review_images`) and verified stay badges (`is_verified`).
- [ ] **🔐 Social Login**: Google and phone number login.

---

## 🔴 Phase 4: Ecosystem Expansion (Long-term)
*Broadening the horizons of Apartex.*

- [ ] **📱 Native Mobile Apps**: Dedicated iOS and Android applications.
- [x] **🤝 Referral Program (MVP)**: Shareable referral codes and signup bonus points (pending verification/anti-abuse hardening).
- [ ] **🛍️ Experiences Marketplace**: Booking tours and activities alongside stays.
- [ ] **🔌 Developer API**: Public API for third-party integrations.

---

## 🛠️ Technical Debt & Quality Goals
- **Unit & Integration Testing**: Expand `pytest` coverage across backend routers/services and add frontend tests.
- **CI/CD**: Automate test runs, dependency audits, and deployment pipelines.
- **Performance**: Remove per-request `init_db()` calls in `get_db()` and optimize database queries.
- **Accessibility**: Ensure WCAG 2.1 compliance across the frontend.
