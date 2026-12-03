# Local-First Sync Engines, CRDTs & Edge Computing Relays

Authoritative guide for engineering offline-capable, conflict-free collaborative software using Conflict-free Replicated Data Types (CRDTs) and stateless Edge Wasm sync relays.

---

## 1. Why Local-First + CRDTs?

Traditional request/response CRUD apps break offline and lose concurrent edits under naive "last-write-wins" overwrites. **CRDTs** (such as **Automerge** and **Yrs / Yjs**) guarantee deterministic mathematical convergence: any two devices applying the same set of updates in *any order* arrive at the identical final state (**Commutative, Associative, Idempotent**).

---

## 2. Deterministic CRDT State Vector Sync Flow

1. **Local Mutation (`< 1ms`)**: User edits state locally; the embedded Rust CRDT engine appends an operation to local SQLite/OPFS and updates UI immediately.
2. **State Vector Exchange**: On reconnect, Client A sends its compact **State Vector** (summary of seen sequence numbers per actor) over WebSocket/WebRTC to the nearest **Edge Compute Relay**.
3. **Minimal Delta Transfer**: The Edge relay computes *only* the missing operations and streams back the binary delta—preserving mobile battery and cellular bandwidth.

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

## 3. Edge Computing Security & Persistence Rules
- **End-to-End Encryption (E2EE)**: Encrypt CRDT binary payloads on-device before transmitting through Edge sync relays so edge nodes route opaque ciphertext without reading sensitive user data.
- **Periodic Snapshot Compaction**: Compact historical CRDT tombstones into pruned snapshots in background workers to prevent unbounded storage growth.
