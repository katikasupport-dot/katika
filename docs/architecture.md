# Initial architecture and monorepo boundaries

This document translates the supplied product requirements into repository boundaries. It does not choose a framework, cloud provider, payment aggregator, or production topology; those decisions require engineering and legal review.

## Repository map

- `apps/web`: player and spectator web experience. It renders server-owned game state and must never decide dice, legal moves, winners, balances, or payouts.
- `apps/admin`: staff-only back office. Access is role-scoped; sensitive actions require authorization and auditable approval.
- `apps/api`: backend entry point for authenticated APIs and real-time connections. Organize server responsibilities around accounts/KYC, game sessions, wallet/ledger, and live/chat. These are logical boundaries, not a requirement to deploy separate microservices.
- `packages/contracts`: future shared request/response and real-time event contracts. Runtime validation and versioning should be agreed before clients depend on them.
- `docs`: product specification, architecture decisions, and operational/security documentation.

## Trust boundaries and invariants

1. Clients are untrusted presentation layers. Server validates every command and owns game rules, randomness, state transitions, and result determination.
2. Money movement uses an immutable double-entry ledger, integer XAF minor units (no floating-point arithmetic), idempotency keys, and atomic settlement/refund operations.
3. Every stake must be reserved before a game starts. Cancellation, draw, or indeterminate result refunds stakes; only completed eligible games incur commission.
4. Keep player funds separate from company funds. Do not enable real-money flows until local legal approval, provider readiness, independent fairness/security reviews, reconciliation, and end-to-end acceptance are complete.
5. KYC documents and personal data are sensitive: collect minimally, encrypt, limit access, define retention, and audit staff access/actions.
6. Live spectators receive delayed, non-secret state only. Do not send future dice, hidden cards, or other private player information.
7. Responsible-play limits, pause, self-exclusion, age and country eligibility must be enforced server-side, not only in UI.
8. Audit events for money, staff actions, game outcomes, and dispute decisions must be append-only and traceable.

## Phase boundaries

- MVP: accounts/KYC, Ludo 2/4, matchmaking/private games, server-authoritative game engine, wallet/escrow interfaces, spectator chat, rankings, limits, and back office. Payment integration remains gated by legal readiness.
- Phase 2: coins, gifts, hosts, leagues, tournaments, additional games, referrals.
- Phase 3: spectator pools/duels only after favorable legal advice and operational anti-collusion controls. No platform-set fixed odds.

## Engineering decisions to record before implementation

Choose runtime/frameworks, database and real-time state store, hosting/regions, mobile strategy, payment/SMS/KYC providers, retention policy, operational recovery targets, and concrete limit/commission/disconnection rules. Record decisions as ADRs in `docs/decisions/` when made. Never commit credentials; use environment-specific secret management.
