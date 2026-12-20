# Gather · Event Ticket Booking System

Gather is a MERN web application for discovering events and booking tickets. Attendees can cancel part of a group booking without losing the remaining tickets. Organizers can manage events and keep seat counts accurate even when several people book at once.

[Live app](https://gatherxyz.vercel.app/) · [Attendee demo](https://gatherxyz.vercel.app/login?demo=user) · [Organizer demo](https://gatherxyz.vercel.app/login?demo=admin)

## Features and functionality

- **Discover events** — Browse 12 categories without an account. Register or sign in to search by name and filter by venue, category, date or price.
- **Manage tickets** — Reserve seats, view upcoming and past bookings, and cancel some or all of your tickets before the event starts.
- **Organize events** — Create, edit or delete listings. Choose a venue, schedule, time zone and ticket price, and adjust seat availability.

## Technologies used

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, React Router, Vite, Tailwind CSS |
| Backend | Node.js, Express.js, TypeScript |
| Database | MongoDB, Mongoose |
| Testing | Vitest, Supertest, React Testing Library, jsdom |
| Deployment and CI | Vercel, Render, MongoDB Atlas, GitHub Actions |

## Application architecture

```mermaid
flowchart TD
    Users["Visitors, attendees and organizers"] --> UI["React app on Vercel"]
    UI -->|"/api/*"| API

    subgraph Server["Node.js backend on Render"]
        API["Express REST API"]
        API --> Auth["Authentication and sessions"]
        API --> Events["Events and bookings"]
        API --> Locations["Venue search"]
        Auth --> Models["Mongoose"]
        Events --> Models
    end

    Models --> DB[("MongoDB Atlas")]
    Locations -->|Primary| Photon["Photon"]
    Locations -.->|City fallback| Meteo["Open-Meteo"]
```

In local development, [Vite](frontend/vite.config.ts) proxies `/api` to [Express](backend/src/app.ts) on port 3000. Each [reservation](backend/src/events.ts) checks availability, records the booking and deducts seats in one atomic MongoDB update.

## Setup and installation

Install Node.js 24 and npm. Use a local MongoDB server or MongoDB Atlas.

```sh
git clone https://github.com/faizjamadar18/gather.git
cd gather
npm ci
```

Copy [backend/.env.example](backend/.env.example) to `backend/.env`. Use the settings below for local MongoDB, or replace `MONGODB_URI` with your Atlas connection string including the database name.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/event_ticket_booking
PORT=3000
```

**Optional demo data** — Set `SEED_ADMIN_PASSWORD` in `backend/.env.seed` and run `npm run seed -w backend` to add sample events and create the organizer account `organizer@example.test`.

## Run the application

From the repository root, start each service in a separate terminal.

| Service | Command | Address |
| --- | --- | --- |
| API | `npm run dev -w backend` | `http://localhost:3000` |
| Web app | `npm run dev -w frontend` | [http://localhost:5173](http://localhost:5173) |

Open [Gather](http://localhost:5173) and register as an attendee. To manage events, sign in with the seeded organizer account and the password you chose.

## Screenshots

### Find an event

| Landing page | Discover events | Search and filters |
| --- | --- | --- |
| [![Landing page](docs/screenshots/home.jpg)](docs/screenshots/home.jpg) | [![Discover events](docs/screenshots/discover.jpg)](docs/screenshots/discover.jpg) | [![Search and filters](docs/screenshots/filters.jpg)](docs/screenshots/filters.jpg) |

### Choose tickets

| Concert listings | Event details | Ticket selection |
| --- | --- | --- |
| [![Concert listings](docs/screenshots/category.jpg)](docs/screenshots/category.jpg) | [![Event details](docs/screenshots/event.jpg)](docs/screenshots/event.jpg) | [![Ticket selection](docs/screenshots/booking.jpg)](docs/screenshots/booking.jpg) |

### Manage bookings

| My bookings | Cancel tickets |
| --- | --- |
| [![My bookings](docs/screenshots/tickets.jpg)](docs/screenshots/tickets.jpg) | [![Cancel tickets](docs/screenshots/cancel.jpg)](docs/screenshots/cancel.jpg) |

### Organize events

| Manage events | Create an event | Edit details and seats |
| --- | --- | --- |
| [![Manage events](docs/screenshots/manage.jpg)](docs/screenshots/manage.jpg) | [![Create an event](docs/screenshots/create.jpg)](docs/screenshots/create.jpg) | [![Edit details and seats](docs/screenshots/edit.jpg)](docs/screenshots/edit.jpg) |

## AI development experience

I connected **OpenAI Codex** to the [CodeZero (Code0) extension for VS Code](https://marketplace.visualstudio.com/items?itemName=frigga.code0). I used this setup throughout the test-driven development cycle, reviewing every change before moving to the next stage.

1. **Plan** — I outlined the feature in Code0 and worked with Codex to turn my initial ideas into a structured implementation plan.
2. **Red** — I reviewed and approved the proposed test cases before Codex wrote the tests. I verified that the tests failed for the expected reasons and committed them separately.
3. **Green** — Once I approved the failing tests, I asked Codex to implement the feature. I reviewed the changes and verified that the full test suite passed.
4. **Refactor** — I asked Codex to suggest improvements. I reviewed each proposal and reran the tests after any changes. If no refactor was needed, I moved on to the next feature.

### How I used Code0 on Gather

| Task | How Code0 helped | What I independently verified |
| --- | --- | --- |
| Prevent overbooking | Proposed a test for two attendees requesting two seats each when only three remained. | I checked the [API responses and MongoDB records](backend/test/bookings.test.ts). One request succeeded, the other returned `409`, and one seat remained. |
| Support partial cancellations | Split the work into a quantity selector, a booking update and seat restoration. | I checked the [ticket count](frontend/src/MyBookings.test.tsx) and [seat availability](backend/test/bookings.test.ts). Cancelling one of four tickets kept three confirmed and released one seat. |
| Simplify cancellation logic | Suggested moving database updates and retries out of the HTTP handler. | I reran the [cancellation tests](backend/test/bookings.test.ts) and confirmed that overlapping requests could not restore the same seats twice. |

The partial cancellation commits show the [Red tests](https://github.com/faizjamadar18/gather/commit/8ed31ce23cf1eceba8340969773f4369c91bc1bc), [Green implementation](https://github.com/faizjamadar18/gather/commit/be4dd3f32bf0d087a856996d05f4dec9de94e0d5) and [Refactor](https://github.com/faizjamadar18/gather/commit/8fc8e09aee9fb76411250de0d3c66757db8b1646).

## Testing and debugging

**All 201 tests passed** (110 backend and 91 frontend). The suites cover authentication, event management, search, reservations and cancellations.

Start MongoDB at `127.0.0.1:27017` before testing. Each persistence suite uses its own temporary database, even when the app uses Atlas.

```sh
npm run typecheck
npm test
npm run build
```

**Venue search fix** — Cross-origin requests from the event editor could fail. I routed searches through Express and verified that the [API falls back to city results](backend/test/events.test.ts) when the venue provider is unavailable.

## Known limitations

- Gather records reservations without processing payments or refunds.
- Deleting an event also removes its bookings from attendees' histories.
