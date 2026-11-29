# SFG Mobile App Plan (sfg-mobile)

| | |
|---|---|
| **Status** | Draft v0.1 for review |
| **Date** | 29 November 2026 |
| **Repo** | `github.com/sdebie/sfg-mobile` |
| **Builds on** | [High-level design](high-level-design.md), section 3.3 (sfg-mobile), 6 (security), 9 (testing), 10 (deployment) |

This is the plan for the SFG customer app on **Android and iPhone**, built with **React Native**. It is
written for a team that has not shipped a React Native app before, so each choice says what it is, why it
is the current industry standard, and what we give up. Nothing here is built yet. Choices marked
**[Decision]** need Shawn's confirmation; they are collected with a recommendation each in
[section 14](#14-open-decisions).

---

## 1. Summary of the recommended stack

| Area | Recommendation | One-line reason |
|---|---|---|
| Framework | **React Native + Expo**, using *development builds* (not Expo Go) | The React Native team itself now recommends starting with a framework, and Expo is that framework. We keep full native access. |
| Language | **TypeScript**, `strict` mode | Same as sfg-frontend; catches API mismatches at compile time. |
| Navigation | **Expo Router** (file-based, built on React Navigation) | Screens are files, like web routes; deep links work automatically. |
| Server data | **TanStack Query** | Caching, retries, loading and error states for API calls, without hand-written plumbing. |
| Local UI state | React state + a small **Zustand** store (current workspace, session flags) | Redux is not needed at this size. |
| API client and types | Generated from the backend's **OpenAPI** document (`openapi-typescript` + `openapi-fetch`) | Types match the Quarkus DTOs; no hand-written models. |
| Forms and validation | **react-hook-form** + **zod** | De facto standard; same libraries can be used on web. |
| Styling | **NativeWind** (Tailwind classes in React Native) | Web already uses Tailwind v4, so colours, spacing and habits carry over. |
| Auth | **OIDC Authorization Code + PKCE** against Keycloak in the system browser (`expo-auth-session`) | The standard for native apps (RFC 8252); the app never sees the password. |
| Secure storage | **expo-secure-store** (iOS Keychain / Android Keystore) for the refresh token only | Hardware-backed storage; nothing sensitive in plain app storage. |
| Biometrics | **expo-local-authentication** (Face ID / fingerprint) to unlock the app | Quick, safe re-entry after the idle timeout. |
| Push | **expo-notifications** with native FCM/APNs device tokens | Content never carries financial figures (HLD 3.3). |
| Unit/component tests | **Jest** (`jest-expo`) + **React Native Testing Library** | Standard, ships with Expo templates. |
| End-to-end tests | **Maestro** | Simple YAML flows, works well with Expo, easier than Detox to learn. |
| Builds and store delivery | **EAS Build + EAS Submit** to TestFlight and Google Play internal testing | Builds iOS without us owning a CI Mac; handles signing. |
| CI | **GitHub Actions**: lint, type check, tests on every PR; store builds from `main`/tags | Same pattern as the other repos. |

---

## 2. Expo or "bare" React Native ([Open] Q7)

**What the two options mean.**
- *Bare React Native*: you own the `ios/` and `android/` native projects, edit Xcode and Gradle files by
  hand, and upgrade them yourself on every React Native release.
- *Expo*: a framework and toolset on top of React Native. The native projects are **generated** from a
  config file (`app.config.ts`) whenever needed ("Continuous Native Generation", `npx expo prebuild`).
  Native settings (permissions, bundle id, icons, URL schemes) are declared in config or through
  *config plugins*, so upgrades are mostly a version bump.

**Why Expo is the recommendation.** Since 2024 the official React Native docs recommend starting new apps
with a framework, and name Expo. Most new production apps (including banking and fintech apps) are built
this way. The old reasons to avoid Expo ("you can't use custom native code") no longer apply: with
**development builds** any native library can be added, and you can still drop to native code with a
local Expo module if ever needed.

**Expo Go vs development build.** Expo Go is the sandbox app from the store used in tutorials; it
cannot contain our own native configuration (secure store settings, push credentials, our URL scheme for
the login redirect). We use a **development build**: our own debug app, installed on the simulator or a
phone, that loads JavaScript from the dev server with hot reload. This is what production teams use.

**What we give up.** We depend on Expo's release cycle (one SDK roughly every quarter, each pinned to a
React Native version). We commit to upgrading about twice a year, which is good practice anyway.

