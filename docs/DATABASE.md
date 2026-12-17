# 🗄️ Database Schema

Apartex uses a relational database schema managed by **SQLAlchemy 2.0** and versioned with **Alembic** (`backend/alembic/versions/`). This document reflects all 11 tables currently defined in `backend/app/models/`.

---

## 🗺️ Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ PROPERTIES : owns
    USERS ||--o{ BOOKINGS : makes
    USERS ||--o{ WISHLISTS : saves
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ LOYALTY_REWARDS : earns
    USERS ||--o{ PAYOUTS : receives
    USERS ||--o{ USERS : refers

    PROPERTIES ||--o{ ROOMS : contains
    PROPERTIES ||--o{ BOOKINGS : receives
    PROPERTIES ||--o{ APARTMENT_IMAGES : has
    PROPERTIES ||--o{ BLOCKED_DATES : blocks
    PROPERTIES ||--o{ REVIEWS : receives
    PROPERTIES ||--o{ WISHLISTS : saved_in

    ROOMS ||--o{ BOOKINGS : reserved_in
    BOOKINGS ||--o| LOYALTY_REWARDS : redeems
    REVIEWS ||--o{ REVIEW_IMAGES : attaches
```

---

## 📋 Tables

### `users` (`app/models/user.py`)
Stores guest (`renter`) and host (`owner`) accounts, loyalty state, and referral tracking.
- `id` (Integer, PK): Unique identifier.
- `email` (String, Unique, Not Null): User email address.
- `hashed_password` (String, Not Null): Bcrypt-hashed password.
- `full_name` (String, Indexed): Display name.
- `role` (String, Default `"renter"`): `"renter"` or `"owner"`.
- `is_active` (Boolean, Default `True`): Account active flag.
- `total_bookings` (Integer, Default `0`): Count of completed stays.
- `loyalty_points` (Integer, Default `0`): Current redeemable points balance.
- `loyalty_tier` (String, Default `"bronze"`): `"bronze"`, `"silver"`, `"gold"`, or `"platinum"`.
- `has_pending_reward` (Boolean, Default `False`): Indicates an unused milestone reward.
- `referral_code` (String, Unique, Nullable): Shareable 8-character referral code.
- `referred_by_id` (Integer, FK → `users.id`, Nullable): Referrer's user ID.
- `created_at`, `updated_at` (DateTime): Audit timestamps.

### `properties` (`app/models/apartment.py` — `Property` model)
Stores all accommodation listings (apartments, hotels, lodges, and guest houses).
- `id` (Integer, PK): Unique identifier.
- `owner_id` (Integer, FK → `users.id`, Not Null): Owner user ID.
- `title` (String(200), Not Null): Property name.
- `description` (Text): Detailed listing description.
- `address` (String(300), Not Null): Street address.
- `city` (String(100), Not Null): City name (e.g., Lusaka, Livingstone, Ndola).
- `price_per_night` (Numeric(10, 2), Not Null): Base nightly rate.
- `capacity` (Integer, Not Null): Maximum guest count.
- `bedrooms`, `bathrooms` (Integer, Not Null): Unit room counts (`0` for multi-room properties).
- `property_type` (String(20), Default `"apartment"`): `"apartment"`, `"hotel"`, `"lodge"`, or `"guest_house"`.
- `star_rating` (Integer, Nullable): Optional 1–5 star rating (hotels/lodges).
- `amenities` (Text): JSON-serialized list of amenity names.
- `image_url` (String(500)): Primary cover image URL.
- `is_available` (Boolean, Default `True`): Listing availability toggle.
- `latitude` (Numeric(10, 8), Nullable), `longitude` (Numeric(11, 8), Nullable): Map coordinates.
- `created_at`, `updated_at` (DateTime): Audit timestamps.

### `rooms` (`app/models/room.py` — `Room` model)
Stores bookable room categories for multi-unit properties (hotels, lodges, guest houses).
- `id` (Integer, PK): Unique identifier.
- `property_id` (Integer, FK → `properties.id`, Not Null): Parent property ID.
- `room_type` (String(100), Not Null): Room category name (e.g., `"Deluxe Room"`, `"Luxury Chalet"`).
- `description` (Text, Nullable): Room details.
- `price_per_night` (Numeric(10, 2), Not Null): Nightly rate for this room category.
- `capacity` (Integer, Not Null): Max guests per room unit.
- `total_units` (Integer, Default `1`, Not Null): Number of physical rooms of this type (used for concurrent occupancy checks).
- `amenities` (Text, Nullable): Room-level amenities.
- `image_url` (String(500), Nullable): Room photo URL.
- `is_available` (Boolean, Default `True`): Room availability toggle.
- `created_at`, `updated_at` (DateTime): Audit timestamps.

### `bookings` (`app/models/booking.py`)
Stores both online guest reservations and owner-recorded walk-in POS bookings.
- `id` (Integer, PK): Unique identifier.
- `property_id` (Integer, FK → `properties.id`, Not Null): Booked property ID.
- `room_id` (Integer, FK → `rooms.id`, Nullable): Room category ID (`NULL` for whole-apartment bookings).
- `user_id` (Integer, FK → `users.id`, Nullable): Guest user ID (`NULL` for walk-in guests without an account).
- `check_in`, `check_out` (Date, Not Null): Stay date range.
- `total_price` (Numeric(10, 2), Not Null): Calculated stay total after any discounts.
- `status` (String(20), Default `"pending"`): `"pending"`, `"confirmed"`, `"completed"`, or `"cancelled"`.
- `guests` (Integer, Default `1`): Number of guests.
- `earned_loyalty_points` (Integer, Default `0`): Points credited on completion.
- `used_reward_id` (Integer, FK → `loyalty_rewards.id`, Nullable): Redeemed reward applied to this booking.
- `is_walk_in` (Boolean, Default `False`, Not Null): Marks Front Office POS walk-in entries.
- `payment_method` (String(50), Nullable): `"cash"`, `"mobile_money"`, `"card"`, or `"bank_transfer"`.
- `walk_in_guest_name` (String(200), Nullable): Walk-in guest full name.
- `walk_in_guest_phone` (String(50), Nullable): Walk-in guest phone number.
- `created_by_owner` (Boolean, Default `False`, Not Null): Indicates owner-created booking.
- `created_at`, `updated_at` (DateTime): Audit timestamps.

### `loyalty_rewards` (`app/models/loyalty.py`)
Stores milestone rewards earned by guests (every 3 bookings = 10% discount; every 6 bookings = free night).
- `id` (Integer, PK): Unique identifier.
- `user_id` (Integer, FK → `users.id`, Not Null): Reward recipient.
- `reward_type` (String(50), Not Null): `"free_night"` or `"percentage_discount"`.
- `reward_value` (Numeric(10, 2), Nullable): Percentage value (e.g., `10.00`) or `NULL` for free night.
- `status` (String(20), Default `"available"`): `"available"`, `"used"`, or `"expired"`.
- `earned_from_booking_id` (Integer, FK → `bookings.id`, Nullable): Originating booking.
- `earned_at`, `used_at`, `expires_at` (DateTime): Lifecycle timestamps.

### `payouts` (`app/models/payout.py`)
Tracks owner settlement requests and payout history.
- `id` (Integer, PK): Unique identifier.
- `owner_id` (Integer, FK → `users.id`, Not Null): Host user ID.
- `amount` (Numeric(10, 2), Not Null): Payout amount.
- `status` (String(20), Default `"pending"`): `"pending"`, `"processed"`, or `"completed"`.
- `period_start`, `period_end` (Date, Not Null): Settlement period window.
- `processed_at` (DateTime, Nullable): Settlement completion timestamp.
- `created_at` (DateTime): Creation timestamp.

### `reviews` (`app/models/review.py`) & `review_images` (`app/models/review_image.py`)
Stores verified guest reviews and attached review photos.
- **`reviews`**: `id` (PK), `apartment_id` (FK → `properties.id`, Not Null), `user_id` (FK → `users.id`, Not Null), `rating` (Integer, 1–5), `comment` (Text), `is_verified` (Boolean), `created_at`, `updated_at`.
- **`review_images`**: `id` (PK), `review_id` (FK → `reviews.id`, Not Null), `image_url` (String(500), Not Null), `created_at`.

### `apartment_images` (`app/models/apartment_image.py`)
Stores gallery images for a property.
- `id` (PK), `apartment_id` (FK → `properties.id`, Not Null), `image_url` (String(500), Not Null), `is_primary` (Boolean, Default `False`), `created_at`.

### `blocked_dates` (`app/models/blocked_date.py`)
Stores owner-blocked unavailable dates for calendar management.
- `id` (PK), `apartment_id` (FK → `properties.id`, Not Null), `blocked_date` (Date, Not Null), `reason` (String, Default `"maintenance"` — `"maintenance"`, `"off-market"`, or `"personal"`).

### `wishlists` (`app/models/wishlist.py`)
Stores user-saved favorite properties.
- `id` (PK), `user_id` (FK → `users.id`), `apartment_id` (FK → `properties.id`).

---

## 🛠️ Data Types & Migrations
- **Passwords**: Hashed with `bcrypt`.
- **Financial Values**: Stored as `Numeric(10, 2)` for decimal precision.
- **Coordinates**: Stored as `Numeric(10, 8)` / `Numeric(11, 8)`.
- **Migrations**: Managed via Alembic (`alembic upgrade head`) with existing revisions for V2 property/walk-in fields (`a45c016ae33d`) and the `rooms` table (`b1c2d3e4f5a6`).
