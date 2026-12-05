# Lezhi Liu

CS & Mathematics at NYU, graduating May 2027.

I work on the backend side of AI and data products: the services, the state they keep, and the plumbing that lets long-running work fail, retry and pick up where it left off. I'm looking for 2027 new-grad software engineering roles.

[Email](mailto:ll5359@nyu.edu) · [LinkedIn](https://linkedin.com/in/lezhi-liu)

## Experience

**Dify** · AI Engineer Intern · May–Aug 2026

I built Dify Bot, the support agent in production in Dify's Discord community of about 30K members. The bot had to keep conversation state across multi-turn threads, hand cases off to humans, and avoid losing long agent runs. I moved those runs out of in-process background tasks and onto Redis Streams consumer groups, with explicit acknowledgment, retries and recovery of stale pending work. After the move, a job no longer depends on one process staying alive.

**Z.ai** · Applied AI Engineer Intern · Jul–Sep 2024

I built applications on the GLM model family. One was a multimodal workflow in which GLM-4V reads the last frame of each CogVideoX clip and plans the next one, producing a continuous multi-clip video. Another turns lecture transcripts into structured notes. I also fine-tuned CogVideoX-2B with LoRA and DeepSpeed ZeRO-2.

## What I'm building

Two projects, both in progress: one about serving and data correctness, the other about agent execution and state.

**[FeedRank](https://github.com/lezhi-liu/FeedRank)**: a backend for a short-video feed. A Java service pages the feed through Redis sessions. A retried request gets exactly the page it already received, and if Redis goes down, the service keeps serving in a clearly marked degraded mode. Offline Python jobs build time-split, versioned artifacts and load each one in a single transaction. Personalized ranking comes next.

**[memagent](https://github.com/lezhi-liu/memagent)**: a multi-user agent service in Python. A hand-written tool loop with a step limit runs inside each user's own sessions. Every step is scrubbed of secrets and appended to a Postgres log that cannot be edited, and every model call records its cost. Long-term memory built on that log is the current work. Today, each session still starts blank.
