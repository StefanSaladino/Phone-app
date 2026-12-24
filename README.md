# Together

A private, mobile-first React PWA designed for two people to share plans, places, recipes and notes, with optional private games and notifications. The application is an authenticated two-member workspace, not a public registration service.

## Engineering highlights

- Route guards, shared identity/workspace state and feature-specific Supabase services.
- PostgreSQL row-level authorization for shared data, recipient-specific note state and private bet/wheel information.
- Realtime notes and an installable shell; authenticated data is not assumed available while disconnected.
- Server-side Web Push delivery with per-device subscriptions, plus an optional on-demand map.

The project targets free-tier operation; usage is subject to provider quotas and configuration.

## Local development

Node.js 22.12+ and npm are required. From a complete checkout:

```sh
npm ci
cp env.example .env.local
npm run dev
```

PowerShell: `Copy-Item env.example .env.local`. See [env.example](env.example) for browser-safe values. Authenticated flows require an isolated Supabase project and approved test accounts; see [database setup](docs/DATABASE-SETUP.md). Do not copy privileged credentials into the frontend.

## Validation

```sh
npm run typecheck
npm run lint
npm run build
```

The repository declares these static/build gates, not an automated unit/E2E test script. See [manual acceptance](docs/VALIDATION.md) for authorization, realtime and notification checks.

## Code navigation

| Path | Responsibility |
| --- | --- |
| [src/app/](src/app/) | Route composition |
| [src/contexts/](src/contexts/) | Auth and couple workspace state |
| [src/pages/](src/pages/), [src/components/](src/components/) | Product UI |
| [src/services/](src/services/) | Feature queries, RPCs and subscriptions |
| [src/pwa/](src/pwa/), [public/](public/) | Installation and static shell |
| [supabase/migrations/](supabase/migrations/) | Schema and permissions |
| [supabase/functions/](supabase/functions/) | Trusted notification worker |
| [supabase/setup/](supabase/setup/) | Scheduled worker configuration |

[Architecture](docs/ARCHITECTURE.md) · [Deployment](docs/DEPLOYMENT.md) · [Documentation index](docs/README.md) · [Contributing](CONTRIBUTING.md)
