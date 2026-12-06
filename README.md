<div align="center">

<img src="app/assests/logos/brown%20logo.png" alt="Eyebrow Hub Logo" width="320"/>

# Eyebrow Hub

**A modern booking platform for Eyebrow Hub — a local eyebrow threading and facial hair removal studio in Yuba City, CA.**

Built by **Haki Stack** · CSC 190/191 Senior Project · California State University, Sacramento

[Synopsis](#synopsis) · [Features](#features) · [Screenshots](#screenshots) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [Testing](#testing) · [Deployment](#deployment) · [Team](#team)

</div>

---

## Synopsis

Haki Stack built Eyebrow Hub for an eyebrow threading studio in Yuba City, California, to reduce the time staff spend coordinating appointments by phone and help prevent double-booking. Customers can browse services, request an available appointment, and use their confirmation number and phone number to check its status or cancel an eligible booking. Staff use the same application to review requests, schedule walk-ins, update prices, and block time when the salon is closed.

---

## Features

### Public Website (Customer-Facing)
- Single-page scrollable layout with sticky **Book Now** CTA
- Sections: Home/Hero, Services, Booking, Business Hours, Contact/Location, Policies, About
- Mobile-first responsive design
- Service catalog with current pricing, plus loading, empty and retry states

### Booking Flow
- Customer selects service(s), stylist (or "Next Available"), date, and time
- Required contact info (name, phone, email) plus optional note
- On-screen confirmation number for a request pending staff approval, plus a calendar download
- Look up booking status using the confirmation number and booking phone number
- Cancel the entire booking online while all services are pending or confirmed and the first service starts more than four hours from now
- Contact the salon by phone for rescheduling or other assistance; automated email/SMS notifications and customer self-service rescheduling are not included at launch
- Enforces business rules: hours, buffer time, lead time, advance booking window, cancellation policy
- Prevents double-booking at the slot level

### Admin Portal (Owner-Facing, Auth Required)
- Secure login for owner and staff (role-based)
- Dashboard with pending requests, today's appointments, weekly counts, and cancellations
- Approve/reject pending booking requests
- Day and week schedule views with full appointment details
- Manually create, edit, reschedule, or cancel appointments (for walk-ins or phone bookings)
- Block off time for breaks, lunches, vacations, or closures
- Manage service catalog (add/edit/disable services, update price/duration)

---

## Screenshots

### Customer booking lookup

Customers open **Manage Booking** and enter the confirmation number from their booking request and the phone number they booked with. This lets them check a request without creating an account.

![Manage Booking page with confirmation number and phone number fields](docs/images/customer-booking-lookup.png)

### Staff day schedule

Staff can see when each appointment starts and which bookings overlap. In this example, the noon and 12:30 appointments appear side by side, and the red line marks the current time. The screenshot uses seeded demo appointments. [Day schedule walkthrough](docs/DT-463-walkthrough.md)

![Staff day schedule showing appointment times, status colors, and two overlapping bookings](docs/images/dt-463-day-schedule.png)

---

## Tech Stack

**Framework & Language**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

**Database & ORM**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

**Styling**

![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Hosting & Deployment**

![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**Development Tools**

![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black)

**Project Management & Collaboration**

![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

---

## Getting Started

### Download and install

Install Git, Node.js 22 (the version in `.nvmrc`), and npm 10 or newer. Clone the repository and install the dependencies from its lockfile.

```bash
git clone https://github.com/brentcrosby/eyebrow-hub.git
cd eyebrow-hub
npm ci
cp .env.example .env.local
```

### Database setup (Supabase)

Edit `.env.local` at the repository root. Set `DATABASE_URL` to your development PostgreSQL connection string. For staff login, supply the Supabase project URL and anonymous key and add the authorized staff account’s Supabase user ID to `ADMIN_USER_IDS`. For local booking and login, set a random `BOOKING_RATE_LIMIT_SECRET` of at least 32 characters and keep `BOOKING_CLIENT_IP_HEADER=x-trusted-client-ip`. [Environment template](.env.example)

Check the settings, generate the Prisma client, and apply the committed migrations to your development database.

```bash
npm run preflight
npx dotenv -e .env.local -- npx prisma generate
npx dotenv -e .env.local -- npx prisma migrate deploy
```

For sample services, stylists, and appointments, use the disposable local database instructions. The demo seed replaces data and is intended only for that database. [Local database and seed instructions](docs/staging-checklist.md)

### Run locally

Start Next.js in one terminal and the repository’s trusted-IP proxy in a second terminal, both from the project root. The proxy supplies the client IP used by booking and login rate limits.

```bash
# Terminal 1
npx next dev --hostname 127.0.0.1 --port 3101
```

```bash
# Terminal 2
node scripts/dt524-local-proxy.mjs
```

Open the site through the proxy to request an appointment, look up an existing booking, or sign in as an approved staff member. [Customer site](http://localhost:3100) · [Manage Booking](http://localhost:3100/manage-booking) · [Staff login](http://localhost:3100/admin/login)

---

## Folder Overview

| Folder | What's in it |
|---|---|
| `app/` | App Router pages, layouts, global styles, API route handlers |
| `app/assests/` | Logos and prototype/design images |
| `components/` | Shared UI components |
| `lib/` | Shared utilities, helpers, and service code |
| `prisma/` | Prisma schema and migration files |
| `public/` | Static assets |
| `docs/` | Project notes and architecture docs |

---

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the local dev server |
| `npm run build` | Build for production |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run preflight` | Check that every required setting is present and valid |
| `npm run format` | Run Prettier across the repo |

Database commands (with `.env.local` loaded) are documented under [Database Setup](#database-setup-supabase).

---

## Testing

From the repository root, run the automated suite and lint checks after installing dependencies.

```bash
npm test
npm run lint
```

`npm test` generates the Prisma client and runs Node’s built-in test runner. The suite covers booking rules, availability, cancellation, and staff access. Database and HTTP tests can skip locally when their dedicated databases or proxy are unavailable. The GitHub Actions workflow provisions disposable PostgreSQL databases, applies migrations, builds the app, and runs the suite serially with zero skips required. [Test files](tests) · [PR checks workflow](.github/workflows/pr-checks.yml)

**Manual booking check.** On a local instance with demo data, request an available appointment and save its confirmation number. Open **Manage Booking**, enter that number and the phone number used for the request, and verify the status is pending. Sign in as approved staff, approve the request, and repeat the customer lookup to verify the status change. [Staff guide](docs/sprint09-staff-guide.md)

---

## Deployment

The project uses Vercel for the Next.js application and Supabase for PostgreSQL and staff authentication.

1. Import the repository into Vercel as a Next.js project. For staging, select Node.js 22, use `npm ci` as the install command, and enable deployment protection.
2. Configure the target environment with its own database URL, Supabase settings, approved admin IDs, and rate-limit secret. On Vercel, leave `BOOKING_CLIENT_IP_HEADER` unset so the application uses its Vercel configuration.
3. With the target database URL loaded in the release shell, run `npx prisma migrate deploy` to apply the committed migrations. Configure the Vercel build command as `npx prisma generate && npm run preflight && npm run build`, then deploy the reviewed revision.
4. Open `/api/health` on the deployed site, then verify the public booking lookup and staff sign-in using the hosted smoke checks. Follow the data checklist before using the salon’s production records. [Staging and release checklist](docs/staging-checklist.md) · [Production data checklist](docs/DT-593-production-data-checklist.md)

---

## Developer Instructions

Create a focused branch from `main`, run the tests and lint checks, and open a pull request against `main`. Link the Jira ticket and request a teammate’s review. Keep credentials in local or provider-managed environment settings.

---

## Team

**Haki Stack** — California State University, Sacramento

| Member | Email |
|---|---|
| Suyog Neupane | suyograjneupane@csus.edu |
| Babar Chechi | babarchechi@csus.edu |
| Brent Crosby | bcrosby@csus.edu |
| Fraz Ahmed | ahmeddfraz887@gmail.com |
| Mohamed Thameezudeen | mthameezudeen@csus.edu |
| Swechha Shrestha | swechhashrestha8@gmail.com |
| Essam Mashal | essammashal123@gmail.com |
| Mosab Abumarkhieh | mosab.abumarkhieh@gmail.com |

**Product Owner:** Talwinderi Kattaria, Owner, Eyebrow Hub (Yuba City, CA)

---

## Notes

- Do not commit `.env.local`, real connection strings, or passwords. Use placeholders in documentation only.
- `GET /api/health` returns `{ "status": "ok", "db": "connected" }` when the database responds.
- This project is academic and developed under the CSC 190/191 senior project sequence; see the project charter in `docs/` for full terms.
