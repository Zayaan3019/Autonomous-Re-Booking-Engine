# ZKD Concierge — Technical Report

*Codebase analyzed: a Round 1 → Round 2 hybrid — design canon + written docs + Monte Carlo engine, a Next.js 16 web prototype, an Expo/React-Native Android prototype, a Temporal.io + OPA/Rego executable prototype, and three round-1 Vite/React demo sites.*

---

## 1. Project Summary

**ZKD Concierge** (Codestreet 2026 / American Express, Team ZKD — IIT Madras) is an autonomous travel-disruption concierge for Indian domestic aviation. It watches a card member's booked flights, predicts or detects an **IRROPS** (irregular operations) event, re-accommodates the member across an alternative flight + hotel + ground transfer, claims duty of care from the carrier, and stops safely when the risk is beyond acceptable. The reference scenario: **Priya** flies MAA→DEL→LHR for a London board meeting; at 06:12 the Chennai–Delhi leg is cancelled; the concierge re-plans the flight, re-timed Delhi hotel, and re-timed airport transfer in ~11 s, gated by real policy, and compensates (rolls back) every forward booking if any supplier fails.

The repository is a **documented design + prototype package**, not yet a living airline integration: no trained model, no live supplier calls, no real payment. The distinctive engineering content spans:

- **A design canon** — four `*_v2.0.md` agent specs (Supervisor/Negotiator, Flight Reshop, Hotel Re-accommodation, Ground Transfer), each a Part A (an LLM prompt that writes one section of a system-design doc) + Part B (the runtime LangGraph **node** prompt), with a byte-identical FROZEN ARCHITECTURAL FACTS block shared across all four.
- **Four written docs** — prediction model, data sources & APIs, action policy, infrastructure & cost.
- **A reproducible Monte Carlo** — `iropssim.py` → `iropssim-output.json`, 250,000 disruption cases, fixed seed, diff-green.
- **A working web prototype** — Next.js 16 / React 19 (`zkd-app`), 8 routes.
- **A working Android prototype** — Expo SDK 52 / React Native (`zkd-android`), 4 screens, real notifications.
- **A Temporal.io + Open Policy Agent prototype** (`amex-travel-disruption-concierge`) — a durable-execution **saga** with LIFO compensation, every booking gated through real Rego policy evaluated by a live OPA server, decision + compensation ledgers in SQLite, and a React dashboard.
- **Three round-1 demo sites** (`Code/` = `zkd-sites/`) — system design, success metrics, personas.

Running the numbers is deterministic: `python3 iropssim.py | diff - iropssim-output.json` is byte-empty today (verified this session), and the four canon hashes match (`122fbb15711c2a4a`).

---

## 2. Architecture

### The authority model — the load-bearing idea

The architecture separates **cognition from execution** and gates all execution through an external policy engine:

- **Layer A — LangGraph planning.** The four agents do *cognition only*: detect/classify, search, allocate, negotiate, choose, and emit a JSON "decision object". Layer A holds **zero execution / zero spend authority**; its MCP clients are read-only and have no network route to a mutating API.
- **Layer B — Temporal.io durable execution.** The only layer that can touch money and inventory, via a workflow that owns the compensation stack and forwards exactly what the planning layer proposed and the policy engine allowed.
- **Between them — the Control Plane: Open Policy Agent (OPA/Rego), default deny.** Nothing executes without an explicit `allow`. Every policy evaluation lands in a `decision_ledger` (SQLite) with its input, result, rule path, and timestamp; the dashboard's "why" chip renders that `rule_path` straight from the ledger — nothing on screen is hard-coded.

This composes into a **seven-phase lifecycle**: `WATCH → WARM → ASK → WAIT → ACT → VERIFY → CLAIM`. The central safety claim is the **THINK gate**: *nothing irreversible happens left of WAIT*; ACT is the irreversibility boundary.

```
push feed → risk scorer (P ≥ 0.25) → LangGraph planning (ZERO spend)
          → OPA allow ? → Temporal saga (reserveVAN → bookFlight → bookHotel → bookGround)
          → suppliers / vPayment / FCM        (from docs/04 infra diagram)
```

Two implementations of the execution layer exist in the repo:

