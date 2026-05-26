# رحلتي (Rehlati) — Project Documentation v1.0
> Transport & Logistics Marketplace for Yemen  
> Stack: Flutter · Node.js · PostgreSQL · Google Cloud Storage  
> Language: Arabic (primary)  
> Last updated: May 2026
---
## 1. Project Overview
Rehlati is a digital marketplace that connects passengers and cargo senders with transport providers across Yemen. It addresses the near-total absence of digitalized transport coordination in the country by giving bus owners, truck owners, and individual drivers a platform to post trips and logistics services, and giving passengers and businesses a way to find, book, and review those services.
The platform supports three cargo/passenger modes in a single unified feed: passenger trips, goods/logistics trips, and combined trips (passengers + goods on the same vehicle — common in Yemen). Users filter by what they need.
---
## 2. User Roles
| Role | Description |
|---|---|
| `passenger` | Searches and books trips or logistics services |
| `bus_owner` | Owns a fleet; manages buses, drivers, and posts trips |
| `individual_driver` | Posts trips using their personal vehicle; no fleet management |
| `admin` | Full platform control via web dashboard |
> A single `users` table holds all roles. Role is an enum field. One user can only have one role at registration. Admins are created manually in the database or dashboard — no public registration for admin.
---
## 3. Core Concepts
### 3.1 Vehicle Types (v1)
- `bus` — passenger buses
- `private_car` — individual driver's personal car
- `truck` — logistics/cargo trucks
More types (minibus, pickup, boat) can be added later via enum extension.
### 3.2 Trip Types (cargo_type)
- `passengers` — carries passengers only
- `goods` — carries cargo/goods only
- `both` — carries passengers and goods (common in Yemen)
### 3.3 Trip Schedule Types
- `one_time` — has a specific start date and end date (can be the same day)
- `recurring` — runs every day at a fixed departure time
### 3.4 Trip Stops Model
Every trip has an ordered list of stops stored in `trip_stops`. The first stop is the origin, the last is the final destination. Each stop has a `price_from_origin` value. Sub-segment pricing is derived at query time:

```
price(stop B → stop C) = price_from_origin(C) - price_from_origin(B)
```

