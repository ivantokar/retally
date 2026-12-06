# Retally

**Resumable LLM requests for Swift.**

Retally is a lightweight, provider-agnostic Swift library designed to bring request-level checkpointing and recovery to LLM-powered applications.

Instead of repeating every model request when a workflow fails, Retally aims to persist completed responses and reuse them when the application resumes the same work. Your application owns the workflow; Retally owns the request-level recovery mechanism.

> **Project status:** Early development. This README describes the intended design and scope. No public package release or stable API is available yet.

## Why Retally?

AI workflows rarely consist of a single model request. Research pipelines, document processing, content generation, and agent-based applications can make many independent or sequential requests before producing a final result.

A timeout, rate limit, provider error, or application restart can interrupt the workflow after several requests have already succeeded. Running everything again consumes additional tokens, increases latency, and may produce different intermediate results.

Retally is designed to preserve completed work so that a restarted workflow can reuse it.

## Recovery in practice

Imagine a research workflow that analyses five documents. The fifth request fails with a temporary provider error. When the workflow is run again using the same request identities, the first four responses can be recovered from persistent storage.

```mermaid
flowchart TD
    subgraph first["First execution"]
        A1["Request 1 · saved"] --> A2["Request 2 · saved"] --> A3["Request 3 · saved"] --> A4["Request 4 · saved"] --> A5["Request 5 · failed"]
    end
    A5 --> R["Restart workflow"]
    subgraph second["Second execution"]
        B1["Request 1 · recovered"] --> B2["Request 2 · recovered"] --> B3["Request 3 · recovered"] --> B4["Request 4 · recovered"] --> B5["Request 5 · new API call"]
    end
    R --> B1
    B5 --> C["Workflow continues"]
    classDef saved fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef recovered fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef failed fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A1,A2,A3,A4 saved
    class B1,B2,B3,B4 recovered
    class A5 failed
```

In this example, recovery requires **one new provider request instead of five** — 80% fewer API calls during the second execution, assuming all four checkpoints remain valid.

## How it works

At the request boundary, Retally checks whether a valid completed result already exists. If it does, the result is returned without calling the provider. Otherwise, the application-supplied operation executes, its result is validated, and the completed response is persisted before being returned.

```mermaid
sequenceDiagram
    participant App as Application
    participant R as Retally
    participant S as Result store
    participant P as LLM provider
    App->>R: Execute request with identity
    R->>S: Look up checkpoint
    alt Valid checkpoint exists
        S-->>R: Persisted response
        R-->>App: Recovered result
    else Missing or invalid checkpoint
        S-->>R: Cache miss
        R->>P: Run supplied operation
        alt Successful and valid response
            P-->>R: Response
            R->>S: Persist completed result
            alt Write succeeds
                S-->>R: Write confirmed
                R-->>App: Fresh result
            else Storage failure
                S-->>R: Write error
                R-->>App: Report failure
            end
        else Request or validation fails
            R-->>App: Report failure
        end
    end
```

The provider interaction is conceptual: Retally does not need to implement the provider client itself. A caller supplies the operation and the information required to identify its result.

## Where Retally fits

```mermaid
flowchart TD
    A["Application / agent harness"] --> W["Workflow orchestration"]
    W --> R["Retally · request checkpointing"]
    R --> P["Provider SDK or custom LLM client"]
    P --> L["LLM provider"]
    R <--> S[(Persistent result store)]
    classDef focus fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    class R focus
```

Retally is a building block for **durable AI execution**, not a complete execution engine. It is intended to work with direct model calls, deterministic pipelines, or agent frameworks without requiring a particular orchestration architecture.

## Design goals

- **Provider independence.** Work with existing LLM clients and custom request implementations.
- **Stable request identity.** Fingerprint the effective request, including inputs, model, configuration, and relevant context, so changed requests do not accidentally reuse stale responses.
- **Persistent checkpoints.** Preserve completed results across application restarts using a replaceable storage abstraction.
- **Explicit recovery.** Let callers distinguish recovered results from freshly executed requests and deliberately bypass or invalidate a checkpoint.
- **Validation before persistence.** Store only completed results that satisfy the caller's acceptance criteria.
- **Transparent failures.** Surface provider, validation, and storage failures rather than treating them as successful checkpoints.
- **Swift-native ergonomics.** Keep the public API small and suitable for asynchronous Swift applications.

## Checkpointing is not just caching

Both approaches reuse previously computed results. The difference is the intent and lifecycle: a cache typically optimises repeated access; a checkpoint preserves the completed work of an execution so it can be recovered.

| | Conventional response cache | Retally's intended checkpoint model |
| --- | --- | --- |
| Primary purpose | Reduce repeated computation | Recover completed work |
| Identity | Cache key | Request identity and execution context |
| Lifetime | Often TTL or eviction driven | Defined by the caller's recovery policy |
| Restart recovery | Depends on cache persistence | A primary design goal |
| Regeneration | Cache bypass or eviction | Explicitly controlled by the caller |

Retally cannot guarantee exactly-once execution: if a process stops after a provider completes a request but before its response is durably written, that request may need to run again. It also does not make external side effects replay-safe.

## Use cases

- Multi-step research and content generation.
- Batch document analysis, extraction, and classification.
- Structured output generation with validation.
- Agent harnesses that need to recover completed model requests.
- Local-first applications that must survive interruptions or restarts.

## Project scope

The initial release is intended to include:

- [ ] Request fingerprinting and checkpoint lookup.
- [ ] Persistent response storage with a file-based implementation.
- [ ] Caller-defined response validation.
- [ ] Explicit checkpoint invalidation and regeneration.
- [ ] Recovery metadata and metrics.
- [ ] Clear error handling and recovery tests.

Potential later work includes in-flight request deduplication to avoid concurrently executing identical requests within an appropriate scope.

### Non-goals

Retally is not an LLM provider SDK, agent framework, graph executor, workflow scheduler, RAG framework, or general-purpose distributed durable execution system. It does not own workflow state, select the next agent action, or automatically replay side-effecting tools.

## Data and privacy

Persistent responses may contain sensitive application or user data. Storage location, access, retention, and deletion policies must be considered by integrating applications. Checkpoints should be scoped appropriately to prevent results being reused across unrelated users or executions.

## Getting started

Installation instructions and Swift API examples will be added when the first package release is available.
