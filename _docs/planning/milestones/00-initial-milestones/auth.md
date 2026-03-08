# Authentication

This app does **not** use server-side authentication or user accounts.

---

## Current model

- **Local-only:** All data (sessions, reps, stats) lives in the browser:
  - **sql.js** holds the workout log (SQLite in WASM).
  - **localStorage** holds theme preference (and any other client-only settings).
- There is no login, no sign-up, no passwords, no API that identifies the user.
- The “user” is whoever is using the device and browser; data is tied to that browser/device only.

---

## Implications

- No cloud sync: if the user clears site data or uses another device, history is not available there.
- No multi-user: one logical user per browser profile.
- Deployment is static (e.g. GitHub Pages); no auth endpoints or secrets.

---

## Future (out of scope for initial plan)

If we later add identity or sync (e.g. “Sign in with Google” + backend), we would:
- Introduce an auth doc and user-flow updates.
- Keep local-first as an option (use app without signing in, data stays local).

For the initial plan and MVP, **auth is not implemented**—only local storage and theme preference.
