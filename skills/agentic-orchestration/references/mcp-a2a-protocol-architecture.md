# Model Context Protocol (MCP) & Agent2Agent (A2A v1.0) Architecture

Authoritative engineering manual for building, securing, and deploying enterprise-grade Model Context Protocol (MCP) servers and Agent2Agent (A2A v1.0) distributed multi-agent swarms.

---

## 1. Model Context Protocol (MCP) Specification

The Model Context Protocol establishes a standardized client-server boundary between host agent harnesses and execution capabilities across 5 distinct primitives:
1. **Prompts**: Parameterized reusable prompts registered on the server.
2. **Resources**: Structured file, data, or context streams read by the agent.
3. **Tools**: Executable functions with Pydantic v2 JSON Schema input validation.
4. **Sampling**: Nested sub-model generation delegation.
5. **Roots**: Filesystem root boundary declarations.

### 1.1 Transport Protocol & Streaming Fallback
- Primary transport: **Streamable HTTP (`/mcp`)** using standard HTTP `POST` requests for JSON-RPC 2.0 payloads.
- Streaming transport: **Server-Sent Events (SSE)** at `/mcp/events` for long-running tool execution progress notifications.
- Local transport: **Standard I/O (`stdio`)** for sub-process isolated tools.

### 1.2 Tool Annotations & Safety Hints
Every MCP tool schema must expose explicit safety hints to the host agent:
- `readOnlyHint`: Boolean flag asserting zero side-effects.
- `destructiveHint`: Boolean flag asserting permanent state mutation (triggers HITL cryptographic confirmation).
- `idempotentHint`: Boolean asserting identical outcome on repeated calls with identical parameters.
- `openWorldHint`: Boolean indicating whether the tool interacts with untrusted external networks.

---

## 2. Agent2Agent (A2A v1.0) Interoperability Standard

While MCP connects agents to tools and resources vertically, A2A v1.0 connects autonomous agents horizontally across network and trust boundaries.

### 2.1 Agent Card Discovery Schema (`/.well-known/agent.json`)
Every A2A-compliant agent node exposes its capabilities via `GET /.well-known/agent.json`:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "name": "ExpertArchitectWorker",
  "version": "1.0.0",
  "url": "https://agent-node.internal.net/a2a",
  "description": "Autonomous Staff Engineer agent for backend architecture and code generation",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "statePersistence": true
  },
  "authentication": {
    "type": "oauth2",
    "authorizationUrl": "https://auth.internal.net/oauth2/authorize",
    "tokenUrl": "https://auth.internal.net/oauth2/token",
    "scopes": {
      "a2a:tasks:submit": "Submit asynchronous tasks",
      "a2a:tasks:read": "Inspect task execution status and logs"
    }
  },
  "skills": [
    {
      "id": "fastapi-backend-architecture",
      "version": "3.0.0"
    },
    {
      "id": "aiml-engineering",
      "version": "3.0.0"
    }
  ]
}
```

### 2.2 Task Lifecycle State Machine
A2A tasks transition through a deterministic finite-state automaton:
1. `submitted`: Task accepted and assigned UUIDv7 ID.
2. `working`: Agent is executing subagent DAG or tool chains.
3. `input-required`: Agent requires clarification or approval (HITL).
4. `completed`: Terminal state; artifacts and receipts delivered.
5. `failed`: Terminal state; error details returned via RFC 9457 format.
6. `canceled`: Terminal state; explicitly revoked by caller.

---

## 3. Python MCP-to-A2A Adapter Pattern

```python
from __future__ import annotations

import httpx
from typing import Any
from pydantic import BaseModel, Field

class A2ATaskSubmission(BaseModel):
    task_id: str
    target_agent_url: str
    intent: str
    input_payload: dict[str, Any]

