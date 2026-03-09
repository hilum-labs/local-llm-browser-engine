# local-llm-browser-engine

WebGPU browser engine for local LLM inference and on-device AI.

`local-llm-browser-engine` is an open source browser inference engine focused on running large language models with WebGPU, efficient memory management, model loading, kernel execution, and browser-native runtime design.

## What It Is

- Browser inference engine for LLM execution
- WebGPU runtime for local AI workloads
- Engine layer behind `local-llm-browser`
- Foundation for client-side transformer inference

## Planned Engine Scope

- WebGPU device abstraction
- GPU buffer and memory management
- SafeTensors model loading and caching
- WGSL kernels for transformer inference
- Graph execution for prefill and decode
- Tokenization and sampling support

## Why It Exists

- Browser SDKs need a serious engine layer, not thin wrappers
- WebGPU model execution needs dedicated runtime infrastructure
- Local AI in the browser requires predictable memory, caching, and kernel control
- This repository isolates engine concerns from SDK ergonomics

## Use Cases

- Browser-native LLM runtimes
- WebGPU inference research and engineering
- Local-first AI applications
- In-browser transformer execution
- Engine-level experimentation for model loading and dispatch

## Status

Active development. This repository is the engine core for browser LLM inference.

The higher-level SDK lives in [`local-llm-browser`](https://github.com/hilum-labs/local-llm-browser).

## Related Repositories

- [`local-llm-browser`](https://github.com/hilum-labs/local-llm-browser): browser JavaScript SDK
- [`local-llm`](https://github.com/hilum-labs/local-llm): Node.js local LLM runtime
- [`hilum-local-llm-engine`](https://github.com/hilum-labs/hilum-local-llm-engine): native C/C++ inference engine

## Keywords

WebGPU inference engine, browser LLM engine, local LLM engine, on-device AI, browser AI runtime, client-side inference, transformer engine.