We start on the **latest Expo SDK at the time of scaffolding**, with React Native's New Architecture
(the default in current SDKs) and Hermes (the default JavaScript engine).

---

## 3. Project layout

```
sfg-mobile/
├─ app/                         Expo Router: every file is a screen or layout
│  ├─ _layout.tsx               Root: providers (Query, Auth, Theme), privacy overlay
│  ├─ (auth)/                   Signed-out screens
│  │  ├─ welcome.tsx
│  │  └─ callback.tsx           OIDC redirect target
│  ├─ (app)/                    Signed-in area, guarded by the auth layout
│  │  ├─ _layout.tsx            Redirects to (auth) when there is no session
│  │  ├─ workspaces.tsx         Pick personal or business workspace
│  │  └─ w/[workspaceId]/       Same routing idea as web (/w/:workspaceId/...)
│  │     ├─ _layout.tsx         Bottom tabs
│  │     ├─ index.tsx           Financial X-ray (home)
│  │     ├─ ask.tsx             Ask SFG assistant
│  │     ├─ uploads/…           Upload, review and confirm
│  │     ├─ goals/…
│  │     ├─ reports/…
│  │     └─ settings/…          Consent, notifications, export/delete, sign out
│  └─ +not-found.tsx
├─ src/
│  ├─ api/                      Generated OpenAPI types + typed client, query keys
│  ├─ auth/                     OIDC login, token refresh, secure storage, biometric lock
│  ├─ features/                 Feature code used by screens (xray, ask, uploads, goals…)
│  ├─ components/               Shared UI (buttons, cards, money text, disclaimers)
│  ├─ hooks/
│  ├─ i18n/                     Strings (English only for the pilot, Q13)
│  ├─ theme/                    Design tokens (shared with web, see 9)
│  └─ lib/                      Logging (with redaction), formatting (ZAR, dates), env
├─ assets/                      Icons, splash, fonts
├─ e2e/                         Maestro flows
├─ app.config.ts                App name, ids, permissions, plugins, per-environment values
├─ eas.json                     Build profiles: development, preview, production
├─ tsconfig.json  eslint.config.js  jest.config.js
└─ .github/workflows/
```

Rules of thumb: screens in `app/` stay thin and call hooks from `src/features/`; only `src/api/` talks to
the network; only `src/auth/` touches tokens.

`ios/` and `android/` are **not committed**; they are generated by `expo prebuild` and listed in
`.gitignore`. This keeps upgrades cheap.

---

## 4. Environments and configuration

| Variant | Bundle id / package (example) | API | Who installs it |
|---|---|---|---|
| `development` | `…sfg.dev` | Local backend (Mac or `192.168.1.220`) | Developers, via dev build |
| `staging` | `…sfg.staging` | Staging server, synthetic data | Team testers (internal distribution) |
| `production` | `…sfg` | Pilot environment | Pilot participants via TestFlight / Play testing |

- One `app.config.ts` reads `APP_VARIANT` and sets the name ("SFG Dev"), id, icon badge and API URL, so
  all three apps can sit side by side on one phone.
- **Nothing in the app bundle is secret.** Anyone can unpack an app and read its config. Values prefixed
  `EXPO_PUBLIC_` are public by design: API base URL, Keycloak URL and client id only. No API keys, no
  client secrets (the Keycloak client is a *public* client, protected by PKCE).