1. **Spec-level (design only)** — the seven-phase lifecycle, three clocks, hold gate, portfolio levers, per-route coordinator, LIFO, idempotency invariant (documented in the four v2.0 specs + `architecture.md`).
2. **Prototype-level (running)** — the Temporal/OPA prototype in `amex-travel-disruption-concierge/` which actually *executes* a saga in a local dev environment with mocked suppliers.

### The Temporal prototype saga

A single deterministic workflow (`worker/workflows.ts`) runs the recovery as a guarded forward saga with pre-registered compensations:

| | Forward activity | Compensation |
|---|---|---|
| A1 | `reserveVAN` — single-use Amex virtual account number | C1 `releaseVAN` |
| A2 | `bookFlight` — rebook MAA→DEL + protect DEL→LHR, one PNR | C2 `voidFlight` |
| A3 | `bookHotel` — Delhi hotel funded by duty of care | C3 `cancelHotel` |
| A4 | `bookGround` — airport transfer | C4 `cancelGround` |

Each compensation is registered **before** its forward activity executes; on failure the stack unwinds **LIFO** (C4→C3→C2→C1). Compensations are idempotent, keyed on a persisted `compensation_ledger` table so replaying a rollback cannot double-cancel or double-refund. Activity IDs (A1–A4 / C4–C1) are deliberately bare so the unwind is legible in Temporal Web.

### Policy: real Rego, enforced at runtime

`policy/rebook.rego` is a `default deny` gate: a booking is allowed only if the action has a supplier offer, TTL > 30 s, permitted cabin, non-blocked carrier, and within the fare-delta cap. Denials carry machine-readable **denial reasons** (`missing_supplier_offer`, `offer_expired`, `cabin_not_permitted`, `carrier_blocked`, `fare_delta_exceeds_cap`). `policy/dutyofcare.rego` encodes DGCA CAR Section 3 Series M Part IV entitlements (meals ≥ 2 h, hotel+transfer ≥ 6 h **and** overnight, alt-flight/refund ≥ 6 h) and the cancellation compensation slab (₹5,000 / ₹7,500 / ₹10,000 by block time, or the booked fare, whichever is less), with `force_majeure` removing cash but never care. There is deliberately **no allow/deny logic in TypeScript** anywhere; the client module (`src/opa.ts`) only carries inputs to the OPA server and results back.

---

## 3. Technical Depth / Domain Complexity

### Monte Carlo: `iropssim.py` (359 LOC) — the numbers everyone quotes

An **event-level, not passenger-level** model of IROPS re-accommodation — an design choice justified in the docstring: displaced passengers on one cancelled flight compete for the *same finite pool* of alternative seats, so independent per-user draws would model away the very thing being measured. Key features:

- **Declared parameter set** (`PARAMS` dict), each with a one-line rationale: load factors (0.87 normal / 0.92 systemic), systemic event probability 0.35, route thickness (`trunk` 8–14 alts @1.5 h, `medium` 4–8 @3 h, `thin` 1–3 @7 h), airline auto-rebook consumption (0.45–0.70 reactive vs 0.25–0.50 if predicted), cross-carrier access (0.60–0.80), our share of displaced (0.02–0.06 — deliberately realistic), prediction lead 0.55, hard constraint 0.30, irreducible complexity 0.04.
- **Modelled architecture**: per-alternative empty-seat inventory is built with systemic scarcity (0.25–0.55 × seats), time-of-attack weighting (earlier flights ~1.25× take-rate), then a greedy earliest-first allocation across OUR members only.
- **Outputs** (`run()`): outcome distribution across four buckets (A same-day + constraint held, B same-day compromised, C next-day duty-of-care, D escalated), `same_day_seat_pct`, `closed_without_human_pct`, median & P90 delay (hours).
- **Breadth vs allocation decomposition** (`decomposition_breadth_vs_allocation`) — the most professional part. It isolates the effect of "search more alternatives" (breadth) from "allocate within what we see" (allocation) by running the model at share → 0.001 where self-contention is impossible by construction, then attributing the remainder. Result: breadth alone ≈ **+26.31 points**; allocation scales with our share.
- **Sensitivity sweep** (`sensitivity`) — runs 120k-case runs per lever with (`MAX_ALTS`, `ACCESS_OVERRIDE`, `SHARE_OVERRIDE`, parameter toggles) and returns a **`delta_same_day`** table.
- **Seed stability** (`ci`) — 12×40 k reps for both headline metrics reporting mean/stdev/min/max.

