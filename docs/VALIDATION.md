# Validation

Run `npm ci`, `npm run typecheck`, `npm run lint` and `npm run build`. These static/build checks do not prove RLS, realtime delivery or Web Push.

## Manual release acceptance

| Area | Expected behavior |
| --- | --- |
| Auth | Approved accounts sign in/out; protected URLs are gated |
| Workspace | Separate workspaces cannot access each other's records |
| Shared plans | Ideas, places and recipes operate within the member boundary |
| Notes | Recipient receives content; sender cannot change recipient-only states |
| Games | Hidden predictions and private wheel contents remain private until authorized reveal/settlement |
| Maps | Current filters determine results; geolocation is user-triggered |
| Push | Permission, subscription and preferences apply per device; failures are not reported as delivery |
| PWA | Install, offline messaging, updates/badge and safe areas |
| Responsive | 320 px, representative mobile/desktop, keyboard and dialog focus |

Use synthetic accounts and an isolated database; record revision, environment, browser and actual results.
