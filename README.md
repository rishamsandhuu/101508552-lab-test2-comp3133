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
url: https://101508552-lab-test2-comp3133-6la5nc9hw-rishamsandhuus-projects.vercel.app/missions

## Screenshots

<img width="1512" height="982" alt="Screenshot 2026-04-08 at 1 19 12 PM" src="https://github.com/user-attachments/assets/21144168-69f4-4e68-9d8a-3d0d60c08e5f" />
<img width="1512" height="982" alt="Screenshot 2026-04-08 at 1 19 17 PM" src="https://github.com/user-attachments/assets/71b60c79-da19-440a-b90a-b0ec943f4589" />
<img width="1512" height="982" alt="Screenshot 2026-04-08 at 1 19 23 PM" src="https://github.com/user-attachments/assets/9fd63361-5e35-44dd-a9a1-d7e93c0c224a" />
<img width="1512" height="982" alt="Screenshot 2026-04-08 at 1 19 31 PM" src="https://github.com/user-attachments/assets/32960d39-a621-4c1f-95aa-fe787a2b4aae" />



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