Headline result (current fixed seed): same-day 65.48% (isolated 81.22% / systemic 38.15%), closed-without-human 93.12% (which the code itself flags is the `p_intrinsically_complex` assumption restated, not a model finding), median delay 6.0 h, P90 10.5 h.

### The risk model (`zkd-app/lib/risk.ts`) and its production plan

- **Prototype**: transparent **weighted sum** — five features × weights summing to 100: weather 34, aircraft rotation 26, airport congestion 18, route history 14, time-of-day 8. Each factor is a `[0,1]` score embedded in the UI as an equation "bar". Bands: <25 low, 25–55 mid, 55–79 high, ≥80 pre-authorise (in `how-it-works`).
- **Production design** (docs/01): gradient-boosted trees (LightGBM/XGBoost, 400–800 trees, depth 6–8, CPU batch every 10 min), mandatory **isotonic calibration** with time-based validation (never random split), and metrics PR-AUC/Brier for recall@2h/6h/24h lead. Cold-start plan: Phase 0 heuristic from DGCA cause splits → Phase 1 supervised after ≥ 5k labelled events → Phase 2 shadow+PR-AUC promotion. **A false positive costs an API call; a false negative costs 42 seconds. Nothing irreversible.**

### The dispute-aware execution flow (Temporal prototype)

`worker/activities.ts` — every side effect. `workflows.ts` — sequence + compensation stack only. Highlights: `gateOffers()` runs **every** candidate through the Rego gate and returns denials-as-data (they are what escalation is cited); `rankOptions()` is a pure deterministic scorer (arrival delay −4/h, fare −3/₹10k, onward buffer +2 capped at 8h); `assessDutyOfCare()` builds a DGCA packet *entirely from the Rego output* — no amounts computed in TypeScript; `describeFailure()` walks Temporal's ApplicationFailure cause chain to recover the original `CarrierUnavailableError`.

### The consent gate, in code

The web (`app/recovery/[id]/page.tsx`) and Android prototypes implement the 90-second **WAIT window** as a live state machine: `deciding → waiting → (approve|browse|handover) → acting → booked/handed`. Silence semantics differ by consent tier (`lib/recovery.ts`): **autopilot** (silence proceeds), **ask-me-first free recovery** (silence books anyway — no spend to consent to), **ask-me-first that costs money** (silence *stops*, holds remain). Opening options pauses the clock — *intervention holds the countdown*. Rejected alternatives are permanently excluded and that exclusion is modeled as a **policy input** (the `rejected[]` list in `WorldProvider`), not a preference a planner may ignore. Pre-authorisation (≥ 80% risk) is conditional-and-specific: if any part of the pre-approved plan has vanished, the app does **not** substitute silently — it falls back to asking.

### Other non-trivial logic worth reporting

