# BIDNEX — Real-Time Technical Competition Platform

BIDNEX is a real-time technical bidding competition platform designed for college events. Participants answer a shared question sequence while teams manage bids, scores and competition state through a live interface.

## Highlights

- Real-time participant and admin communication using Socket.IO
- Configurable bidding flow with starting scores and per-question bids
- A 30-question official question bank
- Live timers and synchronized competition updates
- Reconnection support for participant sessions
- Server-side question payload handling to avoid sending answer explanations to participant clients

## Technology

- React 19 and Vite
- Node.js and Express 5
- Socket.IO 4
- JavaScript (ES modules)

## Architecture overview

```text
React participant/admin clients
            |
         Socket.IO
            |
    Express + Node.js server
            |
   Tournament state and archive
```

The React application provides the browser interface. The Express server hosts the production build and exposes the Socket.IO connection used for synchronized competition events.

## Requirements

- Node.js 20 or later
- npm
- A configured server admin password before starting the server

## Environment configuration

Create a local `.env` file using `.env.example` as a reference. Never commit real credentials.

Required server settings:

- `ADMIN_PASSWORD` — strong, unique admin password
- `ALLOWED_ORIGINS` — comma-separated list of trusted browser origins in production
- `NODE_ENV` — set to `production` for deployment
- `PORT` — optional server port (defaults to 5000)

Keep secrets in the deployment provider's environment-variable settings.

## Run locally

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

In a second terminal, configure the environment variables and start the server:

```bash
npm run server
```

The Vite client normally runs at `http://localhost:5173`; the Socket.IO server listens on port `5000` by default.

## Build and production

```bash
npm run build
npm start
```

The production server serves the built client and the Socket.IO endpoint. Check the health endpoint at:

```text
http://localhost:5000/api/health
```

## Tests

The repository includes functional and load-oriented test scripts.

```bash
npm test
npm run test:load
```

Set `ADMIN_PASSWORD` in the test environment before running tests that authenticate as the admin. Run the test suite against an isolated development/test instance; test scripts may reset tournament state.

## Validation

A GitHub Actions pull-request workflow runs dependency installation, lint and a production build. The test scripts require an isolated server configured with `ADMIN_PASSWORD` and optional `TEST_URL`; execute the functional and load suites against a dedicated test instance, not production.

## Security

- Admin credentials must be supplied through environment variables.
- Use an explicit allowlist for production browser origins.
- Do not commit `.env` files, passwords, tokens or live tournament state.
- Rotate any credential that may have been exposed previously.

## Status

This README documents the repository structure and intended local workflow. Run the build and tests in the target environment before treating a deployment as production-ready.
