<div align="center">

# Lala Trivedi Catering Service (LTCS)

**Website for a pure-vegetarian catering house in Kanpur, serving since 1982.**

Single-page marketing site with a quote/booking flow and a staff admin panel.

[**Live site → lalatrivedicateringservice.com**](https://www.lalatrivedicateringservice.com/)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?logo=greensock&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer&logoColor=white)
![Deployed on Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?logo=vercel&logoColor=white)

![Hero section](docs/screenshots/hero.jpg)

</div>

---

## Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Routes](#routes)
- [API contract](#api-contract)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Design system](#design-system)
- [Deployment](#deployment)
- [Performance and SEO](#performance-and-seo)

---

## Overview

This repository holds the **frontend** of the LTCS website: a React + Vite single-page app. It has two parts:

| Part | Path | Audience | What it does |
|---|---|---|---|
| Public site | `/` | Customers | Presents the brand, services, cuisines, menu, gallery, reviews and charity work, and collects quote requests |
| Admin panel | `/admin/*` | Staff | Manages bookings, charity requests, testimonials and gallery images |

The site talks to a separate REST backend through `VITE_API_URL`. The backend is **not** part of this repository; the endpoints it must provide are listed under [API contract](#api-contract).

---

## Screenshots

| About | Services |
|---|---|
| ![About section](docs/screenshots/about.jpg) | ![Services section](docs/screenshots/services.jpg) |

| Cuisines | Menu |
|---|---|
| ![Cuisines grid](docs/screenshots/cuisines.jpg) | ![Menu cards](docs/screenshots/menu.jpg) |

**Quote request modal**

![Request a Quote modal](docs/screenshots/quote-modal.jpg)

---

## Features

### Public site

| Section | Component | Anchor id | Highlights |
|---|---|---|---|
| Top bar + navbar | `TopBar`, `Navbar` | — | Sticky nav, active-section indicator, "Book Now" button |
| Hero | `Hero` | `#hero` | Split-text headline, Hindi tagline, quote and WhatsApp CTAs |
| About | `About` | `#about` | Brand story, feature checklist, animated year counter |
| Founders | `Founder` | `#founder` | Founder and co-founder profiles with quotes |
| Services | `Services` | `#services` | Lunch box, thali and live buffet catering cards |
| Speciality | `Speciality` | `#speciality` | Satvik food and eco-friendly cutlery highlights |
| Stats | `Stats` | `#stats` | Count-up figures |
| Cuisines + menu | `Cuisines`, `Menu` | `#cuisines` | 8 cuisine cards with dish views, 15 menu categories |
| Our Honour | `Personalities` | `#personalities` | Notable guests served |
| National events | `NationalEvents` | `#national-events` | Event photo collections |
| Gallery | `Gallery`, `VideoGallery` | `#gallery`, `#videos` | Photo lightbox and video gallery |
| Reviews | `Testimonials` | `#testi` | Client reviews, loaded from the API |
| Seva | `Charity` | `#charity` | Charity work and a request form |
| CTA + FAQ | `Cta`, `Faq` | `#cta`, `#faq` | Booking prompt and accordion FAQs |
| Contact + footer | `ContactBar`, `Gratitude`, `Footer` | `#contact-bar`, `#gratitude` | Contact details and quick links |
| Quote modal | `QuoteModal` | — | Validated enquiry form, WhatsApp fallback |
| Floating actions | `FloatingActions` | — | Always-visible call, WhatsApp and booking buttons |

### Admin panel

| Page | Route | Capabilities |
|---|---|---|
| Login | `/admin/login` | JWT login; token kept in `localStorage` |
| Dashboard | `/admin/dashboard` | Summary of bookings, charity requests and testimonials |
| Bookings | `/admin/bookings` | Search, filter by status, view details, update status |
| Charity | `/admin/charity` | Review and update charity requests |
| Testimonials | `/admin/testimonials` | Create, edit and delete reviews |
| Gallery | `/admin/gallery` | Add and remove gallery images |

### Motion and interaction

| Effect | Where it lives |
|---|---|
| Smooth scrolling (Lenis) | `components/ui/SmoothScroll.jsx` |
| Scroll-triggered reveals (GSAP) | `lib/gsapSetup.js`, `lib/useGsap.js`, `ui/Reveal.jsx` |
| Split-text headings | `ui/SplitHeading.jsx` |
| Magnetic buttons and tilt cards | `ui/MagneticButton.jsx`, `ui/TiltCard.jsx` |
| Custom cursor, film grain, scroll progress bar | `ui/Cursor.jsx`, `ui/Grain.jsx`, `ui/ScrollProgress.jsx` |
| Marquee, count-up, lightbox | `ui/Marquee.jsx`, `ui/CountUp.jsx`, `ui/Lightbox.jsx` |

Tilt, magnetic hover and the custom cursor switch off on touch devices and when the visitor prefers reduced motion.

---

## Tech stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| UI | React | 18 | Component framework |
| Build | Vite | 5 | Dev server and bundler |
| Routing | React Router | 6 | Public route plus nested admin routes |
| Animation | GSAP, Framer Motion | 3, 12 | Scroll timelines and component transitions |
| Scrolling | Lenis | 1 | Smooth scroll |
| Carousel | Swiper | 14 | Sliders |
| HTTP | Axios | 1 | API client |
| Icons | React Icons | 5 | Icon set |
| Styling | Plain CSS with custom properties | — | Token-based "Heritage Luxe" design system |
| Hosting | Vercel, GitHub Pages | — | Production and mirror deploys |

---

## Architecture

```mermaid
flowchart LR
    V([Visitor]) --> SPA
    S([Staff]) --> SPA

    subgraph SPA["React SPA (this repo)"]
        direction TB
        R[React Router] --> P["Public site<br/>App.jsx + sections"]
        R --> A["Admin panel<br/>lazy-loaded chunk"]
        P --> AX["api/api.js<br/>Axios client"]
        A --> AX
    end

    AX -- "REST + JWT" --> API[("Backend API<br/>VITE_API_URL")]
    P -. "wa.me / tel: links" .-> W([WhatsApp and phone])
```

### Booking flow

```mermaid
sequenceDiagram
    actor C as Customer
    participant M as QuoteModal
    participant API as Backend API
    actor St as Staff (Admin panel)

    C->>M: Click "Book Now" / "Get a Free Quote"
    C->>M: Fill name, phone, event type, date, guests
    M->>M: Validate required fields
    M->>API: POST /bookings
    API-->>M: 201 Created
    M-->>C: Success message
    St->>API: GET /bookings (Bearer token)
    API-->>St: Booking list
    St->>API: PATCH /bookings/:id { status }
```

---

## Routes

```mermaid
flowchart TD
    root["/"] --> App["App.jsx — public one-page site"]
    admin["/admin/*"] --> login["/admin/login"]
    admin --> layout["AdminLayout (requires token)"]
    layout --> d["/admin/dashboard"]
    layout --> b["/admin/bookings"]
    layout --> c["/admin/charity"]
    layout --> t["/admin/testimonials"]
    layout --> g["/admin/gallery"]
```

`/admin` redirects to `/admin/dashboard`. `AdminLayout` checks for `ltcs_token` in `localStorage` and sends unauthenticated visitors to the login page.

---

## API contract

Base URL: `VITE_API_URL` (defaults to `http://localhost:5000/api`).

| Method | Endpoint | Used by | Auth |
|---|---|---|---|
| `POST` | `/auth/login` | Admin login | — |
| `POST` | `/bookings` | Quote modal | — |
| `GET` | `/bookings` | Dashboard, Bookings | Bearer |
| `PATCH` | `/bookings/:id` | Bookings (status update) | Bearer |
| `POST` | `/charity` | Seva request form | — |
| `GET` | `/charity` | Dashboard, Charity | Bearer |
| `PATCH` | `/charity/:id` | Charity (status update) | Bearer |
| `GET` | `/testimonials` | Public reviews, admin | — |
| `POST` | `/testimonials` | Testimonials admin | Bearer |
| `PATCH` | `/testimonials/:id` | Testimonials admin | Bearer |
| `DELETE` | `/testimonials/:id` | Testimonials admin | Bearer |
| `GET` | `/gallery` | Gallery admin | Bearer |
| `POST` | `/gallery` | Gallery admin | Bearer |
| `DELETE` | `/gallery/:id` | Gallery admin | Bearer |

**Request bodies sent by the public forms**

| Form | Fields |
|---|---|
| Booking (`POST /bookings`) | `name`, `phone`, `email`, `eventType`, `eventDate`, `guests`, `message` |
| Charity (`POST /charity`) | `name`, `phone`, `email`, `type`, `message` |

The login response is expected to return `{ token, admin }`.

---

## Project structure

```text
Catering-Service/
├── index.html               # Static shell, meta tags, JSON-LD
├── vite.config.js           # Base path + manual vendor chunks
├── vercel.json              # SPA rewrite for Vercel
├── DESIGN-SYSTEM.md         # Rules every section follows
├── .env.example
├── .github/workflows/
│   └── deploy-pages.yml     # GitHub Pages build and deploy
├── public/                  # Favicons, OG image, robots.txt, sitemap.xml
└── src/
    ├── main.jsx             # Router: public site + lazy admin routes
    ├── App.jsx              # Public page: section order + quote modal state
    ├── api/api.js           # Axios instance and public API helpers
    ├── components/          # One component per page section
    │   └── ui/              # Reusable motion and UI primitives
    ├── admin/               # Login, layout, dashboard, CRUD pages, admin.css
    ├── lib/                 # GSAP setup and hooks (magnetic, tilt)
    ├── styles/
    │   ├── tokens.css       # Design tokens (--lx-*)
    │   ├── ui.css           # Shared UI primitives
    │   ├── main.css         # Imports every section stylesheet
    │   └── sections/        # One CSS file per section
    └── assets/              # Photos: hero, gallery, events, seva, reviews…
```

---

## Getting started

**Prerequisites:** Node.js 18+ (20 recommended) and npm.

```bash
# 1. Clone
git clone https://github.com/Abhishek102501/Catering-Service.git
cd Catering-Service

# 2. Install
npm install

# 3. Configure
cp .env.example .env.local

# 4. Run
npm run dev
```

The dev server starts at `http://localhost:5173`. Forms and the admin panel need the backend running at the URL set in `VITE_API_URL`; the rest of the site works without it.

| Script | Command | Description |
|---|---|---|
| `npm run dev` | `vite` | Start the dev server with hot reload |
| `npm run build` | `vite build` | Production build into `dist/` |
| `npm run preview` | `vite preview` | Serve the production build locally |

---

## Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `VITE_API_URL` | Yes (for forms and admin) | `http://localhost:5000/api` | Backend base URL, including the `/api` suffix |
| `VITE_BASE_PATH` | No | `/` | Base path for the build. The GitHub Pages workflow sets it to `/<repo>/` automatically |

Vite only exposes variables prefixed with `VITE_`.

---

## Design system

The visual language is called **Heritage Luxe**: antique gold on deep forest green, editorial serif headings and generous whitespace. Full rules are in [`DESIGN-SYSTEM.md`](DESIGN-SYSTEM.md).

| Token group | Examples | Values |
|---|---|---|
| Green | `--lx-green-950` → `--lx-green-400` | `#06230F` → `#46B865` |
| Gold | `--lx-gold-700` → `--lx-gold-100` | `#8A6420` → `#F8EED6` |
| Saffron | `--lx-saffron`, `--lx-saffron-dp` | `#E8A33D`, `#C97F1C` |
| Ground | `--lx-ivory`, `--lx-paper` | `#FBF9F2`, `#FFFFFF` |
| Ink | `--lx-ink` → `--lx-ink-4` | `#14170F` → `#83887A` |

| Role | Typeface |
|---|---|
| Display | Cormorant Garamond |
| Body | DM Sans |
| Devanagari | Noto Serif Devanagari |

**Conventions**

- Never hard-code a colour, radius, shadow, font or easing; use the `--lx-*` tokens.
- New class names are prefixed `lx-` and namespaced per section (`lx-hero-…`).
- One section = one stylesheet in `src/styles/sections/`.
- Keep section `id` attributes; the navbar and footer scroll to them.
- Verify every section at 390, 768, 1024 and 1440 px.

---

## Deployment

```mermaid
flowchart LR
    push["git push → main"] --> vercel["Vercel build<br/>npm run build"]
    push --> gha["GitHub Actions<br/>deploy-pages.yml"]
    vercel --> prod["Production<br/>lalatrivedicateringservice.com"]
    gha --> build["npm ci + build<br/>VITE_BASE_PATH=/repo/"]
    build --> fb["Copy index.html → 404.html"]
    fb --> pages["GitHub Pages"]
```

| Target | Config | Notes |
|---|---|---|
| Vercel | `vercel.json` | Rewrites every path to `index.html` so client-side routes resolve |
| GitHub Pages | `.github/workflows/deploy-pages.yml` | Builds with the repo base path and adds a `404.html` fallback for deep links such as `/admin/login` |

For GitHub Pages, set `VITE_API_URL` as a repository **variable** (Settings → Secrets and variables → Actions → Variables).

---

## Performance and SEO

| Technique | Detail |
|---|---|
| Route-level code splitting | Admin pages are lazy-loaded, so public visitors never download them |
| Vendor chunking | `react`, `motion` (Framer Motion, GSAP, Lenis) and `swiper` ship as separate long-lived chunks |
| Static shell | `index.html` carries real page copy for crawlers and a branded first paint, removed once React mounts |
| Lazy media | `loading="lazy"` on below-the-fold images, `preload="metadata"` on video thumbnails |
| Metadata | Canonical URL, Open Graph image, JSON-LD, `robots.txt` and `sitemap.xml` |

---

<div align="center">

Built for **Lala Trivedi Catering Service**, Kanpur · [Visit the live site](https://www.lalatrivedicateringservice.com/)

</div>
