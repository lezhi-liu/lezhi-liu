# Lezhi Liu

CS & Mathematics at NYU, graduating May 2027.

I build the backend side of AI and data products: services, the state behind them, and execution that survives failures and retries. Looking for 2027 new-grad SWE roles.

[Email](mailto:ll5359@nyu.edu) · [LinkedIn](https://linkedin.com/in/lezhi-liu)

## Experience

**Dify** · AI Engineer Intern · May–Aug 2026

Built Dify Bot, the production support agent in Dify's Discord community of about 30K members. It keeps state across multi-turn threads and hands cases off to humans. I moved its long-running agent jobs from in-process background tasks to Redis Streams consumer groups, with acknowledgment, retries and recovery of stale pending work, so a job no longer dies with its process.

**Z.ai** · Applied AI Engineer Intern · Jul–Sep 2024

Built applications on GLM models, including a multimodal workflow in which GLM-4V plans each next CogVideoX clip from the last frame of the previous one. Fine-tuned CogVideoX-2B with LoRA and DeepSpeed ZeRO-2.

## Open source

**[langgenius/dify-official-plugins#3595](https://github.com/langgenius/dify-official-plugins/pull/3595)** · Python · merged

Added Discord Bot API support to Dify's official Discord plugin: a new `get_channel_messages` tool for reading recent channel messages, an optional bot-token credential, and richer message payloads for the existing webhook tool, all backward compatible with webhook-only setups. Shipped with tests for the provider and both tools.

## Projects

**[FeedRank](https://github.com/lezhi-liu/FeedRank)** · Java, Spring Boot, PostgreSQL, Redis, Python

The serving backend for a short-video recommender, built on the KuaiRand dataset's 1.4M logged exposures.

- Each feed page is committed once by a Redis Lua script, so retries and concurrent requests for one cursor get the same page. A full session over 6,727 candidates serves each video exactly once.
- When Redis is down, it keeps serving from PostgreSQL in a flagged degraded mode, tested by pausing the real container.
- Offline jobs build time-split, content-addressed artifacts and switch them in one transaction, with rollback by re-activation. CI covers integration tests on real databases and an end-to-end Compose smoke test.

Next: an event pipeline (transactional outbox to Kafka) and a learned ranker.

**[memagent](https://github.com/lezhi-liu/memagent)** · Python, FastAPI, PostgreSQL

A multi-user agent backend: authenticated sessions, a tool-calling loop over web search, page fetching and a private workspace, and a durable event log for long-term memory to build on.

- Turns are serialized per session by a Postgres advisory lock, across processes. Each step is committed to a trigger-enforced append-only log, so a crash mid-turn leaves an accurate record.
- Tenant isolation in the API, schema and filesystem: hashed keys, user-scoped queries, composite foreign keys, confined workspace paths. Fetches are re-checked against private addresses on every redirect.
- Secrets are scrubbed before storage, every model call records tokens, latency and cost, and the test suite runs on a scripted model with no API key.

Next: memory extraction and retrieval over the log, evaluated against no-memory baselines.
