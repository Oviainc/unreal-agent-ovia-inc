# Unreal Agent, on the OVIA shelf

> **Ovia Inc fork.** This repository is a fork of [unreallabsai/unreal-agent](https://github.com/unreallabsai/unreal-agent), kept by Ovia Inc Studio Lab. Upstream credit: Unreal Labs AI and the upstream contributors. Licence: MIT (see LICENSE in this repository). This repository holds no image assets of its own, so this header carries no picture rather than an invented one.

## What this is, and why we hold it

Unreal Agent is an async-first agent harness written in Go. A coordinator persists accepted inputs, runs model turns, resolves tool translators through a registry and dispatches committed operations to an operation manager built for durable, asynchronous execution. Sessions are append-only persisted histories that can be forked, an inbox deduplicates inputs by caller supplied identifiers, and a context builder assembles model input in memory while recording anything omitted, truncated or compacted.

On our shelves Unreal Agent is a core seat in the agent harnesses group. Harness shape decides whether agent work survives crashes, retries and long tasks, and this design treats those questions as first class mechanics rather than as wrappers around a model call.

## Story

The upstream project opened on September 21, 2026, from Unreal Labs AI, with the library, executables and benchmark runners laid out from the start. We forked the project on September 24, 2026, at the September 2026 snapshot, for the collection to study a harness where durability is the design centre. What we evaluate: scheduling and operation durability under failure, session forking and recovery, the translator discipline that keeps tool validation synchronous and free of input and output side effects, the context builder record of omitted material, and benchmark behaviour against the other harness seats in the collection. The fit runs across our work in AI agents, where this is a direct harness candidate; context engineering, where assembly and omission records are core mechanics; BI and data work, where long running operations need durable state; and virtual production, where render and pipeline tasks run asynchronously by nature.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines: des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout. Unreal Agent occupe, sur nos étagères, un siège central du groupe des harnais d'agents: un harnais asynchrone en Go, avec sessions persistantes qui se ramifient, opérations durables et un constructeur de contexte qui consigne ce qui est omis. Nous évaluons la planification, la reprise après panne, la discipline des traducteurs d'outils et le comportement en banc d'essai. Licence: MIT; tout le crédit revient à Unreal Labs AI et aux contributeurs amont.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier ámbito: sistemas que responden, aprenden, crean, sumergen, aseguran y duran, todo gestionado de principio a fin. Unreal Agent ocupa, en nuestros estantes, un asiento central del grupo de arneses de agentes: un arnés asíncrono en Go, con sesiones persistentes que se ramifican, operaciones duraderas y un constructor de contexto que registra lo omitido. Evaluamos la planificación, la recuperación tras fallos, la disciplina de los traductores de herramientas y el comportamiento en bancos de pruebas. Licencia: MIT; todo el crédito es de Unreal Labs AI y de los colaboradores originales.

## OVIA modifications and sync

Our modifications are limited to this README header and repository metadata unless stated otherwise. The code is unchanged from the fork point. Sync status at this pass, December 7, 2026: diverged, ahead 1 documentation commit, behind 54 upstream commits. No sync was applied in this pass; a reviewed sync is the recommendation. Upstream ships no translated README editions of its own.

Related in the collection: orca-ovia-inc carries the parallel fleet seat beside this harness, and the decision model forks in the collection supply the typed decision layer a harness like this one can call.

---
# Unreal Agent

An async-first agent harness from Unreal Labs.

- [harness/](harness/) — the library.
- [cmd/](cmd/) — executables that use the library.
- [benchmarks/](benchmarks/) — benchmark runners.

## Glossary

- **Input**: an event with a caller-supplied globally unique ID that remains
  stable across redeliveries.
- **Inbox**: session-scoped, in-memory deduplication of external, control, and
  crash inputs.
- **Session**: append-only persisted history that can be forked.
- **LLM turn**: the coordinator-managed sequence around one logical LLM request.
- **Tool**: a capability described by a schema and bound to a translator.
- **Tool call**: a model-produced request to use a tool.
- **Tool translator**: validates a tool call and translates it into one or more
  operations. It runs synchronously on the coordinator's event loop and must not
  perform I/O or suspend the loop.
- **Tool call status**: the translation outcome: a validation error or references
  to submitted operations. Operation execution state is tracked separately;
  the translator formats these into a model-facing result.
- **Operation**: a serializable description of work produced by a tool translator
  for asynchronous execution. Implementations are encouraged to use the available
  [primitives](harness/primitives/).

## Components

| Component | Responsibility |
| --- | --- |
| Session inbox | Volatile, session-scoped input idempotency. |
| Coordinator | Persist accepted inputs, run LLM turns, resolve tool translators through the registry, and dispatch committed operations. |
| Session store | Persist canonical session history and operation state; support recovery and forks; atomically record tool-call status with operations. |
| Context builder | Statefully assemble model input in memory. Return the model input together with a record of anything omitted, truncated, or compacted. Perform no I/O and accept no persistence dependencies. |
| LLM Adapter | Send prepared model input to a provider and return a normalized completed response. Own authentication, cancellation, and provider errors. |
| Tool registry | Own the fixed Bash, ViewImage, and skill-use definitions and their translators; expose the host-selected set. |
| Tool translator | Validate a tool call and produce its status and operations. Format a recorded call status and prepared operation output into model results. Perform no I/O. |
| Operation manager | Actor runtime for durable operations. The local implementation is swappable. |

## Extending the harness

Harness components are composable, and alternative implementations of their interfaces are encouraged.

We intend to preserve these invariants:

- Session-store items are serializable, and the storage format is versioned.
- We'll do our best to maintain backwards compatibility for sessions.
  An unsupported session version will always cause an explicit error on resume.
- Operations are versioned and always serializable.

For example, a proxy operations manager can send serialized operations to a
local operations manager running in a process inside a remote sandbox, allowing
tools to execute there.
