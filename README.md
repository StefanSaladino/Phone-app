# Together — Collaborative PWA

A private, mobile-first PWA that gives two people one shared space for plans, saved places, recipes and notes, with optional private games and notifications. Updates sync in real time on both devices, while settings and answers that belong to one person stay private to them.

[Case study](https://stefansaladino.pages.dev/work/collaborative-pwa/) · [Architecture](docs/ARCHITECTURE.md) · [Documentation](docs/README.md)

<img src="https://raw.githubusercontent.com/StefanSaladino/Personal-portfolio/main/public/projects/collaborative-pwa-private-blurred.png" alt="Collaborative PWA home screen with private names blurred" width="300">

## What it does

- **Shared plans:** ideas move from saved to planned to done, with planned dates, favourites and filters.
- **Places and recipes:** categorized saved places with an optional filtered map, and shared recipes.
- **Notes:** notes and surprise pop-ups arrive in real time. Only the recipient can mark a note as seen or dismissed.
- **Private games:** prize wheels and hidden-answer predictions whose contents stay hidden until the agreed reveal.
- **Notifications:** per-device Web Push for date reminders, notes and game updates, sent from the server.
- **Installable app:** a home-screen PWA with an offline app shell.

The app is an authenticated workspace for two members, not a public sign-up service.

## How it's built

React 19 · TypeScript · Vite · React Router · Supabase (PostgreSQL, Auth, Row Level Security, RPCs, Realtime, Edge Functions) · Web Push · Service worker · Netlify

Route guards and workspace context manage navigation and state. Feature services handle Supabase queries, RPCs and realtime subscriptions. Row Level Security and database functions enforce access, so hiding something in the interface is never the only protection. See [Architecture](docs/ARCHITECTURE.md).

## Engineering challenges

- **Shared doesn't mean public.** Some records belong to both people and some belong to one. Permission rules live in migrations, row-level policies and database functions, and new features such as shared recipes reuse the same membership checks.
- **Secrets that the server keeps.** A hidden prediction or private wheel isn't sent to the other person's device until the reveal step, because the server returns nothing for that field until then.
- **Real-time without leaking state.** Notes reach the other device instantly, but only the recipient can change a note's state.
- **Notifications with no credentials in the browser.** Push delivery runs in a server-side Edge Function, and the browser holds only the public VAPID key.
- **A $0 operating target.** The app runs on free tiers of Supabase and Netlify. The service worker caches only the static app shell, so private data stays on the network.

## Testing and security

- `npm run typecheck`, `npm run lint` and `npm run build` are the automated checks. There's no automated unit or end-to-end suite yet.
- A [manual acceptance checklist](docs/VALIDATION.md) covers authorization, realtime delivery and notifications, tested with separate accounts and synthetic data.
- Service-role keys and push credentials never go into the frontend.

## Project status

Built in phases and still growing. The [roadmap](docs/ROADMAP.md) keeps the phase history.

## Run it locally

Use Node.js 22.12+ and npm. From a complete checkout:

```sh
npm ci
cp env.example .env.local   # PowerShell: Copy-Item env.example .env.local
npm run dev
```

Fill `.env.local` with the browser-safe values listed in [env.example](env.example). Signed-in flows need an isolated Supabase project and two test accounts. See [database setup](docs/DATABASE-SETUP.md) and [deployment](docs/DEPLOYMENT.md).

## Code navigation

| Path | Responsibility |
| --- | --- |
| [src/app/](src/app/) | Route composition |
| [src/contexts/](src/contexts/) | Auth and shared workspace state |
| [src/pages/](src/pages/), [src/components/](src/components/) | Product UI |
| [src/services/](src/services/) | Feature queries, RPCs and subscriptions |
| [src/pwa/](src/pwa/), [public/](public/) | Installation and static shell |
| [supabase/migrations/](supabase/migrations/) | Schema and permissions |
| [supabase/functions/](supabase/functions/) | Trusted notification worker |
| [supabase/setup/](supabase/setup/) | Scheduled worker configuration |

[Architecture](docs/ARCHITECTURE.md) · [Deployment](docs/DEPLOYMENT.md) · [Documentation](docs/README.md) · [Contributing](CONTRIBUTING.md)
