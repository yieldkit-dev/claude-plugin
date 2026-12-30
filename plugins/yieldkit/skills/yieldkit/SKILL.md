---
name: yieldkit
description: "Build or change a Yieldkit integration (paid surveys inside an app: users, sessions, offers, balance, cashouts, webhooks, test mode, going live). Use whenever code calls api.yieldkit.dev, handles Yieldkit webhooks, or the user asks to add surveys, rewards, earning or cashouts to their app."
---

# Yieldkit integration

Latest copy of this skill: https://yieldkit.dev/skill/SKILL.md

Yieldkit pays an app's users for taking surveys inside the app, and pays the app a share of revenue. Yieldkit holds every balance, holds new earnings until they clear, and pays cashouts (PayPal, Venmo). The app never stores money as a source of truth.

**Before writing Yieldkit code, fetch https://yieldkit.dev/llms-full.txt** (every docs page in one file: modes, money, webhooks, paging, every error code). For exact request and response shapes use https://api.yieldkit.dev/openapi.json. Its `info.version` is the date of the latest change; if it is newer than what this project was built against, read the changelog before touching code. The source of truth is the spec's own `x-changelog` (top level and under `info`): every release, newest first, with `app_build` listing native packages that need a new app build. The changelog page and the end of llms-full.txt show the same entries but can lag a few minutes behind a release.

## Shape of every integration

```
Phone app  ── session token ──▶  api.yieldkit.dev /v1/me/*   (offers, balance, history, cashouts)
   │
   └─ your auth ──▶  Your server  ── secret key ──▶  api.yieldkit.dev /v1/users/*  (create user, open session)
                         ▲
                         └── signed webhooks (completion.*, bonus.*, payout.*, user.*)
```

- **Secret keys** (`sk_test_...`, `sk_live_...`) live only on the server. Never in the app bundle, never in `EXPO_PUBLIC_*` or any client env.
- **`external_user_id`** is the server's own stable id for the person. Never an email or phone (those change).
- **Sessions** last 30 minutes. The app asks its server for one and calls `/v1/me*` with it as a bearer token.
- **Offers come from the phone.** Call `GET /v1/me/offers` from the device, not the server: surveys are matched to the requester's IP.
- **Test mode is the default while building.** No money moves; webhooks still fire. Test and live never mix (users, events, webhook endpoints, secrets are all per mode).

## Native packages: ALL of them, in the FIRST build

Same list, explained for people: https://yieldkit.dev/docs/build/native-packages. Every prompt or step you give the person that touches the app must assume these are installed; if they aren't, install them first.

A native package only reaches phones with a new store build and review; JavaScript ships over the air in minutes. So every native package any step of this skill uses (or the app might use in the next six months) goes in before the first build, even ones no screen uses yet. Never add a native package mid-build-order.

**Install all of these in one command** (`npx expo install` picks versions matching the Expo SDK):

```
npx expo install expo-updates expo-dev-client expo-router react-native-screens react-native-safe-area-context expo-linking expo-constants expo-status-bar expo-splash-screen expo-system-ui expo-web-browser expo-secure-store @react-native-community/datetimepicker expo-store-review expo-haptics react-native-reanimated react-native-worklets react-native-gesture-handler react-native-svg expo-symbols @expo/vector-icons expo-font expo-linear-gradient expo-blur expo-image lottie-react-native expo-clipboard expo-application
```