A passenger books a contiguous segment by selecting a from-stop and a to-stop. Validation ensures `from_stop.stop_order < to_stop.stop_order` on the same trip.
### 3.5 Booking Flow
1. Passenger finds a trip and taps "Book"
2. Booking is created with status `pending`
3. Driver/owner sees the booking request and can `confirm` or `reject`
4. On confirmation: the poster's mobile number is revealed to the passenger
5. If `confirmed_seats >= available_seats` → trip is marked `full`, no more bookings accepted
6. Passenger can cancel a booking at any time before confirmation
### 3.6 Individual Driver Vehicle
When a user with role `individual_driver` posts a trip, they enter vehicle details inline (not managed as a fleet). Fields: vehicle name, model, year of manufacture, number of available seats, optional images, optional description. This data is stored in a separate `individual_vehicles` table linked to the trip.
### 3.7 Subscription Plans (future — managed from admin dashboard)
| Plan | Buses | Drivers | Billing |
|---|---|---|---|
| Free | 1 | 1 | Always free |
| Basic | Up to 3 | Up to 3 | Monthly or yearly |
| Standard | Up to 6 | Up to 6 | Monthly or yearly |
| Premium | Unlimited | Unlimited | Monthly or yearly |
Subscriptions are created and assigned manually by admins from the dashboard. Price per plan is configurable from the dashboard (not hardcoded).
---
## 4. Database Schema
### 4.1 `provinces`
Seeded static data — Yemen's governorates.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| name_ar | VARCHAR(100) | Arabic name |
| name_en | VARCHAR(100) | English name |
---
### 4.2 `cities`
Seeded static data — cities within each governorate.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| province_id | UUID FK → provinces | |
| name_ar | VARCHAR(100) | |
| name_en | VARCHAR(100) | |
---
### 4.3 `users`
One table for all roles.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| full_name | VARCHAR(150) | |
| phone | VARCHAR(20) UNIQUE | Primary identifier / login |
| email | VARCHAR(150) UNIQUE | Optional |
| password_hash | VARCHAR | |
| role | ENUM | `passenger`, `bus_owner`, `individual_driver`, `admin` |
| profile_photo_url | TEXT | Google Cloud Storage URL |
| is_verified | BOOLEAN | Phone verification |
| is_active | BOOLEAN | Admin can deactivate |
| created_at | TIMESTAMPTZ | |
| updated_at | TIMESTAMPTZ | |
---
### 4.4 `buses`
Owned by `bus_owner` users. Must be approved by admin before use.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| owner_id | UUID FK → users | Must have role `bus_owner` |
| vehicle_type | ENUM | `bus`, `truck` |
| plate_number | VARCHAR(20) UNIQUE | |
| model | VARCHAR(100) | |
| year | SMALLINT | Year of manufacture |
| total_seats | SMALLINT | Nullable for trucks |
| photo_urls | TEXT[] | Array of GCS URLs |
| approval_status | ENUM | `pending`, `approved`, `rejected` |
| approved_by | UUID FK → users | Admin who approved |
| approved_at | TIMESTAMPTZ | |
| is_active | BOOLEAN | |
| created_at | TIMESTAMPTZ | |
---
### 4.5 `drivers`
Managed by `bus_owner` users. Must be approved by admin.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| owner_id | UUID FK → users | The bus owner who added this driver |
| full_name | VARCHAR(150) | |
| phone | VARCHAR(20) | |
| license_number | VARCHAR(50) | |
| photo_url | TEXT | GCS URL |
| approval_status | ENUM | `pending`, `approved`, `rejected` |
| approved_by | UUID FK → users | |
| approved_at | TIMESTAMPTZ | |
| is_active | BOOLEAN | |
| created_at | TIMESTAMPTZ | |
---
### 4.6 `individual_vehicles`
Entered per-trip by `individual_driver` users. No pre-approval needed.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| owner_id | UUID FK → users | Must have role `individual_driver` |
| vehicle_type | ENUM | `private_car`, `truck` |
| vehicle_name | VARCHAR(100) | e.g. "Toyota Land Cruiser" |
| model | VARCHAR(100) | |
| year | SMALLINT | |
| available_seats | SMALLINT | |
| photo_urls | TEXT[] | Optional GCS URLs |
| description | TEXT | Optional |
| created_at | TIMESTAMPTZ | |
---
### 4.7 `subscription_plans`
Admin-managed from dashboard. Prices are configurable.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| name | VARCHAR(50) | e.g. "Basic", "Standard", "Premium" |
| max_buses | SMALLINT | NULL = unlimited |
| max_drivers | SMALLINT | NULL = unlimited |
| monthly_price | INT | In Yemeni Rial |
| yearly_price | INT | |
| is_active | BOOLEAN | |
| created_at | TIMESTAMPTZ | |
---
### 4.8 `subscriptions`
Assigned manually by admin to a bus owner.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| owner_id | UUID FK → users | |
| plan_id | UUID FK → subscription_plans | |
| billing_cycle | ENUM | `monthly`, `yearly` |
| status | ENUM | `active`, `expired`, `cancelled` |
| start_date | DATE | |
| end_date | DATE | |
| amount_paid | INT | |
| payment_reference | VARCHAR(100) | Manual ref from admin |
| assigned_by | UUID FK → users | Admin |
| created_at | TIMESTAMPTZ | |
---
### 4.9 `trips`
The central table. Works for both bus owners and individual drivers.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| posted_by | UUID FK → users | Any non-passenger user |
| poster_type | ENUM | `bus_owner`, `individual_driver` |
| bus_id | UUID FK → buses | Nullable — only for bus_owner |
| driver_id | UUID FK → drivers | Nullable — only for bus_owner |
| individual_vehicle_id | UUID FK → individual_vehicles | Nullable — only for individual_driver |
| origin_city_id | UUID FK → cities | |
| destination_city_id | UUID FK → cities | |
| cargo_type | ENUM | `passengers`, `goods`, `both` |
| schedule_type | ENUM | `one_time`, `recurring` |
| start_date | DATE | For one_time trips |
| end_date | DATE | For one_time trips |
| daily_departure_time | TIME | For recurring trips |
| available_seats | SMALLINT | Total capacity for bookings |
| confirmed_seats | SMALLINT DEFAULT 0 | Increments on booking confirmation |
| base_price | INT | Full trip price (origin → destination) |
| status | ENUM | `active`, `full`, `cancelled`, `completed` |
| notes | TEXT | Optional Arabic description |
| created_at | TIMESTAMPTZ | |
| updated_at | TIMESTAMPTZ | |
---
### 4.10 `trip_stops`
Ordered stops within a trip. Includes origin (order=1) and destination (last order).
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| trip_id | UUID FK → trips | |
| city_id | UUID FK → cities | |
| stop_order | SMALLINT | 1 = origin, ascending |
| price_from_origin | INT | Cumulative price from stop 1 |
| departure_time | TIME | Optional per-stop time |
---
### 4.11 `bookings`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| passenger_id | UUID FK → users | |
| trip_id | UUID FK → trips | |
| from_stop_id | UUID FK → trip_stops | |
| to_stop_id | UUID FK → trip_stops | |
| seats_count | SMALLINT DEFAULT 1 | |
| total_price | INT | Calculated at booking time |
| status | ENUM | `pending`, `confirmed`, `rejected`, `cancelled` |
| phone_revealed | BOOLEAN DEFAULT false | True after confirmation |
| booked_at | TIMESTAMPTZ | |
| updated_at | TIMESTAMPTZ | |
---
### 4.12 `reviews`
Any registered user can review a driver or bus after a trip. Must be approved by admin before becoming visible.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| reviewer_id | UUID FK → users | User leaving the review |
| target_type | ENUM | `driver`, `bus` |
| target_id | UUID | ID of the driver or bus being reviewed |
| trip_id | UUID FK → trips | The trip context |
| rating | SMALLINT | 1–5 |
| comment | TEXT | Optional Arabic text |
| approval_status | ENUM | `pending`, `approved`, `rejected` |
| approved_by | UUID FK → users | Admin |
| approved_at | TIMESTAMPTZ | |
| created_at | TIMESTAMPTZ | |
---
### 4.13 `chat_conversations`
User-to-user. No trip context required. Admin is a regular user so participates via same table.
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| participant_one_id | UUID FK → users | Lower UUID (for dedup) |
| participant_two_id | UUID FK → users | Higher UUID (for dedup) |
| last_message_at | TIMESTAMPTZ | For sorting inbox |
| created_at | TIMESTAMPTZ | |
> Unique constraint on `(participant_one_id, participant_two_id)` prevents duplicate conversations between the same two users.
---
### 4.14 `chat_messages`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| conversation_id | UUID FK → chat_conversations | |
| sender_id | UUID FK → users | |
| content | TEXT | |
| is_read | BOOLEAN DEFAULT false | |
| sent_at | TIMESTAMPTZ | |
---
### 4.15 `notifications`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| user_id | UUID FK → users | Recipient |
| title_ar | VARCHAR(200) | Arabic title |
| body_ar | TEXT | Arabic body |
| type | VARCHAR(50) | e.g. `booking_confirmed`, `review_approved` |
| reference_id | UUID | ID of related entity (trip, booking, etc.) |
| reference_type | VARCHAR(50) | e.g. `booking`, `trip` |
| is_read | BOOLEAN DEFAULT false | |
| created_at | TIMESTAMPTZ | |
---
## 5. Business Rules
### Fleet limits (enforced server-side)
- Before a bus owner adds a new bus or driver, the API checks their active subscription plan against `max_buses` / `max_drivers`
- Free plan: max 1 bus, 1 driver
- If no active subscription → treated as free plan
### Trip posting rules
- `bus_owner` must select an approved bus and an approved driver
- `individual_driver` enters vehicle details inline (stored in `individual_vehicles`)
- A trip with `schedule_type = recurring` must have `daily_departure_time` set and `start_date` / `end_date` are ignored
- A trip with `schedule_type = one_time` must have `start_date` set; `end_date` optional (defaults to `start_date`)
### Seat management
- `available_seats` is set by the poster at trip creation
- On booking confirmation: `confirmed_seats += booking.seats_count`
- If `confirmed_seats >= available_seats` → trip `status` becomes `full`
- On booking cancellation (if was confirmed): `confirmed_seats -= booking.seats_count`, trip status reverts to `active` if it was `full`
### Phone number exposure
- Poster's phone is NOT returned in trip listing API responses
- It is returned only in the booking detail response when `booking.status = confirmed`
### Review moderation
- Review is created with `approval_status = pending`
- Not visible to any user until admin sets it to `approved`
- Admin can reject with no reason required (v1)
### Admin approvals
- Buses: `approval_status` must be `approved` before the bus can be assigned to a trip
- Drivers: same — must be `approved` before assignment
- Individual vehicles: no approval needed
---
## 6. API Structure (Node.js)
### Authentication
- Phone + password login → returns JWT
- JWT contains: `user_id`, `role`
- All protected routes validate JWT via middleware
### Route groups