- `ZKD Website/serve.js`: zero-dependency static multi-site host with **SPA fallback** (extension-less routes → index.html), a **decode-then-normalise** path-traversal defense (`decodeURIComponent` → `path.posix.normalize`) that blocks `..%2f` escapes, root-containment check with a load-bearing trailing separator, and immutable caching for hashed assets.
- `Code/deploy.config.js`: dual-mode base/hash-router selection (BrowserRouter locally vs **HashRouter under GitHub Pages** because Pages serves only the root 404 page and can't disambiguate three sub-apps), plus Vercel multi-domain sibling-link resolution.
- Supplier mocks (`mocks/suppliers.ts`): deterministic FNV-1a-hash booking-ref generator (no `Math.random`, no raw clock), a static `FORCE_FAILURE=bookGround` switch that throws a **non-retryable** `ApplicationFailure` so the workflow must roll back rather than retry.
- `src/clock.ts` (virtual clock): latency is advanced by the full simulated value even under `--fast`, so ledger timestamps are identical between a real-time and fast run — making captured dashboards byte-identical to a live run.

---

## 4. Data Engineering & Security

- **Determinism is treated as a data-security property.** "Now" is frozen at `2026-08-25T06:12:00+05:30`; every supplier response replays a recorded fixture; booking references are hashes of idempotency keys. Capture artifacts (`artifact/dashboard.png`, `push.png`, `temporal-trace.png`) and static snapshots (`web/public/api/state.json`+`push.json`) are therefore byte-reproducible.
- **No secrets shipped.** The web/Android/frontends are fixture-driven; the prototype's only credentials are local dev servers; the README flags that the temporary dev servers bind `0.0.0.0` and must never run on conference/public Wi-Fi.
- **Payment safety model**: a single-use Amex **virtual account number** (vPayment) locked to amount+merchants+date; the overspend guarantee is the VAN itself, not a policy rule. `payment` is mocked behind a contract test.
- **Data minimization, stated in the profile screen**: masked passport/card data, `never` list (never store CVV or full card number, never share passport except with the operating airline, never hold reusable payment credentials).
- **Compliance in-scope** (docs): DPDP Act 2023, DGCA duty-of-care (tier `deck` pending primary text re-retrieval), RBI AFA mapping of the 90 s window, PCI-DSS scoped out by not storing PAN.

---

## 5. Feature Set

### Web prototype — `zkd-app` (Next.js 16, React 19, 8 routes)
- `/flights` — flight list with live risk scoring (5 factor bars + banded "chance of cancellation"), pre-auth banner above 80%, auto-triggered disruption banner that pushes you into recovery.
- `/flights/[id]` — per-flight detail with cancellation risk breakdown.
- `/prepare/[id]` — the early ask: show the *conditional and specific* re-accommodation plan, "authorise if it cancels" vs "ask me at the time" (consent with hours to spare).
- `/recovery/[id]` — the centerpiece: animated timeline (WARM 42 s already-done → DECIDE ~1 s → 90 s WAIT → ACT ~11 s), the three-action consent gate, live options overrides that reject + lock out, post-booking "before → after" diff + cost table.
- `/profile`, `/settings` (autopilot vs ask-me-first + "what never changes"), `/history`, `/how-it-works` (band explainer, honest limitations).
- Cross-page state (`WorldProvider`) syncs `consent`, `preAuth`, `rejected[]`, `settled` to `localStorage` so deep links survive reloads.

### Android prototype — `zkd-android` (Expo SDK 52 / RN 0.76, 16 modules)
- 4 screens: Flights, Flight detail, Recovery, Profile.
- Real **local notifications** (`src/notify.ts`): a dedicated MAX-importance "disruptions" channel with vibration/lock-screen, a DEFAULT "updates" channel, and an action category that maps to the three in-window actions (Book it now / Other options / I'll handle it); tap-to-recovery deep link.
- Release APK bundled with the JS preloaded (no dev server needed).

### Temporal + OPA prototype (working executable)
- A deterministic success saga and an **induced-failure rollback** demo (`FORCE_FAILURE=bookGround`), both driven by a single `npm run demo`.
- OPA policy server launched as a subprocess (`src/procs.ts` dual-stack port probe), Temporal dev server with local History DB, ledger API (`scripts/api-server.ts`), a React dashboard that renders `rule_path`-backed "why" chips, and a push-notification frame payload (`/api/push`).
- `scripts/run-demo.ts`, `capture.ts`, `capture-trace.ts` produce the three 2×-density artifacts; `data/ledger.db` is wiped between runs.

### Round-1 demo sites — `Code/` = `zkd-sites/`
Three Vite/React apps (ports) sharing a token/CSS package: **design** (architecture, scalability-with-arithmetic, feasibility ratings), **metrics** (the Monte Carlo visuals with proof registry + sensitivity), **personas** (4 member scenarios across the consent spectrum). Every figure carries a VERIFIED/CALC/SIM/ASSUMED badge that links to a `/proof/:id` derivation page. `packages/shared/data/proofs.js` is the single source of truth for every number.

---

## 6. Platform Scope

| Program | Stack | Runs today |
|---|---|---|
| `/zkd-app` | Next.js 16 · React 19 · TypeScript | `npm run dev` → :5176 |
| `/zkd-android` | Expo SDK 52 · RN 0.74 · native-stack + expo-notifications | `npm run android` / APK |
| `amex-travel-disruption-concierge` | Temporal.io · OPA · Node 22/24 `node:sqlite` · React | `npm run demo` (needs `temporal` + `opa` on PATH) |
| `iropssim.py` | Python 3, stdlib only | `python3 iropssim.py | diff - iropssim-output.json` |
| `Code/` + `ZKD Website/` | Vite · React · Mermaid/flowchart | `npm run dev` or `node serve.js` (ports 5173/5174/5175) |

The feature is CPU-only: the designed risk model is a CPU GBDT; the entire live-path recovery is **~11 s at the event** of which ≈ **0.6 s is allocation & negotiation** and the rest is supplier API wait-time. **No GPU on the critical path** — the README's headline claim, argued in `docs/04-infrastructure-and-cost.md`.

---

## 7. Quantifiable Metrics

| Metric | Value |
|---|---|
| First-party source files (excl. built, nodes_modules, docs) | **165** |
| Code LOC (TS/TSX/JS/JSX/Python/CSS/Rego, excl. spec markdown) | **~19,959** |
| — of which: `/zkd-app` | 22 files · ~2,757 LOC |
| — `/zkd-android` | 15 files · ~2,616 LOC |
| — `amex-travel-disruption-concierge` | 25 files · ~3,933 LOC |
| — `iropssim.py` + output | 360 LOC Python + 8 KB JSON |
| — Round-1 sites source (`Code/` = `zkd-sites/`) | ~2,912 / ~2,905 LOC (duplicate trees, 28 shared) |
| Agent spec design docs | 4 × `v2.0.md` (≈ 62–65 KB each, canon byte-identical) + 4 × superseded `v1.0.md` |
| Monte Carlo case volume | **250,000** (2.5 lakh) disruption cases, seed `20260726` |
| Outcome split (headline) | A 52.61% · B 12.87% · C 27.64% · D 6.88% |
| Same-day seat | 65.48% blended · 81.22% isolated · 38.15% systemic |
| Sensitivity spread | breadth-1-only −37.85 pts · single-carrier −25.43 · share 2% vs 25% +11.39/−35.95 |
| Latency budget | ~11 s the live path (WARM already done); ~1 ms policy gate; 90 s member window |
| API call collapse (coordinator) | **≈ 300 → 102** per 100 members (−66%) |
| Pre-authorisation threshold | ≥ 80% |
| Policy tests | OPA `25` tests (reobook + dutyofcare) |

---

## 8. Known Limitations (stated in the docs and code)

- **No trained risk model** — prototype is a transparent weighted sum; no accuracy claimed.
- **No live supplier integration** — Duffel/LiteAPI sandboxes are the intended proving ground; the prototype calls nothing and replays fixtures.
- **Payment is mocked** behind an Amex vPayment contract test.
- **API failure is not modelled** — rate limits, timeouts, circuit breakers are called out as the biggest production gap; modelled only via the induced-failure saga.
- **Diversions and turn-backs out of scope.**
- **Android is a subset of the web app** — no pre-auth/consent settings screen (the imperfections).
- **DGCA duty-of-care thresholds carry `deck` tier** until primary CAR text is re-retrieved.

---

## 9. Resume-Bullet-Ready Takeaways

- Architected a two-layer autonomous agent (LLM planning → OPA-gated code) with a **default-deny policy control plane** — every booking decision is written to a decision ledger and the UI renders the `rule_path` / denial reason rather than hard-coded copy.
- Built a **Temporal.io durable-execution saga** for airline rebooking, hotel, and transfer, with **pre-registered LIFO compensation** (reserveVAN→void, bookFlight→void, bookHotel→cancel, bookGround→cancel) and *idempotent-by-key* compensations demonstrated against an induced non-retryable `CarrierUnavailableError`.
- Wrote a **real Rego (OPA) policy layer** encoding DGCA CAR Section 3, Series M, Part IV duty-of-care (2 h/6 h thresholds, ₹5k/7.5k/10k slab-or-fare cash compensation, force-majeure non-payment) + a fare/cabin/access gate with explicit denial reasons.
- Authored a **250,000-case event-level Monte Carlo** (`iropssim.py`) that isolates the "search breadth vs allocation" levers, publishes a sensitivity sweep with `delta_same_day`, and is byte-reproducible under a fixed seed.
- Engineered the **consent-as-policy UX**: a 90-second quiet WAIT window whose silence semantics differ by consent tier, member-rejected offers enforced as immutable exclusions, and conditional-and-specific pre-authorisation at ≥ 80%.
- Shipped two working prototypes — a Next.js web app (8 routes) and an Expo/RN Android app with real MAX-importance notification channels + action buttons — driven by a single `buildWorld(now)` world model that derives every screen from one timestamp.
- Predicted the risk as **CPU-only gradient-boosted trees with mandatory isotonic calibration**, showing a **~11 s** live recovery where ~0.6 s is planning and the rest is `.awaiting` supplier APIs — no GPU in the critical path.