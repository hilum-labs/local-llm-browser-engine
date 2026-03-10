# local-llm-web-core

WebGPU runtime core for local LLM inference and on-device AI.

`local-llm-web-core` is an open source runtime core focused on running large language models in web applications with WebGPU, efficient memory management, model loading, kernel execution, and client-side runtime design.

## What It Is

- WebGPU runtime core for LLM execution
- Low-level package behind `local-llm-web`
- Foundation for client-side transformer inference
- Runtime-focused layer for web model execution

## Planned Scope

- WebGPU device abstraction
- GPU buffer and memory management
- SafeTensors model loading and caching
- WGSL kernels for transformer inference
- Graph execution for prefill and decode
- Tokenization and sampling support

## Why It Exists

- Web SDKs need a serious runtime core, not thin wrappers
- WebGPU model execution needs dedicated runtime infrastructure
- Local AI on the web requires predictable memory, caching, and kernel control
- This repository isolates runtime concerns from SDK ergonomics

## Use Cases

- Web-native LLM runtimes
- WebGPU inference research and engineering
- Local-first AI applications
- Client-side transformer execution
- Runtime-level experimentation for model loading and dispatch

## Status

Active development. This repository is the runtime core for web LLM inference.

The higher-level SDK lives in [`local-llm-web`](https://github.com/hilum-labs/local-llm-web).

## Related Repositories

- [`local-llm-web`](https://github.com/hilum-labs/local-llm-web): web JavaScript SDK
- [`local-llm`](https://github.com/hilum-labs/local-llm): Node.js local LLM runtime
- [`hilum-local-llm-engine`](https://github.com/hilum-labs/hilum-local-llm-engine): native C/C++ inference engine
