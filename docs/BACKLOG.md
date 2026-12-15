# Quantex Estimator — Backlog

Last updated: 15/12/2026

## Next release — highest priority

| ID    | Item                                                                                                               | Type     | Status                      | Owner  | Target Date  |
| ----- | ------------------------------------------------------------------------------------------------------------------ | -------- | --------------------------- | ------ | ------------ |
| BL-20 | Cloudflare Zero Trust sign-in — Cloudflare Access with one-time PIN and independent MFA replaces username/password | Security | Planned — awaiting approval | Oliver | Next release |

See **BL-20** below for the modules (ZT-01 to ZT-14), the conditions it must meet and what to tackle first.

## Operational backlog

| ID    | Item                                                                                                                                             | Type        | Status                     | Owner  | Target Date          |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- | -------------------------- | ------ | -------------------- |
| BL-01 | Clearer error message when a user signs in with a deactivated account                                                                            | Enhancement | Done — deployed 27/11/2026 | Oliver | 26/11/2026           |
| BL-02 | Move User Management into its own page (`UsersView.jsx`) with an Admin-only sidebar link                                                         | Enhancement | Done — deployed 27/11/2026 | Oliver | 27/11/2026           |
| BL-03 | Rate-limit `/api/auth/login` to stop password guessing                                                                                           | Security    | Done — deployed 27/11/2026 | Oliver | Before wider rollout |
| BL-04 | Decide whether editing a "Pending SPOE Check" estimate should revert it to Draft                                                                 | Decision    | Done — deployed 27/11/2026 | Oliver | 26/11/2026           |
| BL-05 | Remove `server.js` and unused server dependencies (`express`, `helmet`, `cors`, `cookie-parser`, `jsonwebtoken`, `bcryptjs`)                     | Tech debt   | Done — deployed 27/11/2026 | Oliver | 26/11/2026           |
| BL-06 | Remove estimation functionality from the Admin role: Admin is for administrator tasks only                                                       | Enhancement | Done — deployed 27/11/2026 | Oliver | 27/11/2026           |
| BL-19 | Sign in by unique username; one email may hold one account per role (separate Admin and Manager accounts for one person)                         | Enhancement | Done — deployed 27/11/2026 | Oliver | 27/11/2026           |
| BL-17 | Show grand total at Standard Rate vs. the estimate's Applied Rate, with the £/% variance, when a Manager reduces the rate for commercial reasons | Enhancement | Backlog                    | Oliver | TBC                  |
| BL-18 | Rate Discount Report — monthly/annual £ tracking of standard-vs-applied rate variance across Approved estimates, with a by-client breakdown      | Enhancement | Backlog                    | Oliver | TBC                  |

**27/11/2026 deployed:** All of the work below (BL-01, 02, 03, 04, 05, 06, 19) is live as Worker version `7b3d7edc-84fe-4948-be09-d265ac401fde`, deployed from local branch `ops-backlog` (5 commits on `ceaa541`). D1 migration 0003 ran successfully, with a backup taken first. Oliver now has separate Admin and Manager accounts. Smoke tests passed.

**26/11/2026 build:** BL-01, BL-03, BL-04 and BL-05 are built on branch `ops-backlog-bl01-03-05` (3 commits on top of `ceaa541`; the third adds the BL-04 follow-up rules for Approved estimates and approval). Pushing from Claude was blocked by GitHub access, so they were handed over as a patch file to apply with `git am`. Status moves to Done once deployed.

**27/11/2026 build:** BL-02 and BL-06 were added as a 4th commit on the same branch (`quantex-bl02-bl06.patch` applies on top of the first three; `quantex-ops-all.patch` contains all four).

**27/11/2026 (later):** BL-19 (usernames) was added as a 5th commit: `quantex-bl19-usernames.patch` goes on top of the first four, and `quantex-ops-all.patch` was regenerated with all five. **It needs DB migration 0003 run before or with the deploy.**

## Feature roadmap (from competitive analysis, 25/11/2026)

