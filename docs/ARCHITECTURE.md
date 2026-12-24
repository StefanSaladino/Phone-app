# Together architecture

React and Vite implement the browser app; Supabase provides authentication, PostgreSQL, RPCs and realtime events. Route guards and workspace context manage navigation and UI state. RLS and database functions enforce access.

| Boundary | Source |
| --- | --- |
| Route composition | [AppRoutes](../src/app/AppRoutes.tsx) |
| Auth and membership | [Contexts](../src/contexts/) |
| Feature queries and mutations | [Services](../src/services/) |
| Authorization and integrity | [Migrations](../supabase/migrations/) |
| Notification delivery | [Edge Function](../supabase/functions/send-notifications/index.ts) |
| Browser capability | [PWA registration](../src/pwa/) |

## Privacy and state

Couple members share workspace records through database permissions. Recipient-only note states must remain protected. Private bet predictions and wheel contents must not be exposed before the authorized settlement/reveal transition. Client hiding is not authorization.

The service worker supports static application-shell installation; it is not an offline replica of protected data. Push credentials and delivery remain server-side; the browser uses only the public VAPID key. The optional map uses on-demand resolution and filtered places, as described in [the map contract](GOOGLE_MAPS_FILTERED_PLACES.md).

Use synthetic evidence and separate test accounts to exercise authorization. See [database setup](DATABASE-SETUP.md), [deployment](DEPLOYMENT.md) and [validation](VALIDATION.md).