| Package | Used for |
| --- | --- |
| `expo-updates` | Over-the-air updates. Must be in the very first build or OTA never works for that install. |
| `expo-dev-client` | Development builds on a device. |
| `expo-router`, `react-native-screens`, `react-native-safe-area-context` | Navigation, tabs, native sheets, safe areas. |
| `expo-linking` (+ a `scheme` in app config) | The `return_url` deep link (`<scheme>://surveys`). Pick the scheme now; changing it strands old installs. |
| `expo-constants`, `expo-status-bar` | Config, status bar style per theme. |
| `expo-splash-screen`, `expo-system-ui` | Branded splash; root background color in dark mode (no white flash). |
| `expo-web-browser` | Opening surveys (`openBrowserAsync`) and closing them (`dismissBrowser`). |
| `expo-secure-store` | Sign-in token in the keychain. |
| `@react-native-community/datetimepicker` | The onboarding birth-date picker. |
| `expo-store-review` | The review prompt after the onboarding reward. |
| `expo-haptics` | Taps, pull to refresh, money landing. |
| `react-native-reanimated`, `react-native-worklets` | Balance count-up, reward moments, skeleton pulse, onboarding slides. |
| `react-native-gesture-handler` | Pressable feedback, swipes, sheets. |
| `react-native-svg` | Progress ring/bar to the cash-out minimum, custom icons, illustrations. |
| `expo-symbols`, `@expo/vector-icons` | SF Symbols on iOS; Material icons on Android (SF Symbols don't render there). |
| `expo-font` | The app's own typeface (embed it via the config plugin). |
| `expo-linear-gradient`, `expo-blur` | Skeleton shimmer, tab bar and header blur. |
| `expo-image` | Fast cached images (avatars, illustrations, payout method logos). |
| `lottie-react-native` | Richer reward / empty-state animations. |
| `expo-application` | A stable phone id, sent as `device_id` when opening a session (referral self-dealing check). |
| `expo-clipboard` | Copying the invite code on the Rewards invite sheet. |

**Also in the first build if the app will ever use them** (decide now, ask the person):

| Package | When |
| --- | --- |
| `expo-apple-authentication` | Any social sign-in on iOS (Apple requires Sign in with Apple alongside it). |
| `expo-auth-session`, `expo-crypto` | Google or other OAuth sign-in. |
| `expo-tracking-transparency` | Ads + an attribution SDK: ask before that SDK starts. |
| `react-native-appsflyer` (or Adjust) | Attribution for paid installs. |
| `posthog-react-native` + `expo-file-system expo-device expo-localization` | Product analytics. |
| `react-native-google-mobile-ads` | Rewarded ads from the app's own AdMob account (Rewards). Config plugin with the AdMob app ids; on iOS add `expo-tracking-transparency` for personalized ads. |
| `expo-notifications` | Push. Adds the push entitlement: builds fail to sign until the provisioning profile has push. Leave it out if push is not planned. |

**How to apply it:**
1. Compare `package.json` with both tables. List what's missing, install all of it in ONE `npx expo install`, add any config plugins those packages need to app config (`expo-router`, `expo-font` with the font files, `expo-splash-screen`, `expo-secure-store`, `expo-web-browser`, `expo-build-properties` if needed), then make ONE new build. Tell the person plainly: "this needs one new build; after that, everything ships over the air."
2. Traps: config plugins can add entitlements you didn't ask for (Clerk's Expo plugin turns on Sign in with Apple; set `["@clerk/expo", { "appleSignIn": false }]` if unused, or iOS signing fails). Push (`expo-notifications`) and Sign in with Apple also need that capability enabled on the bundle ID (developer portal Identifiers, or App Store Connect API `POST /v1/bundleIdCapabilities`) before building, then a fresh provisioning profile. Bump `runtimeVersion` only together with a new native build, or OTA updates reach nobody.
3. If later work needs a native package not on these lists, stop and tell the person it needs a new build before writing code that depends on it. Never quietly ship JS that imports a native module the installed build lacks: it crashes.

## Build order

Do these in order and verify each before the next.