- Cleartext HTTP is allowed **only** in the development variant (for the LAN backend); staging and
  production are HTTPS only (iOS App Transport Security and Android network security config enforce it).

---

## 5. Authentication and session

Follows HLD 6.1 and the brief's requirements for MFA and short sessions.

```mermaid
sequenceDiagram
  autonumber
  actor U as Customer
  participant App as SFG app
  participant B as System browser
  participant KC as Keycloak
  participant API as SFG API
  U->>App: Sign in
  App->>B: Open /authorize (PKCE challenge, state)
  B->>KC: Login + MFA
  KC-->>App: Redirect with code (app link)
  App->>KC: Exchange code + PKCE verifier
  KC-->>App: Access token (5-10 min) + rotating refresh token
  App->>App: Refresh token -> Keychain/Keystore, access token -> memory
  App->>API: Authorization: Bearer <access token>
```

- **System browser, not a WebView.** The login page opens in `ASWebAuthenticationSession` (iOS) /
  Chrome Custom Tabs (Android). The app never handles the password or MFA code, and password managers
  and passkeys work. This is RFC 8252, "OAuth 2.0 for Native Apps".
- **Keycloak client:** a new public client `sfg-mobile`, PKCE (S256) required, rotating refresh tokens,
  exact redirect URIs only.
- **Redirect URI [Decision]:** in production use a claimed HTTPS link (iOS Universal Link / Android App
  Link on an SFG domain), which another app cannot hijack. A custom scheme (`sfg-dev://callback`) is fine
  for development.
- **Tokens:** access token in memory only; refresh token in `expo-secure-store` with "this device only,
  when unlocked" protection (not synced to iCloud backups). Nothing token-related in AsyncStorage.
- **Idle and absolute timeouts:** after 15 minutes in the background or idle, the app locks and asks for
  biometrics (or a fresh login if biometrics are off or fail). Keycloak's refresh-token lifetime enforces
  the absolute timeout server side.
- **Re-authentication** for sensitive actions (export, delete account, change MFA) uses a fresh Keycloak
  login with `max_age=0`, not just biometrics.
- **Sign out** revokes the refresh token at Keycloak, wipes secure storage and clears the query cache.
- **Backend impact:** web uses the cookie-based backend-for-frontend; mobile sends bearer tokens. Quarkus
  OIDC must accept both (`quarkus.oidc.application-type=hybrid`, or a second OIDC tenant for mobile).
  To add to sfg-backend when auth lands.

---

## 6. Data protection on the device

The app handles small-business and personal financial data, so we design to OWASP **MASVS** (Mobile
Application Security Verification Standard), which is also what the independent mobile pen test (HLD 9)
will test against.

| Risk | Control |
|---|---|
| Data left on a lost phone | No financial data persisted. TanStack Query cache is **in memory only** (no persister). Uploaded files are deleted from the app's cache after upload. Downloaded reports open in a viewer from a temp file that is deleted when closed. |
| Shoulder-surfing via app switcher | A privacy overlay covers the screen whenever the app goes to the background (iOS snapshot, Android recents). |
| Screenshots / screen recording | `expo-screen-capture` blocks capture on Android and detects it on iOS for sensitive screens (X-ray, reports, review). [Decision: all screens vs sensitive only] |
| Token theft | Keychain/Keystore only, "this device only"; short access tokens; refresh-token rotation detects reuse. |
| Traffic interception | HTTPS only, platform trust store. Certificate pinning [Decision], see 14. |
| Leaks through logs and crash reports | One logger in `src/lib/log.ts` that strips amounts, account numbers, names and tokens; `console.*` removed from release builds; no third-party analytics. |
| Leaks through push | Push text is generic ("Your weekly progress update is ready"); the app fetches details after login. |
| Leaks through the clipboard / keyboard | Sensitive fields (ID number, account numbers) masked; `secureTextEntry` / no autocorrect on them. |
| Rooted or jailbroken devices | Detect and warn, not block, for the pilot [Decision]. |
| Tampered app | Store distribution only. Play Integrity / App Attest considered after the pilot. |
| Secrets in the app | None; see section 4. Dependency and secret scanning in CI. |

