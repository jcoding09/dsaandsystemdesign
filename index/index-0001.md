## Real-World System Design Case Studies

### Scaling & Databases
* **[Discord's Database Migrations](https://discord.com)** — How Discord migrated from MongoDB to Cassandra and eventually to ScyllaDB to store trillions of messages.
* **[Figma's Postgres Scaling](https://figma.com)** — How Figma horizontally partitioned and sharded its Postgres stack to handle 100x growth.
* **[WhatsApp's Tiny Team at Huge Scale](https://wired.com)** — How WhatsApp used Erlang and FreeBSD to support 900 million users with only 50 engineers.
* **[Jeff Dean's Latency Numbers](https://github.com)** — Essential back-of-the-envelope latency numbers every programmer should know for system design estimation.

### Architecture & Infrastructure
* **[Shopify's Modular Monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity)** — Why Shopify chose to build a well-structured modular monolith instead of breaking into microservices.
* **[Stripe's API Design](https://stripe.com/blog/api-versioning)** — How Stripe designs backwards-compatible, developer-friendly APIs with seamless versioning.
* **[Zerodha's Boring Tech Stack](https://zerodha.tech/blog/scaling-with-common-sense/)** — How India's largest stockbroker scales to millions of users using simple, proven, and "boring" technologies.
* **[37signals Leaving the Cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0)** — DHH's breakdown of why Basecamp and HEY migrated off AWS/GCP back to on-premise hardware to save millions.

### Reliability & Operations
* **[Netflix's Chaos Engineering](https://netflixtechblog.com/all?topic=chaos-engineering)** — How Netflix intentionally injects failures into production using tools like Chaos Monkey to build resilient systems.
* **[Google's SRE Book](https://sre.google/sre-book/table-of-contents/)** — The foundational free online guide on Site Reliability Engineering, SLOs, error budgets, and automating operations.
* **[Cloudflare's Postmortems](https://blog.cloudflare.com/tag/post-mortem/)** — Transparent, deep-dive engineering analyses of major internet outages and how Cloudflare prevents them from recurring.
