---
status: accepted
date: 2026-03-26
decision-makers: project maintainers
---

# Sign in with the Telegram Login Widget and an encrypted session cookie

## Context and Problem Statement

Users already have Telegram accounts, and the app stores files in a Telegram channel. The app should not store passwords. How should users sign in, and where should the session live?

## Decision Drivers

* No password storage.
* Reuse the user's Telegram identity.
* A session the browser scripts cannot read.

## Considered Options

* Telegram Login Widget, HMAC-SHA256 check of the signed data, and an encrypted cookie managed by iron-session
* Bot `/start` command with a one-time code
* QR code login
* Phone number and one-time code
* Passwords with an email account

## Decision Outcome

Chosen option: "Telegram Login Widget, HMAC-SHA256 check of the signed data, and an encrypted cookie managed by iron-session", because it needs no password store, uses the user's Telegram identity, and the code already has the check (`unlimitade-storage/src/lib/auth/validate.ts`). The server checks the HMAC-SHA256 signature with a key derived from the bot token. It stores the user ID in an encrypted cookie, managed by `iron-session` (`unlimitade-storage/src/lib/auth/session.ts`).

### Consequences

* Good, because no password is stored.
* Good, because the session cookie is HTTP only, uses SameSite Lax and is secure in production.
* Good, because sessions last 30 days, as set in the code.
* Bad, because the Login Widget needs a real domain. Local development uses the dev login or a tunnel (README).
* Bad, because the bot token is used both for the login check and for the file API. A leak affects both.

### Confirmation

`validateTelegramLogin` in `unlimitade-storage/src/lib/auth/validate.ts` must be called before any session is set (`unlimitade-storage/src/app/api/auth/telegram/route.ts`). The session options are in `unlimitade-storage/src/lib/auth/session.ts`. A login route that sets a session without the check would contradict this decision.

## Pros and Cons of the Options

### Bot `/start` command with a one-time code

* Good, because it works on localhost and is simple (`PLAN.md`).
* Bad, because the user takes an extra step (`PLAN.md`).
* Neutral, because `PLAN.md` ranks the widget as the current option. The repository does not say why the code was not built this way (inferred).

### QR code login

* Good, because the experience is good (`PLAN.md`).
* Bad, because it is complex to build (`PLAN.md`).
* Neutral, because it is not built.

### Phone number and one-time code

* Good, because it is familiar (`PLAN.md`).
* Bad, because it stores phone numbers (`PLAN.md`).
* Neutral, because it is not built.

### Passwords with an email account

* Good, because it works on any domain and has no Telegram dependency.
* Bad, because it needs password storage and reset flows.
* Neutral, because the repository does not compare it in detail. The README's "no passwords" goal rules it out (inferred).

## More Information

Backfilled on 2026-03-26 from the code and converted to MADR on 2026-12-06. Evidence: `unlimitade-storage/src/lib/auth/session.ts` and `unlimitade-storage/src/lib/auth/validate.ts` (first added 2026-03-26), `README.md` (Security). The repository history starts on 2026-03-26, so the decision may be older. The original reasoning was not recorded; points marked (inferred) are reconstructed.

If `SESSION_SECRET` is not set, the code uses a built-in default for the cookie password (see [R1](../02-arc42/11-risks-and-technical-debt.md)). The login data has a one-day window and no replay record (see [R11](../02-arc42/11-risks-and-technical-debt.md)).
