# Fig — Architecture

> Voice-first accounting. Speak a transaction, Fig understands it, confirms it, and records the
> ledger entry into a templated spreadsheet.
>
> Logo: cartoon fog. ☁️

This document is the working architecture for the Fig SaaS product. It lives in the `.github`
repo temporarily — once the `Tazwin-Ltd/Fig` repository exists, this doc (and the scaffold
below) moves there as `docs/ARCHITECTURE.md`.

---

## 1. Product flow

```
 ┌─────────┐   speech    ┌──────────────┐   text     ┌─────────────┐
 │  User    │ ──────────▶ │ Speech-to-   │ ─────────▶ │  LLM intent │
 │ (phone/  │             │ text (STT)   │            │  extraction │
 │  web)    │ ◀────────── │              │ ◀───────── │ + clarify   │
 └─────────┘  clarifying  └──────────────┘  questions └──────┬──────┘
                questions                                    │ structured
                                                             │ ledger entry
                                                      ┌──────▼──────┐
                                                      │  Fig API    │
                                                      │ (ASP.NET)   │
                                                      └──────┬──────┘
                                                             │
                                              ┌──────────────┴─────────────┐
                                              │ Ledger store (source of    │
                                              │ truth) + Excel projection  │
                                              └────────────────────────────┘
```

1. User taps the mic and says e.g. *"Paid £42.50 for fuel at Shell yesterday, business card."*
2. Speech is transcribed (streaming).
3. The transcript goes to a cloud LLM with a tool/JSON schema for a ledger entry. If anything
   is ambiguous (date, VAT treatment, which account), the model asks **one short clarifying
   question** at a time.
4. The user confirms the entry on screen (this confirmation step is non-negotiable — it's
   financial data).
5. The API writes the entry to the ledger and updates the user's templated spreadsheet.

## 2. Key architectural decisions

### 2.1 Frontend: one Expo codebase for iOS, Android and web

The concern raised — "same codebase across all platforms with React is difficult" — is real if
you run a separate React web app and a React Native app. The way to avoid maintaining two UI
codebases is **Expo + React Native + `react-native-web`**, with Expo Router as a universal
router:

- One codebase, three targets: iOS, Android, and a static/SSR web build.
- Native APIs we need (microphone, audio streaming) are first-class in Expo
  (`expo-audio` / `expo-speech-recognition`).
- EAS handles builds, signing and store submission, which removes most of the platform pain.

Trade-off: the web output is an "app-like" SPA, not a content site. That fits Fig — the
product *is* an app. If we later need a marketing site with SEO, that's a separate small
Next.js/Astro site; don't force the product app to serve both purposes.

**Decision:** single Expo universal app. No separate React web codebase.

### 2.2 Backend: ASP.NET Core on .NET 10 (agreed)

.NET 10 is LTS and a good fit. Concretely:

