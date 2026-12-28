# Smart Airport

A comprehensive smart airport management system containing real-time flight tracking, baggage status, AI assistance (Aura), live translation, and passenger notifications.

## Main Features
- **Real-Time Flight & Baggage Tracking:** Track flights, gate changes, and baggage carousel updates.
- **Aura AI Assistant:** Passenger AI assistant using Google Gemini/OpenRouter to resolve queries.
- **Multilingual Support & Translation:** Live translation features.
- **Emergency Contact & Telegram Bot Integration:** Connect with live agents or emergency personnel.
- **Mobile Support:** Capacitor integration for generating Android APKs.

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