Ordered by recommended priority — see `claude/quantex-competitive-analysis.md` for the full
gap analysis. The **Priority** column preserves the intended build order even if this table
gets re-sorted; lower number = do sooner. BL-17 isn't part of the original competitive-analysis
roadmap, but sits with it logically (it's a pricing/financials item) — its non-integer priority
reflects that it was slotted in afterwards, not re-sequenced into the original set. BL-18 is
slotted in immediately after BL-17 for the same reason, and because it depends on BL-17's
calculation being in place first.

| ID    | Priority | Item                                                                                                                      | Type        | Size         | Status  | Owner  | Target Date         |
| ----- | -------- | ------------------------------------------------------------------------------------------------------------------------- | ----------- | ------------ | ------- | ------ | ------------------- |
| BL-07 | 1        | Project Templates — clone an existing estimate or a starter template                                                      | Feature     | Small        | Backlog | Oliver | Phase 1             |
| BL-08 | 2        | In-Scope / Out-of-Scope fields on an estimate, printed on the Word export                                                 | Feature     | Small        | Backlog | Oliver | Phase 1             |
| BL-17 | 2.5      | Standard vs. Applied Rate variance — see detail below                                                                     | Enhancement | Small        | Backlog | Oliver | Quick win, any time |
| BL-18 | 2.6      | Rate Discount Report (Monthly/Annual, by client) — see detail below                                                       | Enhancement | Medium       | Backlog | Oliver | After BL-17         |
| BL-09 | 3        | Dual-View Financials — separate internal cost rate from client billable rate, margin visible to Managers only             | Feature     | Medium       | Backlog | Oliver | Phase 1             |
| BL-10 | 4        | Role-Based Rate Cards — replace the single global daily rate with per-role rates (Junior Dev, Senior PM, Architect, etc.) | Feature     | Medium–Large | Backlog | Oliver | Phase 2             |
| BL-11 | 5        | Assemblies ("Recipes") — bundle catalogue items into one pick-list entry that auto-populates several sub-lines            | Feature     | Medium       | Backlog | Oliver | Phase 1             |
| BL-12 | 6        | Revision history / audit trail — record who changed what and when on an estimate                                          | Feature     | Medium       | Backlog | Oliver | Phase 2             |
| BL-13 | 7        | Estimated vs. Actuals feedback loop (needs a time-tracking/actuals source, e.g. ClickUp or Jira)                          | Feature     | Large        | Backlog | Oliver | Phase 3             |
| BL-14 | 8        | Interactive client quotes — client toggles optional add-ons in a live view, total updates dynamically                     | Feature     | Large        | Backlog | Oliver | Phase 3             |
| BL-15 | 9        | Quote-to-Project conversion — turn an Approved estimate into a live project/task list without re-keying                   | Feature     | Large        | Backlog | Oliver | Phase 3             |
| BL-16 | 9        | AI Scope Assist — parse a raw brief/SOW to suggest matching catalogue items, pricing anchored to the rate card            | Feature     | Large        | Backlog | Oliver | Phase 3             |

**Recommended sequencing:** Phase 1 (BL-07, BL-08, BL-09, BL-11) → Phase 2 (BL-10, BL-12) →
Phase 3 (BL-13, BL-14, BL-15, BL-16). Phase 1 items are low-risk, build on data Quantex already
stores, and set up Phase 2's rate cards and audit trail as natural next steps. Phase 3 depends on
integrations (actuals source, AI parsing) not yet wired up, so building it before Phase 1–2 land
would likely mean redoing it. **BL-17 and BL-18 don't depend on any of the phased items** — BL-17
uses only the per-estimate rate and the system default rate, both of which already exist, and
BL-18 only needs BL-17's calculation to snapshot — so both can be picked up whenever convenient,
independent of the phase sequence.

**Cross-reference:** BL-06 (Admin role scope, operational backlog) and BL-09 (Dual-View
Financials) both touch permissions — worth picking up together if either is scheduled. BL-17 and
BL-09 both touch rate display on the estimate; once BL-09 lands, BL-17's variance panel could be
extended to also show the margin impact of the discount, not just the revenue impact — not a
dependency, just a natural follow-on. BL-18 depends on BL-17 landing first (it aggregates and
snapshots the same comparison BL-17 calculates live on a single estimate).

## BL-20 — Cloudflare Zero Trust sign-in

**Priority:** Highest — next release (decided by Oliver, 15/12/2026).

**Status:** Planned, awaiting approval. No code written yet.

**Plan:** [Plan: Cloudflare Zero Trust sign-in](https://claude.ai/artifact/MMcgTp1ak91PBtuNRB2XvT) (overview, STRIDE threat model, modules and acceptance criteria). Builds on the [review of the Cloudflare Access sign-in proposal](https://claude.ai/artifact/ECjeJwUp5mqpMxuJBbxpWF).

**Proposed behaviour:** Users sign in through Cloudflare Access: they type their work email, enter a one-time PIN sent by email and confirm with a passkey or security key (Access independent MFA). Quantex stops storing passwords. The Worker verifies the Access JWT on every request and maps the verified email to the user's roles. Roles, BL-06 Admin separation and the SPOE workflow are unchanged.

**Conditions that must hold before cutover**

1. Independent MFA is on (check it is available on the Zero Trust plan first).
2. The Access policy lists exact email addresses, never a whole domain or "Everyone".
3. `workers.dev` and preview URLs are closed or behind Access.
4. No `DEV_USER_EMAIL` fallback in production code.
5. The migration runs in two steps: additive first, password columns removed a release later.
6. Stricter CSRF check: non-GET API calls with a missing or foreign `Origin` are rejected.
7. A break-glass identity and runbook exist.

**Modules**

| ID    | Module                                    | Priority | Owner          | Status      |
| ----- | ----------------------------------------- | -------- | -------------- | ----------- |
| ZT-01 | Cloudflare Access and MFA setup           | 1        | Oliver         | Not started |
| ZT-02 | Close `workers.dev` and preview routes    | 1        | Claude         | Not started |
| ZT-03 | Access identity (JWT) verification        | 1        | Claude         | Not started |
| ZT-04 | Migration step 1 (additive) and email fix | 1        | Oliver, Claude | Not started |
| ZT-05 | Authorisation by verified email and `sub` | 1        | Claude         | Not started |
| ZT-10 | Stricter CSRF Origin check                | 1        | Claude         | Not started |
| ZT-06 | Front end without passwords               | 2        | Claude         | Not started |
| ZT-07 | User admin by email                       | 2        | Claude         | Not started |
| ZT-08 | Staging rollout and sign-off              | 2        | Oliver, Claude | Not started |
| ZT-09 | Production cutover, password fallback     | 2        | Oliver         | Not started |
| ZT-11 | Audit log                                 | 3        | Claude         | Not started |
| ZT-12 | Break-glass runbook and monitoring        | 3        | Oliver, Claude | Not started |
| ZT-13 | Migration step 2 (remove passwords)       | 3        | Claude         | Not started |
| ZT-14 | ADR 0002, README, CHANGELOG, leaver list  | 3        | Claude         | Not started |

**Tackle first (in parallel):** ZT-01 (confirm independent MFA is on the plan, then set up the staging Access app), ZT-04a (read-only email pre-checks on live and fixing every user's address), and ZT-03 as the first code module. ZT-10 is the second code module.

**Cross-reference:** ZT-13 retires BL-03's login rate limiting and BL-19's usernames once passwords are gone. ZT-11's audit log covers sign-ins, role switches, user changes and approvals, and is a natural base for BL-12's estimate revision history. The 2027 resource-based pricing work (BL-10) moves its rate card migration from `0004` to `0005`, because BL-20 takes `0004`.

**Open decisions:** production hostname (prod runs only on `workers.dev` today: keep it behind Worker-level Access, or add a custom domain), and the release number (2.0.0 suggested, because every user's sign-in changes).

## BL-01 — Deactivated account sign-in message

**Status:** Deployed 27/11/2026. All 5 acceptance criteria were tested against a mocked D1: correct password → 403 with the new message; wrong password or unknown email → generic 401; no session or cookie issued; response times matched (~20 ms each once warm).

**Current behaviour:** A deactivated user who enters the correct password sees the generic "Invalid email or password." They can't tell whether they mistyped or their access was removed.

**Proposed behaviour:** If the email exists, the password is correct **and** the account is deactivated, show:

> "Your account has been deactivated. Please contact your Quantex administrator."

**Acceptance criteria**

1. A deactivated user who enters the **correct** password sees the deactivated message.
2. A deactivated user who enters a **wrong** password still sees "Invalid email or password."
3. An unknown email still sees "Invalid email or password."
4. No session cookie is issued to a deactivated user.
5. Response time is the same for all three cases (no timing difference).

**Design note (security):** Show the deactivated message only after the password has been verified. Otherwise anyone could type any email address and find out which ones belong to deactivated accounts (user enumeration).

**Implementation:** `worker/index.js`, `login()`: split the combined `if (!row || !ok || !row.is_active)` check so that `row && ok && !row.is_active` returns 403 with the new message. `LoginView` already displays the server's error text, so no frontend change is needed.

**Size:** Small (a few lines in the Worker, plus a retest).

## BL-03 — Login rate limiting

**Status:** Deployed 27/11/2026. Tested: 5 bad attempts on one email → 6th gets 429 (from any IP); 10 attempts from one IP across different emails → 11th gets 429; `Retry-After: 60` is set. A `wrangler deploy --dry-run` confirms both bindings.

**Approach:** Cloudflare's **Workers Rate Limiting binding**, not a dashboard WAF rule. It lives in `wrangler.toml`, so it's version-controlled and works on `workers.dev` as well as a custom domain. (Dashboard WAF rules only apply to a zone/custom domain.)

| Limit                                                                           | Key                            | Threshold | Stops                               |
| ------------------------------------------------------------------------------- | ------------------------------ | --------- | ----------------------------------- |
| `LOGIN_IP_LIMITER`                                                              | Client IP (`CF-Connecting-IP`) | 10 / 60 s | One machine trying many accounts    |
| `LOGIN_USER_LIMITER` (was `LOGIN_EMAIL_LIMITER`; keyed by username since BL-19) | Username                       | 5 / 60 s  | A distributed attack on one account |

- Both are checked **before** any password hashing, so blocked requests cost almost no CPU.
- Blocked response: `429 "Too many sign-in attempts. Please wait a minute and try again."` + `Retry-After: 60`. `LoginView` shows the server's message as-is.
- If the bindings are missing (e.g. `vite dev`), login still works without limits.

**Known limitations (accepted):**

- Limits are per Cloudflare location and approximate (eventually consistent), so they throttle guessing rather than give an exact global cap. A strict global limit would need a Durable Object, which isn't justified for an internal tool.
- The per-email limit means an attacker could lock a real user out for up to a minute by spamming their email. That's acceptable at this scale.

**Optional extra:** Once Quantex sits on a custom domain, a dashboard WAF rate-limiting rule on `/api/auth/login` can be added as an outer layer.

## BL-04 — Editing a "Pending SPOE Check" estimate (decision)

**Decision (Oliver, 26/11/2026):** Once an estimate is submitted for SPOE check, **any change to its items reverts it to Draft, not just a change to the totals.** Part of the SPOE review is checking that every relevant pick-list item has been selected (e.g. a pen test hasn't been missed out). Adding or removing a £0 item, or swapping items at the same total, must therefore count as a change.

**Status:** Deployed 27/11/2026. 7 server-side scenarios tested.

**Rule as built**

- **Counts as a change** (reverts to Draft): daily rate, buffer %, Admin & Project constants, Service Menu items, API Service Menu items, T&M sections/lines, including additions, removals, quantity/days/price edits and £0 items.
- **Doesn't count:** header fields (project name, Jira ref, project date, owner). Renaming an estimate doesn't change what was reviewed. Retyping the same value (`"2"` vs `2`) also doesn't count.
- **Approval is locked to the submitted version:** if a Manager tries to approve content that differs from what was submitted (e.g. the Estimator edited it after the Manager opened it), the server returns `409 "This estimate has changed since it was submitted for SPOE check. Reload it and review again."`
- **UI:** an amber banner warns "Items changed since the SPOE check was requested. Saving will revert this estimate to Draft." The Approve button refuses locally if items changed, and a refused approval is undone on screen.

**Implementation:** new `shared/estimateContent.js` (`contentFingerprint()`), imported by both `worker/index.js` (`upsertEstimate()`, which enforces the rule) and `src/App.jsx` (which warns first), so the two can't drift apart. No DB migration is needed.

**Follow-up decisions (Oliver, 26/11/2026), built in a third commit:**

- **Approved estimates revert to Draft if any item changes, or the total changes.** It uses the same fingerprint as Pending, so header-only edits keep the approval. Approved estimates that already exist are unaffected until someone edits their items.
- **Approval requires an SPOE request.** A Manager can only approve an estimate whose saved status is "Pending SPOE Check". Approving a Draft, or saving a new estimate straight as Approved, returns `409 "An SPOE check must be requested before this estimate can be approved."` In the UI, the Approve button was already shown only when Pending, and nothing else in the frontend sets Approved.
- Tests: 6 more scenarios pass (13 in total for the workflow rules).

## BL-05 — Remove Express server

**Status:** Deployed 27/11/2026. Deleted `server.js` and the `start` script, removed `express`, `helmet`, `cors`, `cookie-parser`, `jsonwebtoken` and `bcryptjs`, and regenerated `package-lock.json` (~1,000 lines smaller). `npm run build` and the wrangler dry-run both pass. `scripts/create-admin.mjs` uses `node:crypto` only, so it's unaffected.

**Note:** `README.md` is out of date (it still describes LocalStorage persistence and a simulated role switcher). A README refresh would be a worthwhile small item.

## BL-06 — Admin role limited to administrator tasks (with BL-02)

**Decisions (Oliver, 27/11/2026):**

1. **Read access:** none. Admin can't list, open, create, edit, delete or approve estimates, and sees no Reports data.
2. **Daily rate:** Manager only. The Pricing & Rates card is hidden in Admin view.
3. **Landing page:** Admin goes straight to User Management (the new BL-02 page).
4. **View-as switch:** kept as a preview only. An Admin can see the Estimator and Manager screens, but they're empty because the server returns no estimate data, and every estimate action is refused. They're labelled "Preview only".
5. **Dual roles:** separate accounts. The first attempt failed because `users.email` was unique, which is what led to **BL-19** (usernames). After BL-19, the Admin account can create a Manager account with the same email straight after deploying, so there's no lock-out risk.

**Status:** Deployed 27/11/2026. 11 server-side role tests pass, covering all 5 acceptance criteria. The Admin home, sidebar and Estimator preview were also checked in a headless browser against a mocked API: no estimate requests were made and there were no console errors.

**As built:**

- `worker/index.js`: `isManagerLevel` was replaced by `isManager` (Manager only) and `isAdmin`. Admin gets 403 on every `/api/estimates` route. `/api/settings` PUT and approval are Manager-only. Admin keeps `/api/users`, change-password and `/api/settings` GET (the app needs it to start up; it's just the rate number).
- Frontend: new `src/UsersView.jsx` (BL-02). `App.jsx` sends Admins to the Users page after sign-in, never requests estimates for an Admin, and routes estimate screens back to Users in Admin view. `Sidebar.jsx` shows User Management for Admins and hides estimate navigation in Admin view. `SettingsView.jsx` no longer holds User Management. `DashboardView.jsx` shows the "Preview only" badge.

**Current behaviour:** The roles are cumulative (Estimator < Manager < Admin). An Admin can do everything a Manager can: create, edit and delete estimates, approve SPOE and change the daily rate. They can also manage users.

**Proposed behaviour:** Admin becomes a separate administration role, not a step above Manager. It keeps only administrator tasks:

- Manage users (add, change role, reset password, deactivate, reactivate)
- Change their own password (My Account)
- Any future admin-only settings

Admin can **no longer**:

- Create, edit, delete or save estimates
- Request or approve an SPOE check
- See the dashboard or estimate editor as a working user

**To decide before build**

1. **Read access:** Should Admin be able to _view_ estimates and reports (for support or audit), or see none at all?
2. **Daily rate:** Is the default daily rate a Manager business setting (recommended) or an Admin setting?
3. **Admin landing page:** After sign-in, an Admin goes straight to User Management, not the estimates dashboard.
4. **"View as" switch:** This currently lets an Admin preview Estimator and Manager screens. Once Admin is restricted, it either goes, or stays as a view-only preview with the server still blocking estimate actions. Day-to-day testing of each role would then use separate test accounts.
5. **Can one person hold both?** Users have a single role today. If someone needs to administer _and_ estimate (e.g. Oliver), they'll need two accounts: an Admin account and a Manager or Estimator account. Separate accounts are simpler and give a cleaner audit trail.

**Acceptance criteria**

1. The server rejects estimate create, update, delete and approve requests from an Admin with 403, not just the UI hiding the buttons.
2. Admins can still manage users and change their own password.
3. Admins don't see estimate-related navigation (New Estimate, Dashboard estimate list, Reports unless read access is agreed).
4. Existing Manager and Estimator permissions are unchanged.
5. There's always at least one active Admin (existing safeguard retained).

**Implementation:** `worker/index.js`: replace the cumulative `isManagerLevel` check (Manager **or** Admin) with explicit per-role permissions, and add an Admin block on the `/api/estimates` routes (plus `/api/settings` PUT if the daily rate is a Manager setting). In the frontend: update `isManagerLevel` in `src/api.js`, role-aware navigation in `Sidebar.jsx`, the default view for Admin in `App.jsx`, and the View-as switch in `DashboardView.jsx`. Pairs naturally with **BL-02** (Users as its own page, which becomes the Admin home).

**Size:** Medium.

**Dependency (resolved):** BL-19 let the Admin account create a same-email Manager account after deploying, which was done on 27/11/2026.

## BL-19 — Usernames; one account per role per email

**Problem (raised 27/11/2026):** BL-06 needs one person (e.g. Oliver) to hold separate Admin and Manager accounts so no single account combines user administration with estimating and approving. `users.email` was `UNIQUE`, so a second account with the same email was impossible.

**Decision (Oliver):** allow several accounts per email, and sign in with a **unique username** instead.

**Rules as built**

- Usernames are unique and case-insensitive (stored lowercase): 3–64 characters, using letters, digits and `. _ - @`. A username can't be changed after creation, which keeps the audit trail clean.
- **One account per role per email.** Admin + Manager under the same email is fine, but two Manager accounts under the same email are refused (`409 "This email already has a Manager account."`). This also applies when an account's role is changed.
- Existing accounts keep **username = their email**, so nobody's sign-in changes. The sign-in page says so under the Username field.
- The login rate limit is now per username (`LOGIN_USER_LIMITER`, still 5 per minute) plus per IP (10 per minute). Error messages say "Invalid username or password."
- For a smooth rollout, the Worker still accepts the old `{ email }` login body from any cached old frontend.

**Changes:** `migrations/0003_usernames.sql` (rebuilds `users` without `UNIQUE(email)`, adding unique indexes on `username` and `(email, role)`), `worker/index.js`, `src/LoginView.jsx`, `src/AccountViews.jsx` (Username field and column), Sidebar and Dashboard header (show username and role), `scripts/create-admin.mjs` (optional username argument) and `schema.sql` (updated to the final shape).

**Status:** Deployed 27/11/2026. The migration was tested on a copy of the current schema: all rows, password hashes, active flags and sessions survive, and both unique rules hold. There are 14 end-to-end tests against real SQLite, covering Admin creating a same-email Manager, duplicate and invalid usernames, role-change clashes, the new Manager signing in, and the toxic-combination checks.

**Deploy order:** (1) `npx wrangler d1 export quantex-db --remote --output=./backup-before-0003.sql`; (2) `npx wrangler d1 execute quantex-db --remote --file=./migrations/0003_usernames.sql`; (3) build and deploy; (4) sign in as Admin and create your Manager account (same email, a new username).

## BL-17 — Standard vs. Applied Rate variance

**Current behaviour:** Each estimate has its own `globalDailyRate`, initially populated from the system default (Settings → Pricing & Rates) but freely editable per estimate. If a Manager lowers it for a commercial reason (e.g. a strategic client, a volume deal), nothing on the estimate shows what that decision actually cost — there's no visible comparison back to the standard rate.

**Proposed behaviour:** Whenever an estimate's `globalDailyRate` differs from the current system default rate, show a clear comparison, e.g.:

> Grand Total (Standard Rate: £1,267/day): **£58,420**
> Grand Total (Applied Rate: £1,000/day): **£46,110**
> Variance: **−£12,310 (−21.1%)**

**Acceptance criteria**

1. If the estimate's `globalDailyRate` equals the current system default, no variance panel is shown (nothing to compare — avoids clutter on the common case).
2. If it differs, show both grand totals and the £ and % variance, recalculated live as the rate or any line item changes.
3. The comparison re-runs the _same_ totals formula already used for the real total (constants + standard items + API items + T&M, with buffer applied), just substituting the standard rate for the comparison pass — it must never diverge from or duplicate the existing calculation logic in the `Estimator`'s totals `useMemo`.
4. Doesn't require a cost rate or margin concept (that's BL-09) — this is about rate-discount transparency, not cost/margin accounting.
5. Visible at minimum to Manager/Admin; confirm with product owner whether Estimators should see it too (see open question below).

**Open questions (confirm before build)**

1. **Is the per-estimate rate field currently role-gated?** The Settings page's system default rate is Manager-only, but the per-estimate "Standard Daily Rate" field on the Estimator screen appears editable without a role check today. If a rate reduction is meant to be a deliberate commercial decision, should changing it below the system default require Manager approval (e.g. folding into the SPOE check), rather than being freely editable by an Estimator?
2. **Export visibility:** should this variance ever appear on the client-facing Word export, or stay strictly internal (recommended: internal only)?
3. **Reporting roll-up:** total variance/discount given now has a dedicated reporting item — see **BL-18**, which aggregates this panel's comparison by month/year (and by client) across Approved estimates.

**Implementation sketch:** No new database fields needed — uses the existing per-estimate `globalDailyRate` and the existing system default (`appSettings.dailyRate`, already fetched in `App.jsx`). Pass the system default down to the `Estimator` as a prop; add a derived `totalsAtStandardRate` alongside the existing `totals` `useMemo`, re-running the same formula with the standard rate substituted; render the comparison panel in the Summary tab next to the existing Grand Total.

**Size:** Small. Independent of BL-09/BL-10 — can be built any time.

## BL-18 — Rate Discount Report (Monthly/Annual, by client)

**Current behaviour:** `ReportsView` (in `src/LoginView.jsx`) filters by a flat date range (`filterType`: 30days/90days/ytd/custom) and includes an "Approved Estimates Report" section, but there's no period-grouped breakdown, no per-client grouping, and no concept of rate discount at all — BL-17 shows the standard-vs-applied comparison on a single estimate, but nothing rolls it up over time or by client.

**Proposed behaviour:** A new report section, grouped by **month or year** (user-selectable) and broken down **by client/project**, showing how much has been discounted in £ by applying a reduced rate instead of the standard rate, across all Approved estimates in that period — so Oliver can track total discount given over time, and see which clients are driving most of the discounting, not just the aggregate figure.

**Acceptance criteria**

1. A Monthly/Annual grouping toggle for this report, independent of (or replacing, for this section) the existing flat date-range filter.
2. Within each period, a breakdown **by client** (using the estimate's existing project/client field), not just a single aggregate row per period.
3. For each period × client combination, show: count of Approved estimates with a non-zero rate variance, total Grand Total at Standard Rate, total Grand Total at Applied Rate, total £ variance, and % variance. A period-level total row rolls up all clients for that period.
4. Only **Approved** estimates count — a Draft estimate's variance isn't a realised discount yet, and an estimate that reverted to Draft (per the auto-revert rule) shouldn't be counted until re-approved.
5. Figures reflect the rate that was actually approved at the time, not today's system default rate recalculated retrospectively — see the dependency below.
6. Exportable to CSV, consistent with `ReportsView`'s existing export pattern (period, client, and totals as columns, so it pivots cleanly in Excel).
7. Visible to Manager/Admin only, same gating as the existing Approved Estimates Report section.

**Key design dependency:** An accurate historical report needs to **snapshot** "Grand Total at Standard Rate" at the moment of approval, not recalculate it live against today's system default — because the system-wide default rate can itself change over time, and comparing a 2025 approval against 2026's default rate would misstate what was actually discounted at the time. This extends the existing approval-snapshot pattern already used for `approvedGrandTotal`/`approvedBy`/`approvedAt` with one new field, e.g. `approvedStandardRateGrandTotal`, captured in the same `upsertEstimate()` approval branch in `worker/index.js` where `approvedGrandTotal` is currently set.

**Implementation sketch:**

- `worker/index.js`: add an `approved_standard_rate_total` column (migration required), populated alongside `approvedGrandTotal` whenever a **new** approval is recorded — reusing BL-17's `totalsAtStandardRate` calculation at the moment of approval, not recalculated later.
- `src/LoginView.jsx` (`ReportsView`): new section grouping Approved estimates first by month/year of `approvedAt`, then by the estimate's existing client/project field, summing `approvedStandardRateGrandTotal − approvedGrandTotal` per group, with the same table/CSV pattern as the existing Approved Estimates Report.
- Depends on BL-17 being built first, since this report snapshots and aggregates the same comparison BL-17 calculates live on a single estimate.

**Size:** Medium (DB migration + Worker change to capture the snapshot, new grouped-and-filtered report UI, CSV export).

**Dependency:** Build after or alongside BL-17 — without BL-17's standard-rate calculation in place, there's nothing to snapshot.

## BL-07 — Project Templates

**Proposed behaviour:** Let a user clone an existing estimate (its sections, constants, buffer, rate structure) as a starting point for a new one, or pick from a small set of curated starter templates (e.g. "Standard Client Onboarding", "API Integration Only").

**Acceptance criteria**

1. "Save as Template" on an estimate stores a copy, stripped of client-specific fields (project name, Jira ref, owner, status), as a reusable template.
2. "New from Template" on the dashboard lists available templates and creates a new Draft estimate pre-filled from the chosen one.
3. Editing a template doesn't affect estimates already created from it.
4. Only Managers (or above) can create/delete templates; any Estimator can use one.

**Implementation sketch:** Reuses the existing estimate data shape in D1. Likely a `templates` table (or an `is_template` flag on `estimates`) plus two new Worker routes and a small picker UI on the dashboard's "Create New Estimate" flow.

**Size:** Small.

## BL-08 — In-Scope / Out-of-Scope fields

**Proposed behaviour:** Add free-text (or structured bullet) fields for assumptions and exclusions, attached to the estimate as a whole (or per T&M section, if that proves more useful in practice). Printed on the Word export alongside the pricing breakdown.

**Acceptance criteria**

1. Estimator can add/edit In-Scope and Out-of-Scope text on any Draft estimate.
2. **Per BL-04 (decided 26/11/2026):** add these fields to `CONTENT_FIELDS` in `shared/estimateContent.js`, so a scope change on a Pending or Approved estimate reverts it to Draft. Scope is part of what the SPOE check reviews.
3. Both fields appear in the Word export in a clearly labelled section.
4. Empty fields don't produce an awkward blank section in the export.

**Size:** Small.

## BL-09 — Dual-View Financials

**Proposed behaviour:** Each rate (daily rate, or later each role-based rate from BL-10) gets two values: an internal cost rate and a client billable rate. Estimators and the client-facing export only ever see the billable rate and resulting totals. Managers get an additional view showing cost, gross margin £ and margin %.

**Acceptance criteria**

1. Cost rate is stored but never rendered to an Estimator-role session, in the UI or in any API response they receive.
2. Managers see a margin summary (cost, margin £, margin %) on the estimate, hidden from Estimators.
3. Client-facing exports (Word/CSV) never include cost or margin figures.
4. Existing estimates default sensibly (e.g. cost = billable, margin = 0%) so nothing breaks on rollout.

**Implementation sketch:** Extend the rate model (currently a single `globalDailyRate`) to carry both values; gate the margin view in `SettingsView`/`Estimator` on `isManagerLevel`; filter cost/margin fields out of API responses for Estimator-role requests, not just the UI (same principle as the server-side permission checks already in place).

**Size:** Medium. Natural pairing with BL-06 and BL-10.

## BL-10 — Role-Based Rate Cards

**Proposed behaviour:** Replace the single `globalDailyRate` with a rate card: a set of named roles (e.g. Junior Dev, Senior Dev, PM, Architect), each with a day rate (and, once BL-09 lands, a cost rate too). T&M line items and Constants select a role instead of using one global rate.

**Acceptance criteria**

1. Admin/Manager can maintain a rate card (add/edit/retire roles and rates) in Settings.
2. Existing estimates keep working unchanged (their stored `globalDailyRate` becomes a per-item override or a "Legacy/Standard" role).
3. New T&M/Constants line items can pick a role, and the line total uses that role's rate.
4. Totals calculation (`useMemo` in `Estimator`) correctly sums across mixed roles.

**Size:** Medium–Large — touches the core calculation engine and data model. Do after BL-09.

## BL-11 — Assemblies ("Recipes")

**Proposed behaviour:** Let a Manager/Admin define a bundle of existing catalogue items (Standard Service, API Service, or T&M line templates) under one pick-list name. Selecting the assembly on an estimate adds all its sub-lines at once, still editable individually afterwards.

**Acceptance criteria**

1. An assembly can be created from a named set of existing catalogue items.
2. Adding an assembly to an estimate inserts all its sub-lines, correctly categorised (Service Menu / API Service Menu / T&M section).
3. Removing or editing a sub-line afterwards doesn't affect the assembly definition.
4. Assemblies appear as a distinct, clearly labelled option in the item picker.

**Implementation sketch:** A new `assemblies` table mapping to existing catalogue item IDs/quantities; a picker UI addition; no change needed to the totals engine since it still operates on individual line items.

**Size:** Medium.

## BL-12 — Revision history / audit trail

**Proposed behaviour:** Record a log of changes to an estimate — who, when, and a summary of what changed (status transitions, total changes, key field edits) — beyond the current single `lastModified` timestamp.

**Acceptance criteria**

1. Every save appends an entry: user, timestamp, and at minimum the status before/after and grand total before/after.
2. A "History" view on the estimate shows the log in order.
3. The automatic reversions to Draft (Approved or Pending SPOE Check → Draft on an item or total change, per BL-04) are each captured as a logged event, not a silent change.
4. History is read-only and can't be edited or deleted by any role except via the standard D1 admin tooling.

**Size:** Medium. Pairs naturally with BL-10 (rate card changes should also be logged) if built together.

## BL-13 — Estimated vs. Actuals feedback loop

**Proposed behaviour:** Compare an estimate's original line-item effort/cost against actual time/cost logged during delivery, to refine future defaults.

**Blocked on:** a connected actuals source. Quantex has no time-tracking integration today; this would need a ClickUp or Jira connector (both already used elsewhere at FirstBaseIT, per existing delivery tooling) before this is buildable.

**Size:** Large. Phase 3 — revisit once BL-09/BL-10 give clean cost data to compare against.

## BL-14 — Interactive client quotes

**Proposed behaviour:** A shareable client-facing view of an Approved estimate where optional add-on line items can be toggled on/off, with the total updating live.

**Open question:** Quantex's current workflow is internal-approval-first (SPOE Check → Manager approval), not client-self-serve. This feature implies a different commercial motion — worth confirming it's wanted before scoping further.

**Size:** Large. Phase 3.

## BL-15 — Quote-to-Project conversion

**Proposed behaviour:** Turn an Approved estimate directly into a live project schedule/task list/budget baseline without re-keying data.

**Blocked on:** a target system to convert into (e.g. ClickUp, per existing FirstBaseIT tooling) and an agreed mapping from estimate line items to tasks.

**Size:** Large. Phase 3.

## BL-16 — AI Scope Assist

**Proposed behaviour:** Parse a raw brief or statement of work and suggest matching catalogue items (including BL-11 assemblies), with pricing anchored strictly to the existing rate card — never inventing prices.

**Blocked on:** a catalogue mature enough to match against (benefits from BL-07/BL-11 landing first) and a document-parsing pipeline.

**Size:** Large. Phase 3 — last item, highest dependency on everything else above.
