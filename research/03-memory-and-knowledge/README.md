# 03. Memory & Knowledge

What should the core remember after an encounter, how can it retrieve the memory later, and how can it correct an error? One memory framework may cover several subgroups.

## 03.01 Memory Architectures

Long-term Memory, Working Memory, Episodic Memory, Semantic Memory, Procedural Memory, Spatial Memory, Autobiographical Memory, Social Memory.

In the proposed model, an episode records the event time, place, participants, and source. Several episodes can refer to the same person or object. [Memory design](../../docs/memory-design-2026-11-18.md)

## 03.02 Storage & Indexing

Vector Databases, Graph Databases, Relational Databases, Multimodal Storage, Hybrid Storage, Semantic Indexing.

SQLite is a candidate for the first demo. An earlier local FTS5 text query found a record in an in-memory database. Retrieving events after a process restart is a success criterion for the proposed demo. [FTS5 check and storage proposal](../../docs/memory-design-2026-11-18.md)

## 03.03 Knowledge Representation

Knowledge Graphs, Temporal Knowledge Graphs, Entity Resolution, Knowledge Extraction, World Representation, Hierarchical Knowledge.

One mug can have several descriptions, and two mugs can share a color. For an ambiguous observation, the proposal keeps the possible matches and records the source of any later clarification. [Object identity](../../docs/memory-design-2026-11-18.md)

## 03.04 Memory Management

Memory Encoding, Memory Classification, Memory Retrieval, Memory Consolidation, Memory Importance, Memory Decay & Forgetting, Memory Conflict Resolution.

The proposal distinguishes how easily an episode can be retrieved, how important it is, and how long its source image is retained. [Retrieval and forgetting](../../docs/memory-design-2026-11-18.md)

[Research catalog](../README.md) · [Technology registry](../TECHNOLOGY_REGISTRY.md)
