# FlyNext

FlyNext is a Next.js App Router application for searching flights and hotels,
building a cart, and managing bookings. FlyNext stores its own data in PostgreSQL
through Prisma. Flight search, booking, and verification also depend on the
Advanced Flights System (AFS).

## Local development

- Install dependencies with `npm ci`. The Dockerfile uses Node 18.
- Point `DATABASE_URL` at a disposable local PostgreSQL database. Run
  `npx prisma generate` and `npx prisma migrate deploy`, then start the app with
  `npm run dev`. Seed with `npm run seed` when you have the dependencies the
  seed needs.
- The Compose file expects a separate AFS checkout at `../afs`. It also
  references `docker-postgres-multiple-databases.sh`, while the tracked
  initializer is `postgres-multiple-databases.sh`. Check the mount before using
  Compose to initialize a fresh database.
- Before changing AFS configuration, check the handler you are editing.
  Flight search reads `AFS_BASE_URL`, Compose sets `AFS_API_URL`, and several
  flight routes read `AFS_API_KEY`. Use local or approved test credentials.

## Where to work

- Pages and API route handlers live under `src/app/`. Start flight changes
  with `src/app/flights/page.tsx` and `src/app/api/flights/`. Check both
  `search` and `roundtrip` handlers when changing flight search behavior.
- For changes to checkout, follow the caller from `src/app/checkout/page.tsx`
  and `src/app/components/booking/` into `src/app/api/checkout/route.ts`.
  Check invoice generation in `src/app/api/invoices/generate/route.ts` when
  changing confirmation behavior.
- For hotel inventory, use the room availability logic in
  `src/utils/roomAvailability.ts` and the models in `prisma/schema.prisma`.
  Trace both `src/app/api/hotels/book/route.ts` and
  `src/app/api/bookings/[bookingId]/cancel/route.ts` before changing how rooms
  are allocated or released.
- Use `collection.openapi` as a reference for API changes, and check the
  frontend caller before changing a request or response shape.

## Booking behavior and verification

- Preserve booking ownership checks in server handlers. For cancellation,
  verify that hotel owners can cancel only reservations for hotels they own
  and that a hotel-only or flight-only cancellation preserves the other
  part of a mixed booking.
- When changing hotel availability, verify that booking reduces availability
  for the requested dates and cancellation restores it once. Exercise an
  unavailable room and a repeated cancellation.
- When changing checkout, exercise a flight-only, hotel-only, or mixed cart
  as applicable. Check what happens to pending bookings and invoices on
  failure, and verify that another user's booking is unaffected.
- Run `npm run lint` and `npm run build` when local dependencies are ready.
  There is no `npm test` script. For changed booking flows, run the relevant
  smoke checks with disposable data and report which checks you ran and
  which were blocked by unavailable services.
