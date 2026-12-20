# Flowers Transport PWA (`vliet-angular`)

Progressive Web App built with **Angular 21**, **Firebase 12**, and **TypeScript 5.9** for floral transport drivers and logistics across Poland, Germany, and the Netherlands — combining returnable packaging calculation (**CC / KK / TAG / pallets**), waybill PDF generation, live highway traffic cameras, customer directories, and offline-resilient state caching.

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)](package.json)
[![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=black)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](package.json)
[![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?logo=pwa&logoColor=white)](src/manifest.webmanifest)

---

## Features

- **Packaging & Load Calculator** — tracks **CC, CC-SH, KK, KK-SH, TAG-5, TAG-6, NC, EXT, Euro-pallets**, and crates (`520`–`598`, `TRAAY`) with a built-in sanitized arithmetic calculator, unsaved-change protection (`PendingChangesGuard`), per-user scoped local cache, and **WhatsApp** sharing.
- **Waybills & PDF Export** — creates, filters, and archives route waybills with automated PDF generation via **jsPDF** (`jspdf-autotable`) and **pdfmake**.
- **Highway Traffic & Cameras** — live traffic monitoring and camera links along key floral corridors (**A2, A12, A30, A10**).
- **Customer & Loading Directories** — searchable Polish client directory (`klienty-pl`) and European loading locations (e.g., Royal FloraHolland: Aalsmeer, Naaldwijk, Rijnsburg).
- **Fleet & Driver Profiles** — vehicle/trailer directory and driver profiles protected by **Firebase Authentication**, `AuthGuard`, and `StatusGuard`.
- **Offline-Resilient PWA** — installable on Android and iOS via `@angular/service-worker`, using Angular **Signals** and UID-scoped `localStorage` persistence so edits survive reloads and weak cellular coverage.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework & Language** | Angular 21 (Standalone Components, Signals, `@if`/`@for`), TypeScript 5.9, RxJS 7.8 |
| **Backend & Auth** | Firebase 12 (Authentication, Cloud Firestore realtime sync) |
| **Documents** | `jspdf`, `jspdf-autotable`, `pdfmake` |
| **PWA & Tooling** | `@angular/service-worker`, Angular CLI 21, ESLint 9, Prettier, Vitest 4 |

## Project Structure

```text
vliet-angular/
├── public/                        # Static PWA icons & assets
├── scripts/                       # Version bump & release automation scripts
├── src/
│   ├── index.html
│   ├── manifest.webmanifest
│   └── app/
│       ├── app.config.ts          # Routing, PWA & provider configuration
│       ├── app.routes.ts          # Guarded application routes
│       ├── auth/                  # Sign-in / Sign-up module
│       ├── core/                  # Singleton services & route guards
│       ├── features/
│       │   ├── packaking-manager-page/  # Packaging lists & calculator
│       │   ├── waybiils/                # Waybills, filters & PDF export
│       │   ├── traffic-page/            # A2, A12, A30, A10 traffic & cameras
│       │   ├── klienty-pl/              # Polish customer directory
│       │   ├── load-location-page/      # Loading docks & auctions
│       │   ├── vehicle-fleet-page/      # Fleet directory
│       │   └── profile-page/            # Driver profile
│       ├── firebase/              # Firebase SDK integration
│       ├── helpers/               # Date/time formatting helpers
│       └── shared/                # Navigation, modals & alerts
└── package.json
```

## Quick Start

Requires Node.js `v20+` (or `v22 LTS`).

```bash
git clone https://github.com/Dj-Rom/vliet-angular.git
cd vliet-angular
npm install

# Start development server (http://localhost:4200)
npm start

# Run unit tests (Vitest)
npm test

# Lint & build production bundle
npm run lint
npm run build

# Build / deploy for GitHub Pages
npm run build:gh
npm run deploy
```

## Author

**Aleh Kapusta** — Full-Stack Developer (.NET / TypeScript / React / Angular)  
[GitHub](https://github.com/Dj-Rom) · [LinkedIn](https://pl.linkedin.com/in/aleh-kapusta) · [Telegram](https://t.me/DjRomPoland)
