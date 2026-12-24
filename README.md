# OceanPulse API

[API readiness](https://oceanpulse-api.onrender.com/api/v1/health/ready) · [Mobile app](https://github.com/dinukaly/oceanpulse-mobile) · [Station dashboard](https://ocean-pulse-coastguard-web.vercel.app) · [Dashboard source](https://github.com/dinukaly/OceanPulse-Coastguard-Web)

OceanPulse serves the Android app and Coast Guard dashboard through an Express 5 REST API and authenticated WebSockets. The hosted service runs on Render with MongoDB Atlas. Its base URL is `https://oceanpulse-api.onrender.com/api/v1/`.

## Features

- Account registration, email verification, sign-in, and password reset through Resend or SendGrid.
- Profile management with version checks and a paginated user directory.
- Direct messaging with retry protection, read receipts, unread counts, and WebSocket events.
- Current weather from OpenWeather and hourly wave forecasts from Open-Meteo.
- SOS location records with duplicate prevention and receipt lookup.
- Text-only community posts, likes, and comments.

A receipt confirms storage of an SOS location. Authorized station users can review alerts, acknowledge them, add notes and record outcomes. Recording a dispatch does not send a rescue unit.

## Getting started

Install Node.js, npm, and a running MongoDB instance, then run:

```sh
git clone https://github.com/dinukaly/oceanpulse-api.git
cd oceanpulse-api
npm ci
```

Copy `.env.example` to `.env`, set `JWT_SECRET_KEY`, and update the MongoDB connection and optional service credentials. The `.env` file is ignored by Git.

```sh
npm start
```

The default API root is `http://localhost:3000/api/v1`. The server starts listening after MongoDB connects and required indexes are ready.

## Configuration

| Variable | Purpose |
| --- | --- |
| `JWT_SECRET_KEY` | Required JWT signing secret; at least 32 bytes in production. |
| `MONGODB_URI` | MongoDB connection string. Defaults to `mongodb://127.0.0.1:27017/oceanpulse_db` in development; required in production. |
| `HOST` / `PORT` | Listening address and port; defaults to `0.0.0.0:3000`. |
| `NODE_ENV` | `development`, `test`, or `production`; defaults to `development`. |
| `EMAIL_PROVIDER` | Select `resend` or `sendgrid` (default). |
| `RESEND_API_KEY` / `RESEND_FROM_EMAIL` | Resend credentials and verified sender. Set both when using Resend. |
| `SENDGRID_API_KEY` | SendGrid key for account verification and password-reset emails. |
| `SENDGRID_FROM_EMAIL` | Verified SendGrid sender address. Configure with the SendGrid key to enable email delivery. |
| `WEATHER_API_KEY` | OpenWeather API key. Weather requests return 503 when it is missing. |
| `CORS_ALLOWED_ORIGINS` | Comma-separated exact HTTP(S) origins. Required in production; include the API origin used by Android WebSocket clients. Use `none` only for clients that omit Origin headers. |
| `TRUST_PROXY` | Defaults to `false`; accepts trusted proxy IPs/CIDRs or `loopback`. |
| `LOG_LEVEL` | `silent`, `error`, `warn`, or `info`; defaults to `info` outside tests. |

See `.env.example` for database timeout, readiness, and shutdown settings. Keep credentials out of source control. Email verification and reset require a configured email provider.

## Deploy on Render

Use a Node web service with `npm ci --omit=dev` as the build command, `npm start` as the start command and `/api/v1/health/ready` as the health check. Render supplies `PORT`.

- Set `NODE_ENV=production`, a private signing secret and an Atlas URI that includes the database name. Allow the service’s outbound IP ranges in Atlas.
- Include the API and dashboard origins in `CORS_ALLOWED_ORIGINS`, separated by commas, without paths or trailing slashes.
- Leave `DEV_SEED_COASTGUARD` and `DEV_LOG_VERIFICATION_CODES` unset or set both to `false`. Provision station accounts separately.
- Check [liveness](https://oceanpulse-api.onrender.com/api/v1/health/live) for the process and [readiness](https://oceanpulse-api.onrender.com/api/v1/health/ready) for database availability.

## API routes

All paths below are relative to `/api/v1`.

| Route group | Purpose |
| --- | --- |
| `/users` | Registration, verification, login, password reset, own profile, and user directory. |
| `/messages` | Send/history, read acknowledgements, receipt recovery, and unread counts. |
| `/weatherLogs` | Current weather lookup. |
| `/riskPredictions` | Hourly wave-height forecasts; no safety rating is calculated. |
| `/sosAlerts` | Record an SOS request and retrieve the authenticated user's receipts. |
| `/sosAlerts/responder` | Station-only alert list, details, status changes, notes and statistics. Requires the `coastguard` role. |
| `/communityAlerts` | Text posts, likes, and comments. |
| `/boatLocations` | Own-location read/write; nearby discovery is disabled. |

Health endpoints:

- `GET /health/live`: process liveness.
- `GET /health/ready`: readiness to serve requests; returns 503 while unavailable.

Protected routes require a valid access token:

```http
Authorization: Bearer <access-token>
```

Authentication endpoints are under `/users`: `POST /register`, `/verify-otp`, `/resend-verification-otp`, `/login`, `/forgot-password`, `/verify-reset-otp`, and `/reset-password`. JSON requests use `Content-Type: application/json`.

Successful REST responses use `{ "success": true, "data": ... }`; paginated lists also include pagination metadata. Failed requests use the corresponding HTTP error status and a JSON error response.

WebSocket messaging connects at `/api/v1/messages/socket`. Connections must authenticate before receiving events; message writes remain REST requests.

## Tests

Run the test directory explicitly:

```sh
node --test test/*.test.js
```

Tests use controlled database, email, and provider substitutes where applicable. Real MongoDB suites are skipped unless their test configuration is supplied.

For database integration tests, supply an explicit test connection string through `INTEGRATION_TEST_MONGODB_URI`, then run:

```sh
npm run test:integration
```

Alternatively, use an existing local MongoDB Docker container exposed on port 27017:

```sh
npm run test:integration -- --container <container-name>
```

The integration runner uses disposable databases and never falls back to the application database URI. Install dependencies in the sibling `OCEANPULSE-FRONTEND-HACKATHON` repository before running the mobile-client integration journeys.

## Project structure

- `index.js`: startup and shutdown lifecycle.
- `app.js`: shared Express application and HTTP/WebSocket server setup.
- `routes/` and `controller/`: HTTP routes and handlers.
- `model/`: Mongoose schemas and indexes.
- `middleware/`: authentication, validation, rate limits, and errors.
- `services/` and `realtime/`: email, health checks, and messaging events.
- `test/`: automated tests.
- `Dockerfile` and `compose.api.yml`: API container configuration.
