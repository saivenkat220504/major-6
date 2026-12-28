# Smart Airport

A comprehensive smart airport management system containing real-time flight tracking, baggage status, AI assistance (Aura), live translation, and passenger notifications.

## Main Features
- **Real-Time Flight & Baggage Tracking:** Track flights, gate changes, and baggage carousel updates with FCM push notifications.
- **Terminal Navigation:** Indoor/outdoor wayfinding with MapLibre GL and A\* pathfinding.
- **Step-by-Step Journey Guide:** Guided airport walkthrough from arrival to public transit.
- **Personal Guardian:** OTP-verified guardian email alerts for security checkpoints, journey milestones, and SOS emergencies.
- **Aura AI Assistant:** Passenger AI assistant using OpenRouter / Google Gemini to resolve airport queries.
- **Multilingual Support & Translation:** Live voice and image translation features.
- **Emergency Contact & Disability Assistance:** 24/7 Police, Medical, Fire, Wheelchair, and Staff Companion dispatch with Telegram Bot integration.
- **Airport Transit Services:** Metro and airport bus/shuttle connectivity.
- **Mobile Support:** Capacitor integration for generating Android APKs with Light & Dark Mode support.

## Engineering Highlights
- **Indoor Wayfinding:** Custom **A\* pathfinding** over multi-level GeoJSON indoor graphs with level-aware node snapping and MapLibre GL 3D camera tracking.
- **Security & Reliability:** **AES-256-CBC** encrypted guardian credentials + **bcrypt-hashed OTP** verification, and **PostgreSQL-persisted state snapshots** (`FlightStateSnapshot`, `BaggageStateSnapshot`) for deduplicated FCM push notifications across server restarts.

## Mobile App Screenshots

| Boarding Pass Scanner | Home & Journey Guide | Personal Guardian | Aura AI Assistant | Emergency SOS (Telegram) |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./docs/screenshots/01-boarding-pass-scanner.jpg" width="180" alt="Boarding Pass Scanner" /> | <img src="./docs/screenshots/02-home-journey-guide.jpg" width="180" alt="Home & Journey Guide" /> | <img src="./docs/screenshots/03-personal-guardian.jpg" width="180" alt="Personal Guardian" /> | <img src="./docs/screenshots/04-aura-ai-assistant.jpg" width="180" alt="Aura AI Assistant" /> | <img src="./docs/screenshots/05-emergency-telegram-sos.jpg" width="180" alt="Emergency SOS Telegram" /> |

## Technology Stack
- **Frontend:** React, Vite, TailwindCSS, Capacitor, Leaflet, MapLibre GL
- **Backend:** Node.js, Express, Socket.io, Prisma ORM, PostgreSQL
- **Integrations:** Firebase (FCM), Resend, Telegram, Google Gemini / OpenRouter

## System Architecture

```mermaid
flowchart LR
    classDef client fill:#1e3a8a,stroke:#3b82f6,color:#fff
    classDef backend fill:#065f46,stroke:#10b981,color:#fff
    classDef db fill:#7c2d12,stroke:#f97316,color:#fff
    classDef ext fill:#4c1d95,stroke:#8b5cf6,color:#fff

    C["Client App\n(React + Capacitor)"]:::client
    S["Backend API\n(Node.js + Express)"]:::backend
    DB[("PostgreSQL\n(Prisma)")]:::db
    E["External Services\n(FCM, Resend, Telegram, LLM)"]:::ext

    C -->|REST / Map / AI| S
    S <--> DB
    S -->|Alerts & AI| E
```

## Project Structure
- `/client` - Frontend React/Vite application.
- `/server` - Backend Node.js/Express API.
- `/client/android` - Capacitor Android mobile project.

## Getting Started

Please see the full setup instructions:
- [SETUP.md](./SETUP.md)

If you are a new developer setting up the project, you will also need specific secrets from the author. See:
- [AUTHOR_REQUIREMENTS.md](./AUTHOR_REQUIREMENTS.md)

### Quick Start Summary
1. Clone the repository.
2. Run `npm install` in both `/client` and `/server`.
3. Create `.env` files in both directories based on `.env.example`.
4. Setup PostgreSQL and run `npx prisma db push` inside `/server`.
5. Run `npm run dev` in both `/client` and `/server`.

## Important Notes on Security
- **Never commit `.env` files.** The `.gitignore` prevents this, but be cautious if moving files.
- Any secrets needed for APIs, DBs, or services should remain in your local `.env` and be provided by the author securely.

## API Endpoints Overview

| Route Group | Purpose |
| --- | --- |
| `/api/auth` | User registration & JWT login |
| `/api/flight-info` | Flight terminal, gate, seat & delay tracking |
| `/api/baggage` | Baggage tag lookup & BCAS/DGCA travel rules |
| `/api/aura` | Aura AI assistant chat & tool-calling |
| `/api/guardian` | Personal Guardian setup, OTP verification & milestone emails |
| `/api/emergency-alert` | SOS & disability assistance dispatch |
| `/api/transit-services` | Metro & airport bus connectivity |

## Building the Android APK
1. Inside `/client`, build the web bundle:
   ```bash
   npm run build
   ```
2. Sync web assets with Capacitor Android:
   ```bash
   npx cap sync android
   ```
3. Build the debug APK inside `/client/android`:
   ```bash
   .\gradlew.bat assembleDebug
   ```

## Required Environment Variables
See `client/.env.example` and `server/.env.example` for full templates. Key variables include:
- **Server:** `DATABASE_URL`, `JWT_SECRET`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `LLM_API`
- **Client:** `VITE_API_URL`, `VITE_GEMINI_API_KEY`, `VITE_ORS_MAP_API`

## License & Contributors
- **License:** MIT
- **Maintainer:** [saivenkat220504](https://github.com/saivenkat220504)
