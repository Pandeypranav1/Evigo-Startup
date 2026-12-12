# Evigo: Bihar's Event & Tourism Marketplace

[Next.js](https://nextjs.org/) · [TypeScript](https://www.typescriptlang.org/) · [Tailwind CSS](https://tailwindcss.com/) · [Supabase](https://supabase.com/)

Evigo connects people planning weddings, functions and trips in Bihar with local event vendors and tourism information. The pilot area is Jamui district.

<!-- TODO: Before publishing, check every TODO and every "To confirm" item, then delete these comments. -->

## Who it is for

- **Clients:** browse and book event professionals for celebrations.
- **Providers:** register their services and receive bookings after admin approval.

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

## Setup

Install dependencies:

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

## Contact

Founder: Pranav Kumar · 
support.evigo@gmail.com · 7808807340 · Samastipur, Bihar
