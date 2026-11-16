## Hi, I'm Ye Win Tay Za

Android and backend engineer. I build ride-hailing systems end to end: the Kotlin apps that drivers and
customers use every day, and the backend behind them, from realtime dispatch to the wallet.

### What I've built

**[Call Me Taxi](https://github.com/ywtzdev/callme-taxi-showcase)**: a ride-hailing platform live in Yangon with about 1,000 drivers.
I replaced its hosted backend with **callme-core**, a Node.js and PostgreSQL backend with its own realtime layer and job queue, on one 4-core server.
- A new order reaches the last of ~1,090 drivers in **1.0 s** (was 4.3 s)
- 200 active drivers in the load test with **0 server errors**; every simultaneous accept has exactly one winner
- Deploys back up the database first and roll back on their own

**[Mingalarpar Taxi](https://github.com/ywtzdev/mingalarpar-taxi-showcase)**: a sister product on the same platform, with vehicle classes, an SOS channel, coin rewards and automatic order recovery.
- A 42-step end-to-end check of everything a customer can do, from sign-up to SOS
- Same platform code, its own server and database: one product's incident can't touch the other

### Tools I use

Kotlin · Jetpack Compose · Coroutines · Node.js · Fastify · PostgreSQL / PostGIS · WebSocket · Docker · Caddy · Firebase Cloud Messaging

### How I work

Measure before fixing. Keep the server in charge of time, money and identity. Test on real phones, not only in CI.

[LinkedIn](https://www.linkedin.com/in/yewintayza/)
