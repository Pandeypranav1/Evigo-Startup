# Evigo: Bihar's Event & Tourism Marketplace

Evigo connects people planning weddings, functions and trips in Bihar with local event vendors and tourism information. The pilot area is Jamui district.

<!-- TODO: Before publishing, check every TODO and every "To confirm" item, then delete these comments. -->

## Table of contents

- [The problem](#the-problem)
- [How Evigo helps](#how-evigo-helps)
- [Who it is for](#who-it-is-for)
- [User journeys](#user-journeys)
- [Status](#status)
- [Features in detail](#features-in-detail)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Data models](#data-models)
- [Setup](#setup)
- [Testing](#testing)
- [Deployment](#deployment)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)

## The problem

Planning a function in a smaller Bihar town often depends on phone calls and word of mouth. Families find it hard to compare vendors and prices. Skilled local people, such as photographers, caterers and mehendi artists, have few ways to reach new clients. Visitors to Jamui also lack one easy source of information about places to see and stay.

## How Evigo helps

Evigo brings event vendors and tourism information into one website. Clients can search and filter providers, and providers can apply to be listed. An admin reviews each application before it becomes public. The tourism section shows destinations on a map and offers an AI assistant for questions.

The approach is to start in one district, check providers carefully, and expand only when the information for a new area is reliable.

## Who it is for

- **Clients:** browse and book event professionals for celebrations.
- **Providers:** register their services and receive bookings after admin approval.

## User journeys

### Client

1. Open the website and choose a service or visit the tourism section.
2. Filter providers by service type, location and price on `/explore`.
3. Log in through `/login/client`.
4. Send a booking and follow it on the dashboard. A booking can be `pending`, `confirmed`, `completed` or `cancelled`.

### Provider

1. Create a provider account through `/login/provider`.
2. Submit business details on `/partner`.
3. The application starts as pending, unverified and unbookable.
4. An admin approves or rejects it. Only approved, verified and bookable listings appear in public search.

### Admin

1. Sign in with an email listed in `ADMIN_PROVIDER_EMAILS`, or with the admin role claim.
2. Review pending provider applications and approve or reject them.

<!-- TODO: Walk through all three journeys on the live site and correct any step that differs. -->

## Status

### Built
<!-- TODO: Test each item on the live site. Move anything that fails to "In progress". -->

- Homepage, explore, services, hotels, tourism, about and contact pages
- Client and provider login (Supabase Auth)
- Provider registration with admin approval or rejection
- Provider browse and filter by service, location and price
- Client dashboard for bookings and profile
- Jamui tourism explorer with map, category filters and directions
- AI travel assistant (30 queries per day per IP)
- Nearby hotel search (Leaflet and OpenStreetMap)
- Responsive design and basic page analytics

### To confirm

- **Hotel partners:** Usha Nand Palace, GenX Brij, Hotel JP Grand, Hotel Nirmala Inn. <!-- TODO: agreed in writing? published on the site? real phone numbers and addresses added? -->
- **FaabCab (transport):** <!-- TODO: partnership status and approval status -->
- **Jamui destinations:** <!-- TODO: confirm the count (8) and that photos and GPS points have a source -->

### Planned

- Backup replacement when a provider cancels
- Free cancellation up to 72 hours before an event
- Combo packs and offers
- More categories: decorators, videographers, local guides, cabs
- More districts: Patna, Gaya, Nalanda, Vaishali, Bhagalpur, Munger, Darbhanga

## Features in detail

### Provider marketplace
Visitors filter listings by category, city or service area, and listed price. If nothing matches, the site directs them to the contact page. A failed search is shown as an error, so it is not mistaken for an empty result.

### Tourism explorer
`/services/tourism` shows destinations by district, with an interactive map and filters for Nature, Pilgrimage and Heritage. The directions link opens Google Maps in a new tab. It uses coordinates when they are available and the place name otherwise.

### AI travel assistant
The assistant answers tourism questions and helps plan a visit. Provider questions are answered from the approved listings in the database. Other questions use Claude 3 Haiku if an API key is set, or the built-in knowledge base for known places. AI answers can be wrong, so travellers should confirm timings and prices.

### Nearby hotel search
Users search around their GPS location or a chosen city. City names are resolved locally, without an external geocoding service.

## Service categories

Catering, Photography, DJ, Mehendi & Makeup, Restaurant

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.2.4 (App Router, Server Components, API Routes) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4, `globals.css` |
| UI | Radix UI, shadcn, class-variance-authority, tailwind-merge |
| Auth | Supabase Auth |
| Database | Supabase (PostgreSQL); MongoDB via Mongoose (legacy) |
| Maps | Leaflet 1.9.4, OpenStreetMap |
| AI | Built-in knowledge base, optional Claude 3 Haiku |
| Hosting | Vercel |

## Architecture

```
Browser
  |
Next.js app on Vercel (pages + API routes)
  |-- Supabase: login, user data, provider listings (PostgreSQL)
  |-- MongoDB: older provider and booking data
  |-- Claude API: optional AI answers
  |-- OpenStreetMap: map tiles
```

Pages live in `src/app`. Server logic lives in `src/app/api`. Fixed data, such as categories and tourism places, lives in `src/lib/constants.ts`.

## Project structure

```
public/
  partners/events/{hotel_slug}/   Hotel photos
  tourism/jamui/                  Destination photos
src/
  app/          Pages and API routes
  components/   Shared UI (header, footer, maps, booking modal, vendor card)
  context/      Auth state
  lib/          Static data (constants.ts)
  models/       Mongoose schemas
```

**Layout rule:** wrap every page section in `<PageContainer>` (or `<Container>`). Do not add `max-w-*` or `px-*` to the outer section.

## Pages

| Route | Purpose |
|---|---|
| `/` | Homepage |
| `/explore` | Browse and filter providers |
| `/hotels` | Hotel details and booking modal |
| `/services` | Services overview |
| `/services/tourism` | Tourism explorer and AI planner |
| `/partner` | Provider registration |
| `/dashboard` | Client dashboard |
| `/login/client`, `/login/provider` | Login |
| `/about`, `/contact` | Information |

## API routes

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/ai/tourism-assistant` | POST | Tourism and provider questions |
| `/api/providers` | GET, POST, PATCH, DELETE | Provider listings |
| `/api/nearby-hotels` | GET | Hotel search by location |
| `/api/users` | GET, POST | User profiles |
| `/api/auth/*` | POST | Auth helpers |
| `/api/analytics`, `/api/track-visit` | POST | Page tracking |

## Data models

These are the MongoDB (Mongoose) models in `src/models/`.

| Model | Main fields |
|---|---|
| Provider | businessName, ownerName, category, startingPrice, city, phone, experienceYears, description, imageUrl, isActive, services, pricing, location |
| Booking | clientId, providerId, status |
| User | Basic profile linked to the login account ID |

The newer provider search reads the `public.providers` table in Supabase.

## Setup

### Requirements

- Node.js and npm (use a version supported by Next.js 16)
- A Supabase project
- A MongoDB connection string
- An Anthropic API key (optional)

### Steps

Clone your repository, open the project folder, then install dependencies:

```bash
npm install
```

Create `.env.local`. Never commit real key values.

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SERVICE_ROLE_KEY=      # server only
ADMIN_PROVIDER_EMAILS=          # server only, comma separated
MONGODB_URI=

# Optional
ANTHROPIC_API_KEY=
GOOGLE_MAPS_API_KEY=            # server only
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

Run and check:

```bash
npm run dev             # http://localhost:3000
npx tsc --noEmit        # type check
npm run test:provider   # provider workflow tests
npm run build           # production build
```

## Testing

Before each release:

- Run the type check, provider tests and build.
- Registration without login returns 401.
- Registration by a non-provider account returns 403.
- A non-admin cannot approve applications.
- Approving and rejecting a test application works.
- Check the main pages on a phone and a desktop.

## Deployment

1. Push the code to your Git repository.
2. Import the repository in Vercel.
3. Add the environment variables in the Vercel project settings.
4. Deploy, then test login, search, maps and the AI assistant on the live URL.

## Security

- Keep `.env.local` out of Git.
- Never prefix a secret with `NEXT_PUBLIC_`, because the browser can read it.
- If a key is leaked, replace it at once.
- Review Supabase row-level security policies before launch.

## Troubleshooting

| Problem | What to check |
|---|---|
| Provider search is empty | Are listings approved, verified and bookable? Do the read policies allow access? |
| Login fails | Supabase URL and publishable key |
| AI gives only basic answers | `ANTHROPIC_API_KEY` |
| AI stops answering | The daily limit of 30 queries may be reached |

## Provider approval and search

- Admins are set through `ADMIN_PROVIDER_EMAILS` or the Supabase `app_metadata.role=admin` claim.
- Registration needs a signed-in account with the `provider` role. New applications are pending, unverified and unbookable.
- Public search returns only approved, verified, bookable listings, under existing row-level security rules. Do not use the service-role key to make listings visible.
- Budget filters skip listings with missing or unreadable prices. Date availability is not checked.
- Test approval flows on a non-production Supabase project.

## Known limitations

- Move provider and booking data from MongoDB to Supabase.
- Choose Supabase or Firebase Auth and remove the other.
- Replace the in-memory AI rate limit, which resets on restart.
- Check whether `GOOGLE_MAPS_API_KEY` is still needed.
- Remove or archive the old `head_page.tsx` file.

## Roadmap

These are plans, not current features.

| Phase | Goal |
|---|---|
| 1 | Prove the model in Jamui and Samastipur: confirm partners and onboard verified providers |
| 2 | Add backup replacement, cancellation rules, combo packs and more categories |
| 3 | Expand to more Bihar districts using sourced destination information |

## Contact

Founder: Pranav Kumar 
support.evigo@gmail.com · 7808807340 · Samastipur, Bihar
