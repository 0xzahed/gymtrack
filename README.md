# GymTrack

A gym management dashboard for members, plans, check-ins and fees.

## Features

- Members and membership plans with duration and price
- Renewal starts from today or from the current expiry date, and the payment is recorded automatically
- Check-in at the entrance, with a flag for expired memberships
- Lists of active, expiring and expired members, plus monthly revenue

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/gymtrack.git
cd gymtrack
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/gymtrack
```

Without `MONGODB_URI` the app keeps data in memory, so it resets when the server restarts.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/members` | GET, POST, DELETE | Manage members |
| `/api/members/subscribe` | POST | Start or renew a plan |
| `/api/plans` | GET, POST | Membership plans |
| `/api/checkin` | GET, POST | Today's check-ins |
| `/api/payments` | GET, POST | Monthly revenue and new payments |
| `/api/alerts` | GET | Expiring and expired members |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
