# SafarSetu - bus ticket booking for India

React + Vite + Tailwind CSS app for booking state RTC and private bus tickets.

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Logins (demo)

| Role  | Email                  | Password   |
|-------|------------------------|------------|
| Admin | admin@safarsetu.in     | Admin@123  |
| Admin | ops@safarsetu.in       | Ops@12345  |
| User  | user@safarsetu.in      | User@123   |

New admins must enter the invite code `SAFAR-ADMIN-2026` while signing up (stored in `public/db.json` under `settings`).

## How it is organised

- `public/db.json` - the data layer: states, cities, RTCs, private operators, buses, offers, seed accounts.
- `src/` - the frontend only. `context/AppContext.jsx` loads db.json with Axios and holds all app state.
- Accounts, bookings and buses added by admins are saved in the browser (localStorage), because there is no server.

## Pages

Home, search results, seat selection, e-ticket, my bookings, modify ticket, within-state buses, intercity buses,
state RTCs (+ detail), private travels (+ detail), RTC offers, travels offers, help, about, login, register, admin panel.

## Notes

- Operator names, timings, fares and seat availability are sample data, not a live feed.
- Passwords in db.json are plain text because this is a demo with no backend.