1. **Probe the loop with curl** using the test key and a throwaway `external_user_id`: `POST /v1/users` → `POST /v1/test/completions` (`hold_hours: 0`) → `POST /v1/users/{id}/sessions` → `GET /v1/me` → `POST /v1/me/payouts` → `POST /v1/test/payouts/{id}/settle` (`approve`, then `paid`). Seeing real responses first prevents most wrong guesses.
2. **Server: config guard.** Refuse to boot if a live Yieldkit key is paired with a dev auth or dev database (or the reverse). Mixed environments are the most expensive bug in this kind of app.
3. **Server: users and sessions.** On sign-up and sign-in, `POST /v1/users` (idempotent; send a `profile` when you have one). Expose one authenticated endpoint that returns `{ token, expires_at }` from `POST /v1/users/{id}/sessions`. Let the app send a stable phone id (`expo-application`: `getIosIdForVendorAsync()` / `getAndroidId()`) and pass it as `{"device_id": "..."}` on that call: it stops people referring themselves. Also add account deletion (Apple and Google require it in the app): when the person deletes their account, the server calls `DELETE /v1/users/{id}`; if that returns 409 `balance_remaining`, show the amount ("You have $4.20. Cash out first, or delete and give it up.") and call again with `{"forfeit": true}` only after they agree.
4. **Server: profile is a patch.** Surveys are targeted by `profile`. Usually the app collects it (step 9), but if the server already knows answers, send them on `POST /v1/users`: fields you send are set, `null` removes one, the rest are kept. Never send a whole object to "reset" it.
5. **Server: webhooks.** One route, e.g. `POST /webhooks/yieldkit`:
   - verify with the `standardwebhooks` package against the **raw body string** (before JSON parsing) and the request headers; reject failures with 400
   - ignore events whose `livemode` doesn't match the server's key
   - insert-or-ignore on the event `id` (events can repeat)
   - handle `bonus.credited` like `completion.credited`; `entry.reward` says which bonus (`onboarding`, `weekly`, `streak`, `referral`, `welcome`, `ad`)
   - apply `data.balance` only if its `sequence` is higher than the last one stored for that user (events can arrive out of order; never order by `created`)
   - return 2xx within 10 seconds; do slow work afterwards