```
POST   /auth/register
POST   /auth/login
POST   /auth/logout
GET    /trips               — public feed (filter by cargo_type, city, date)
GET    /trips/:id           — trip detail
POST   /trips               — create trip (bus_owner, individual_driver)
PUT    /trips/:id           — update trip (owner only)
DELETE /trips/:id           — cancel trip (owner only)
GET    /trips/:id/stops     — list stops for a trip
POST   /trips/:id/stops     — add stop (owner only)
POST   /bookings            — create booking (passenger)
GET    /bookings/:id        — booking detail (includes phone if confirmed)
PUT    /bookings/:id/confirm   — confirm booking (trip poster)
PUT    /bookings/:id/reject    — reject booking (trip poster)
PUT    /bookings/:id/cancel    — cancel booking (passenger)
GET    /fleet/buses         — list owner's buses
POST   /fleet/buses         — add bus
PUT    /fleet/buses/:id     — update bus
GET    /fleet/drivers       — list owner's drivers
POST   /fleet/drivers       — add driver
PUT    /fleet/drivers/:id   — update driver
GET    /vehicles            — individual driver's vehicles
POST   /vehicles            — add vehicle
PUT    /vehicles/:id        — update vehicle
POST   /reviews             — submit review (any user)
GET    /reviews/driver/:id  — approved reviews for a driver
GET    /reviews/bus/:id     — approved reviews for a bus
GET    /chat/conversations  — user's inbox
POST   /chat/conversations  — start conversation
GET    /chat/conversations/:id/messages
POST   /chat/conversations/:id/messages
GET    /notifications       — user's notifications
PUT    /notifications/:id/read
GET    /profile
PUT    /profile
--- Admin routes (role: admin) ---
GET    /admin/users
PUT    /admin/users/:id/deactivate
GET    /admin/buses/pending
PUT    /admin/buses/:id/approve
PUT    /admin/buses/:id/reject
GET    /admin/drivers/pending
PUT    /admin/drivers/:id/approve
PUT    /admin/drivers/:id/reject
GET    /admin/reviews/pending
PUT    /admin/reviews/:id/approve
PUT    /admin/reviews/:id/reject
GET    /admin/trips
PUT    /admin/trips/:id/cancel
GET    /admin/subscriptions
POST   /admin/subscriptions        — assign subscription to owner
PUT    /admin/subscriptions/:id    — update subscription
GET    /admin/subscription-plans
POST   /admin/subscription-plans
PUT    /admin/subscription-plans/:id
GET    /admin/analytics/overview
```

