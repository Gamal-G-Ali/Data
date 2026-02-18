# P2P Shipping Marketplace SaaS — Ultimate Prompt + Technical Blueprint

## 1) Ultimate Master Prompt (paste into Bolt.new / Lovable / FlutterFlow AI Gen)

Build a production-ready **two-sided marketplace SaaS** for **peer-to-peer shipping**.

### Product goal
Create a platform where:
- **Shippers** can post package delivery requests.
- **Drivers** can discover shipments along their route and submit offers.

### User roles
1. **Shipper**
2. **Driver**

### Core app requirements

#### A. Authentication & onboarding
- Shared **Sign up / Sign in** flow.
- During onboarding, user must choose a role: **Shipper** or **Driver**.
- Persist role in database and route users to the correct dashboard.

#### B. Shipper dashboard
- “Create Shipment” form with:
  - Package dimensions (L/W/H)
  - Weight
  - Pickup address
  - Dropoff address
- Integrate address autocomplete for pickup/dropoff.
- Calculate and display:
  - **Distance (miles)** between pickup and dropoff
  - **Suggested price** based on distance (`price = miles * base_rate`, default base rate: `$0.50/mile`)
- Allow shipper to submit listing with status `open`.

#### C. Driver marketplace
- Show a searchable list of open shipments.
- Filters:
  - Pickup city/state
  - Dropoff city/state
  - Keyword search on route
- Each shipment card includes a **Make an Offer** CTA.

#### D. Offer workflow
- Driver clicks **Make an Offer**.
- Modal/form collects:
  - Offered price
  - Optional message
- Save offer tied to shipment + driver.
- Shipper can view incoming offers and click **Accept**.
- On accept:
  - Shipment status changes from `open` -> `bid_accepted`
  - Accepted offer marked accordingly.

#### E. Driver profile
- Driver can save/edit:
  - Vehicle type: `Sedan`, `SUV`, `Truck`
  - Optional capacity notes

#### F. Integrations (prepare abstractions)
- **Google Maps Platform**:
  - Places API (autocomplete)
  - Distance Matrix API (distance + duration)
  - Maps SDK (optional route preview map)
- **Database/Auth**: Firebase or Supabase (clean repository/service layer).

#### G. Non-functional expectations
- Mobile-first responsive UI.
- Role-based routing and access guards.
- Realtime or near-realtime updates for offers.
- Clean component architecture and reusable UI sections.

---

## 2) Technical Blueprint (How-to)

## A. Data model (Supabase SQL)

```sql
-- USERS (extends auth user with role/profile fields)
create table if not exists public.users (
  uid uuid primary key,
  email text unique not null,
  role text not null check (role in ('shipper', 'driver')),
  vehicle_type text check (vehicle_type in ('Sedan', 'SUV', 'Truck')),
  created_at timestamptz default now()
);

-- SHIPMENTS
create table if not exists public.shipments (
  id uuid primary key default gen_random_uuid(),
  shipper_id uuid not null references public.users(uid),
  pickup_loc text not null,
  dropoff_loc text not null,
  pickup_city text,
  pickup_state text,
  dropoff_city text,
  dropoff_state text,
  weight numeric not null,
  dimensions text not null,
  distance_miles numeric,
  suggested_price numeric,
  status text not null default 'open' check (status in ('open','bid_accepted','delivered')),
  created_at timestamptz default now()
);

-- OFFERS
create table if not exists public.offers (
  id uuid primary key default gen_random_uuid(),
  shipment_id uuid not null references public.shipments(id) on delete cascade,
  driver_id uuid not null references public.users(uid),
  price_offered numeric not null,
  message text,
  is_accepted boolean default false,
  created_at timestamptz default now()
);
```

> Firebase equivalent collections:
> - `users/{uid}`
> - `shipments/{shipmentId}`
> - `offers/{offerId}`

## B. Google Maps APIs to enable
In Google Cloud Console, enable:
1. **Places API** (autocomplete)
2. **Distance Matrix API** (distance calculation)
3. **Maps SDK** (route visualization)

## C. Distance API wiring

- Endpoint:
  - `https://maps.googleapis.com/maps/api/distancematrix/json`
- Query params:
  - `origins` = pickup address
  - `destinations` = dropoff address
  - `key` = maps API key

Example request:

```http
GET /maps/api/distancematrix/json?origins=Boston,MA&destinations=New+York,NY&key=API_KEY
```

Extraction logic:
- Read `rows[0].elements[0].distance.value` (meters)
- Convert to miles: `miles = meters / 1609.34`
- Suggested price: `suggested = miles * 0.50`

## D. Marketplace filtering logic
For “on-route-ish” discovery, start with city/state filters:
- where `pickup_state = search_state`
- OR `dropoff_state = search_state`

Optional advanced v2:
- Save geocoordinates for pickup/dropoff.
- Filter by radius from driver’s current location.

## E. Offer acceptance state transitions

1. Driver submits offer -> insert into `offers`.
2. Shipper accepts one offer:
   - Set `offers.is_accepted = true` for selected offer.
   - Set `shipments.status = 'bid_accepted'`.
   - Optionally reject/expire other offers for that shipment.
3. On completion, shipper/driver sets `shipments.status = 'delivered'`.

---

## 3) Build sequence checklist

1. Implement auth + role selection.
2. Add role-based navigation guards.
3. Build shipper create-shipment form.
4. Connect Distance Matrix and suggested pricing.
5. Build driver marketplace list + city/state filters.
6. Implement make-offer modal + offers table insert.
7. Build shipper offer inbox + accept action.
8. Build driver profile vehicle type editor.
9. Add loading/error states and validations.
10. Add analytics + notifications (optional enhancement).

---

## 4) Suggested MVP acceptance criteria

- New user can sign up, choose role, and see the correct dashboard.
- Shipper can create shipment with computed miles + suggested price.
- Driver can search/filter open shipments and place an offer.
- Shipper can accept offer and shipment status updates correctly.
- Driver vehicle type is stored and editable.
- Data persists in Firebase/Supabase.

