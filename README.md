# HemoGrid · Frontend

**The coordination console for HemoGrid: hospitals request blood, blood banks fulfil it, and everyone sees where each request stands.**

🏆 Winner, **Terumo BCT Africa Hackathon 2026** (Team Relay)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Playwright](https://img.shields.io/badge/tested%20with-Vitest%20%2B%20Playwright-2EAD33?logo=playwright&logoColor=white)

Backend: [hemo-grid-backend](https://github.com/dennisikechukwu/hemo-grid-backend)

## What you can do

- **Hospital:** create a blood request, compare ranked provider matches, assign one and track the request to delivery.
- **Blood bank:** see assigned requests, accept or decline, move them through preparation and transit, and manage inventory.
- **Admin (prototype):** platform-wide views of facilities, requests and inventory.

## Under the hood

- **Server-first:** Server Components do authenticated reads and Server Actions do mutations.
- **Safer sessions:** the Spring Boot JWT lives in an HttpOnly cookie, never in browser storage.
- **Typed boundary:** Zod validation and mappers between API payloads and UI models.
- **Quality gates:** ESLint, strict TypeScript, Vitest unit tests and Playwright end-to-end tests with axe accessibility checks.

## Run locally

Start the [backend](https://github.com/dennisikechukwu/hemo-grid-backend) first, then:

```bash
cp environment.example .env.local
npm install
npm run dev
```

Open http://localhost:3000. Demo credentials are prefilled on the login screen.

```bash
npm run lint && npm test && npm run build    # checks
npm run test:e2e                             # browser tests (both apps running)
```

## Docs

[Architecture](docs/FRONTEND_ARCHITECTURE.md) · [Auth flow](docs/AUTHENTICATION_FLOW.md) · [Hospital flow](docs/HOSPITAL_REQUEST_FLOW.md) · [Provider and inventory flow](docs/PROVIDER_AND_INVENTORY_FLOW.md) · [Testing](docs/TESTING.md) · [Deployment](docs/DEPLOYMENT_PREPARATION.md)

## Author

Built by [Dennis Ikechukwu](https://github.com/dennisikechukwu) · [dennislab.me](https://www.dennislab.me)
