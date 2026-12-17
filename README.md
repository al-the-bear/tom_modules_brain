# Tom Brain Modules

The framework packages of Tom Brain that other Tom components build on: the
shared contracts, the property-graph memory and the LLM and embedding
substrate. Tom Assistant's brain (its access, configuration, procedures,
run loop and observatory) and the TomSpecs scripting engine's memory plane
both take them from here.

> **Attribution.** The Tom Framework is developed by Peter Nicolai Alexis Kyaw.
> These packages are BSD-3-Clause licensed.

## The packages

| Package | What it holds |
| --- | --- |
| [`tom_brain_shared`](tom_brain_shared/README.md) | The shared types: ids, events, memory nodes and edges, recall queries and results, memory configuration and profiles. Plain Dart, no storage. |
| [`tom_brain_memory`](tom_brain_memory/README.md) | The self-organizing property-graph memory: storage on SQLite with sqlite-vec vectors, retrieval, the cognitive agents and sleep cycles, the MCP server, multi-machine sync and backup. |
| [`tom_brain_substrate`](tom_brain_substrate/README.md) | The substrate: the LLM provider abstraction, roles and personas, the embedding service, web tools and the MCP client. |

`tom_brain_shared` depends on nothing here; `tom_brain_memory` and
`tom_brain_substrate` depend on it. All three build on Tom Core
(`tom_core_kernel`, `tom_core_server`), `tom_core_agentic`, `tom_llm` and
`tom_basics`, so they belong to the framework layer (`tom_ai`) and depend on
no application.

## Working on them

Each package has its own README, `_agent_guidelines/` and tests
(`testkit :test` in the package). `prerequisites.yaml` names what the tests
need beyond Dart.
