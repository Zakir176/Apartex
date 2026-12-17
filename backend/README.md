# Apartex Backend

FastAPI-based REST API for the Apartex multi-property booking and Front Office POS platform.

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- `pip` (Python package manager)
- SQLite (default for local development) or PostgreSQL (for production)

### Installation

1. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**:

   Create a `.env` file in `backend/` (`SECRET_KEY` is required — the app will refuse to start without it):
   ```env
   DATABASE_URL=sqlite:///./apartex.db
   SECRET_KEY=replace-with-a-strong-random-secret
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   BCRYPT_ROUNDS=12
   ```

   > **Note:** `app/database.py` currently hardcodes `sqlite:///./apartex.db`. Update `app/database.py` to consume `settings.DATABASE_URL` when deploying with PostgreSQL.

4. **Run database migrations (optional for fresh SQLite, required for schema upgrades)**:
   ```bash
   alembic upgrade head
   ```

5. **Run the server**:
   ```bash
   uvicorn main:app --reload
   ```

   The API will be available at `http://localhost:8000` (all REST endpoints are mounted under `/api`).

## 📚 API Documentation

Once the server is running:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
- **Health Root**: `http://localhost:8000/`

## 🏗️ Project Structure

```
backend/
├── alembic/                    # Alembic database migrations
│   ├── env.py
│   └── versions/
├── app/
│   ├── core/
│   │   ├── config.py           # Pydantic BaseSettings (.env)
│   │   └── security.py         # Password hashing & JWT utilities
│   ├── database.py             # SQLAlchemy engine, SessionLocal, Base, get_db
│   ├── models/
│   │   ├── user.py             # User (guest/owner, loyalty, referrals)
│   │   ├── apartment.py        # Property (apartment, hotel, lodge, guest_house)
│   │   ├── room.py             # Room (multi-unit room categories)
│   │   ├── booking.py          # Booking (online + walk-in POS bookings)
│   │   ├── loyalty.py          # LoyaltyReward
│   │   ├── payout.py           # Payout
│   │   ├── review.py           # Review
│   │   ├── review_image.py     # ReviewImage
│   │   ├── apartment_image.py  # ApartmentImage
│   │   ├── blocked_date.py     # BlockedDate
│   │   └── wishlist.py         # Wishlist
│   ├── routers/
│   │   ├── auth_enhanced.py    # Auth, JWT refresh, user profile
│   │   ├── apartments.py       # /api/properties (+ /api/apartments v1 alias)
│   │   ├── rooms.py            # /api/rooms
│   │   ├── bookings.py         # /api/bookings (online, walk-in, availability, QR verify)
│   │   ├── availability.py     # /api/availability (owner date blocking)
│   │   ├── loyalty.py          # /api/loyalty
│   │   ├── dashboard.py        # /api/dashboard (analytics, payouts, CSV export)
│   │   ├── reviews.py          # /api/reviews
│   │   ├── wishlist.py         # /api/wishlist
│   │   └── uploads.py          # /api/upload
│   ├── schemas/                # Pydantic v2 schemas
│   ├── services/
│   │   ├── dashboard_service.py
│   │   └── loyalty_service.py
│   └── scripts/
│       └── seed_demo_data.py   # Demo data seeder
├── tests/                      # Pytest suites and test helpers
├── uploads/                    # Uploaded static files (mounted at /static)
├── alembic.ini
├── main.py                     # FastAPI app entry point
└── requirements.txt
```

## 🔌 API Endpoints

All routes are served under the `/api` prefix:

### Authentication (`/api/auth-enhanced`)
- `POST /api/auth-enhanced/register` — Register a new user (`renter` or `owner`, optional `referral_code`)
- `POST /api/auth-enhanced/login` — OAuth2 form login (returns access + refresh tokens)
- `POST /api/auth-enhanced/simple-login` — JSON login (returns access + refresh tokens)
- `POST /api/auth-enhanced/refresh` — Mint a new access token from a refresh token
- `GET /api/auth-enhanced/me` — Get current authenticated user profile
- `PUT /api/auth-enhanced/me` — Update current user's profile (`full_name`)
- `POST /api/auth-enhanced/logout` — Logout endpoint

