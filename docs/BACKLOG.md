# Backlog

Work planned for Quantex Estimator, highest priority first. Each item links to its design document. Nothing is built
until its plan is approved. Shipped work moves to `CHANGELOG.md`.

## Next release: highest priority

### Cloudflare Zero Trust sign-in (ZT-01 to ZT-14)

Replace usernames and passwords with Cloudflare Access: one-time PIN by email, independent MFA (passkey or security
key) and an exact-email allow-list. Roles, BL-06 Admin separation and the SPOE workflow are unchanged.

- Plan: [Plan: Cloudflare Zero Trust sign-in](https://claude.ai/artifact/MMcgTp1ak91PBtuNRB2XvT)
- Review and adoption conditions: [Review of the Cloudflare Access sign-in proposal](https://claude.ai/artifact/ECjeJwUp5mqpMxuJBbxpWF)

| ID    | Module                                   | Priority | Owner          | Status      |
| ----- | ---------------------------------------- | -------- | -------------- | ----------- |
| ZT-01 | Cloudflare Access and MFA setup          | 1        | Oliver         | Not started |
| ZT-02 | Close `workers.dev` and preview routes   | 1        | Claude         | Not started |
| ZT-03 | Access identity (JWT) verification       | 1        | Claude         | Not started |
| ZT-04 | Migration step 1 (additive) and emails   | 1        | Oliver, Claude | Not started |
| ZT-05 | Authorisation by verified email and sub  | 1        | Claude         | Not started |
| ZT-10 | Stricter CSRF Origin check               | 1        | Claude         | Not started |
| ZT-06 | Front end without passwords              | 2        | Claude         | Not started |
| ZT-07 | User admin by email                      | 2        | Claude         | Not started |
| ZT-08 | Staging rollout and sign-off             | 2        | Oliver, Claude | Not started |
| ZT-09 | Production cutover, password fallback    | 2        | Oliver         | Not started |
| ZT-11 | Audit log                                | 3        | Claude         | Not started |
| ZT-12 | Break-glass runbook and monitoring       | 3        | Oliver, Claude | Not started |
| ZT-13 | Migration step 2 (remove passwords)      | 3        | Claude         | Not started |
| ZT-14 | ADR 0002, README, CHANGELOG, leaver list | 3        | Claude         | Not started |

Conditions from the review that must hold before cutover: independent MFA on, exact-email allow-list,
`workers.dev` and preview URLs closed or behind Access, no `DEV_USER_EMAIL` fallback, two-step migration, stricter
CSRF Origin check, break-glass access.

## After that

### 2027 resource-based pricing (RB-04, steps 0 to 6)

Let each estimate switch between a blended daily rate and role rates from a rate card.

- Spec: [Spec: Blended vs resource-based rate switching](https://claude.ai/artifact/88bq7R3mDevo4G4UHZGbTq)
- Background: `docs/adr/0001-engineering-foundations.md`
- Its rate card migration moves from `0004` to `0005`, because Zero Trust takes `0004`.
