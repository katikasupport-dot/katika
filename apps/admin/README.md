# Staff back office

Restricted web app for user support, KYC review, finance/escrow monitoring, disputes, moderation, fraud/compliance alerts, analytics, configuration, audit logs, and role/access administration.

Every action must be authorized server-side and audited. Sensitive actions (for example high-value withdrawals or commission changes) require the specified second approval. Do not expose this app or its data to player sessions.

Implementation framework and package scripts are intentionally undecided; see `docs/architecture.md`.
