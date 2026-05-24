# QuickStay Hotel Booking Frontend

A React + Vite frontend for a hotel booking experience. It includes a customer-facing site with listings and room details, plus a hotel owner dashboard area for managing rooms, bookings, and revenue insights. The UI is styled with Tailwind CSS, uses Clerk for authentication, and relies on local dummy data for the current UI flows.

## Highlights

- Landing page with hero search, featured destinations, exclusive offers, testimonials, and newsletter sections.
- Hotel listings with filters, sorting UI, and room cards.
- Room details page with image gallery, amenities, pricing, and availability form.
- My Bookings page with booking status and payment state.
- Owner dashboard with summary stats, recent bookings table, add room form, and room listing management.
- Fully responsive UI with shared header/footer and a separate owner layout.

## Tech Stack

- React 19 + React Router 7
- Vite 8
- Tailwind CSS 4 (via @tailwindcss/vite)
- Clerk authentication (@clerk/react)
- ESLint

## Pages and Routes

- / -> Home page
- /rooms -> All rooms listing
- /rooms/:id -> Room details
- /my-bookings -> User booking history
- /owner -> Owner dashboard layout
- /owner/add-room -> Add room form
- /owner/list-room -> Room listings management

## Project Structure

- [src/](src/)
- [src/components/](src/components/)
- [src/pages/](src/pages/)
- [src/pages/hotelOwner/](src/pages/hotelOwner/)
- [src/components/hotelOwner/](src/components/hotelOwner/)
- [src/assets/](src/assets/)

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create a .env file in the client root and add your Clerk publishable key:

```bash
VITE_CLERK_PUBLISHABLE_KEY=your_key_here
```

3. Run the development server:

```bash
npm run dev
```

## Scripts

- `npm run dev` Start the Vite dev server
- `npm run build` Build for production
- `npm run preview` Preview the production build
- `npm run lint` Run ESLint

## Notes

- Data is currently sourced from local dummy data in the assets module for rooms, bookings, and dashboard stats.
- The owner area is routed under /owner and uses its own layout and navigation.
- Clerk is required for auth and user menu actions (Login, My Bookings).
