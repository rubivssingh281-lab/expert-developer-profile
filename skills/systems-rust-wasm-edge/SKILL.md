---
name: systems-rust-wasm-edge
description: >-
  Use this skill when building cross-platform core libraries in Rust (UniFFI for iOS/Android), compiling WebAssembly (Wasm Component Model, Proxy-Wasm, Edge Workers), or architecting offline-capable local-first sync engines with CRDTs (Automerge/Yrs) and embedded SQLite.
trigger_patterns:
  keywords: ["rust", "wasm", "webassembly", "wasi", "uniffi", "crdt", "local-first", "automerge", "yrs", "edge computing", "cloudflare workers", "proxy-wasm", "ffi", "sqlite"]
  file_globs: ["**/Cargo.toml", "**/*.rs", "**/*.wit", "**/wrangler.toml", "**/*crdt*"]
  architectural_intents: ["rust-cross-platform-core", "wasm-edge-compute", "local-first-crdt-sync", "proxy-wasm-filter"]
theta_bindings:
  governing_parameters: ["sigma", "rho", "delta"]
  parameter_mappings:
    sigma:
      local-edge: "Single-device Rust core + embedded SQLite + local-first CRDT document state"
      startup-1k-rps: "Rust/Wasm Edge sync relays on Workers/Spin with WebSocket delta streaming"
      growth-10k-rps: "Multi-region Edge Wasm gateways + Proxy-Wasm telemetry filters + compacted CRDT snapshots"
      hyperscale-100k-rps: "Global distributed edge mesh with encrypted zero-knowledge CRDT state vectors and regional storage tiering"
cross_skill_hooks:
  upstream:
    - skill: "frontend-fullstack-engineering"
      contract: "Exposes Wasm bindings and local-first optimistic state engines to React/Next.js and mobile UIs"
  downstream:
    - skill: "cybersecurity-appsec"
      contract: "Enforces memory safety, zero-copy capability sandboxing (WASI), and end-to-end encrypted sync payloads"
    - skill: "devops-engineering"
      contract: "Packages Envoy Proxy-Wasm filters and edge Wasm modules with deterministic reproducible builds"
lazy_references:
  - file: "references/rust-wasm-component-model.md"
    condition: "Activated when building shared Rust cores with UniFFI (Swift/Kotlin), Wasm Component Model (WIT), or Envoy Proxy-Wasm plugins"
  - file: "references/local-first-crdts-and-edge-sync.md"
    condition: "Activated when designing offline-first apps, CRDT merge math (Automerge/Yrs), or Edge Wasm delta-sync relays"
---

# Systems, Cross-Platform Rust, WebAssembly & Local-First Edge Skill

Authoritative knowledge base for building universal, memory-safe, offline-capable software across mobile, web, and global edge networks:
- **Universal Rust & Wasm Portability** — [Rust Core, UniFFI & Wasm Component Model Reference](./references/rust-wasm-component-model.md)
- **Offline-First Convergence & Edge Relays** — [Local-First CRDTs & Edge Computing Reference](./references/local-first-crdts-and-edge-sync.md)

---

## 1. The Universal Core Architecture

1. **Write Once in Rust, Run Everywhere**: Centralize cryptography, validation, sync state machines, and parsing inside one memory-safe Rust crate (`no_std`-friendly where needed) instead of duplicating subtle bugs across Swift, Kotlin, and TypeScript.
2. **Typed Cross-Language Boundaries**: Generate native Swift/Kotlin bindings via **UniFFI** and browser/edge interfaces via **WebAssembly Interface Types (WIT)**.
3. **Local-First Primary Storage**: Treat the local embedded database (SQLite/OPFS) as the source of truth for UI responsiveness (`120 FPS`), synchronizing deltas asynchronously via **CRDTs** through microsecond-cold-start **Edge Wasm** relays.