class MCPtoA2ABridge:
    """Invokes remote A2A agents from an MCP server environment."""
    def __init__(self, http_client: httpx.AsyncClient, bearer_token: str) -> None:
        self.client = http_client
        self.token = bearer_token

    async def dispatch_task(self, submission: A2ATaskSubmission) -> dict[str, Any]:
        headers = {
            "Authorization": f"Bearer {self.token}",
            "Content-Type": "application/json",
            "Idempotency-Key": submission.task_id,
        }
        payload = {
            "jsonrpc": "2.0",
            "method": "tasks/send",
            "params": {
                "id": submission.task_id,
                "intent": submission.intent,
                "input": submission.input_payload,
            },
            "id": 1,
        }
        resp = await self.client.post(
            f"{submission.target_agent_url}/tasks/send",
            headers=headers,
            json=payload,
            timeout=30.0,
        )
        resp.raise_for_status()
        result: dict[str, Any] = resp.json()
        return result
```

---

## 4. Production Multi-Agent MCP Operations (2026 Best Practices)

### 4.1 Streamable HTTP & L7 Scaling
- Replace local `stdio` with **Streamable HTTP** over SSE (`/mcp` and `/mcp/events`) for microservice-based MCP servers deployed behind Kubernetes L7 ingresses.
- Decouple agent state using external distributed caches (Redis / PostgreSQL) to allow seamless failover during multi-agent handoffs.

### 4.2 Dynamic Tool Discovery & Code Execution Overload Mitigation
- To prevent context window saturation when agents access dozens of MCP servers, avoid inlining massive static JSON Schemas.
- Implement tool search endpoints (`tools/search`) and dynamic Python/code execution execution wrappers where the agent discovers schemas on-demand.
- Propagate OpenTelemetry trace contexts (`traceparent` header) across all horizontal A2A and vertical MCP requests.

---

## 5. MCP OAuth 2.1 Authorization & A2A Bounded State Machines (2026 Standard)

### 5.1 Remote MCP OAuth 2.1 Security Flow
Remote Streamable HTTP MCP servers act as **OAuth 2.1 Resource Servers**:
1. **Discovery (`RFC 9728` & `RFC 8414`)**: Unauthenticated calls return `401 Unauthorized` with `WWW-Authenticate` pointing to `/.well-known/oauth-protected-resource` and the Authorization Server metadata.
2. **Client ID Metadata Documents**: Prefer static hosted Client ID Metadata Documents over open Dynamic Client Registration (`RFC 7591`), which enterprise IdPs (Okta, Entra ID, Keycloak) commonly disable.
3. **PKCE (`S256`) + Resource Indicators (`RFC 8707`)**: Cryptographically bind the issued access token to the exact target MCP server `resource` URI so tokens cannot be replayed across unrelated MCP servers.
4. **Anti-Confused-Deputy & Out-of-Band Elicitation**: Never forward raw incoming client tokens directly to downstream databases unless performing explicit OAuth token exchange with narrowed audience claims. Capture `401` challenges in the host UI and surface an interactive out-of-band authorization prompt rather than letting autonomous agent loops retry blindly.

### 5.2 A2A Bounded Maker-Checker State Machine
Under Linux Foundation A2A (`/.well-known/agent-card.json`), pair agent handoffs with a deterministic finite-state machine (`Awaiting_A2A_Response` -> `Evaluating_Artifact` -> `Next_Step`) and sandwich **OPA / JSON Schema validation gates** between `Maker` and `Checker` agents with a strict `max_retries` cap.

---

## 6. MCP `2025-11-25` Async Tasks, Elicitation & LangGraph + Temporal Durability

### 6.1 MCP Tasks, Elicitation & Structured Outputs
- **Asynchronous Tasks (`working`, `input_required`, `completed`, `failed`, `cancelled`)**: Supports *"call-now, fetch-later"* execution by returning a task handle/URI immediately for long-running operations without holding synchronous HTTP/SSE connections open.
- **Form & URL Mode Elicitation**: Servers pause safely in `input_required` to collect missing structured arguments via JSON Schema forms or direct users out-of-band via URL mode (OAuth consents, payment approvals).

### 6.2 LangGraph (Brain) + Temporal (`temporalio[langgraph]`, Muscle)
- **The Inside-the-Node Crash Trap**: Database checkpointers like `PostgresSaver` persist state only *between* graph nodes—if a worker container is evicted mid-loop inside a node, state is lost.
- **Production Solution**: Wrap LangGraph supervisor/swarm handoffs inside **Temporal Workflows** so `429` backoffs, multi-day `interrupt()` HITL pauses (at zero compute cost), and concurrent parallel reducer writes survive process crashes cleanly.