Permissions are requested only when first needed (files: none on modern OS versions; camera only if
camera capture is approved, Q4; notifications after the customer opts in).

---

## 7. Talking to the backend

- **REST first [Decision, HLD Q16].** Uploads, commands and the assistant are REST already. For reads we
  also start with REST, so web and mobile share one generated client and one set of types. GraphQL can
  be added later for the X-ray and dashboards if over-fetching becomes a real problem
  (`graphql-codegen` + TanStack Query, no extra client library).
- **Generated client.** `npm run api:generate` pulls `/q/openapi` from the backend and writes
  `src/api/schema.d.ts` with `openapi-typescript`; `openapi-fetch` gives typed calls (`client.GET("/api/v1/workspaces/{id}")`).
  The generated file is committed so builds do not need a running backend; CI fails if it is stale.
- **One fetch wrapper** adds the bearer token, the workspace id and a request id; on `401` it refreshes
  once and retries, then signs out.
- **TanStack Query** owns loading, error, retry and refetch-on-focus. Query keys always include the
  workspace id, so switching workspace can never show the other workspace's cached data (personal/business
  separation, HLD 6.2).
- **Uploads:** `expo-document-picker` (PDF, CSV) then a multipart upload with progress; the server
  answers `202` and the app polls the document status (or is told by push).
- **Ask SFG streaming:** answers stream from the local LLM. React Native's classic `fetch` cannot read a
  streamed body, so we use Expo's streaming `fetch` (`expo/fetch`) or Server-Sent Events. The backend
  chat endpoint should offer a streaming variant (SSE) for both web and mobile.

---

## 8. Offline behaviour

Offline mode is a **recommended deferral** in the HLD (section 11), and caching financial data at rest
would conflict with section 6. For release 1:
- The app needs a connection for everything except the lock screen and settings.
- A clear offline banner, friendly retry, and no half-finished uploads (an interrupted upload restarts).
- No local database (no SQLite/WatermelonDB) in release 1.

---

## 9. Sharing with the web app ([Open] Q17)

Web and mobile cannot share the Java `sfg-common` library, but they can share TypeScript.

| What | How |
|---|---|
| API types and client | Generated from the same OpenAPI document in both apps (same tool, same script) |
| Validation (zod schemas) | Initially duplicated where needed; move to a shared package once there are several |
| Design tokens (colours, spacing, fonts) | One Tailwind theme definition; NativeWind reads the same tokens |
| Disclaimer and compliance wording | One source of truth (e.g. "not a credit score", report limitations) |
| UI components | **Not shared.** Web uses DOM elements and mobile uses native views; sharing them adds complexity for little gain |

**Recommendation:** start by generating inside each app (no new repo, nothing to publish). When the
second or third shared item appears, create one small package, `@sfg/shared` (new repo `sfg-common-ts`,
published to GitHub Packages like sfg-common), holding the generated client, zod schemas, tokens and
wording. [Decision]

---

## 10. Quality: code style, testing, accessibility

- **Lint and format:** ESLint (Expo config) + Prettier; TypeScript `strict`; `npm run check` runs lint,
  type check and tests, and is what CI runs.
- **Unit and component tests:** Jest + React Native Testing Library for hooks, formatting (ZAR amounts,
  dates) and screens; API mocked with MSW. Focus on auth/session logic and workspace separation.
- **End-to-end:** Maestro flows for sign-in (against a test Keycloak user), workspace switch, upload a
  CSV, ask a question. Run on PRs to `main` on an Android emulator; iOS run before each release.
- **Accessibility:** labels on every control, dynamic font size respected, colour contrast from the
  shared tokens, screen reader check (VoiceOver/TalkBack) as part of the release checklist.
