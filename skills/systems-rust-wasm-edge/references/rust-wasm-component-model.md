# Rust Universal Core, UniFFI Cross-Platform & Wasm Component Model

Authoritative manual for sharing one memory-safe Rust core across iOS (Swift), Android (Kotlin), Browsers (`wasm32`), and Cloud Gateways (WASI / Proxy-Wasm).

---

## 1. Cross-Platform Architecture Topology

```text
                ┌──────────────────────────┐
                │   Universal Rust Core    │  (Crypto, Sync, Parsing, Rules)
                └────────────┬─────────────┘
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
   [UniFFI FFI]      [Wasm Component]     [WASI / Edge]
   iOS & Android      Web Browser UI     Cloudflare / Envoy
  (Swift / Kotlin)     (wasm32-js)        (Proxy-Wasm Filter)
```

---

## 2. Typed Contracts with WebAssembly Interface Types (`WIT`)

The **Wasm Component Model** replaces raw linear-memory pointer juggling with strongly typed `.wit` interface contracts across languages:

```wit
package app:sync-engine@1.0.0;

interface delta-codec {
    record sync-packet {
        doc-id: string,
        actor-id: string,
        payload: list<u8>,
    }

    encode-delta: func(doc-id: string, state-vector: list<u8>) -> result<sync-packet, string>;
}

world edge-worker {
    export delta-codec;
}
```

---

## 3. Production Rust Guardrails & WASI 0.2 Targets
- **Zero `unsafe` by Default**: Enforce `#![forbid(unsafe_code)]` in domain crates; isolate any FFI glue behind minimal audited wrappers.
- **No Panics Across FFI/Wasm**: Never call `.unwrap()` or `.expect()` on untrusted input in exported functions; return typed `Result<T, DomainError>` mapped cleanly across UniFFI/WIT boundaries.
- **WASI 0.2 (`wasi:cli` / `wasi:http/proxy`)**: Target standardized capability-based WASI 0.2 worlds on Wasmtime, WasmEdge, Fastly Compute, or Cloudflare Workers instead of legacy POSIX emulation.
- **UniFFI Native Mobile Packaging**: Generate idiomatic Swift/Kotlin bindings via UniFFI proc-macros or `.udl` files compiled into `.a`, `.so`, or `.framework` artifacts without manual JNI boilerplate.
- **Proxy-Wasm for Gateways**: Compile lightweight auth/telemetry filters to `wasm32-wasip1` for sandboxed execution inside Envoy/Istio/Kong proxies without process restarts.

