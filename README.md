## Hi, I'm Ye Win Tay Za

Backend and Android engineer, based in Kuala Lumpur. I build ride-hailing systems end to end: the Kotlin apps that drivers, customers and operations staff use every day, and the self-hosted Node.js / PostgreSQL platform behind them—from realtime dispatch to wallets, GPS meter integrity and cross-company federation. Before that, eight years in enterprise IT (24/7 NOC, then sole IT for a 70-user company), which is where I learned to run production carefully.

### What I've built

**[Taxi Platform Showcase](https://github.com/ywtzdev/taxi-platform)** — public architecture, product tours, engineering case studies and curated reliability patterns for two ride-hailing products live in Yangon (production source code is private; guided walkthroughs available on request).

- **[Call Me Taxi](https://github.com/ywtzdev/taxi-platform/blob/main/apps/callme.md)** ([Google Play](https://play.google.com/store/apps/details?id=com.christayza.pickuptaxi) · [Case Study](https://github.com/ywtzdev/taxi-platform/tree/main/case-studies/callme)): about 1,000 drivers (16,100+ orders, 18,200+ trips). Replaced its hosted BaaS with a self-hosted Node.js 22 and PostgreSQL 16 + PostGIS backend that runs its own realtime layer and durable job queue.
  - A new order reaches the last of ~1,090 drivers in **1.0–1.2 s** (was 4.3 s).
  - Worst-case burst test ran 200 live drivers and 100 concurrent flows with **0 server errors**; every simultaneous accept has exactly one winner.
  - Staged deploys back up PostgreSQL first and roll back with zero leftover files; off-site backups are verified via isolated ephemeral PostGIS restore drills (**0 errors** in 7–15 s) paired with an offline `age`-encrypted DR vault.
- **[Mingalarpar Taxi](https://github.com/ywtzdev/taxi-platform/blob/main/apps/mingalarpar.md)** ([Google Play](https://play.google.com/store/apps/details?id=com.chris.mingalarpar) · [Case Study](https://github.com/ywtzdev/taxi-platform/tree/main/case-studies/mingalarpar)): sister product on the same platform (10,000+ orders, **85** shared backend modules enforced byte-identical), with EV/Standard vehicle classes, independent scheduled/regular dispatch lanes, an SOS emergency channel, coin rewards and race-safe 3-minute auto-freeze.
  - Runs on its own isolated VPS, PostgreSQL database and Firebase project so an incident at one company cannot touch the other.
  - Connected to Call Me via HMAC-signed cross-company order federation (**912/912** transfers and **334/334** settled commissions verified with **0** discrepancies).
  - Protected against Yangon GPS jamming/spoofing via self-hosted OpenRouteService road-gap bridging, persistent backoff retries, shadow-mode isolation and Device Meter Evidence V2.
  - **846** Android unit tests (`:core` 134, Call Me 374, Mingalarpar 338; **0** Release Lint errors) with shared `:core` Keystore-only revocable session storage (zero plaintext login proofs) plus **422+** PostgreSQL backend tests.

**[pg-lease-queue](https://github.com/ywtzdev/pg-lease-queue)** — the platform's job-queue design, published as a standalone MIT library: a durable queue in PostgreSQL with `FOR UPDATE SKIP LOCKED` claims, per-attempt lease tokens and `LISTEN/NOTIFY` wake-up, tested on PostgreSQL 13 and 16.

### Tools I use

Node.js · Fastify · PostgreSQL / PostGIS · OpenRouteService · WebSocket · Docker · Caddy (mTLS) · Kotlin · Jetpack Compose · Coroutines · Firebase Cloud Messaging

### How I work

Measure before fixing. Keep the server in charge of time, money and identity. Test on real phones, not only in CI.

[Portfolio](https://www.cloudbytz.io) · [LinkedIn](https://www.linkedin.com/in/yewintayza/)