- **Internationalisation:** strings in `src/i18n` from day one (English only for the pilot, Q13), ZAR
  formatting via `Intl`.
- **Devices:** phones, portrait; iOS and Android minimums are the Expo SDK defaults. Tablets later. [Decision]

---

## 11. CI/CD and app store delivery

```mermaid
flowchart LR
  PR["Pull request"] --> CHK["GitHub Actions:<br/>lint, type check, Jest,<br/>npm audit, secret scan"]
  MAIN["Merge to main"] --> PREV["EAS Build 'preview'<br/>(staging, internal install)"]
  TAG["Tag v1.2.3"] --> PROD["EAS Build 'production'"] --> SUB["EAS Submit"]
  SUB --> TF["TestFlight (iOS)"]
  SUB --> GP["Google Play internal / closed testing"]
```

- **Why EAS Build:** iOS apps can only be built on macOS with Xcode. EAS Build gives us hosted macOS and
  Linux build machines and manages signing certificates and provisioning profiles, which are the hardest
  part for first-time mobile teams. Only source code and signing credentials go to Expo; no customer
  data. The free tier is enough to start; the alternative is GitHub Actions macOS runners with fastlane
  (more setup, no Expo dependency). [Decision]
- **Versioning:** semantic version for humans (`1.2.3`); build numbers auto-incremented by EAS.
- **Over-the-air (OTA) updates:** Expo can push JavaScript-only updates without a store release (EAS
  Update). Useful, but it is a code delivery channel for a financial app. Recommendation: use it for
  internal staging builds only; pilot builds go through the stores until we have signed updates and a
  release process. [Decision]
- **Store accounts (needed before the first TestFlight build):**
  - Apple Developer Program, about USD 99/year. An **organisation** account (needs a D-U-N-S number)
    shows the company as the seller and avoids personal names on the store.
  - Google Play Console, USD 25 once. Organisation accounts avoid the rule that new personal accounts
    must run a 12-tester, 14-day closed test before production.
  - Owner [Decision]: Finance Blueprint, with the dev team invited, so the apps stay with the client.
- **Pilot distribution:** TestFlight external testing (requires a short Apple beta review) and Google Play
  internal testing (up to 100 testers) or closed testing. Both fit the ~100-person pilot.
- **Store paperwork:** privacy policy URL, Apple privacy "nutrition label", Google Data Safety form, and a
  test account for app reviewers. Plan a week for the first review cycle.

---

## 12. Developer setup (on a Mac)

1. Node.js LTS, Watchman (`brew install watchman`).
2. Xcode (iOS simulator) and Android Studio (Android emulator, SDK, JDK 17).
3. `npm install`, then `npx expo run:ios` / `npx expo run:android` to build and install the dev build once.
4. `npx expo start` for daily work: edit code, the app reloads instantly.
5. Backend: the Android emulator reaches the Mac as `10.0.2.2`; a physical phone uses the Mac's or the
   server's LAN address (for example `http://192.168.1.220:8080`).

A first-time setup guide goes in the sfg-mobile README when the app is scaffolded.

---

## 13. Delivery steps

Aligned with HLD section 11. Each step is a PR to sfg-mobile.

| Step | Contents | Done when |
|---|---|---|
| **M0 Scaffold** | Expo app (TypeScript, Expo Router, NativeWind), lint/format/tests, variants in `app.config.ts`, CI on PRs, README | Dev build runs on iOS simulator and Android emulator; CI green |
| **M1 Ask SFG POC** | Chat screen against the existing `POST /api/v1/ai/chat` (same as the web `/chat` screen), no auth yet, dev variant only | Ask a question on a phone and get an answer from the local model |
| **M2 Auth** | Keycloak `sfg-mobile` client, PKCE login, secure storage, refresh, biometric lock, privacy overlay, sign out; backend accepts bearer tokens | Login with MFA works; app locks after idle |
| **M3 API client + workspaces** | OpenAPI generation, fetch wrapper, TanStack Query, workspace picker and switcher | Lists real workspaces; switching clears data |
| **M4 First store builds** | Store accounts, EAS Build/Submit, staging build to TestFlight and Play internal testing | Team installs from TestFlight and Play |
| **M5 Features** | Uploads, review/confirm, X-ray, streaming Ask SFG, goals, reports, notifications, settings (in the order the backend delivers them) | Feature parity with web for the pilot scope |
| **M6 Hardening** | MASVS self-check, screenshot protection, log redaction review, Maestro suite, accessibility pass, store paperwork | Ready for the independent pen test |