---
## 7. Flutter App Structure
### Screens by role
**Passenger**
- Home feed (filter: passengers / goods / both, from city, to city, date)
- Trip detail (stops, price, driver info, book button)
- My bookings (pending, confirmed, cancelled)
- Chat inbox + conversation
- Profile
**Bus owner**
- Dashboard (active trips, pending bookings)
- Fleet → buses list + add bus
- Fleet → drivers list + add driver
- My trips → list + create trip
- Trip creation form (select bus, driver, stops, schedule)
- Bookings management (confirm/reject per trip)
- Subscription status
- Chat inbox + conversation
- Profile
**Individual driver**
- My trips → list + create trip
- Trip creation form (enter vehicle details, stops, schedule)
- Bookings management
- Chat inbox + conversation
- Profile
**Admin (web dashboard — React)**
- Overview analytics
- Users management
- Pending buses approval
- Pending drivers approval
- Pending reviews approval
- All trips management
- Subscriptions management
- Subscription plans management
---
## 8. File Storage

### 8.1 Storage Abstraction Layer
All file operations go through a single `StorageService` interface in the backend. The active provider is selected via the `STORAGE_PROVIDER` environment variable. Swapping providers requires only a config change — no application code changes.

```
STORAGE_PROVIDER=gcs    # default — Google Cloud Storage
STORAGE_PROVIDER=local  # local filesystem (VPS deployments)
```

