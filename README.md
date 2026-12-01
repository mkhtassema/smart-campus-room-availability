# Smart Campus Room Availability Checker

A small React + TypeScript app that decides whether a (fictional) campus room can be booked for a requested time slot. All rooms and bookings are fictional data; no real personal data or secrets are used.

## Rules (acceptance criteria)

- AC1: start time must be after the current campus time
- AC2: duration is a whole number > 0 and <= 120 minutes
- AC3: overlapping bookings make the room unavailable (touching intervals do not overlap)
- AC4: a blocked room is unavailable
- AC5: the result is clear and existing bookings are never changed
- AC6: invalid inputs show understandable feedback

## Setup

```bash
npm install
npm run dev        # start the dev server
```

## Test, lint and build

```bash
npx vitest run     # run all unit tests
npm run lint       # ESLint
npm run build      # production build into dist/
```

## Workflow (team practice)

- Work is tracked in GitHub Issues.
- Every change is made on a feature branch (e.g. `fix/duration-feedback`) and merged into `main` only through a pull request with at least one human approval and passing tests.
- `.env`, `node_modules/` and `dist/` are ignored by `.gitignore`; never commit secrets.
