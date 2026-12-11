# Player and spectator web app

Web client scope: registration/profile flows, public live feed, Ludo game presentation, matchmaking/private-game entry, spectator chat, rankings, wallet views, and responsible-play settings as requirements are implemented.

The client is not authoritative. It must not generate dice, validate final game outcomes, calculate authoritative balances, or settle stakes. Backend API, accessibility, French/English localization, mobile-network resilience, and low-end device performance are required considerations.

Implementation framework and package scripts are intentionally undecided; see `docs/architecture.md`.
