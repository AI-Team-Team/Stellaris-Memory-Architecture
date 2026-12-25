# Stellaris Memory Architecture (SMA)

**A general-purpose memory architecture for long-running AI Agents.**

Stellaris Memory Architecture (SMA) is designed to give an Agent the ability to actively explore, organize, recall, and reuse its own historical memory, as well as deliberately curate the context in which it continues to operate.

SMA distinguishes chronological history from mutable runtime context. Its central idea is that an Agent should be able to manage what it currently remembers and uses without rewriting the history of what it has experienced.

🎄 **Merry Christmas!**

Stellaris Memory Architecture made its public debut on Christmas Day, 2026.

**Current design:** [Conceptual Design v0.4](docs/Conceptual_Design_v0.4.md)

> SMA is currently in the conceptual design stage. This repository contains the architectural design; a runnable implementation and stable API are not yet available.

> [!NOTE]
> Many thanks to Gemini and GPT for their help, with special gratitude to GPT for its substantial contributions to the conceptual development, architectural refinement, and documentation of SMA.

> [!TIP]
> If you notice any issues or have suggestions, we would greatly appreciate your feedback in the Issues section. Thank you!

## Why SMA?

An Agent operating continuously accumulates conversations, tool interactions, decisions, discoveries, mistakes, and revised conclusions. Even a very large context window cannot contain an indefinitely growing history.

Keyword search, vector retrieval, and automatic summarization can help manage this information, but they do not by themselves address how an Agent organizes its own history, decides what to recall, or replaces outdated material in its current context.

SMA treats retrieval as one capability within a broader, Agent-directed memory architecture rather than as the architecture itself.

## Core Concepts

| Concept | Description |
| --- | --- |
| **Full History** | A chronologically continuous record of the Agent's normal-runtime experiences and accepted curation outcomes. Original historical content is preserved. |
| **Real-time Runtime Context** | The mutable context used for the Agent's current execution, distinct from its complete historical memory. |
| **Memory Curation** | Agent-directed historical search, browsing, annotation, folding, summarization, indexing, and selective recall. |
| **Runtime Context Curation** | Deliberate removal, modification, and addition of eligible material in the normal runtime context. |
| **Curation Session** | A restricted, isolated working environment in which the two curation capabilities may be enabled independently or together. |
| **Historical Provenance** | Automatically maintained Direct Source and Original Source relationships for directly recalled historical material. |
| **Curation Session Archive** | Host-maintained records of internal curation activity, excluded from the Agent's ordinary Full History view. |

The architecture also defines a coordinated transition back to normal runtime: selected material is carried back, context changes are atomically applied, and the host informs the Agent of applicable runtime notifications and persistent changes made to its Private DocLib, where supported.

## Example

Suppose an Agent discovers that a conclusion in its current context has become outdated.

With SMA, the Agent could:

1. Enter a Curation Session and search its historical memory for more recent evidence.
2. Inspect the earlier and later conclusions.
3. Enable Runtime Context Curation, where permitted, and stage a replacement of the outdated conclusion.
4. Exit the session and resume normal operation with the revised context.

The original historical record remains intact, the committed change becomes a new historical outcome, and the internal curation activity is retained by the host without being imported into ordinary Full History.

## Design Principles

- **Historical evidence is not current understanding.** An Agent may revise its conclusions without modifying the past.
- **Recall is not endorsement.** Retrieval does not determine truth, belief, or usefulness.
- **Forgetting is not historical erasure.** Removing material from the current context or folding its historical presentation does not erase its source.
- **Curation is Agent-directed.** The Agent chooses what to inspect, organize, retain, and modify within its permitted capabilities.
- **Retrieval technology is replaceable.** SMA is not tied to a particular vector database, embedding model, storage engine, or model provider.
- **Host independence.** SMA's core concepts are intended to remain independent of any particular Agent runtime.

## Project Direction

SMA originated from the memory architecture research of [AI-Team-Team (ATT)](https://github.com/AI-Team-Team/AI-Team-Team).

It is intended as a general-purpose architecture rather than an ATT-specific memory subsystem. ATT is currently the planned initial implementation and validation host, while SMA's conceptual design is maintained independently in this repository.

The next stage is to translate the conceptual design into detailed architectural contracts, host integration, and an implementation. Data structures, APIs, persistence mechanisms, and runtime integration remain subject to detailed design.

## Documentation

- [Stellaris Memory Architecture — Conceptual Design v0.4](docs/Conceptual_Design_v0.4.md): motivation, core principles, terminology, historical memory, configurable curation sessions, provenance, runtime-context management, host integration, and open design questions.

## License

See [LICENSE.txt](LICENSE.txt) for the applicable license.
