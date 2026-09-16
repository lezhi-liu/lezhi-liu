# Lezhi Liu

Computer Science and Mathematics student at NYU, previously at the University of Washington.

I'm interested in applied AI and software engineering, especially LLM agents, evaluation, and developer tools.

[Email](mailto:ll5359@nyu.edu) · [LinkedIn](https://linkedin.com/in/lezhi-liu)

---

## Currently

* Building [Claire](https://github.com/lezhi-liu/Claire), an AI calculus tutor with symbolic answer verification and trajectory-based evaluation.
* Looking for research opportunities in LLM agents and 2027 new-grad software engineering or applied AI roles.

---

## Experience

### Dify · AI Engineer Intern, DevRel

*May–Aug 2026*

Built Dify Bot, a production support agent for Dify's 30K-member Discord community. Across 25 merged PRs, worked on message routing, retrieval, multi-turn context, persistence, human handoff, and deployment.

Moved long-running agent jobs from in-process background tasks to Redis Streams consumer groups, adding acknowledgment, retry, and recovery of stale pending work.

### Z.ai (Zhipu AI) · Applied AI Engineer Intern

*Jul–Sep 2024*

Published notebooks and demos for GLM-4, GLM-4V, CodeGeeX, CogView-3, and CogVideoX in the official [glm-cookbook](https://github.com/MetaGLM/glm-cookbook).

Built a pipeline for generating a continuous multi-clip video with CogVideoX and GLM-4V, as well as a long-text workflow that converts lecture transcripts into structured notes. Fine-tuned CogVideoX-2B using LoRA, SAT, DeepSpeed ZeRO-2, and gradient checkpointing.

---

## Open Source

* **[langgenius/dify-official-plugins#3595](https://github.com/langgenius/dify-official-plugins/pull/3595)** — Extended Dify's official Discord plugin with bot-token authentication and a `get_channel_messages` tool, expanded the existing webhook functionality, and added test coverage for the provider and tools.

* **[HKUDS/DeepTutor#508](https://github.com/HKUDS/DeepTutor/pull/508)** — Fixed GPT-5 compatibility in the `deeptutor init` wizard by replacing a hardcoded token parameter with the compatibility helper already used elsewhere in the codebase.

* **[MetaGLM/glm-cookbook#39](https://github.com/MetaGLM/glm-cookbook/pull/39)** — Built a CogVideoX demo that extracts the final frame of each generated clip, uses GLM-4V to predict what could happen next, and generates five connected clips for an approximately 30-second video.

* **[MetaGLM/glm-cookbook#41](https://github.com/MetaGLM/glm-cookbook/pull/41)** — Added a long-text processing notebook that turns a raw lecture transcript into structured Markdown notes.

---

## Projects

### [Claire](https://github.com/lezhi-liu/Claire)

*Python · FastAPI · React · PostgreSQL · SymPy*

An AI calculus tutor designed around guided dialogue rather than immediately giving students the answer.

Claire uses SymPy and numerical checks to verify derivatives, integrals, and limits. It can extract steps from photographed handwritten work, preserve tutoring sessions in PostgreSQL, and evaluate simulated student trajectories against versioned rubrics, including checks for answer leakage.

### [voice-agent](https://github.com/lezhi-liu/voice-agent)

*JavaScript · Express · WebSocket · Web Audio API*

A voice interface prototype for an AI tutor, built with AssemblyAI's Voice Agent API. The browser streams raw PCM16 microphone audio through an `AudioWorklet`, while a small Express backend issues short-lived tokens so the API key is never exposed to the client.

### [RiskDominion](https://github.com/rlin25/RiskDominion)

A multiplayer strategy game built by a five-person team during a three-day SpacetimeDB hackathon at New York Tech Week. Helped unblock its AI integration by identifying that reducers prohibit external network calls and moving the model interaction into procedures.

### [snowy-village](https://github.com/webimpactuw/snowy-village)

*React · TypeScript*

A production website for a local dessert chain, built with an eight-person Web Impact team at UW. Contributed reusable components and UI fixes across 23 pull requests. [View the live site](https://webimpactuw.github.io/snowy-village/).
