# Katika

Katika is a social multiplayer games platform focused first on server-authoritative Ludo, responsible play, and a trustworthy player experience in Cameroon.

> **Launch gate:** real-money payments remain disabled until legal advice, required approvals, and the security/equity audits described in the cahier des charges are complete.

## Monorepo

```text
apps/
  web/       Player and spectator web experience
  admin/     Restricted operations and back-office web application
  api/       Backend API and real-time platform services
packages/
  contracts/ Shared API/event contracts (planned)
docs/
  cahier-des-charges.md  Product requirements provided for Katika
  architecture.md        Initial system boundaries and security constraints
```

The repository is intentionally technology-neutral at this stage: the requirements document leaves framework and infrastructure choices to the engineering team. Each application directory contains its scope and implementation constraints. No payment provider, production credentials, or real-money behavior is configured here.

## Product phases

1. **MVP:** accounts and KYC, responsible-play controls, Ludo for 2/4 players, matchmaking, server-authoritative gameplay, escrow and wallet flows (only after legal approval), spectator chat, rankings, and basic back office.
2. **Coins and gifts:** internal currency, gifts, hosts, leagues, tournaments, and additional games.
3. **Spectator betting:** only after favorable legal advice and operational anti-collusion controls.

See [the full cahier des charges](docs/cahier-des-charges.md) and [architecture notes](docs/architecture.md).
