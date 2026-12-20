## Hi, I'm Ye Win Tay Za

Backend and Android engineer, based in Kuala Lumpur. I build ride-hailing systems end to end: the Kotlin apps that drivers and customers use every day, and the Node.js / PostgreSQL backend behind them, from realtime dispatch to the wallet. Before that, eight years in enterprise IT (24/7 NOC, then sole IT for a 70-user company), which is where I learned to run production carefully.

### What I've built

**[Taxi Platform](https://github.com/ywtzdev/taxi-platform)**: source for two ride-hailing products live in Yangon. It has Kotlin/Compose Android apps with a shared core module, and a self-hosted Node.js + PostgreSQL/PostGIS backend for each company.

- **[Call Me Taxi](https://github.com/ywtzdev/taxi-platform/tree/main/case-studies/callme)**: about 1,000 drivers (16,100+ orders, 18,200+ trips). I replaced its hosted backend with a Node.js and PostgreSQL backend that has its own realtime layer and job queue.
  - A new order reaches the last of ~1,090 drivers in **1.0 s** (was 4.3 s).
  - The load test ran 200 active drivers with **0 server errors**. Every simultaneous accept has exactly one winner.
  - Deploys back up the database first and roll back on their own; daily off-site backups are verified with isolated ephemeral PostGIS restore drills (**0 errors** in 7–15 s) plus an offline `age`-encrypted DR secrets vault.
- **[Mingalarpar Taxi](https://github.com/ywtzdev/taxi-platform/tree/main/case-studies/mingalarpar)**: a sister product on the same platform (10,000+ orders, 72 shared backend modules), with vehicle classes, independent scheduled/regular dispatch lanes, cross-company order federation (regular & scheduled), an SOS channel, coin rewards and automatic order recovery.
  - Its own server and database, so one product's incident can't touch the other.
  - 788 Android unit tests (`:core` 96, Call Me 367, Mingalarpar 325) plus PostgreSQL 16 backend integration suites.

**[pg-lease-queue](https://github.com/ywtzdev/pg-lease-queue)**: the platform's job-queue design, published as a small open-source library. It is a durable queue in PostgreSQL with `SKIP LOCKED` claims, per-attempt lease tokens and `NOTIFY` wake-up, tested on Postgres 13 and 16.

### Tools I use

Node.js · Fastify · PostgreSQL / PostGIS · WebSocket · Docker · Caddy · Kotlin · Jetpack Compose · Coroutines · Firebase Cloud Messaging

### How I work

Measure before fixing. Keep the server in charge of time, money and identity. Test on real phones, not only in CI.

[Portfolio](https://www.cloudbytz.io) · [LinkedIn](https://www.linkedin.com/in/yewintayza/)
