# 101508552-lab-test2-comp3133

## SpaceX Mission Tracker — COMP3133 Lab Test 2

An Angular 21 application that fetches and displays SpaceX launch data using the public SpaceX REST API v3.

---

## Features

- **Mission List** — All SpaceX launches with patch, status, rocket info, and external links
- **Filter by Year** — Dropdown search using ReactiveForms to filter launches by year
- **Mission Details** — Full detail page for any selected mission via route parameter
- **Signals** — All state managed with Angular signals
- **Control Flow** — Uses `@for`, `@if`, `@switch` throughout
- **TypeScript Models** — Typed interfaces for all API data
- **HTTP Service** — Centralized `SpacexapiService` for all API calls

---

## API Endpoints

| Feature | Endpoint |
|---|---|
| All launches | `GET https://api.spacexdata.com/v3/launches` |
| Filter by year | `GET https://api.spacexdata.com/v3/launches?launch_year=YYYY` |
| Single launch | `GET https://api.spacexdata.com/v3/launches/{flight_number}` |

---

## How to Run

```bash
npm install
ng serve
# Open http://localhost:4200
```

## Build

```bash
ng build
```

## Deploy (Vercel)

```bash
npx vercel --prod
# Output dir: dist/101508552-lab-test2-comp3133/browser
```

---

## Project Structure

```
src/app/
├── models/mission.ts         # TypeScript interfaces
├── network/spacexapi.ts      # HTTP service
├── missionlist/              # All launches component
├── missiondetails/           # Single mission detail
├── missionfilter/            # Filter by year
├── app.ts / app.html         # Root + navbar
├── app.routes.ts             # Routes
└── app.config.ts             # Providers
```

---

*101508552 · George Brown College · COMP3133 Winter 2026*
