# Polyglot APIs (gRPC, GraphQL, REST), DDD & Distributed Resilience

Authoritative manual for selecting the optimal protocol per boundary (gRPC, GraphQL, REST), enforcing Domain-Driven Design (DDD) Bounded Contexts, and engineering fault-tolerant distributed backends.

---

## 1. Hybrid Polyglot API Strategy

Modern systems reject one-size-fits-all protocols and match each boundary to its constraints:

| Boundary | Protocol | Why |
| :--- | :--- | :--- |
| **Internal Service-to-Service** | **gRPC / ConnectRPC (HTTP/2 + Protobuf)** | Binary payloads, strict `.proto` contracts, bidirectional streaming, up to 10x lower serialization overhead than JSON; **ConnectRPC** also supports standard HTTP/1.1 JSON/Protobuf without complex client framing. |
| **Client Aggregation (Web/Mobile)** | **GraphQL** | Eliminates over-fetching and under-fetching across multi-entity screens in a single round-trip. |
| **Public / Partner Ecosystems** | **REST (OpenAPI + JSON)** | Ubiquitous HTTP caching, human readability, and mature OAuth2/API Gateway compatibility. |

---

## 2. Microservices Governance: DDD & Contract Testing

- **Bounded Contexts & Database-per-Service**: Never share database tables across independent services (prevents the *"distributed monolith"*). Coordinate cross-service workflows asynchronously using the **Transactional Outbox** or **Saga** pattern.
- **Consumer-Driven Contract Testing (Pact)**: Verify OpenAPI and `.proto` schema compatibility in CI before deploying breaking changes across service boundaries.

---

## 3. Distributed Fault Tolerance: Circuit Breakers, Bulkheads & Jitter

Assume every downstream dependency will fail or stall. Protect FastAPI event loops and connection pools with explicit timeouts, **Bulkhead Isolation** (`asyncio.Semaphore` per dependency), **Circuit Breakers**, and **Full-Jitter Exponential Backoff**:

```python
from __future__ import annotations

import asyncio
import random
import time
from typing import Awaitable, Callable, TypeVar

T = TypeVar("T")

class CircuitBreakerOpenError(RuntimeError):
    """Raised immediately when downstream circuit is tripped open."""

class ResilientClient:
    def __init__(self, max_concurrent: int = 20, failure_threshold: int = 5, reset_sec: float = 15.0) -> None:
        self._bulkhead = asyncio.Semaphore(max_concurrent)
        self._failures = 0
        self._threshold = failure_threshold
        self._open_until = 0.0
        self._reset_sec = reset_sec

    async def call(self, fn: Callable[[], Awaitable[T]], retries: int = 3) -> T:
        if time.monotonic() < self._open_until:
            raise CircuitBreakerOpenError("Downstream circuit breaker is OPEN")

        async with self._bulkhead:
            for attempt in range(retries):
                try:
                    result = await asyncio.wait_for(fn(), timeout=2.5)
                    self._failures = 0
                    return result
                except (asyncio.TimeoutError, OSError):
                    self._failures += 1
                    if self._failures >= self._threshold:
                        self._open_until = time.monotonic() + self._reset_sec
                        raise
                    if attempt == retries - 1:
                        raise
                    # Exponential backoff with full jitter prevents thundering herds
                    await asyncio.sleep(random.uniform(0.0, 0.2 * (2 ** attempt)))
        raise RuntimeError("Unreachable")
```
