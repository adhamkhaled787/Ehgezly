# احجزلي — Ehgezly

Restaurant reservation app for Alexandria, Egypt.
احجزلي = "Reserve for me"

## Project Structure

```
Ehgezly/
├── apps/
│   ├── api/          # Express + TypeScript backend
│   ├── customer/     # Expo app for customers
│   └── owner/        # Expo app for restaurant owners
├── supabase/
│   ├── migrations/   # SQL schema + RLS policies
│   └── seed.sql      # Sample seed data
└── .env.example      # Environment variable template
```

## Prerequisites

- Node.js 20+
- [Expo CLI](https://docs.expo.dev/get-started/installation/)
- [Supabase account](https://supabase.com)
- iOS Simulator / Android Emulator (or Expo Go app)

---

## 1. Supabase Setup

1. Create a new project at [supabase.com](https://supabase.com)
2. In the SQL Editor, run the migrations in order:
   ```sql
   -- Run migration 1
   supabase/migrations/001_initial_schema.sql

   -- Run migration 2
   supabase/migrations/002_rls_policies.sql
   ```
3. (Optional) Run seed data:
   ```sql
   supabase/seed.sql
   ```
4. Enable **Phone Auth** under Authentication → Providers → Phone
5. Copy your **Project URL**, **anon key**, and **service_role key** from Project Settings → API

---

## 2. API Server Setup

```bash
cd apps/api

# Install dependencies
npm install

# Create .env from template
cp ../../.env.example .env
# Edit .env — fill in SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY

# Start dev server
npm run dev
```

Server runs at `http://localhost:3000`
Health check: `GET http://localhost:3000/health`

---

## 3. Customer App Setup

```bash
cd apps/customer

# Install dependencies
npm install

# Create .env.local for Expo
echo "EXPO_PUBLIC_API_URL=http://localhost:3000/api" > .env.local

# Start Expo
npm start
```

Scan the QR code with **Expo Go** or press `i` for iOS simulator / `a` for Android.

---

## 4. Owner App Setup

```bash
cd apps/owner

# Install dependencies
npm install

# Create .env.local for Expo
echo "EXPO_PUBLIC_API_URL=http://localhost:3000/api" > .env.local

# Start Expo
npm start
```

---

## API Endpoints

### Public
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/phone` | Send OTP to phone |
| POST | `/api/auth/verify` | Verify OTP, get token |
| GET | `/api/restaurants` | List active restaurants |
| GET | `/api/restaurants/:id` | Restaurant detail with tables & slots |

### Customer (requires Bearer token)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/reservations` | My reservations |
| POST | `/api/reservations` | Create reservation |
| PATCH | `/api/reservations/:id/cancel` | Cancel reservation |

### Owner (requires Bearer token + owner role)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/owner/restaurant` | Get my restaurant |
| POST | `/api/owner/restaurant` | Create restaurant |
| PUT | `/api/owner/restaurant` | Update restaurant |
| GET | `/api/owner/reservations` | Today's reservations |
| PATCH | `/api/owner/reservations/:id/status` | Confirm / decline |
| POST | `/api/owner/tables` | Add table |
| PUT | `/api/owner/tables/:id` | Update table |
| DELETE | `/api/owner/tables/:id` | Delete table |
| POST | `/api/owner/time-slots` | Add time slot |
| PUT | `/api/owner/time-slots/:id` | Update time slot |
| DELETE | `/api/owner/time-slots/:id` | Delete time slot |

---

## WhatsApp Notifications

Four message templates are implemented (stubs — wire up credentials to activate):

1. **Booking received** — sent to customer on reservation creation
2. **Booking confirmed** — sent when owner accepts
3. **Booking declined** — sent when owner rejects
4. **Booking cancelled** — sent when customer cancels

To activate, set `WHATSAPP_TOKEN` and `WHATSAPP_PHONE_NUMBER_ID` in `.env`, then uncomment the API call block in `apps/api/src/services/whatsappService.ts`.

---

## Database Schema

| Table | Description |
|-------|-------------|
| `users` | Customer accounts |
| `owners` | Restaurant owner accounts |
| `restaurants` | Restaurant profiles |
| `tables` | Physical tables per restaurant |
| `time_slots` | Available booking windows |
| `reservations` | Booking records |

RLS is enabled on all tables. Customers can only access their own reservations. Owners can only manage their own restaurant's data.

---

## Tech Stack

- **Backend**: Node.js, Express, TypeScript, Supabase JS
- **Database**: PostgreSQL via Supabase (with RLS)
- **Auth**: Supabase Phone OTP
- **Customer App**: React Native (Expo), React Navigation
- **Owner App**: React Native (Expo), React Navigation
- **Notifications**: WhatsApp Business API (stub, ready to wire)