---

## 14. Open decisions

Each has a recommendation. Confirming the recommendations lets M0 to M2 start.

| # | Decision | Recommendation | Why |
|---|---|---|---|
| M1 (HLD Q7) | Expo or bare React Native | **Expo with development builds** | Official RN recommendation; config-driven native projects; cheap upgrades; no loss of native access |
| M2 | Navigation library | **Expo Router** | File-based like web routes, typed routes, deep links for the login redirect and notifications |
| M3 (HLD Q16) | REST or GraphQL for app reads | **REST first**, GraphQL later only if needed | One generated client for web and mobile; GraphQL can be added per screen |
| M4 (HLD Q17) | Where shared TS lives | **Generate in each app now**; create `sfg-common-ts` when 2-3 shared items exist | No extra repo or publishing until it pays off |
| M5 | Styling | **NativeWind** | Reuses Tailwind knowledge and tokens from sfg-frontend |
| M6 | Who builds the store apps | **EAS Build + EAS Submit** (free tier to start) | No CI Mac needed; handles signing; no customer data involved |
| M7 | OTA updates (EAS Update) | **Staging only**; pilot via store releases | Keeps code delivery for the financial app behind store review until a signed release process exists |
| M8 | Push delivery | **Backend sends directly to FCM/APNs** (native device tokens) | One fewer third party handling device tokens; Expo's push service is simpler if we prefer |
| M9 | Login redirect in production | **HTTPS Universal/App Link** on an SFG domain | Cannot be hijacked by another app; needs a domain we control |
| M10 | Certificate pinning | **Not for the pilot**; revisit with the pen tester | Pinning causes outages when certificates rotate; platform TLS + HTTPS-only is the baseline |
| M11 | Rooted/jailbroken devices | **Warn, don't block**, for the pilot | Avoids locking out pilot users; revisit for general release |
| M12 | Crash reporting | **Store built-ins only** (Xcode Organizer, Play Console) for the pilot | No new third-party processor before POPIA review; self-hosted Sentry/GlitchTip later if needed |
| M13 | Store account owner and app id | **Finance Blueprint organisation accounts**; id like `za.co.<company>.sfg` | The app belongs to the client; the id can never change after the first release |
| M14 | Screenshot blocking | **Sensitive screens only** (X-ray, review, reports, Ask SFG) | Protects figures without blocking harmless screens |
| M15 (HLD Q4) | Camera capture of documents | **Not in release 1**; file picker only | Photos need OCR, which is deferred; avoids a camera permission |
| M16 | Devices | **Phones, portrait**; Expo SDK minimum OS versions | Smaller test matrix for the pilot |

---

## Appendix: glossary

- **Expo SDK**: a versioned bundle of React Native plus Expo's libraries that are tested together.
- **Development build**: our own debug version of the app with our native config, which loads code from the dev server.
- **Prebuild / CNG**: generating the `ios/` and `android/` projects from `app.config.ts`.
- **EAS**: Expo Application Services (Build, Submit, Update), cloud services for building and shipping apps.
- **PKCE**: "Proof Key for Code Exchange", protects the login code so only the app that started login can use it.
- **Keychain / Keystore**: the operating system's protected storage for secrets on iOS / Android.
- **MASVS**: OWASP's Mobile Application Security Verification Standard.
- **TestFlight / Play internal testing**: the official ways to give pre-release builds to testers.
