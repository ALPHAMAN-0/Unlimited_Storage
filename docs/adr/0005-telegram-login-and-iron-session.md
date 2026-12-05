# ADR-0005: Sign in with the Telegram Login Widget and an encrypted session cookie

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Users already have Telegram accounts, and the app stores files in a Telegram channel. The app should not store passwords. The README lists Telegram OAuth with HMAC-SHA256 checks and an encrypted cookie with a 30-day expiry as the security model. The login route checks the signed data (`unlimitade-storage/src/lib/auth/validate.ts`), and the session is set with `iron-session` (`unlimitade-storage/src/lib/auth/session.ts`).

## Decision
We sign users in with the Telegram Login Widget. The server checks the HMAC-SHA256 signature with a key derived from the bot token. It stores the user ID in an encrypted cookie, managed by `iron-session`.

## Alternatives Considered
### Alternative 1: Bot /start command with a one-time code
- **Pros**: Works on localhost. Simple. (PLAN.md)
- **Cons**: An extra step for the user. (PLAN.md)
- **Why not**: The repo does not say why it was not chosen (inferred). PLAN.md ranks the widget as the current option.

### Alternative 2: QR code login
- **Pros**: Good experience. (PLAN.md)
- **Cons**: Complex to build. (PLAN.md)
- **Why not**: Not built. PLAN.md lists it as an option.

### Alternative 3: Phone number and one-time code
- **Pros**: Familiar. (PLAN.md)
- **Cons**: Stores phone numbers. (PLAN.md)
- **Why not**: Not built. PLAN.md lists it as an option.

### Alternative 4: Passwords with an email account
- **Pros**: Works on any domain, no Telegram dependency.
- **Cons**: Password storage and reset flows.
- **Why not**: The repo does not compare this option (inferred from the README's "no passwords" goal).

## Consequences
### Positive
- No password storage.
- The session cookie cannot be read by browser scripts (HTTP only). It uses SameSite Lax and is secure in production.
- Sessions last 30 days, set in the code.

### Negative
- The login widget needs a real domain. Local development uses a dev login or a tunnel (README).
- The bot token is used both for the login check and for the file API. A leak affects both.

### Risks
- If `SESSION_SECRET` is not set, the code uses a fixed default string (see [risk R1](../architecture/11-risks-and-technical-debt.md)).
- The login data has a one-day window and no replay record (see [risk R11](../architecture/11-risks-and-technical-debt.md)).
