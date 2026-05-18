# CORE-IT | Golden Tulip Holland Resort Batu

**Hotel IT Management System** - A premium, production-ready web application for managing IT assets, issues, maintenance, and analytics.

## Features

- **Authentication** - Login/Register with Glassmorphism UI
- **Role-Based Access Control (RBAC)** - SPV, Staff, and User/Dept roles
- **Dashboard** - Real-time metrics (Total Assets, Open Issues, Health Index, Maint Logs)
- **Issue Reporting** - Trouble ticketing with QR scanning and auto-fill
- **Asset Management** - Full inventory with QR code support, age calculation
- **Maintenance** - Preventive maintenance checklists with logging
- **Analytics** - Location issue maps, category distribution, device health, PIC leaderboard

## Tech Stack

- React 18 (via CDN for instant demo, Vite for production build)
- Tailwind CSS (V5.7 Premium Hotel Design System)
- Firebase (Firestore) with graceful mock data fallback
- lucide-react icons (inline SVG)
- jsQR (QR code scanning)

## Quick Start (Demo Mode)

Simply open `index.html` in any modern browser. The app loads from CDN and uses mock data.

### Demo Accounts

| Role | Username | Password |
|------|----------|----------|
| SPV (Supervisor) | admin | admin123 |
| Staff (IT Team) | staff1 | staff123 |
| User/Dept (FO) | fo1 | fo123 |

## Production Setup (with Firebase)

```bash
npm install
cp .env.example .env
# Fill in your Firebase credentials in .env
npm run dev
```

## Design System (V5.7 Premium Hotel Concept)

- **Extreme Rounding**: `rounded-[3.5rem]` for cards, `rounded-[2rem]` for inputs/buttons
- **Deep Shadows**: `shadow-xl`, `shadow-2xl` with colored shadows
- **Typography**: `font-black` headings, `uppercase tracking-widest text-[10px]` labels
- **Glassmorphism**: Login page with blurred orbs and frosted glass card
- **Color Palette**: Navy (`bg-blue-900`), status greens/reds/yellows

## RBAC Matrix

| Feature | SPV | Staff | User/Dept |
|---------|-----|-------|-----------|
| Dashboard | ✅ | ✅ | ❌ |
| Issues | ✅ | ✅ | ✅ |
| Assets | ✅ | ✅ | ❌ |
| Register Assets | ✅ | ❌ | ❌ |
| Maintenance | ✅ | ✅ | ❌ |
| Analytics | ✅ | ❌ | ❌ |

## Firestore Schema

Collections under `artifacts/{appId}/public/data/`:
- `users` - User accounts with role assignments
- `assets` - IT inventory with QR codes
- `issues` - Trouble tickets
- `maintenance` - Preventive maintenance logs
- `history` - Asset movement/change logs