### Properties (`/api/properties` — legacy alias `/api/apartments`)
- `GET /api/properties/` — List & filter properties (city, price range, capacity, bedrooms, `property_type`, `amenities`, map bounding box)
- `GET /api/properties/me` — List properties owned by the authenticated owner
- `GET /api/properties/{apartment_id}` — Get single property details
- `POST /api/properties/` — Create property (owner only)
- `PUT /api/properties/{apartment_id}` — Update property (owner only)
- `DELETE /api/properties/{apartment_id}` — Delete property (owner only)

### Rooms (`/api/rooms`)
- `GET /api/rooms/property/{property_id}` — List available rooms for a property
- `GET /api/rooms/my/property/{property_id}` — List all rooms for an owner's property
- `GET /api/rooms/{room_id}` — Get room details
- `POST /api/rooms/` — Create room type (property owner only)
- `PUT /api/rooms/{room_id}` — Update room type (property owner only)
- `DELETE /api/rooms/{room_id}` — Delete room type (property owner only)

### Bookings (`/api/bookings`)
- `POST /api/bookings/` — Create online booking (supports `room_id` and `points_applied`)
- `POST /api/bookings/walk-in` — Record walk-in POS booking (owner only)
- `GET /api/bookings/` — List bookings (renter's own or owner's properties)
- `GET /api/bookings/{booking_id}` — Get booking details (renter or property owner)
- `PUT /api/bookings/{booking_id}` — Update booking status
- `DELETE /api/bookings/{booking_id}` — Cancel/delete booking (renter only)
- `GET /api/bookings/apartment/{apartment_id}/availability` — Check property availability & price
- `GET /api/bookings/room/{room_id}/availability` — Check room-type unit availability & price
- `GET /api/bookings/property/{property_id}/booked-dates` — Public calendar ranges of booked dates
- `GET /api/bookings/user/{user_id}/bookings` — Get bookings for a specific user
- `GET /api/bookings/owner/{owner_id}/bookings` — Get bookings across an owner's properties
- `GET /api/bookings/verify/{booking_id}` — Public QR receipt booking verification

### Availability / Blocked Dates (`/api/availability`)
- `POST /api/availability/block` — Block a date range on an owned property
- `GET /api/availability/{apartment_id}` — List blocked dates for a property
- `DELETE /api/availability/{block_id}` — Remove a blocked date entry

### Loyalty (`/api/loyalty`)
- `GET /api/loyalty/tiers` — Public loyalty tier definitions
- `GET /api/loyalty/users/{user_id}/status` — Get user loyalty status & tier
- `GET /api/loyalty/users/{user_id}/rewards` — List user rewards
- `POST /api/loyalty/rewards/redeem` — Apply a reward to a booking
- `PUT /api/loyalty/bookings/{booking_id}/complete` — Mark a booking completed and award points/rewards

### Dashboard & Payouts (`/api/dashboard`, Owner Only)
- `GET /api/dashboard/owners/{owner_id}/overview` — Revenue, ADR, RevPAR, occupancy trends, recent bookings, top properties
- `GET /api/dashboard/owners/{owner_id}/payouts` — List owner payout history
- `POST /api/dashboard/owners/{owner_id}/payouts/request` — Submit a payout request
- `GET /api/dashboard/owners/{owner_id}/analytics/export-csv` — Export financial report as CSV

### Reviews, Wishlist & Uploads
- `POST /api/reviews/` — Create verified guest review (with optional `image_urls`)
- `GET /api/reviews/apartment/{apartment_id}` — List reviews for a property
- `GET /api/wishlist/` — List current user's wishlist
- `POST /api/wishlist/` — Add property to wishlist
- `DELETE /api/wishlist/{apartment_id}` — Remove property from wishlist
- `POST /api/upload/images` — Upload an image file (authenticated users; static files mounted at `/static`)

## 🔐 Authentication

Include the JWT access token in the `Authorization` header:

```
Authorization: Bearer <your-access-token>
```

## 🧪 Testing

Run the pytest suites from `backend/`:

```bash
pytest tests/test_room_model.py tests/test_rooms_router.py tests/test_phase2_bookings.py tests/test_api_authorization.py
```

## 📝 Seeding Demo Data

```bash
python -m app.scripts.seed_demo_data
```

## 📄 License

MIT License — see [LICENSE](../LICENSE).
