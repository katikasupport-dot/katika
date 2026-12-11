# Backend API and real-time services

Backend responsibilities include accounts and sessions, age/KYC gates, server-authoritative Ludo and secure randomness, matchmaking, live/chat delivery, responsible-play limits, and wallet/ledger interfaces. The backend is the source of truth for game state and money.

Money-related operations must be idempotent and transactional, backed by an immutable double-entry ledger. Keep real-money processing disabled until legal approval and operational/audit gates are satisfied. Integrations for Mobile Money, SMS, and identity verification are provider decisions, not configured here.

This directory is a technology-neutral starting boundary; see `docs/architecture.md`.