6. **App: native packages, before any app code.** Apply "Native packages: ALL of them" above: install everything missing in one go and make one new build. Every later step assumes these exist.
7. **App: session handling.** Keep the token in memory. Refresh when missing, when `expires_at` is under 2 minutes away, or on 401 `invalid_session` (then retry once).
8. **App: the look, before the screens.** Follow https://yieldkit.dev/docs/build/design. Ask the person for the app's personality, accent color and typeface; make one theme file (light + dark, type scale, spacing, radii) and use nothing outside it. Rules for every screen below: real tab icons (SF Symbols via `expo-symbols` on iOS, Material on Android), no emoji icons, skeleton loading shaped like the content on first load and old data kept while refreshing, buttons show their own spinner, light haptics on taps (`expo-haptics`), money changes animate (`react-native-reanimated`), empty/error states say what to do next, Reduce Motion + dark mode + large text respected. After each screen, screenshot it and fix anything plain.
9. **App: onboarding mini survey.** Right after sign-up, before the Earn screen, built as a quiz (one question fills the screen, big answer buttons, a progress bar, slide to the next on tap), ask the profile one question per screen, in `onboarding.questions` order from `GET /v1/me`: `date_of_birth`, `gender`, `zip`, `ethnicity`, `education`, `employment`, `income`, `kids`. Show progress ("3 of 8") and the reward up front ("Answer 8 quick questions, earn 5¢": use `onboarding.reward_cents`, never hard-code it; it's set per app with `PATCH /v1/app {"onboarding_reward_cents": n}`, 0 to 100, default 5, and `0` means off: then say it gets them more surveys, and skip the reward moment). Save each answer as it's given with `PATCH /v1/me/profile {"<field>": <answer>}` so quitting halfway loses nothing, and resume at `onboarding.remaining[0]`.
   - Inputs: birth date as a date picker (18+; if `onboarding.underage`, say surveys are for adults and stop); gender `male`/`female`; ZIP numeric keypad, 5 digits; `ethnicity` multi-select (`white`, `black`, `hispanic`, `asian`, `native`, `pacific`, `other`) and `income` single-select, both with a "Prefer not to say" option (`prefer_not_to_say`, on its own); `education`, `employment` single-select; `kids` multi-select (`none` on its own, `under_6`, `6_12`, `13_17`). Use the exact values from the `Profile` schema; show friendly labels.
   - One tap per answer on choice questions (advance on tap), a Back button, a large tappable target, the keyboard avoided on text fields. Skipping a question is allowed but means no reward.
   - When the response has `onboarding.rewarded: true`, show the reward moment: "+5¢" and the balance, then continue to the Earn screen. Yieldkit credits it automatically, once, available right away (ledger kind `bonus`, webhook `bonus.credited`). It's paid from the app's revenue share.
   - **Then ask for an App Store / Play review**, right after the reward moment: `expo-store-review`'s `StoreReview.requestReview()` when `await StoreReview.hasAction()` (native `SKStoreReviewController` / Play In-App Review). Ask once per install (store a flag). The reward must never depend on the review, and the review prompt must never mention money: it comes after the reward, unconditionally. The OS may choose not to show it; never build a fallback screen that nags.
10. **App: Earn screen.** `GET /v1/me` for the balance (`available_cents` as the hero, counting up with a haptic when it changes; `pending_cents` as "on the way, ready <date>" from `balance.next_available_at` / `next_available_cents`, never by paging the ledger; a progress bar to `cashout.minimum_cents`) and `GET /v1/me/offers` for the list. Offers have no titles: lead each row with the reward, large, then the minutes, never "Survey" on every row; make the best-paying one stand out; the whole row is pressable. Survey credits are usually held, so `available_cents` often won't move: the win screen carries the moment (step 11). Format whole cents as dollars. Skip offers whose `kind` isn't one you support.
11. **App: taking a survey.** Open `offer.url` in a plain in-app browser: `expo-web-browser`'s `openBrowserAsync(url)` (SFSafariViewController / Custom Tabs). **Not** `openAuthSessionAsync`: on iOS that is the sign-in browser and shows "<App> Wants to Use yieldkit.dev to Sign In" before every survey. Set the end page's button once with `PATCH /v1/app {"return_url": "<scheme>://surveys"}` (per app, shared by test and live; use the literal production scheme, not a dev-client URL). Add a route for that deep link that calls `WebBrowser.dismissBrowser()` and lands on the Earn screen. Before opening, note `last_credit.id` from `GET /v1/me`. When the browser closes, refresh; the credit can take up to ~5 minutes, so show "Checking for your reward" and refresh again after 30s and 2min. When `last_credit.id` changes, show the **full-screen win** (same component as the onboarding reward): "+$0.75" large, success haptic, balance + progress bar, and if `last_credit.available_at` is in the future, "on the way, ready <date>"; otherwise "added to your balance". Credits noticed any other way get a small "+$0.75" pop.
12. **App: history.** `GET /v1/me/ledger`, newest first, paged with `starting_after` = last id while `has_more`. Kinds: `earn`, `bonus`, `reversal`, `payout`, `payout_refund`, `adjustment`. A `bonus` has `reward` (`onboarding`, `weekly`, `streak`, `referral`, `welcome`, `ad`): give each its own icon.
13. **App: Rewards tab** (on for every app; https://yieldkit.dev/docs/build/rewards). Yieldkit runs streaks, weekly level bonuses, claim cards, referrals and rewarded ads; the app only shows them, and never credits anything itself.
   - `GET /v1/me/rewards` when the tab opens. If `enabled` is false, hide the tab. Before `unlocked`: "x of `unlock_at` surveys to unlock bonuses" with a button to Earn. Then, top to bottom: `claimable` cards (title, detail, amount, a soft countdown to `expires_at`; locked with "Do one survey this week" when `needs_activity`), the Mon-Sun `week` strip (`done`/`today`/`missed`/`ahead`), the streak with the next `streak_pays` milestone, the level with a bar to the next (`weeks_to_next_level`) and `week_bonus_cents` so far, and an invite card.
   - Claim with `POST /v1/me/rewards/claims/{id}` → the same full-screen win as a survey, with "on the way, ready <date>" from `entry.available_at`.
   - Referrals: an optional "Got a friend's code?" screen at the very start of onboarding, shown only when `referral.can_enter_code` is true → `POST /v1/me/referral {"code"}` (show `error.message`). Before unlock the response has `level: 0`, `pct: 0`, `weeks_to_next_level: null`: show the unlock goal, never "Level 0". Invite sheet from `GET /v1/me/invite`: the code large, Copy (`expo-clipboard`) and Share (React Native `Share`), the deal from `pct`/`days`/`welcome_cents`, and the friends ("Friend 1", never names) with their `status`.
   - Rewarded ads, only if the app uses them (the partner's OWN AdMob account; units set with `PATCH /v1/app {"ads": {"ios_unit", "android_unit"}}` and the ad units' server-side verification callback set to `https://api.yieldkit.dev/callbacks/admob`): `react-native-google-mobile-ads`, `GET /v1/me/ads?platform=ios|android`, show "Watch an ad, earn 1¢" only when `unit_id` is set and `remaining_today` > 0, load the rewarded ad with `serverSideVerificationOptions: { userId: ssv_user_id }`, and after it's watched just refresh: Google tells Yieldkit, which credits it.
14. **App: cash out.** Build the screen from `GET /v1/me` → `cashout.methods` and `cashout.minimum_cents`; never hard-code either. Below the minimum, show progress ("$3.60 to go", a bar) instead of a form or a greyed-out button. If `cashout.first_cashout_check` is `start_a_survey`, show "Start any survey to unlock cash out" with a button to Earn instead of the form (a one-time check: the first cash out needs a survey started; `POST /v1/me/payouts` returns `needs_survey_start` until then). `POST /v1/me/payouts {method, receiver, amount_cents}`. Show `error.message` on failure. Statuses: `review` (first cashouts are checked by a person), `queued`, `sent`, `paid`, and `failed` / `returned` / `cancelled` (money is back in the balance).
15. **Register the webhook** once the server has a public https URL: `POST /v1/webhook_endpoints {"url": ...}` with the test key. The `secret` (`whsec_...`) is shown once: store it as a server secret immediately. Fire `POST /v1/test/completions` and confirm the event was stored.

## Test mode, end to end

- `GET /v1/me/offers` returns `test:1`..`test:3`, each with a hosted test survey url (complete / screen out / leave; "cashable now" skips the hold; links last 2h). Use them to test the real survey handoff and `return_url`.
- `POST /v1/test/completions` (`offer_id` to credit exactly that offer; `occurred_at` backdates up to 60 days, to try streaks, weekly bonuses and referral shares), `POST /v1/test/ad_views` (a watched ad), `POST /v1/test/reversals`, `POST /v1/test/payouts/{id}/settle` (`approve`, `reject`, `paid`, `failed`, `cancelled`).
- A test cashout never fires `payout.sent` (test money can never be marked sent). Treat `payout.sent` as optional.
- A server-side "test tools" screen gated on an `sk_test_` key (add credit, approve last cashout) makes device testing fast. It must vanish with a live key.

## Going live

Live mode is switched on per account by Yieldkit. Until then every live key and live call returns 403 `live_not_approved`: ask for it before launch day (https://yieldkit.dev/docs/launch/going-live). Set the app's name users see on the survey end page with `PATCH /v1/app {"name": "..."}` or in the dashboard. Set `accent` the same way (`PATCH /v1/app {"accent": "#2F9E44"}`) to the theme's accent color.

For store screenshots, follow https://yieldkit.dev/docs/launch/screenshots: seed a believable test account, capture real screens, then build the deck in the hosted studio at https://studio.yieldkit.dev (the person opens the Screenshots tab in the Yieldkit dashboard and keeps it open). Drive it with the secret key as Bearer: `GET /api/project` (state + ETag) → `POST /api/project` with the whole state and `If-Match` (412 = they edited too: re-read); `POST /api/upload {"dataUrl"}` → a path for a slide's `screenshot`; after each write poll `GET /api/previews` until `revision` equals your write's ETag, then download and look at every slide and fix what's off. Honest captions only. Before submitting, work through https://yieldkit.dev/docs/launch/store-listing (account deletion, the App Privacy answers for Yieldkit's data, a privacy-policy paragraph, 18+ age rating, review notes with a reviewer account that skips onboarding). If the app shows rewarded ads, hold back `PATCH /v1/app {"ads"}` until AdMob says the app is ready (https://yieldkit.dev/docs/build/rewards#before-ads-fill).

Then all together, never one at a time: Yieldkit live key, production auth, production database. Then register a **second** webhook endpoint with the live key and store its secret, re-check `GET /v1/me` → `cashout.methods` with the live key, and ship. `return_url` already applies.

## Don'ts

- Don't put a secret key or webhook secret in client code or a public env var.
- Don't mirror balances as truth: the `balance` in the latest event (by `sequence`) or `GET /v1/me` is the truth.
- Don't parse JSON before verifying a webhook signature.
- Don't reward people for App Store or Play reviews, ratings or installs, and don't gate anything on a review.
- Don't branch on error `message`; branch on `error.code`. Codes and what to do: https://yieldkit.dev/docs/reference/errors.