- **Minimal APIs** + `Results<T>` typed responses, OpenAPI generated from code.
- **EF Core + PostgreSQL** for the ledger store (or Azure SQL if we're all-in on Azure).
- **SignalR** for streaming the clarification dialogue and live transcript state to the client.
- Hosted on **Azure Container Apps** (scale-to-zero keeps early costs near nil).

### 2.3 The spreadsheet: projection, not database

The riskiest part of the pitch is using Excel as the system of record. Concurrent writes,
no audit trail, no schema enforcement, and a single corrupted file can lose a user's books.
For accounting software that's fatal.

**Decision: Fig's database is the source of truth; the spreadsheet is a generated view.**

- Ledger entries live in Postgres as proper double-entry rows (immutable, append-only, with
  an audit log — corrections are reversing entries, never edits).
- The "templated spreadsheet" the user sees is a **projection**: Fig renders/updates an
  `.xlsx` from the ledger.
- Two delivery modes, phased:
  1. **Fig-hosted workbook (MVP):** we generate the workbook server-side with
     **ClosedXML/OpenXML** and the user downloads/views it. Zero external dependencies.
  2. **User's own OneDrive workbook (v2):** via the **Microsoft Graph Excel API** we write
     into a workbook in the user's OneDrive/SharePoint, so it genuinely *is* "their
     spreadsheet, filled in by talking". Requires Microsoft account consent — which nudges
     the auth choice (below).

This keeps the magic UX ("my spreadsheet fills itself in") without betting the company's
data integrity on xlsx files.

### 2.4 Voice + AI pipeline

- **STT:** start with on-device speech recognition (`expo-speech-recognition` wraps the iOS/
  Android native recognisers — free, fast, offline-capable). Fall back/upgrade to a cloud STT
  (Azure Speech or Whisper) where device recognition is weak. Send *text* to our API, not
  audio, in the common case — cheaper and faster.
- **Intent extraction:** the Fig API (never the client) calls the LLM with a **tool/JSON
  schema** for `LedgerEntry` (date, amount, currency, counterparty, category/account, VAT
  treatment, memo, confidence per field). Low-confidence fields trigger the clarification
  loop.
- The API key stays server-side; the client only ever talks to Fig.
- Keep the model behind an `ILedgerEntryExtractor` interface so we can swap providers or
  models without touching the rest of the system, and capture every prompt/response (minus
  PII where possible) for evaluation.

### 2.5 Auth and tenancy

- **Microsoft Entra External ID** for customer identity. Reasoning: phase 2 (writing to the
  user's own OneDrive workbook) requires Microsoft Graph consent anyway, so one identity
  system covers both login and Graph access. (Auth0 is the fallback if Entra friction is too
  high.)
- Multi-tenant from day one: every row carries a `tenant_id`; enforced in EF Core global
  query filters. One user can belong to multiple businesses (accountants will want this).

### 2.6 Compliance notes (UK)

- Accounting data + voice recordings = personal data: GDPR applies (data residency in UK/EU
  Azure regions, retention policy for audio/transcripts — default to *not* storing raw audio).
- If Fig ever touches VAT returns, HMRC **Making Tax Digital** compatibility becomes a real
  feature/constraint — the append-only ledger design above is exactly what MTD wants.

## 3. Proposed `Fig` repository layout (monorepo)

```
Fig/
├── apps/
│   └── fig/                  # Expo universal app (iOS / Android / web)
│       ├── app/              # Expo Router routes
│       └── src/
├── packages/
│   ├── api-client/           # TS client generated from the API's OpenAPI spec
│   └── core/                 # shared types, currency/date helpers
├── server/
│   ├── Fig.Api/              # ASP.NET Core minimal API host
│   ├── Fig.Domain/           # ledger model, double-entry rules (no dependencies)
│   ├── Fig.Infrastructure/   # EF Core, Graph/Excel, LLM provider adapters
│   └── Fig.Api.Tests/
├── docs/
│   └── ARCHITECTURE.md       # this file
└── .github/workflows/        # CI: dotnet test, expo lint/typecheck, preview builds
```

## 4. Build order

| Phase | Deliverable |
|-------|-------------|
| 0 | Repo scaffold, CI, auth skeleton, deployed "hello" API + Expo app shell |
| 1 | **Typed** entry → LLM extraction → confirm screen → ledger DB → downloadable xlsx from template. (Prove the core loop before voice.) |
| 2 | Voice input via on-device STT, streaming clarification dialogue (SignalR) |
| 3 | Graph integration: write into the user's own OneDrive workbook |
| 4 | Polish: categories learning, recurring entries, accountant/multi-business view, billing (Stripe) |

Phase 1 deliberately ships without voice: if the extract→confirm→record loop isn't right with
typed text, voice only adds noise. Voice is then a thin input layer on a proven pipeline.

## 5. Open questions

1. **Target user:** sole traders / micro-businesses? That changes how opinionated the chart
   of accounts template should be.
2. **Single-entry or double-entry** presentation? (Store double-entry regardless; the
   question is what the user sees.)
3. **Pricing model** — per business, per seat, free tier limits on AI calls?
4. Confirm the logo brief: the product is **Fig** but the logo is a cartoon **fog** — assuming
   that's the joke/brand (fig… fog… cloud?), not a typo. Worth confirming before brand work.
