# Incident Lifecycle Manager

[Demo](#demo) · [Quick start](#quick-start) · [Usage](#usage) · [Operations](#operations) · [Contributing](#contributing)

## Description

A self hosted incident response platform. It covers the whole path from the moment a monitor fires to the moment an engineer resolves the incident, with every step routed, escalated and measured. A single `docker compose up` brings up the whole stack.

## Demo

The video follows one alert from a monitor at 3 AM, shows the app, the architecture and the hard parts, and ends with the team.

https://github.com/user-attachments/assets/4c40a6e4-d35a-4261-a148-3932a61d7d35

## Motivation

When production breaks, on call teams lose time in ways that repeat. An alert goes unseen. The same alert fires fifty times and gets handled twice. The person who was paged is on holiday.

Incident Lifecycle Manager puts the whole path in one system:

1. **An alert arrives** from a tool such as Prometheus.
2. **Duplicates collapse** into a single incident, so there is one thing to work on.
3. **It reaches the right person**, whoever is on call right now, skipping anyone on leave.
4. **Nobody answers, so it escalates** up the on call chain to the team owner.
5. **Everyone sees it live**, with time to acknowledge and time to resolve recorded as it happens.

## Tech stack

| Layer          | Technology |
| -------------- | ---------- |
| Frontend       | ![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?logo=shadcnui&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?logo=reactquery&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-CA4245?logo=reactrouter&logoColor=white) ![Recharts](https://img.shields.io/badge/Recharts-22B5BF?logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?logoColor=white) |
| Backend        | ![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?logo=nestjs&logoColor=white) ![Passport](https://img.shields.io/badge/Passport-34E27A?logo=passport&logoColor=black) ![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white) ![Google OAuth](https://img.shields.io/badge/Google_OAuth_2.0-4285F4?logo=google&logoColor=white) ![RxJS](https://img.shields.io/badge/RxJS-B7178C?logo=reactivex&logoColor=white) ![Joi](https://img.shields.io/badge/Joi-4B32C3?logoColor=white) |
| Data           | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_18-4169E1?logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma_7-2D3748?logo=prisma&logoColor=white) |
| Infrastructure | ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white) ![nginx](https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=white) ![ModSecurity](https://img.shields.io/badge/ModSecurity-EF3B2D?logoColor=white) ![OWASP CRS](https://img.shields.io/badge/OWASP_CRS-000000?logo=owasp&logoColor=white) ![Vault](https://img.shields.io/badge/HashiCorp_Vault-FFD814?logo=vault&logoColor=black) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white) |
| Quality        | ![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white) ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?logo=prettier&logoColor=black) ![commitlint](https://img.shields.io/badge/commitlint-000000?logo=commitlint&logoColor=white) ![Husky](https://img.shields.io/badge/Husky-000000?logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) |

## Quick start

### Prerequisites

- Docker with Compose v2, checked with `docker compose version`.
- Free host ports 8443, 8080 and 8200.
- Node.js 22 or newer, only if you want to run the tests outside Docker.

### 1. Clone

```bash
git clone https://github.com/yahrour/incident-lifecycle-manager.git
cd incident-lifecycle-manager
```

### 2. Configure

Three env files hold the configuration. Copy the examples, then fill them in:

```bash
cp infra/vault/.env.example infra/vault/.env
cp backend/.env.example     backend/.env
cp frontend/.env.example    frontend/.env
```

`infra/vault/.env` holds the secrets, loaded into Vault on first boot:

- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
- `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`
- `JWT_SECRET`, `JWT_REFRESH_SECRET`
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`

> **Google sign in:** both Google values are needed for the backend to start.
>
> - For real login, create an OAuth client in Google Cloud Console with the redirect URI `https://localhost:8443/api/v1/auth/google/callback`.
> - To skip it, any non empty placeholder works, and email login still runs.

`backend/.env` holds config that is not secret, validated when the service starts:

```dotenv
TZ=UTC                       # must be exactly UTC
NODE_ENV=production          # use development for detailed errors
PORT=3000
VAULT_ADDR=http://vault:8200
FRONTEND_URL=https://localhost:8443
GOOGLE_CALLBACK_URL=https://localhost:8443/api/v1/auth/google/callback
IMPORT_MAX_FILE_BYTES=1048576
```

`frontend/.env` is inlined at build time, so rebuild after any change:

```dotenv
VITE_API_URL=https://localhost:8443/api/v1
VITE_IMPORT_MAX_FILE_BYTES=1048576           # must match the backend
```

### 3. Start

```bash
docker compose up --build
```

First boot takes a few minutes. Healthchecks keep the order strict: Vault, then Postgres, then the migration, then the backend, then the frontend, then the WAF.

### 4. Load demo data (optional)

```bash
docker compose exec backend npx prisma generate
docker compose exec backend npm run db:seed
```

This adds 10 teams, 54 users and around 120 incidents from the last 30 days. It is deterministic and safe to run again. Log in with the password `Password123!`:

- `sre@example.com`, owner of the frontend, data and payments teams
- `engineer@example.com`, an engineer who is on call

### 5. Open

| URL                               | What                                                           |
| --------------------------------- | -------------------------------------------------------------- |
| `https://localhost:8443`          | The app, with a self signed certificate, so accept the warning |
| `https://localhost:8443/status`   | Public status page                                             |
| `https://localhost:8443/grafana/` | Grafana                                                        |

For Grafana, log in with the `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` from `infra/vault/.env`.

### 6. Stop

```bash
docker compose down      # keep your data
docker compose down -v   # also wipe the database and Vault state
```

## Usage

### Fire an alert

1. Log in as `sre@example.com`.
2. Create an API key on the **Integrations** page.
3. Send an alert for a service one of your teams owns:

```bash
curl -k https://localhost:8443/api/v1/ingestion/alerts/prometheus \
  -H "Content-Type: application/json" \
  -H "x-api-key: <your-key>" \
  -d '{"alerts":[{"status":"firing","labels":{"alertname":"HighErrorRate","service":"frontend-app","severity":"critical"},"annotations":{"summary":"5xx rate above 5%"}}]}'
```

What you should see:

- Send it again and you get the same `incidentId`, because the alert was deduplicated.
- Leave it unacknowledged and the frontend team escalates it to the secondary on call after five minutes.
- If `incidentId` comes back as `null`, no team owned by this API key lists that service.

### Tests

```bash
cd backend && npm ci && npx prisma generate && TZ=UTC npm test
```

## Operations

- The WAF on port 8443 is the one entry point for the app, the API and Grafana.
- Vault on port 8200 keeps the unseal key and root token in the `vault_init` volume.
- PostgreSQL, the backend, the frontend, Prometheus and Grafana are only reachable inside the Docker network.
- `pg_dump` runs every night at 00:00 UTC into `./backups` on the host, and the [recovery runbook](infra/database/DISASTER_RECOVERY.md) covers restore.
- `/api/metrics` is scraped by Prometheus, and the dashboards are provisioned from `infra/monitoring/grafana/`.

## Contributing

1. Branch off `main` and keep your commits in Conventional Commits style, which commitlint and Husky enforce.
2. Keep lint and formatting clean with ESLint and Prettier.
3. Run the tests before opening a pull request:

```bash
cd backend && npm ci && npx prisma generate && TZ=UTC npm test
```

4. Open a pull request. CI runs the tests and a review is required before merge.
