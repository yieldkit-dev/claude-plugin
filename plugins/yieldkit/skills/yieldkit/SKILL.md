---
name: yieldkit
description: "Build or change a Yieldkit integration (paid surveys inside an app: users, sessions, offers, balance, cashouts, webhooks, test mode, going live). Use whenever code calls api.yieldkit.dev, handles Yieldkit webhooks, or the user asks to add surveys, rewards, earning or cashouts to their app."
---

# Yieldkit integration

Latest copy of this skill: https://yieldkit.dev/skill/SKILL.md

Yieldkit pays an app's users for taking surveys inside the app, and pays the app a share of revenue. Yieldkit holds every balance, holds new earnings until they clear, and pays cashouts (PayPal, Venmo). The app never stores money as a source of truth.

**Before writing Yieldkit code, fetch https://yieldkit.dev/llms-full.txt** (every docs page in one file: modes, money, webhooks, paging, every error code). For exact request and response shapes use https://api.yieldkit.dev/openapi.json. Its `info.version` is the date of the latest change; if it is newer than what this project was built against, read https://yieldkit.dev/docs/changelog before touching code.

## Shape of every integration

```
Phone app  ── session token ──▶  api.yieldkit.dev /v1/me/*   (offers, balance, history, cashouts)
   │
   └─ your auth ──▶  Your server  ── secret key ──▶  api.yieldkit.dev /v1/users/*  (create user, open session)
                         ▲
                         └── signed webhooks (completion.*, payout.*, user.*)
```

- **Secret keys** (`sk_test_...`, `sk_live_...`) live only on the server. Never in the app bundle, never in `EXPO_PUBLIC_*` or any client env.
- **`external_user_id`** is the server's own stable id for the person. Never an email or phone (those change).
- **Sessions** last 30 minutes. The app asks its server for one and calls `/v1/me*` with it as a bearer token.
- **Offers come from the phone.** Call `GET /v1/me/offers` from the device, not the server: surveys are matched to the requester's IP.
- **Test mode is the default while building.** No money moves; webhooks still fire. Test and live never mix (users, events, webhook endpoints, secrets are all per mode).

## Build order

Do these in order and verify each before the next.

1. **Probe the loop with curl** using the test key and a throwaway `external_user_id`: `POST /v1/users` → `POST /v1/test/completions` (`hold_hours: 0`) → `POST /v1/users/{id}/sessions` → `GET /v1/me` → `POST /v1/me/payouts` → `POST /v1/test/payouts/{id}/settle` (`approve`, then `paid`). Seeing real responses first prevents most wrong guesses.
2. **Server: config guard.** Refuse to boot if a live Yieldkit key is paired with a dev auth or dev database (or the reverse). Mixed environments are the most expensive bug in this kind of app.
3. **Server: users and sessions.** On sign-up and sign-in, `POST /v1/users` (idempotent; send a `profile` when you have one). Expose one authenticated endpoint that returns `{ token, expires_at }` from `POST /v1/users/{id}/sessions`.
4. **Server: profile.** Surveys are targeted by `profile` (`date_of_birth` YYYY-MM-DD, `gender`, `zip`, then optional `education`, `employment`, `income`, `kids`, `ethnicity`). Collect at least birth date, gender and ZIP right after sign-up; every field skippable; people must be 18+.
5. **Server: webhooks.** One route, e.g. `POST /webhooks/yieldkit`:
   - verify with the `standardwebhooks` package against the **raw body string** (before JSON parsing) and the request headers; reject failures with 400
   - ignore events whose `livemode` doesn't match the server's key
   - insert-or-ignore on the event `id` (events can repeat)
   - apply `data.balance` only if its `sequence` is higher than the last one stored for that user (events can arrive out of order; never order by `created`)
   - return 2xx within 10 seconds; do slow work afterwards
6. **App: session handling.** Keep the token in memory. Refresh when missing, when `expires_at` is under 2 minutes away, or on 401 `invalid_session` (then retry once).
7. **App: Earn screen.** `GET /v1/me` for the balance (`available_cents` large, `pending_cents` as "on the way") and `GET /v1/me/offers` for the list. Format whole cents as dollars. Skip offers whose `kind` isn't one you support.
8. **App: taking a survey.** Open `offer.url` in an in-app browser (`expo-web-browser`'s `openAuthSessionAsync(url, "<scheme>://surveys")`, or `SFSafariViewController` / Custom Tabs). Set the end page's button once with `PATCH /v1/app {"return_url": "<scheme>://surveys"}` (per app, shared by test and live; use the literal production scheme, not a dev-client URL). Add a route for that deep link that lands on the Earn screen. When the browser closes, refresh; the credit can take up to ~5 minutes, so show "Checking for your reward" and refresh again after 30s and 2min.
9. **App: history.** `GET /v1/me/ledger`, newest first, paged with `starting_after` = last id while `has_more`. Kinds: `earn`, `reversal`, `payout`, `payout_refund`, `adjustment`.
10. **App: cash out.** Build the screen from `GET /v1/me` → `cashout.methods` and `cashout.minimum_cents`; never hard-code either. Below the minimum, show progress instead of a form. `POST /v1/me/payouts {method, receiver, amount_cents}`. Show `error.message` on failure. Statuses: `review` (first cashouts are checked by a person), `queued`, `sent`, `paid`, and `failed` / `returned` / `cancelled` (money is back in the balance).
11. **Register the webhook** once the server has a public https URL: `POST /v1/webhook_endpoints {"url": ...}` with the test key. The `secret` (`whsec_...`) is shown once: store it as a server secret immediately. Fire `POST /v1/test/completions` and confirm the event was stored.

## Test mode, end to end

- `GET /v1/me/offers` returns `test:1`..`test:3`, each with a hosted test survey url (complete / screen out / leave; "cashable now" skips the hold; links last 2h). Use them to test the real survey handoff and `return_url`.
- `POST /v1/test/completions` (`offer_id` to credit exactly that offer), `POST /v1/test/reversals`, `POST /v1/test/payouts/{id}/settle` (`approve`, `reject`, `paid`, `failed`, `cancelled`).
- A test cashout never fires `payout.sent` (test money can never be marked sent). Treat `payout.sent` as optional.
- A server-side "test tools" screen gated on an `sk_test_` key (add credit, approve last cashout) makes device testing fast. It must vanish with a live key.

## Going live

All together, never one at a time: Yieldkit live key, production auth, production database. Then register a **second** webhook endpoint with the live key and store its secret, re-check `GET /v1/me` → `cashout.methods` with the live key, and ship. `return_url` already applies.

## Don'ts

- Don't put a secret key or webhook secret in client code or a public env var.
- Don't mirror balances as truth: the `balance` in the latest event (by `sequence`) or `GET /v1/me` is the truth.
- Don't parse JSON before verifying a webhook signature.
- Don't reward people for App Store or Play reviews, ratings or installs.
- Don't branch on error `message`; branch on `error.code`. Codes and what to do: https://yieldkit.dev/docs/errors.
