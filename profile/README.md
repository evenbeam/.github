<picture>
  <source media="(prefers-color-scheme: dark)" srcset="evenbeam-logo-dark.svg">
  <img src="evenbeam-logo.svg" alt="Evenbeam" height="48">
</picture>

**Open-source platform to build, evaluate and safely ship LLM agents.**

Evenbeam decides if an agent version is ready for production, with numbers you can check. It runs on your machine or on a server of your team: your prompts and data stay with you.

- **Release gates.** A suite runs the agent version on a dataset. Each rate must pass its threshold with the lower bound of its 95% interval. The verdict is `PASS`, `FAIL` or `NOT_ENOUGH_DATA`.
- **Agent registry.** Each version is immutable. Only a lead can promote a version, and only after a `PASS`.
- **Workflow Studio and labs.** Build an evaluation as a graph. Five labs (RAG, prompts, schema, review, memory) work alone or as nodes.
- **One gateway.** All model calls go through one gateway: keys, quotas, provider limits and the egress rule.

[Try the demo with sample data](https://evenbeam.github.io/evenbeam-ui/) · [Start with evenbeam-platform](https://github.com/evenbeam/evenbeam-platform)

| Repository | Function |
|---|---|
| [evenbeam](https://github.com/evenbeam/evenbeam) | Control plane: projects, roles, agent registry, release gates, nightly check, CLI |
| [evenbeam-ui](https://github.com/evenbeam/evenbeam-ui) | Web UI and Workflow Studio |
| [evenbeam-gateway](https://github.com/evenbeam/evenbeam-gateway) | Gateway for all model calls |
| [evenbeam-sdk](https://github.com/evenbeam/evenbeam-sdk) | Shared Python package: model clients and statistics |
| [evenbeam-platform](https://github.com/evenbeam/evenbeam-platform) | Docker Compose install with one command |
| [evenbeam-rag](https://github.com/evenbeam/evenbeam-rag) | RAG lab: chunk size, overlap and model search |
| [evenbeam-prompts](https://github.com/evenbeam/evenbeam-prompts) | Prompt lab: versions, consistency, diff, score |
| [evenbeam-schema](https://github.com/evenbeam/evenbeam-schema) | Schema lab: structured extraction |
| [evenbeam-review](https://github.com/evenbeam/evenbeam-review) | Review lab: code review with tools and one model call |
| [evenbeam-memory](https://github.com/evenbeam/evenbeam-memory) | Memory lab: recall in multi-turn chat |

Formerly LLMOps Studio. Apache-2.0.