**Interface contract** (`IStorageService`):
| Method | Description |
|---|---|
| `upload(file, path)` | Store a file and return its public URL |
| `delete(path)` | Remove a file by its storage path |
| `getUrl(path)` | Return the public-accessible URL for a path |

**Implementations:**
| Class | Provider | When used |
|---|---|---|
| `GcsStorageService` | Google Cloud Storage | Default; cloud/managed deployments |
| `LocalStorageService` | Server filesystem | VPS deployments; served via `/static` route |

> **Note:** Google Firebase Cloud Messaging (FCM) is used for push notifications regardless of which storage provider is active. Switching to local storage does not affect notifications.

### 8.2 Directory Structure
The same logical folder structure is used by both providers:

```
{storage_root}/
├── profiles/
│   └── {user_id}/photo.jpg
├── buses/
│   └── {bus_id}/
│       ├── photo_1.jpg
│       └── photo_2.jpg
├── drivers/
│   └── {driver_id}/photo.jpg
└── vehicles/
    └── {vehicle_id}/
        ├── photo_1.jpg
        └── photo_2.jpg
```

- **GCS:** `storage_root` = GCS bucket name (`rehlati-storage`)
- **Local:** `storage_root` = configurable path on the server (e.g. `/var/rehlati/storage`), exposed publicly at `/static`

### 8.3 Upload Flow
All uploads go through the Node.js backend (never direct from the client). The backend passes the file to `StorageService.upload()`, receives the URL, and persists it in the database. The URL format differs per provider but is treated as an opaque string by the rest of the system.

### 8.4 Backend File Structure

```
src/
└── services/
    └── storage/
        ├── IStorageService.js       — interface / base class
        ├── GcsStorageService.js     — Google Cloud Storage implementation
        ├── LocalStorageService.js   — local filesystem implementation
        └── index.js                 — factory: reads STORAGE_PROVIDER and exports active instance
```

Import everywhere as:
```js
const storage = require('./services/storage');
storage.upload(file, path);
```
---
## 9. Real-time (Socket.io)
Events used in v1:
| Event | Direction | Payload |
|---|---|---|
| `message:new` | server → client | `{ conversation_id, message }` |
| `message:send` | client → server | `{ conversation_id, content }` |
| `booking:updated` | server → client | `{ booking_id, status }` |
| `notification:new` | server → client | `{ notification }` |
Socket connection authenticated via JWT passed as query param on handshake.
---
## 10. Development Stages
### Stage 1 — Backend core (weeks 1–5)
- PostgreSQL schema migration (all tables above)
- Seed provinces and cities data for Yemen
- Auth (register, login, JWT)
- Fleet management endpoints
- Trip CRUD with stops
- Booking flow with seat management
### Stage 2 — Admin dashboard (weeks 6–8)
- React web app
- Auth (admin login)
- Approve/reject buses and drivers
- Approve/reject reviews
- User management
- Subscription assignment and plan management
- Basic analytics (trips posted, bookings, active owners)
### Stage 3 — Flutter mobile app (weeks 9–16)
- Shared component library (Arabic RTL layout)
- Role-based navigation
- Passenger: search, trip detail, booking, profile
- Bus owner: fleet management, trip creation, booking management
- Individual driver: vehicle entry, trip creation, booking management
- Push notifications (Firebase Cloud Messaging)
### Stage 4 — Chat (weeks 17–18)
- Socket.io integration
- Conversation and message screens
- Unread count badges
- In-app notification on new message
### Stage 5 — Reviews (weeks 19–20)
- Submit review flow (from completed booking)
- Rating display on driver and bus profiles
- Admin review queue
### Stage 6 — Subscriptions (weeks 21–22)
- Enforce fleet limits by plan
- Subscription status shown in owner app
- Admin assigns/updates subscriptions from dashboard
---
## 11. Open Decisions (Deferred)
| Topic | Decision needed |
|---|---|
| Seat-level stop capacity | Future: add `available_seats` per stop in `trip_stops` |
| Two-way reviews | Future: owner reviews passenger |
| Featured/promoted trips | Future: admin boosts a listing |
| Additional vehicle types | Future: minibus, pickup, boat |
| Online payment | Future: integrate mobile money (Jaib, etc.) |
| Multi-language | Future: English content fields |
| Driver app (separate) | Currently driver shares the owner app |
---
*End of documentation v1.0*
