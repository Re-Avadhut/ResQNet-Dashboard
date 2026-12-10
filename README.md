# ResQNet Dashboard

A local-first command dashboard for disaster response. Operators use it to track incidents, field nodes, survivors, shelters and resources.

Reports come from an ESP32 mesh network over a USB gateway, so after setup the system can receive them without internet access.

> **Prototype:** this is not a certified emergency system. Use made-up data only. The included database holds demo records, and some screens simulate hardware. See the [feature audit](docs/feature-placeholder-audit.md).

## Features

- **Incidents:** queue, details, duplicate detection and merging
- **Nodes:** inventory, health and sensor modules
- **Situation map:** Leaflet map (the background map needs internet)
- **People and supplies:** survivor registry, shelters and resource requests
- **Accountability:** operator roles, audit log and reports

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Prisma with SQLite, and Socket.IO.

## Getting started

You need Node.js.

```
git clone https://github.com/Re-Avadhut/ResQNet-Dashboard.git
cd ResQNet-Dashboard
npm install
cp .env.example .env
npx prisma generate
npm run db:push
npm run db:seed
npm run dev
```

Open http://localhost:3000.

The last two setup commands create a local database with demo accounts. The demo password is shown on the login page and is for local testing only.

To receive reports from ESP32 hardware, set `RESQNET_GATEWAY_TOKEN` before starting and follow the [gateway guide](docs/gateway-ingestion.md).

## Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start the dashboard and realtime service |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm test` | Run the regression tests |
| `npx tsx --test tests/resqnet-gateway.test.ts` | Run the gateway tests |
| `npm run lint` | Check the code style |

## Project layout

| Folder | Contents |
|---|---|
| `src/` | Dashboard pages and the `/api/v1` API |
| `prisma/` | Database schema and demo data |
| `mini-services/realtime/` | Realtime update service |
| `tools/android/` | [Android app](tools/android/ResQnetLocationCompanion/README.md) that sends a phone's location to a node |
| `docs/` | Gateway guide and feature audit |
| `tests/` | Automated tests |
