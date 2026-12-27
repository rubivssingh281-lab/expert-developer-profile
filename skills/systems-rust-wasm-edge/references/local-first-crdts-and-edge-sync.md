# Local-First Sync Engines, CRDTs & Edge Computing Relays

Authoritative guide for engineering offline-capable, conflict-free collaborative software using Conflict-free Replicated Data Types (CRDTs) and stateless Edge Wasm sync relays.

---

## 1. Why Local-First + CRDTs?

Traditional request/response CRUD apps break offline and lose concurrent edits under naive "last-write-wins" overwrites. **CRDTs** (such as **Automerge**, **Loro**, and **Yrs / Yjs**) guarantee deterministic mathematical convergence: any two devices applying the same set of updates in *any order* arrive at the identical final state (**Commutative, Associative, Idempotent**).

---

## 2. Client SQLite/OPFS + Cloudflare Durable Objects Edge Sync

1. **Browser SQLite on OPFS**: Bypass IndexedDB quota and latency ceilings by running **SQLite Wasm** directly on the **Origin Private File System (OPFS)** for ACID persistence and `< 1ms` local mutations.
2. **State Vector Exchange**: On reconnect, Client A sends its compact **State Vector** (summary of seen sequence numbers per actor) over WebSocket/WebRTC to the nearest **Edge Compute Relay**.
3. **Cloudflare Durable Objects + WebSocket Hibernation**: Map each document/workspace to a single-threaded **Cloudflare Durable Object** with **built-in transactional SQLite** and **WebSocket Hibernation**—eliminating sync race conditions and keeping idle WebSocket costs near zero while preserving state.

```rust
use std::collections::BTreeMap;

/// Minimal Lamport / Vector Clock representation for deterministic CRDT delta comparison.
pub type ActorId = String;
pub type StateVector = BTreeMap<ActorId, u64>;

pub fn missing_ranges(local: &StateVector, remote: &StateVector) -> Vec<(ActorId, u64, u64)> {
    let mut missing = Vec::new();
    for (actor, &local_seq) in local {
        let remote_seq = remote.get(actor).copied().unwrap_or(0);
        if local_seq > remote_seq {
            missing.push((actor.clone(), remote_seq + 1, local_seq));
        }
    }
    missing
}
```

---

## 3. Sync Engines (`ElectricSQL` / `Zero`) & Edge Persistence Rules
- **Automated Postgres Sync Middleware**: Pair client SQLite/OPFS with **ElectricSQL** (partial replication via Postgres "shapes") or **Zero** (query-based authoritative client cache) before building custom WebSocket sync loops from scratch.
- **End-to-End Encryption (E2EE)**: Encrypt CRDT binary payloads on-device before transmitting through Edge sync relays so edge nodes route opaque ciphertext without reading sensitive user data.
- **Periodic Snapshot Compaction**: Compact historical CRDT tombstones into pruned snapshots in background workers to prevent unbounded storage growth.

