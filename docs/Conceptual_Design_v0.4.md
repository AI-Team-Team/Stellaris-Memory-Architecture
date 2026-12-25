# Stellaris Memory Architecture (SMA)

## Conceptual Design — v0.4

| Field | Value |
|---|---|
| Project | [AI-Team-Team (ATT)](https://github.com/AI-Team-Team/AI-Team-Team) |
| Architecture | Stellaris Memory Architecture |
| Abbreviation | SMA |
| Version | 0.4 |
| Date | 2026-12-26 |
| Status | Public conceptual-design draft; not an implementation specification |
| Intended scope | General-purpose Agent memory architecture |
| Initial implementation host | AI-Team-Team (ATT) |
| Implementation direction | Initially implemented within ATT, with independent architectural boundaries |
| Previous design | Conceptual Design v0.3 |
| Earlier working name | Hybrid Semantic Memory (HHM) |

## Abstract

Stellaris Memory Architecture (SMA) is a proposed memory architecture for Agents intended to continue operating over extended periods. It distinguishes an Agent's chronological historical memory from the limited, mutable context in which the Agent currently operates. Instead of treating memory primarily as an automatically retrieved collection of facts, SMA gives the Agent explicit capabilities to discover, inspect, organize, summarize, recall, and reuse its own recorded experiences, and to curate the historical material already present in its operating context.

The architecture preserves original historical records. Recalling a past event creates a new chronological occurrence with automatically maintained source information; modifying the current context does not rewrite the event that originally produced its content. An Agent can organize historical material through annotations, summaries, folding, and indexes without destructively changing the evidence. Keyword search, vector search, and other retrieval techniques are replaceable memory-search capabilities, rather than the architecture itself.

SMA introduces a **Curation Session** as an isolated working environment for memory-related activities. The two principal capabilities, **Memory Curation** and **Runtime Context Curation**, retain distinct semantics but may be enabled separately or together according to configuration. Within a session, an Agent may explore history, identify outdated conclusions, and deliberately prepare additions, replacements, or removals for the normal runtime context that existed at entry. The internal curation activity is archived by the host rather than exposed as the Agent's ordinary Full History. When the session ends, selected outcomes and committed context changes are incorporated into the resumed runtime and recorded historically. The host also informs the Agent of relevant notifications and changes actually made to its Private DocLib during curation.

SMA is initially planned for implementation within ATT, while its central concepts are intended to be independent of ATT-specific organizational mechanisms. This document describes intended semantics and architectural boundaries; it does not claim that the proposed capabilities have been implemented or validated, prescribe storage schemas, or specify a public API.

## Contents

[1. Motivation, scope, and design status](#1-motivation-scope-and-design-status)  
[2. Terminology and conceptual model](#2-terminology-and-conceptual-model)  
[3. Core design principles](#3-core-design-principles)  
[4. Historical memory, runtime context, and archives](#4-historical-memory-runtime-context-and-archives)  
[5. Architectural overview and host-independent boundaries](#5-architectural-overview-and-host-independent-boundaries)  
[6. Curation Sessions and configurable capabilities](#6-curation-sessions-and-configurable-capabilities)  
[7. Memory Curation: retrieval, organization, and selection](#7-memory-curation-retrieval-organization-and-selection)  
[8. Runtime Context Curation: editing the future operating context](#8-runtime-context-curation-editing-the-future-operating-context)  
[9. Historical Provenance](#9-historical-provenance)  
[10. Unified exit, context restoration, and atomic application](#10-unified-exit-context-restoration-and-atomic-application)  
[11. Host-side events and Private DocLib](#11-host-side-events-and-private-doclib)  
[12. Worked examples](#12-worked-examples)  
[13. Relationship to earlier designs and initial implementation](#13-relationship-to-earlier-designs-and-initial-implementation)  
[14. Open questions and detailed-design work](#14-open-questions-and-detailed-design-work)  
[15. Summary of the conceptual contract](#15-summary-of-the-conceptual-contract)

## 1. Motivation, scope, and design status

### 1.1 The problem of continuous Agent activity

An Agent that operates for a long time encounters a growing amount of information. Conversations, tool calls, tool results, decisions, errors, research, and revisions of earlier conclusions accumulate over the course of its activity. Even a model with a very large context window cannot be assumed to retain the entirety of an indefinitely growing history in each invocation.

There are several related but different problems:

- **Retention:** preserving what occurred, including why a conclusion was reached and the material the Agent previously inspected.
- **Discovery:** finding relevant past experiences without reading the entire history.
- **Organization:** allowing the Agent to develop its own navigable understanding of that growing history.
- **Recall:** deliberately returning useful past content or a new interpretation to the context used for ongoing work.
- **Context management:** removing unnecessary or outdated material, replacing an earlier working conclusion, and adding a more useful current representation.
- **Continuity:** preserving the meaning of previous activity and the effects of curation across the transition back to normal operation.

A retrieval system may help solve discovery, but discovery is not the same as retention, organization, recall, or context management. A retrieved passage is not necessarily useful, correct, or appropriate for the next context. An automatic summary is not the original historical event. A large active context is not a complete memory of the Agent's lifetime.

SMA is intended to address these distinctions as one coherent architecture.

### 1.2 Why Agent-directed curation?

Consider an Agent working on a software project. It once concluded that a module should use design A. Later investigation established that design B is necessary. Both conclusions may be present somewhere in its history, alongside the experimental evidence that led to them. Its current runtime context, however, may still contain the obsolete conclusion.

A simple memory-search request can retrieve the newer evidence, but it does not determine what should happen to the old conclusion already in the operating context. Automatically replacing historical records would be worse: it would remove the evidence of how the Agent's understanding changed.

SMA instead allows the Agent to enter an environment dedicated to memory work, examine both conclusions, decide what it now considers useful, optionally organize the earlier material, and deliberately replace the outdated working representation. History continues to record that the Agent once reached design A and later selected design B; future normal execution can use the revised context.

The system provides the operations and enforces their boundaries. It does not independently determine the Agent's beliefs, the correctness of its interpretation, or which experiences deserve to be remembered.

Agent direction does not prohibit automatic indexing, provenance tracking, notification presentation, or other structural assistance. It means that the conceptual distinction between an automated mechanism and an Agent's choice of useful historical material remains explicit.

### 1.3 What SMA is and is not

SMA is a general-purpose architecture for managing an Agent's recorded history and the historical or working material in its live context. It can use search engines, databases, embeddings, structured indexes, and other technologies, but is not defined by any of them.

In particular, SMA:

- is not merely a vector database or a retrieval-augmented generation pipeline;
- is not a requirement to retain every past token in every model request;
- does not equate compression or summarization with historical deletion;
- does not promise that an Agent's historical claims or summaries are correct;
- does not implement general-purpose organizational governance, inter-Agent communication, or a complete Agent runtime;
- does not imply modification of model parameters or prove anything about consciousness, subjective experience, or human memory.

The architecture concerns an observable record of Agent activity and controlled management of the context constructed by a host. The underlying model, its context limits, and its execution mechanisms are external to this document.

### 1.4 Design status

The following distinctions apply throughout the document:

- **Conceptual contract:** a semantic property the design intends to preserve regardless of implementation.
- **Current design direction:** a selected architecture or behavior, subject to refinement before implementation.
- **Illustrative example:** an explanation of the semantics, not a required data format, algorithm, UI, API, or literal system message.
- **Open design question:** a matter intentionally left for detailed design.

This distinction is especially important for persistence, capability activation, exact tool permissions, notification handling, reference granularity, and recovery. The document defines observable behavior and boundaries rather than resolving all of those engineering choices in advance.

### 1.5 Revision scope

Version 0.4 retains the historical-memory model, historical provenance, selective carry-back, folding and annotation, and context curation developed in earlier drafts. Its principal changes are:

1. A shared Curation Session lifecycle in which Memory Curation and Runtime Context Curation can be used independently or in combination, rather than requiring a mandatory exit and re-entry between them.
2. A fixed entry-context boundary that remains valid even if context-curation capabilities become available later in a session.
3. Coordinated application of context edits and selected historical material, with explicit distinction between Agent-selected outcomes and host-generated exit records.
4. A system-generated Private DocLib Change Summary when the Agent actually modifies its private documents during curation.

The document is self-contained; familiarity with v0.1–v0.3 or HHM is not required.

## 2. Terminology and conceptual model

For this document, an **Agent** is an executing entity whose activity and context are managed by a host. The definition does not require a particular model, provider, organizational hierarchy, or cognitive theory.

| Term | Meaning |
|---|---|
| Host | The Agent system that supplies execution, context lifecycle, storage, tools, notifications, and other host facilities. ATT is the intended initial host. |
| Normal runtime | Ordinary Agent activity outside a Curation Session. |
| Full History | The Agent-accessible, chronologically ordered historical record of normal-runtime experiences and explicit curation outcomes. |
| Real-time Runtime Context | The context actively used for current Agent execution, subject to the model and host's input constraints. It is not the entire history. |
| Entry context | The normal Real-time Runtime Context at the moment a Curation Session begins. |
| Target context | The logical representation of the entry context together with staged edits to it; the object of Runtime Context Curation. |
| Curation context | The temporary Real-time Runtime Context actively used by the Agent while performing curation. It is not the editing target. |
| Curation Session | A bounded, restricted environment in which one or more permitted curation capabilities are active. |
| Memory Curation | Capabilities for searching, browsing, organizing, and recalling historical material. |
| Runtime Context Curation | Capabilities for inspecting and deliberately removing, modifying, or adding eligible material in the target context. |
| Exit Payload | Agent-selected material to be carried back into normal runtime independently of, or in coordination with, explicit target-context edits. |
| Curation Session Archive | The host-maintained record of internal curation activity, excluded from the Agent's ordinary Full History view. |
| Historical Provenance | Automatically maintained source relationships for directly recalled historical material. |
| Private DocLib | In ATT, an Agent's own persistent private document library. Other hosts may provide an equivalent facility. |
| Runtime notification | A host-managed notification of an external runtime event, distinct from a chat message. |
| Private DocLib Change Summary | A host-generated notice of document changes actually made by the Agent during curation. |

The names **Memory Curation Mode** and **Runtime Context Curation Mode** remain useful descriptions of configurations in which one of the two curation capabilities is available. They do not require two mutually exclusive execution environments. A combined configuration is also possible.

The context terminology is logical. Saying that a target is based on the entry context does not require a deep copy, a fixed-size block format, or a new physical database. A host may realize a checkpoint or staged representation in different ways while preserving its meaning.

## 3. Core design principles

### 3.1 Historical records are immutable under memory curation

When a historical event is recorded, SMA must not silently overwrite, replace, or remove its original content merely because the Agent later reaches a different conclusion or prefers a shorter representation.

The Agent can annotate, summarize, fold, or index the history; it can also modify the current runtime context. These are changes to organization, presentation, or current working material, not retroactive changes to what happened.

A new assertion can contradict an earlier assertion. The chronology preserves both occurrences. This is essential for investigating the evolution of an Agent's work and for allowing the Agent to reconsider its own past.

This principle describes SMA's curation operations. Administrative retention, privacy, compliance, and exceptional host-level data deletion are separate policy questions not specified here.

### 3.2 Historical evidence is not current understanding

The following principles summarize the distinction:

- **Memory is not belief.** Remembering a proposition does not mean the Agent currently accepts it.
- **Recall is not endorsement.** Reading a historical message does not mean the Agent agrees with it.
- **History is not current understanding.** A past statement does not necessarily reflect the Agent's current interpretation.
- **Similarity is not relevance.** Semantically similar results may be irrelevant to a particular task.
- **Relevance is not truth.** A useful result can be factually incorrect.
- **Forgetting is not historical erasure.** Removing a portion from the current context or folding its historical presentation does not erase the original event.

SMA preserves these distinctions structurally; it does not itself evaluate truth, belief, or semantic validity.

### 3.3 Separate historical continuity from operating context

Full History and the Real-time Runtime Context serve different purposes. The former preserves a time-continuous account of events, while the latter supplies what the Agent currently uses for execution.

History may grow indefinitely in principle; active context is bounded in practice. The Agent may deliberately reduce, revise, or enlarge its current working material without reducing or rewriting its historical record.

The current context must not be inserted wholesale into the Agent's own Full History as a competing historical object or repeated snapshot. Individual events that are legitimately part of the chronology remain historical records, even if their content is also currently in context.

### 3.4 Preserve curation isolation and intentional carry-back

The Agent needs a temporary environment in which to inspect potentially large quantities of historical material without automatically burdening subsequent normal execution with everything it read.

Curation activity therefore takes place in a temporary context with a restricted tool surface. The host archives recorded internal activity; that transcript is not ordinary Full History. The Agent chooses what material to carry back and what target-context changes to commit.

Persistent operations on authorized historical organization and private documents are distinct from transient additions to the curation context. Their actual effects must not be silently lost merely because normal context is restored.

### 3.5 Compose capabilities without conflating their semantics

Historical organization and current-context management are different responsibilities, but real tasks frequently require both. Their distinct semantics should not force the Agent to execute a sequence of redundant mode transitions.

SMA consequently uses a common conceptual session lifecycle with configurable capabilities. Historical retrieval does not grant authority to edit the target context unless the relevant capability is enabled and permitted. Context editing does not grant unrestricted access to the host or the Agent's ordinary tools. Combining the capabilities must not weaken either operation's historical or context boundary.

### 3.6 Preserve the host's authority and the Agent's choices

SMA defines capabilities used by the Agent within the host's permitted operational boundary. The Agent chooses what to search, inspect, organize, select, and modify among eligible material. The host determines available tools, permitted capabilities, execution validity, and protected runtime state.

Curation must not be a way to bypass host restrictions or change the governing semantics of the Agent's runtime. For example, modifying a historical passage in the working context must not itself change the host's tool-access policy or modify an actual external system. The precise inventory of protected context elements and validation rules remains detailed design work.

## 4. Historical memory, runtime context, and archives

### 4.1 Full History: a chronological record

Full History comprises the Agent's normal-runtime historical experiences, including ordinary messages, tool calls, tool results, and other recorded runtime events, as well as explicit outcomes accepted when a Curation Session returns to normal runtime.

A tool call records what the Agent requested. The host preserves the complete content returned by a normal-runtime tool as historical material so that the Agent can inspect it later, including after that content has left the active context. This is a retention principle; how large results, attachments, or host-specific policy constraints are represented remains open.

A runtime context modification is also a historical event. If the Agent removes an old statement, Full History still contains the historical occurrence of that statement. If it modifies that statement in the target context, Full History preserves the prior and resulting material and records that a modification took place. If it adds selected historical material, Full History records the recall or addition with its source lineage.

These outcomes extend the chronology; they do not replace the chronological entries to which they refer.

### 4.2 Real-time Runtime Context: the current operating material

The Real-time Runtime Context is the actual logical context used in constructing a model invocation during execution. Its contents may include recent normal activity, host-provided information, material recalled from history, and Agent-authored summaries, conclusions, or working notes.

For a model with a one-million-token context limit, this concept refers to the actual running context within that limit, not to the numerical window size itself. SMA does not depend on a one-million-token model, or even require a particular message representation.

An Agent can use information in the current context without carrying all historical memory there. When an eligible portion is removed, the next normal invocation no longer receives that portion through the curated context. This is not a claim that the model can retroactively unsee a completed generation or that all other sources of the same information disappear.

The runtime's context-retention policy may already limit the amount of recent tool activity displayed. As an illustration, it could show the ten most recent tool-call/result groups in full while maintaining all complete recorded results in Full History. The window size and exact handling of tool interactions are not fixed by SMA.

### 4.3 Avoiding a current-context mirror

Consider a simplified context:

```text
Normal context at entry: [A, B, C, D, E]
Normal context at exit:  [A, B, C', E, F]
```

If the Agent modified C into C', removed D, and added F, historical continuity is preserved by retaining the original events and recording the later outcomes. It is not preserved by creating a new historical record that contains all of A, B, C', E, and F merely because this is the latest active context.

Repeated complete copies would mix a representation of present operating state with the chronology of events, produce extensive duplication, and potentially create confusing recursive recall relationships.

This design does not prohibit internal snapshots for checkpointing, host recovery, or debugging. It simply rejects the current runtime context itself as an ordinary Agent-visible historical object. The treatment of individual existing history records still represented in the active context, such as whether browsing filters or marks them, remains a presentation and access-design question.

### 4.4 Curation Session Archive: a distinct visibility boundary

During curation, the Agent may perform many searches, inspect numerous historical passages, construct draft summaries, revise its decisions, and stage edits that it ultimately decides not to commit. These activities are recorded by the host as curation-session activity.

The internal records of a Curation Session are **not available through the Agent's ordinary Full History browsing, search, or recall workflow**. Otherwise, each memory-inspection session could generate a new collection of searchable copies and intermediate analyses, which later sessions might retrieve and expand again.

Excluding the internal session history from ordinary historical memory does not mean destroying it. ATT retains the curation archive. A host may maintain a separate physical store or retain all recorded activity in one store with logical classification and access boundaries. The semantics are the same: the Agent's Full History view excludes the internal curation transcript.

The Agent can still use the content that appears within its active curation context while the session is in progress. The explicit outcomes of the session, including selected historical material and committed context changes, can subsequently become normal-runtime historical records. Persistent organization changes remain available through their appropriate historical views.

The archive is not a promise of access to unrecorded model internals. It contains the curation activity actually recorded by the host. Future archive inspection or auditing interfaces, if any, require their own access design.

### 4.5 Visibility throughout the lifecycle

```text
Host-recorded activity:
  A -- B -- [Curation Session 1] -- C -- [Curation Session 2] -- D

Agent-accessible Full History:
  A -- B -- [accepted outcomes 1] -- C -- [accepted outcomes 2] -- D

Host Curation Session Archive:
           [internal session 1]        [internal session 2]
```

| Material | Agent-accessible Full History | Normal runtime context after curation | Host record |
|---|---|---|---|
| Original normal-runtime event | Yes | Only if retained or recalled | Yes |
| Directly selected historical content carried back | New recall occurrence | Yes, in the chosen representation | Yes |
| New Agent-authored content carried back | New historical occurrence | Yes | Yes |
| Removed or replaced context material | Prior material preserved; committed operation recorded | Removed or replaced as selected | Yes |
| Internal search results not selected | No new occurrence merely from inspecting them; original history remains | No automatic carry-back | Archived session activity |
| Internal drafts and abandoned staged edits | No committed outcome recorded | No automatic carry-back | Archived session activity |
| Annotation, fold, summary, or index change | Visible through the appropriate historical organization view | Not automatically copied in full | Persistent organizational information |
| Normal-runtime-facing exit record or summary | Recorded as a normal-runtime outcome | Yes, according to its presentation rules | Yes |
| Current context as a wholesale snapshot | No | It is the operating state, not a history item | Internal snapshot permitted if needed |

This classification is about visibility, historical meaning, and outcomes. It is not a set of database tables.

## 5. Architectural overview and host-independent boundaries

The following diagram shows the conceptual architecture. It does not establish packages, deployment units, data structures, physical storage, or specific APIs.

```mermaid
flowchart TB
    subgraph H["Historical foundation"]
        HIST["Full History"]
        ORG["Annotations, folds, summaries, indexes"]
        PROV["Historical Provenance"]
        HIST --- ORG
        HIST --- PROV
    end

    subgraph S["Curation Session"]
        ENTRY["Fixed entry context"]
        ACTIVE["Temporary curation context"]
        MC["Memory Curation"]
        RC["Runtime Context Curation"]
        EDIT["Stage target-context edits"]
        SELECT["Select historical or newly authored material"]
        ACTIVE --> MC
        ACTIVE --> RC
        ENTRY --> EDIT
        MC --> SELECT
        SELECT -->|"Use selected material in an edit when permitted"| EDIT
        RC --> EDIT
    end

    subgraph HOST["Host facilities"]
        NORMAL["Normal runtime"]
        POLICY["Capability and tool policy"]
        DOC["Private DocLib"]
        NOTIF["Notification system"]
        ARCH["Curation Session Archive"]
        EXIT["Unified exit and normal-runtime handoff"]
        NORMAL --> ENTRY
        POLICY --> ACTIVE
        NOTIF -->|"Receipt, not extra authority"| ACTIVE
        ACTIVE -->|"Permitted document operations"| DOC
        ACTIVE -.-> ARCH
        SELECT -->|"Independent carry-back only"| EXIT
        EDIT --> EXIT
        DOC -->|"Actual change summary"| EXIT
        NOTIF -->|"Post-session summary"| EXIT
        EXIT --> NORMAL
    end

    MC -->|"Search and browse"| HIST
    MC --> ORG
    RC -->|"Optional related organization"| ORG
    EXIT -->|"Record accepted outcomes"| HIST
```

SMA specifies the memory model and curation semantics: history access, retrieval and organization, provenance, context-target isolation, selection, context changes, and session outcomes. The host supplies the execution environment and enforces the capability boundary. It also provides context construction, archival persistence, notification facilities, and any equivalent of Private DocLib.

These are conceptual responsibilities. The host may implement or expose part of the memory functionality through SMA itself. The final division between host services and SMA components is not fixed.

ATT is the first intended implementation host and provides a practical environment in which to develop and validate these concepts. SMA's core must not become dependent on unrelated ATT-specific organizational objects, team governance, or communication policies simply because ATT is its initial host. The possible future extraction of SMA into an independent project is an architectural direction, not a commitment to a repository or release schedule.

ATT Runtime is separately intended to support ATT's operation and external integrations. The precise contracts between SMA, ATT, ATT Runtime, and ATT's existing Selective Episodic Memory (SEM) remain future design work. SMA itself is not a replacement for the entire host runtime.

## 6. Curation Sessions and configurable capabilities

### 6.1 Why use a shared session lifecycle?

Earlier SMA drafts described two modes with separate entry and exit workflows. Although their operations were semantically distinct, strict separation could make ordinary memory work needlessly complicated.

Suppose an Agent wants to locate a more recent design decision in history and replace an outdated working conclusion. With mandatory mode separation, it would have to:

1. Enter Memory Curation Mode.
2. Search and inspect the history.
3. Select the new material, exit, and restore normal runtime.
4. Enter Runtime Context Curation Mode.
5. Remove or replace the outdated material and integrate the newly recalled content.
6. Exit again and resume normal operation.

The second entry does not represent a fundamentally new task. It is the continuation of the same memory-related decision. The intervening restoration and new temporary context are unnecessary if the relevant capabilities can coexist safely.

Version 0.4 therefore introduces a shared **Curation Session** lifecycle. Memory Curation and Runtime Context Curation remain independent capabilities with different operation targets, but can participate in the same session.

### 6.2 The two capability families

| Dimension | Memory Curation | Runtime Context Curation |
|---|---|---|
| Primary object | Full History and its organization | The normal context at session entry, including staged edits |
| Inspection | Search, read, browse historical material | Inspect eligible target-context material |
| Main operations | Select, annotate, fold, summarize, index, recall | Remove, modify, add |
| Related historical organization | Organize eligible historical material | Optionally annotate or fold history associated with an edit |
| Runtime effect | Selected material can be carried back | Staged changes alter the next normal runtime context |
| Historical effect | Accepted recalled or authored content creates a historical outcome | Committed context edits create historical outcomes without rewriting the past |
| Internal workspace | The shared temporary curation context | The same shared context, separate from the target |

The capabilities can be implemented using common selection tools, source identification, historical-organization operations, and session infrastructure. The distinction lies in their purpose and semantics, not a required duplication of every tool.

### 6.3 Configurability without unconditional merging

At a conceptual level, a host can support the following configurations:

| Configuration | Enabled capabilities | Example use |
|---|---|---|
| Memory Curation Mode | Memory Curation | Search older research and select relevant material to bring back. |
| Runtime Context Curation Mode | Runtime Context Curation | Reduce or reorganize the normal context without performing full historical exploration. |
| Combined curation | Both | Recover a later historical conclusion and replace an obsolete conclusion during the same session. |

This table describes possible combinations, not a compulsory enum, three exclusive sets of APIs, a pair of Boolean fields, or a requirement that every host expose the same configuration interface.

The architecture should support flexible combinations while preserving host authority. It is useful to distinguish the capabilities a host permits from those an Agent currently uses. An Agent should be able to request or choose among permitted capabilities; it cannot activate a capability that host configuration prohibits.

The current direction also allows for **dynamic capability activation** within an existing session. An Agent may begin by exploring history and later request Runtime Context Curation when that becomes necessary. A host that supports this transition can enable it without restoring normal runtime or opening a new nested session.

The exact models for configuration, permission checks, activation, deactivation, and denial remain open. The conceptual objective is not to force every task into a combined configuration; it is to avoid requiring an artificial round trip through normal runtime whenever two compatible capabilities are needed.

### 6.4 Session entry establishes an invariant boundary

At session entry, the host establishes the normal Real-time Runtime Context at that instant as the **entry context**. It also prepares the temporary curation context in which the Agent will work.

The entry context is the logical starting point for all changes to the normal runtime context during that session. If Runtime Context Curation is enabled immediately, its target starts from that entry context. If the capability is enabled only after historical exploration has begun, its target still starts from the **same original entry context**.

For example:

```text
C0: Normal runtime before entering session
    [A, B, C, D]

Curation session:
    Search history → read records P, Q, R → draft note S
    Enable Runtime Context Curation

Editing target:
    [A, B, C, D]           (based on C0)
    NOT [A, B, C, D, P, Q, R, S, ...]
```

Historical search results, temporary reasoning, draft summaries, curation-tool calls, and other material produced during the session belong to the curation context. They are not implicitly part of the normal-context target. The Agent may explicitly select or author material for addition or replacement.

This invariant is essential. Without it, dynamically enabling Runtime Context Curation after a long search might make the Agent inadvertently curate its own temporary working environment rather than the normal context it originally intended to edit.

### 6.5 Session execution

A typical session performs the following logical steps:

- establish the fixed entry context and activate an allowed capability configuration;
- construct or extend a temporary context for curation;
- allow only the operations that belong to the enabled and permitted curation capabilities and other explicitly permitted support facilities;
- inspect historical material and/or the target context;
- maintain historical organization changes and any private-document changes according to their own persistence rules;
- choose material for carry-back and stage target-context edits as applicable;
- exit through a coordinated handoff to normal runtime.

```mermaid
flowchart TD
    N["Normal runtime"] --> E["Enter Curation Session"]
    E --> B["Establish entry context C0"]
    B --> P["Activate allowed capability configuration"]
    P --> W["Work in temporary curation context"]
    W --> X{"Need another capability?"}
    X -->|"Request permitted activation"| P2["Update active capabilities"]
    P2 --> W
    X -->|"Continue current work"| W
    W --> O["Prepare selected outcomes and edits"]
    O --> K["Unified exit"]
    K --> R["Resume normal runtime"]
    W -.-> A["Host archive"]
    B -.->|"Unchanged entry boundary"| P2
```

This is an execution model at the conceptual level, not an asynchronous state machine or scheduling specification. Work may involve repeated model invocations or tool interactions.

### 6.6 Restricted activity and tool availability

The earlier Memory Curation Mode rule remains: memory-related tools and Private DocLib operations are available within an authorized memory-curation environment; unrelated tools and ordinary non-curation activities are not. That is an enforced operational boundary, not merely advice to the Agent.

The shared session architecture generalizes this principle: available tools must correspond to the enabled, permitted curation capabilities and expressly authorized support operations. Combining Memory Curation and Runtime Context Curation increases the available **curation** operations, not unrestricted ordinary runtime permissions.

Examples:

- Searching Full History requires an allowed historical-exploration capability.
- Staging a replacement of target-context material requires an allowed context-editing capability.
- Document operations are limited to the Agent's own Private DocLib when access is permitted.
- An Agent that wants to act on an incoming external notification using an ordinary tool must first return to normal runtime.

The exact tool inventory for Runtime Context Curation, whether access to Private DocLib is available in every context-only configuration, and whether additional fine-grained restrictions are useful remain open. A shared session must not silently expand permissions established for an individual capability.

### 6.7 One curation lifecycle, not implicit nesting

The design does not require nested sessions in order to combine the capabilities. Dynamic activation within the current session is different from entering a new session: it does not create another normal entry context, and it does not silently reclassify session activity as normal memory.

The proposed default is one active Curation Session per Agent. If the temporary context becomes too crowded, the Agent can select the desired outcomes, exit, continue from the resulting normal context, and enter another session if needed. The former Memory Curation no-nesting rule is preserved. Any later support for nesting, suspension, or more elaborate transitions would have to specify their entry-target and visibility semantics explicitly.

## 7. Memory Curation: retrieval, organization, and selection

### 7.1 Purpose

Memory Curation gives the Agent an environment for examining its own chronological history. It can explore a broad range of historical material without being required to return everything it reads to the normal runtime context.

An Agent may enter Memory Curation to find the details of a previous experiment, investigate why a decision was made, look for an earlier conversation, revisit a tool result, organize a period of activity, or develop its own summary of what it learned.

The Agent can simply read. No rule requires it to summarize, modify, or recall every item it discovers.

### 7.2 Search as a replaceable tool

The architecture supports different means of discovering historical material:

| Retrieval method | Typical value |
|---|---|
| Keyword or full-text search | Exact names, identifiers, filenames, error messages, symbols, and specific terminology |
| Semantic or vector search | Related concepts, paraphrases, and passages that express a similar idea using different wording |
| Chronological browsing or navigation | Reconstructing the sequence of a conversation or experiment |
| Agent-authored index | Following an organizational structure deliberately created by the Agent |
| Other future mechanisms | Additional retrieval capabilities as the architecture and host evolve |

The earlier HHM proposal suggested hybrid keyword and vector search; this remains a useful current direction. However, SMA does not prescribe a vector database, embedding model, full-text index technology, ranking algorithm, or hybrid fusion strategy.

Search locates candidates. Finding a candidate is not the same as endorsing it or selecting it for carry-back. An Agent might inspect many records because it wants to compare contradictory historical claims before reaching a decision.

All ordinary historical search and browsing respects the Full History visibility boundary. Internal archived curation transcripts must not become normal search results merely because they contain matching text. Repeated legitimate recall occurrences can be grouped or deduplicated in retrieval presentation without discarding those chronological occurrences from history.

### 7.3 Selection and historical references

An Agent can select historical content for further inspection, organization, or later recall. The preferred conceptual direction permits selection of complete records and reasonably precise portions or ranges rather than assuming that each conversation turn is indivisible.

For example, the Agent might select:

- a single sentence from a previous conclusion;
- a conversation exchange with related messages;
- a tool call and the relevant portion of its result;
- several records spanning a research session;
- a prior Agent-authored summary;
- non-contiguous passages that together support a new working note.

Exact selection granularity, stable references, and representation of non-contiguous or mixed-source selections remain detailed design work. The important requirement is that direct selection preserve the appropriate relationship to the material actually selected.

### 7.4 Annotation

An **Annotation** is Agent-authored information associated with historical material. It provides additional context, commentary, an interpretation, or a remark that the Agent wants to see when revisiting that material.

For example:

> Original record: The proposed parser can assume all messages are complete.

> Annotation added later: This assumption was invalidated by partial-message tests. Revisit the subsequent investigation before relying on it.

The annotation does not replace the original historical text. The Agent may edit or delete its own annotation according to the applicable rules. Annotations are versioned derived information; the exact display and retention of deleted versions remain open. The original history remains unchanged.

### 7.5 Folding

A **Fold** changes the default presentation of a historical record or range. It allows an Agent to reduce the detail displayed during browsing without deleting the underlying original material.

Folding may be performed with or without a summary or an explanation.

For example:

```text
Historical range: extensive output from several experimental tool calls

Fold without a summary:
    [Folded historical range — expand to inspect]

Fold with a summary:
    [Folded historical range]
    Three tests compared buffering approaches; approach B was selected.
    [Expand to inspect original records]
```

These labels are illustrative, not a prescribed presentation format.

The Agent is not required to justify every fold. It may optionally write a brief reason, attach an annotation, or provide a more substantial summary. Folded material remains inspectable and can be unfolded. A fold is not deletion, and omission of a summary does not imply that the folded material has no value.

Folding changes the historical view. Removing a portion from the current operating context is a different operation, even if an Agent elects to do both together.

### 7.6 Summary

A **Summary** is a new Agent-authored representation of historical material. It may summarize events, findings, lessons, or the Agent's current interpretation of an earlier period.

A summary can be used as the default presentation of a folded historical range. It may also exist independently: the Agent may write a summary without folding its source material, or fold a range without writing a summary.

Summaries are separate from the original history, versioned, and revisable. A later summary may differ from an earlier summary without changing the source events. The Agent decides whether a summary is useful and may always inspect the original.

It is important to distinguish a persisted historical-organization summary from a summary explicitly carried into normal runtime. The organizational representation can remain available in the historical view; once selected for carry-back as working material, the carried authored content has a historical identity and may itself be recalled later. Its source semantics are described in Section 9.

### 7.7 Agent-authored index

An **Index** is a persistent navigation structure organized by the Agent. Unlike a search engine, which finds results in response to a query, an index represents a structure the Agent chooses to maintain.

For example, an Agent may group previous material by project, research question, design decision, recurring error, or lesson. A possible index could link to historical ranges, selected records, or summaries. Navigation lets the Agent revisit those items without reconstructing the same search each time.

SMA should not prematurely require that indexes form only a tree, a graph, a flat list, or a single global structure. Multiple indexes, links between indexes, versioning, and reference validity are detailed design topics.

### 7.8 Choosing what to carry back

After exploring historical material, an Agent may choose:

- all of the historical material it considers useful;
- only selected historical passages;
- a new authored conclusion or summary;
- a combination of direct historical selections and authored text;
- no material at all.

The system should not force an unnecessary individual approval step for every inspected record when the Agent is already satisfied with the selected material. At the same time, inspecting a record does not automatically create a normal-runtime recall occurrence unless the applicable carry-back behavior actually selects it.

The exact selection interface and default treatment of inspected material remain open. The semantic boundary is that the normal context receives chosen outcomes, not an indiscriminate transcript of curation activity.

## 8. Runtime Context Curation: editing the future operating context

### 8.1 Purpose and relationship to history

Runtime Context Curation allows an Agent to deliberately reorganize eligible material already present in its normal Real-time Runtime Context. It addresses current working state rather than the preservation or organization of Full History itself.

An Agent may wish to remove obsolete intermediate research, replace a previous working conclusion with a stronger one, compress a long explanatory passage into its own summary, add a previously recalled record, or insert a new note that should be available during subsequent normal activity.

The scope is not restricted to historical passages previously recalled through SMA. Eligible normal-context material can be curated regardless of how it originally entered the context. Host-controlled or structurally protected material is a separate permission and validity concern.

### 8.2 The target is not the curation context

The target is based on the normal context at **Curation Session entry**. During curation, the Agent uses a separate temporary operating context to inspect and stage changes.

```mermaid
flowchart TB
    E["Normal context at session entry"]
    E --> T["Target context: based on entry"]
    E --> W["Temporary curation context"]
    W --> D["Decide remove, modify, add"]
    D -->|"Stage edits to target only"| T
    W -.-> A["Archive internal activity"]
    T --> K["Apply on successful exit"]
    K --> N["Next normal runtime context"]
```

The Agent may see a representation of the target while working, but the two roles remain distinct. Editing a target passage must not remove the Agent's current ability to continue the curation session simply because an equivalent passage is also present in the temporary context.

A checkpoint and an editable representation are useful conceptual descriptions; the actual data structure or copy strategy is not prescribed.

### 8.3 Three fundamental operations

| Operation | Effect on the target context | Historical consequence upon commit |
|---|---|---|
| Remove | Exclude a selected portion from subsequent normal context. | Preserve the original historical material and record that the portion was removed from the context. |
| Modify | Replace or revise a selected portion of the target. | Preserve the prior and resulting content and record their relationship as a later context-modification event. |
| Add | Insert or append selected historical material or newly authored content. | Preserve existing records and record the addition; directly selected historical content retains its source lineage. |

These are semantic operations rather than public API names. A compression can be expressed as a modification that replaces a long passage with a short Agent-authored representation. A correction is another modification. An explicit relocation or other higher-level edit could be introduced later if detailed design requires it.

The exact granularity of eligible passages, structural constraints, insertion positions, and composition of several edits remains open.

### 8.4 Optional related historical organization

When removing or modifying a portion of the target context, the Agent may decide that the corresponding historical material should also be folded or annotated. The Agent may likewise organize relevant historical material when adding something to the context.

For example, when removing an old research transcript from normal context, the Agent could fold the transcript in Full History with a short summary. Later it could expand that range if it needs the original details.

Deletion or modification of the target does not automatically fold or modify its historical source. Folding, annotation, and summaries are separate, optional organization decisions. An operation and its related fold need not have a written explanation. Any historical association must identify the appropriate underlying material without implicitly applying the operation to unrelated history.

### 8.5 Example of staged edits

```text
Entry context: [A, B, C, D, E]

Stage:
    Modify C into C'
    Remove D
    Add F

Candidate target: [A, B, C', E, F]
```

The entry-context records remain historically meaningful. The staged result describes what the Agent wants the next normal operating context to contain, not a rewrite of the past.

On successful commit, Full History preserves the affected before/after content, the removal, and the addition as appropriate historical outcomes. If the Agent selects F directly from an earlier historical record, F's recall provenance is recorded. If C' is newly authored text, it has an independent origin, while the edit relationship identifies the old and new representations.

Before successful commit, a proposed change or abandoned draft belongs to the archived internal session activity. It must not be presented as a normal-runtime context change that already occurred.

### 8.6 Context validity and protected material

The host must retain authority over the validity of the context used for normal execution. A particular model provider may impose limits on context size, message ordering, tool-call/result pairing, system inputs, or other protocol structure.

The ability to curate eligible memory material does not imply authority to alter actual host policy, reassign Agent identity, falsify tool execution, or bypass operational protections. Host-controlled and other structurally necessary portions may need to be protected or reconstructed separately.

This document does not settle exactly which segments are editable or which validation strategies the host uses. It establishes the requirement that context curation produce a valid subsequent normal context while preserving the host's actual execution and permission semantics.

## 9. Historical Provenance

### 9.1 The identity of a recalled occurrence

Suppose a historical tool result is recorded during normal runtime. Days later, the Agent finds that result and carries a portion of it into its operating context. Weeks later, it recalls the same material again.

The original tool result happened only once, but both later recalls are real events in their own right. The chronology may contain several occurrences of related content without implying that the tool ran again or that the original result was newly produced.

SMA automatically maintains provenance relationships for **directly selected historical content** when it is carried back or used as committed target-context material.

### 9.2 Direct Source and Original Source

Two source concepts are distinguished:

- **Direct Source:** the historical record or selected historical portion directly used for this particular recall.
- **Original Source:** the root historical record or portion at the origin of the selected content's chain of direct recalls.

The Direct Source answers, "Which historical occurrence did the Agent select this time?" The Original Source answers, "Where did this directly recalled content originate in its recall lineage?"

These relationships are about the actual selection and lineage of content. They do not automatically identify all evidence that influenced a newly authored interpretation.

### 9.3 Newly authored summaries and notes

If the Agent writes a new summary during curation and carries it into normal runtime, that summary is new Agent-authored content. Its origin is the summary itself. It does not automatically become a direct copy of every historical passage that may have influenced its creation.

When the Agent later directly recalls that summary, the summary becomes the Direct Source of the new recall and is the Original Source if it is the root record in that recall lineage.

In the illustrative representation below, a root record has no earlier Direct Source in the sense of an incoming recall relationship. It is its own origin. This does not imply that a physical database must store a self-reference.

| Record | Historical event | Direct Source | Original Source |
|---|---|---|---|
| A | Original historical record | — (new origin) | A |
| B | Direct recall of A | A | A |
| C | New summary authored by the Agent | — (new origin) | C |
| D | Direct recall of C | C | C |
| E | Direct recall of B | B | A |

```mermaid
flowchart LR
    E["E: recalls B"] -->|"Direct Source"| B["B: recalls A"]
    B -->|"Direct Source"| A["A: original record"]
    E -.->|"Original Source"| A
    D["D: recalls summary"] -->|"Direct and Original Source"| C["C: newly authored summary"]
```

An Agent may also wish to associate an authored summary with supporting evidence selected from history. That kind of author-supplied or semantic association is different from automatic recall lineage and may be designed separately.

### 9.4 Mixed selections and context modifications

A single outcome can combine new authored text with direct historical quotations or selected portions. In principle, the provenance of the directly recalled portions must remain distinguishable from the origin of newly authored portions. If one selection refers to multiple sources, each relevant portion's lineage needs to be preserved as appropriate.

The same distinction applies when a historical selection is used inside a target-context edit:

- If the Agent replaces an old conclusion with a directly selected later historical conclusion, preserve the latter's recall provenance.
- If it writes an entirely new synthesis, the synthesis has its own origin.
- The relationship between the previous target material and the replacement describes the **context modification**. It is not necessarily the recall provenance of the new content.

Exact record identities, selection boundaries, content references, and the representation of mixed outcomes remain detailed design work.

### 9.5 Automatic recording and presentation

When the Agent directly chooses historical material, the history system maintains its provenance without requiring the Agent to manually copy or annotate source identifiers. The source relationships remain available as historical metadata.

The current direction is not to display Direct Source and Original Source automatically inside the normal Real-time Runtime Context. The Agent can receive the selected material without unnecessary provenance metadata consuming its working context. Historical browsing can expose the additional information when appropriate.

This does not mean a recalled message or tool result should be interpreted as a new conversation event or fresh tool execution. The historical semantics and normal-context representation must preserve the distinction even if source metadata is not displayed alongside every passage.

The architecture does not prescribe storing both source concepts separately. A host might store direct relationships and derive the original root, or use another representation that provides equivalent semantics.

## 10. Unified exit, context restoration, and atomic application

### 10.1 Exit is a normal-runtime handoff

A Curation Session ends by transitioning from its temporary curation context back to normal runtime. The host must construct the next normal context from the session's fixed entry context and the explicitly accepted outcomes.

The temporary curation context is not itself the output. In particular, search results, intermediate explanations, tool interactions, discarded drafts, and uncommitted edits are not automatically imported into normal runtime or into the Agent's Full History.

Different configurations produce different kinds of outcomes, but they are handled by a common conceptual handoff. It is useful to distinguish:

- the normal entry context, which is the baseline;
- staged target-context changes, if any;
- the Agent-selected Exit Payload, if any;
- system-generated exit records and summaries;
- persistent changes that have already occurred in independent stores or host facilities.

### 10.2 Memory Curation only

If no target-context changes have been made, the earlier Memory Curation behavior is retained: restore the normal entry context, then append the material selected for the Exit Payload.

As an illustration, consider a normal context containing 1,500 lines of a hypothetical serialized representation. During curation, the temporary context expands to 2,500 lines. The Agent chooses 600 lines of useful historical content and new notes for carry-back.

```text
Normal entry context = 1,500 lines
Temporary curation context = 2,500 lines
Selected Exit Payload = 600 lines

Resumed context before host-generated exit additions:
    1,500 + 600 = 2,100 lines
```

This example is only an analogy. Actual model input may be represented as messages, tokens, structured content, references, or other forms. The contents selected are not necessarily the last 600 lines of the temporary context.

The host adds the session record and applicable summaries independently of the Agent-selected payload. An Agent may exit with an empty payload; the normal entry context is still restored and the system-facing handoff rules still apply.

### 10.3 Runtime Context Curation only

If the session contains target-context changes but no independently selected historical material for carry-back, the next normal working context is based on the target that resulted from the accepted edits.

The result is not obtained by treating the curation context as normal runtime or by appending the entire edit transcript. The host applies the target changes and records their committed historical outcomes. It then presents the applicable normal-runtime-facing exit records.

A context-only configuration may also add material through the explicit Add operation. Such an insertion is part of the target-edit outcome; it need not be represented a second time as an independent Exit Payload.

### 10.4 Combined curation: coordinate edits and carry-back

In a combined session, Memory Curation and Runtime Context Curation do not necessarily produce two unrelated outputs. A historical selection may serve different purposes:

- be appended as independent carry-back material;
- be inserted at a chosen target location;
- replace an outdated statement in the target;
- provide evidence for an Agent-authored replacement;
- be inspected but not carried back at all.

The exit process must respect the Agent's intended use of that material. A directly selected conclusion used to replace another conclusion in the target should not also be appended a second time merely because it was selected during Memory Curation. If the Agent deliberately requests both occurrences, that is a different, explicit outcome.

A conceptual expression of normal-context construction is:

```text
C0          = normal entry context
E           = selected target-context edits
P           = independently selected carry-back material
S           = applicable host-generated exit records and summaries

Cnext       = coordinate_and_apply(C0, E, P, S)
```

This notation is not a function signature or an algorithm. It highlights that the final normal context has one coordinated result, derived from the same entry boundary. The exact placement, ordering, normalization, treatment of conflicts, and representation of selected material remain implementation decisions.

### 10.5 Atomic application and historical consistency

The target-context edits are staged during the session and applied atomically on successful exit. The accepted carry-back material and corresponding historical outcomes must be coordinated with that application.

Conceptually, a successful commit means that the resulting normal context and the recorded context-curation outcomes agree. A failed application must not expose a partially edited normal context as though the full change had succeeded, nor present an uncommitted modification as a historical fact.

This does not require a particular transaction technology. It also does not establish a single transaction spanning all host state.

For example:

- An annotation or document modification that already persisted during curation remains a real operation; restoring the normal context is not, by itself, a rollback of that operation.
- Notifications received during curation are retained by the host regardless of whether target edits are committed.
- Draft target changes that were abandoned remain internal archived activity; they are not committed normal-memory outcomes.

How the host validates, commits, recovers, cancels, retries, and reconciles independently persistent operations is a detailed design question. Observable normal-context state and corresponding historical records must remain consistent.

### 10.6 Exit additions and their sources

| Normal-runtime-facing result | Source | When applicable |
|---|---|---|
| Session Record | Host | Each successful normal-runtime return, including an empty Agent-selected outcome |
| Selected Exit Payload | Agent | Material deliberately carried back independently of target edits |
| Target Context Changes | Agent, applied by host | Selected edits successfully committed |
| Notification Summary | Host notification system | Per the post-session notification presentation rule |
| Private DocLib Change Summary | Host document-change records | When the Agent actually modified Private DocLib during the session |

The session record gives the Agent a concise indication that it has just entered and exited a Curation Session. It is provided even when the Exit Payload is empty, no target-context edits were committed, and no notifications or document changes occurred. The record may identify the capabilities used; the precise presentation remains open.

The session record and summaries are distinct from the Agent-authored or selected material. They are not required to be embedded in the Exit Payload or manually described by the Agent.

Their normal-runtime-facing versions enter Full History as ordinary historical outcomes. The archived session transcript and detailed internal tool activity remain outside ordinary Full History.

### 10.7 Lifecycle diagram

```mermaid
flowchart TD
    E["Normal context captured at entry"] --> T["Prepare target from entry and accepted edits"]
    C["Temporary curation context"] --> V["Select intended outcomes"]
    V --> T
    V --> P["Independent carry-back material"]
    T --> K["Coordinate and validate one context result"]
    P --> K
    K --> A["Atomically apply context outcomes"]
    A --> H["Record corresponding committed outcomes in Full History"]
    A --> R["Resumed normal context"]
    N["Host notifications"] --> S["Host exit records and summaries"]
    D["Actual document changes"] --> S
    S -->|"Present on normal-runtime return"| R
    S -->|"Record the presented outcome"| H
    C -.-> Z["Host session archive"]
```

The different arrows indicate semantic relationships and not the precise ordering of database writes. An implementation must provide a consistent handoff in the presence of failure and concurrency.

## 11. Host-side events and Private DocLib

### 11.1 Notifications during curation

An Agent in a Curation Session may receive **runtime notifications**, not to be confused with ordinary chat messages. A notification can inform the Agent that an event has occurred while the Agent continues memory work.

Receipt of a notification does not expand the session's tool permissions. If acting on it requires an activity outside the allowed curation scope, the Agent must return to normal runtime first.

The host retains the full notification records in its notification system. They are not dependent on whether their content remains present in the curation context. For ATT, the intended direction includes a notification surface or notification center distinct from its existing inbox. This is a host-integration direction, not a claim that the dedicated interface has already been implemented.

### 11.2 Post-session Notification Summary

The earlier Memory Curation rule provides a fixed, automatically generated post-exit notification summary. In the shared-session architecture, the same summary concept can be applied over the entire Curation Session, rather than restarting the notification count if the enabled capability configuration changes.

The intended summary informs the returned Agent of:

- the number of notifications received during its session;
- their sources;
- a brief description of each notification.

For example:

> While you were curating, you received 2 notifications:
>
> - Host scheduler: a scheduled activity is ready.
> - Team service: a request is waiting for review.

The summary is generated by the host and does not imply that the Agent has answered a message or completed the activity described. Full notification records remain available through the host's notification mechanism.

The established direction is an automatic summary that cannot be suppressed per session; there is no need for the Agent to request it separately. The precise handling of zero or very many notifications, timing at the session boundary, and host-specific delivery interfaces remain open. Any host supporting a context-only or combined session should apply consistent session-level notification semantics; capability-specific delivery details still require design.

### 11.3 Why Private DocLib access is different from transient curation material

An ATT Agent has a Private DocLib: a persistent private document library it can use to keep documents, notes, research artifacts, and other information. A host-independent implementation of SMA may integrate with an equivalent facility.

Private DocLib access is part of the established Memory Curation tool surface. Within the permitted operations, the Agent can consult its private documents and modify them while organizing memory.

However, a document operation differs from reading a historical passage into the temporary curation context. A successful document write can persist after the session ends. When the temporary context is discarded, the Agent may lose immediate awareness of which documents it changed, even though the documents themselves remain changed.

The resulting problem is not historical loss but **post-session awareness of durable side effects**.

For example, the Agent may enter curation to investigate earlier research, update a private design document, rename a file, and delete an obsolete draft. It may then exit without choosing any historical material for carry-back. The restored normal context can be identical to its entry context while the document library is no longer identical to the one the Agent last saw during normal runtime.

SMA should ensure that the Agent is told what actually changed.

### 11.4 Private DocLib Change Summary

If the Agent makes successful persistent changes to its Private DocLib during curation, the host produces a **Private DocLib Change Summary** for presentation upon return to normal runtime.

The summary is generated from actual document operations or reliable records of their persistent effects, not solely from a recollection or a self-authored claim produced by the Agent. Merely reading a document does not constitute a modification, and an attempted change that did not persist must not be reported as though it succeeded.

Relevant changes may include document creation, content modification, deletion, renaming, movement, or other persistent operations supported by the host.

An illustrative summary is:

```text
While curating, you changed your Private DocLib:

    Created:  architecture/context-design.md
    Modified: research/memory-notes.md
    Renamed:  drafts/design-draft.md -> archive/early-design.md
    Deleted:  drafts/obsolete-plan.md
```

The intended summary is concise and informative. It need not include the complete contents of every changed document, every intermediate write, or the entire curation activity transcript. The host should retain enough detail through its applicable document and archive facilities to support later inspection where appropriate.

The exact granularity of the summary remains an engineering decision. Several writes to the same document may be consolidated if doing so preserves accurate awareness of what changed. A creation followed by deletion, a rename followed by editing, or a failed attempt followed by a successful retry should not be misrepresented; how net effects and operation sequences are summarized is deferred.

If no document changes occurred, the current direction does not require a change summary stating that nothing happened. The exact empty-case presentation is open.

### 11.5 Independence from Agent-selected carry-back

The Private DocLib Change Summary is a system-generated outcome separate from the Exit Payload. It is presented even if the Agent carries back no historical material and makes no target-context edits.

The rule applies to a shared Curation Session in which Private DocLib operations were permitted and actually performed, regardless of whether Memory Curation, Runtime Context Curation, or both were active at different points in the session. Capability changes do not erase or restart the session's awareness of document modifications.

Returning to normal runtime must not falsely imply that persistent changes were undone. If a session is interrupted or cancelled after document effects have already persisted, the host still needs a way to preserve and communicate those actual effects on the next applicable normal-runtime return. The exact recovery behavior in such cases remains open.

The summary describes the changes to the Agent's own private documents. Access to document bodies, revision histories, or other hosts' equivalent facilities is subject to the applicable host policies and is not defined as unconditional by SMA.

### 11.6 Distinguishing host notifications from document-change summaries

| Aspect | Notification Summary | Private DocLib Change Summary |
|---|---|---|
| Origin | External runtime events received by the Agent | Actual persistent document changes made by the Agent during curation |
| Purpose | Restore awareness of events that occurred | Restore awareness of effects the Agent itself caused |
| Source of truth | Host notification records | Host document-operation or change records |
| Full detail | Host notification facility | Host document facilities and/or session archive |
| Relation to Exit Payload | Independent | Independent |

Both are examples of information the Agent needs after its transient curation context disappears. Neither requires importing the entire session transcript into Full History.

## 12. Worked examples

These examples use fictional records and abstract contexts to illustrate the design. Their literal record identifiers, messages, and ordering are not format requirements.

### 12.1 Case A — recalling historical evidence without editing current context

An Agent is investigating a bug and wants to find an error message that appeared in an earlier experiment. It opens a Memory Curation session, performs keyword and semantic searches, and inspects multiple recorded tool results.

It finds historical record H40, which contains the error message and surrounding output. It decides to carry back only a small passage and a new note explaining what it believes that result means.

During the session:

- the historical source remains unchanged;
- internal search calls, read operations, and draft notes belong to the curation context and host archive;
- the Agent selects the passage from H40 and authors a new note;
- it does not need to enable Runtime Context Curation merely to append the chosen outcome.

When it exits, the entry context is restored and the selected passage and note are appended along with the applicable session record and summaries.

Full History records the recall of the passage with H40 as its Direct Source and Original Source if H40 is its root. The authored note has an origin of its own. The existing historical record H40 remains unchanged. Nothing implies that the original tool ran again.

### 12.2 Case B — finding and replacing an outdated conclusion in a single session

Suppose the normal context contains:

```text
C0:
  A. Current project objective
  B. Earlier conclusion: use design A
  C. Current work plan
```

Full History also contains a later investigation, H95, in which design A was shown to be unsuitable and design B was selected.

The Agent begins Memory Curation, searches for the investigation, and reads H95. It may then decide that simply appending H95 to the old conclusion would make the working context unnecessarily contradictory.

If the host permits dynamic capability activation, the Agent enables Runtime Context Curation in the same session. If dynamic activation is not exposed but a combined configuration is supported, the Agent could instead have entered with both capabilities available.

Crucially, the editing target still comes from C0, not from the expanded curation context containing H95 and its search results.

The Agent stages a replacement at B using a directly selected portion of H95:

```text
Prepared target:
  A. Current project objective
  B'. Later conclusion: use design B
  C. Current work plan
```

It also folds the corresponding obsolete historical material with the annotation, "Superseded in the subsequent investigation." It chooses no independent Exit Payload for the replacement because the selected content is already part of the target edit.

When the Agent exits:

- the host applies the target change atomically;
- the next normal context contains B' in place of B, plus applicable host-generated additions;
- Full History preserves the original conclusion, the later investigation, and the committed context-modification outcome;
- the directly selected replacement has H95 as its Direct Source and, if H95 is a root record, its Original Source;
- the folded old history remains inspectable;
- the internal searches and staged-edit transcript remain in the host archive.

This achieves the practical objective with one curation entry and one exit. It does not erase the old decision, repeat the experiment, or append duplicate content merely because both curation capabilities were involved.

### 12.3 Case C — reducing context without summarizing every removed item

An Agent's normal context contains a large amount of prior experimental output. It enters a context-curation configuration, inspects the target, removes several portions no longer needed for ongoing work, and replaces another long passage with a short Agent-authored conclusion.

It can fold the associated historical ranges with no summary, or with a summary for only the material it finds worth describing. It may decline to annotate some removals.

Upon successful exit, the normal context is shorter in the intended way. Full History retains the original historical material, the committed removals and replacements, and the new authored conclusion. The Agent can later reopen the full experimental history if it needs to investigate the conclusion again.

No operation requires destruction of history or mandatory model-generated summaries of every discarded context segment.

### 12.4 Case D — persistent document changes with an empty Exit Payload

An Agent enters Memory Curation to review earlier research. It reads several historical records, corrects a private project document, creates a new note in Private DocLib, and decides that all useful information has already been incorporated into its documents.

It exits with an empty Exit Payload and no target-context changes.

The host restores the entry context. It adds the session record and, because successful Private DocLib changes occurred, presents a concise summary of the actual corrected and newly created documents. If external notifications arrived, the host also presents the notification summary according to the session rule.

The durable documents remain changed even though the temporary curation context is no longer active. The Agent can continue ordinary work with awareness of those changes. The entire internal document-tool transcript is not copied into ordinary Full History.

### 12.5 Case E — a recall of a recall

At time t1, an Agent obtains historical record A during ordinary work. At t2, it recalls A, producing historical occurrence B. At t3, it selects B from its history rather than directly selecting A.

The new recall at t3 has B as Direct Source and A as Original Source. Full History records all three occasions in chronological order. The system does not collapse them into one event merely because the text may be similar.

If an ordinary retrieval result later groups A, B, and the newer recall for convenience, the chronology and relationships remain intact underneath that presentation.

## 13. Relationship to earlier designs and initial implementation

SMA developed from earlier ATT memory discussions, including the proposal titled *Hybrid Semantic Memory and Recall Curation* (HHM). HHM was an earlier design direction rather than the formal implementation specification for SMA. The current architecture retains useful ideas but is not bound to the earlier proposal's exact types, APIs, or workflows.

| Earlier concept | Status in SMA v0.4 |
|---|---|
| Hybrid keyword and semantic/vector retrieval | Retained as a useful retrieval direction, not a defining storage technology. |
| Immutable Journal and Segment | Retained as the foundation principle of preserving historical source records; exact mapping into SMA remains open. |
| Derived Memory Cards, compacted episodes, and reflections | Earlier candidate representations; SMA's current annotation, summary, folding, and index concepts do not require adopting those exact types. |
| Isolated Inspection | Inherited proposal; not assumed equivalent to the interactive Curation Session and not yet reconsidered in detail. |
| Recall Disposition (Dismiss, Condense, Retain, Promote) | Its motivation is reflected in selective carry-back and the broader target-context curation capability; the old operations and state model are not automatically adopted. |
| Agent Reflection | Recording lessons and new interpretations remains an Agent choice; a distinct reflection facility is not settled. |
| Tool Episode Compaction | Remains open; the ability to summarize or fold historical tool activity does not by itself prescribe an automatic compaction policy. |
| Tool episodic capture policies | Remain open within the current principle of retaining complete recorded normal-runtime tool results. |
| Forgetting and supersession | Non-destructive folding and context removal or modification are now defined concepts; broader policy and representation remain open. |
| Provenance | Direct Source and Original Source for directly recalled material are part of the current design. |
| Persistence and recovery | Required topics; the conceptual consistency and atomic-application boundary is specified, while implementation mechanisms remain open. |

The historical comparison is intended to explain the evolution of the design. It is not necessary to understand SMA's behavior from the earlier proposal.

The current plan is to develop SMA within ATT initially. The intention is to use real Agent execution to validate the memory model, curation lifecycle, and host integration, while keeping the conceptual and dependency boundaries suitable for later extraction into a separate project. SMA's applicability should not depend on ATT-specific organization or governance semantics.

## 14. Open questions and detailed-design work

The conceptual architecture establishes intended behaviors and distinctions, not a complete engineering contract. The following topics deliberately remain open. Their inclusion does not imply that all are blockers for a first implementation.

### 14.1 Historical identity, retention, and visibility

- What exact units are addressable: a record, message, turn, tool group, range, or arbitrary subrange? How are non-contiguous selections represented?
- How are large tool results and attachments retained and made inspectable?
- How does historical browsing present original records whose content is already present in the current context, without introducing a current-context mirror?
- Should Full History and the Curation Session Archive use separate physical storage or a unified underlying store with distinct access rules?
- Which archive inspection, retention, privacy, and administrative controls are required beyond ordinary Agent-visible memory?

### 14.2 Retrieval and historical organization

- Which keyword, semantic, chronological, and other retrieval methods should the initial implementation provide? What ranking, filtering, fallback, pagination, and retrieval limits are appropriate?
- How are embedding models and indexes versioned? How are repeated recalls grouped while preserving their individual chronological meaning?
- How are annotation, summary, and fold versions represented, and what happens to derived information after editing or deletion?
- Can annotations or folds span overlapping or multiple ranges? Can multiple summaries exist for the same material?
- What index structures, navigation operations, cross-links, and versioning rules are useful? How are references kept valid?
- Which inherited reflection, compaction, forgetting, or supersession ideas should be revisited?

### 14.3 Provenance

- How are Direct Source and Original Source represented for selected portions, mixed-source content, and repeated recalls?
- Should Original Source be persisted explicitly, derived from direct relationships, or represented another way?
- How should the historical view expose source information without unnecessarily adding it to the normal context?
- What additional author-supplied associations between summaries and supporting evidence, if any, should be supported?

### 14.4 Capability configuration and session lifecycle

- What is the configuration model for Memory Curation, Runtime Context Curation, their combination, and supported dynamic activation or deactivation?
- How do host policy and Agent requests determine permitted and active capabilities?
- What exact tools are available in each configuration, and how are capability transitions validated and communicated to the Agent?
- Which Private DocLib operations are available in each configuration, especially context-only sessions?
- How are cancellation, interruption, session re-entry, temporary-context limits, recovery, and mode transitions handled? Should the proposed single-session/no-nesting rule be extended or refined?
- Which details are needed in the Agent-facing session record?

### 14.5 Target-context editing and unified exit

- How does the host capture the entry context and expose an editable target without requiring an unnecessary physical copy?
- Which normal-context elements are eligible for removal, modification, or addition, and which system-managed or protocol-bound elements are protected?
- How do selection, staged edit composition, insertion positions, and validation work for multiple edits?
- How should simultaneous carry-back and target edits be coordinated, including conflicting instructions and mixed-source outcomes?
- What are the size and format limits for selected material and the resulting context across different model adapters?
- How are context commits and historical records made recoverably consistent? How are interrupted commits, duplicate exit attempts, retries, cancellation, and partial failure addressed?
- How do independently persistent folds, annotations, summaries, indexes, and document operations interact with an abandoned context-edit attempt?

### 14.6 Notifications and Private DocLib outcome reporting

- How does the host deliver notifications during curation without enabling unrelated activity?
- How are notifications near session entry or exit assigned to the session, and how are very large notification summaries bounded or paginated?
- What is the exact empty-case presentation, source information, and ordering of host-generated exit summaries?
- How does Private DocLib expose reliable committed changes, including renames, moves, deletions, repeated writes, retries, or creation followed by deletion?
- Should document changes be presented as a concise net-change summary, a grouped operation sequence, or another form? How is the final state and the Agent's contribution made clear?
- How should completed private-document changes be reported after an interrupted or cancelled curation session?
- How much detail should be presented directly, and which details should remain accessible through document or archive facilities?
- What Agent Guidance, if any, is useful for large-scale document modifications?

### 14.7 Host independence and integration

- Which concepts and interfaces belong to SMA itself, and which are supplied by ATT or another host?
- What are the boundaries between SMA, ATT, ATT Runtime, existing SEM facilities, model adapters, and host-provided communication mechanisms?
- How do Agent identity, lifecycle, permissions, asynchronous activity, and persistence constrain historical access?
- Which guarantees should host integration tests establish before the conceptual architecture is considered validated?
- What criteria would justify extracting SMA into an independent project?

### 14.8 Suggested next phase

A possible progression from conceptual design to detailed design is:

1. Formalize the host-independent memory, provenance, session, context, and outcome contracts.
2. Design historical selection, retention, organization, retrieval, and visibility interfaces.
3. Define configurable curation capabilities, the fixed entry-target boundary, and the unified exit behavior.
4. Specify host integration for permitted tools, notifications, Private DocLib change tracking, and persistent organization.
5. Define context validity, durability, cancellation, recovery, and consistency requirements; design tests around those guarantees.
6. Implement and validate within ATT while preserving the intended independence of SMA.

This is a suggested design sequence, not a project schedule or a statement of implementation progress.

## 15. Summary of the conceptual contract

SMA's central idea is that an Agent can deliberately manage its own recorded history and its current operating context without confusing the two.

The current design can be summarized as follows:

1. **Full History is chronological and non-destructive under curation.** It preserves original normal-runtime events and explicit accepted curation outcomes. Historical organization or context editing does not rewrite previous occurrences.
2. **The Real-time Runtime Context is mutable and bounded.** It is the material currently used for execution, not the Agent's entire historical memory. The current context is not repeatedly inserted as a historical snapshot.
3. **Search is a capability, not the architecture.** Keyword search, vector search, chronological browsing, Agent-authored indexes, and future retrieval mechanisms serve discovery without deciding what is true or useful for the Agent.
4. **The Agent can organize history.** Annotations, folds, summaries, and indexes supplement the original material. A fold does not require a summary or a reason, and the original remains inspectable.
5. **Historical recall preserves provenance.** Direct Source identifies the historical material selected immediately; Original Source identifies the origin of its direct recall lineage. Newly authored content has its own origin. Provenance is maintained historically without requiring automatic display in the active context.
6. **Curation capabilities are composable.** Memory Curation and Runtime Context Curation have distinct semantics but can be enabled separately or together within a shared configurable session. Supported dynamic capability activation should not require an unnecessary normal-runtime round trip.
7. **The entry-context boundary is fixed.** Runtime Context Curation edits the normal context from the moment the Curation Session began, even if the capability is activated later. It never edits the temporary curation context through those target operations.
8. **Curation has a restricted operational boundary.** Only permitted curation and explicitly authorized support operations are available; capability composition does not grant ordinary runtime permissions.
9. **The exit result is deliberate and consistent.** The Agent selects carry-back material and stages context removals, modifications, and additions. The host coordinates their intended use and atomically applies committed context changes, preserving corresponding historical outcomes.
10. **The host archives internal curation activity.** Internal session records are not ordinary Agent-accessible Full History and are not automatically carried back into normal runtime.
11. **Independent durable effects survive context restoration.** Historical organization and permitted Private DocLib changes are not undone solely because the temporary context is discarded.
12. **Host-generated summaries restore awareness.** A returned Agent receives the session record and applicable notification summary, and is informed of actual persistent Private DocLib changes even if it chooses an empty Exit Payload.
13. **SMA is intended to be host-independent.** ATT is its initial planned implementation and validation environment; the underlying concepts do not require ATT-specific organizational or governance structures.
14. **Engineering choices remain open.** Physical storage, API shape, detailed configuration, model-context representation, retrieval algorithms, persistence mechanisms, and recovery protocols are the subject of subsequent design and implementation work.

The architecture consequently treats historical memory as more than a collection of searchable fragments, and operating context as more than an automatically expanding message list. It introduces a controlled relationship between the two: an Agent can revisit what it experienced, organize it in its own way, and deliberately decide how selected historical knowledge and revised working material should influence its subsequent activity, while preserving the record of what actually happened.

---

*End of Conceptual Design v0.4.*
