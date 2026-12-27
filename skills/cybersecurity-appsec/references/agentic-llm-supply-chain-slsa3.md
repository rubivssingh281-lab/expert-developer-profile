# Agentic LLM Threat Modeling, Supply-Chain SLSA Level 3 & Sigstore Cosign

Authoritative engineering manual on defending against Indirect Prompt Injection, confused deputy vulnerabilities in Model Context Protocol (MCP) agents, SLSA Level 3 provenance, and Sigstore Cosign keyless signing.

---

## 1. Dual-LLM Quarantine Architecture

When autonomous agents consume untrusted external content (web pages, repositories, emails, tool outputs), single-LLM architectures are susceptible to **Indirect Prompt Injection** that hijacks tool calls.

```mermaid
flowchart LR
    A["Untrusted Input (Web, Mail, Repo)"] --> B["Quarantined Reader LLM (Zero Tools)"]
    B -->|"Typed Pydantic DTO (Sanitized)"| C["Privileged Planner LLM (Tool Access)"]
    C -->|"Validated Tool Call"| D["Tool Execution Sandbox"]
```

- **Quarantined Reader LLM**: Has zero tool-call capability. Its prompt instructs it exclusively to parse, extract, and populate a strict Pydantic model.
- **Privileged Planner LLM**: Holds tool definitions and operational secrets, but NEVER directly views raw untrusted strings.

---

## 2. MCP Path Traversal & SSRF Defense

```python
from __future__ import annotations
import ipaddress
import socket
from pathlib import Path
from urllib.parse import urlparse

WORKSPACE_ROOT = Path("/workspace").resolve()

def sanitize_file_path(target_path_str: str) -> Path:
    target = (WORKSPACE_ROOT / target_path_str).resolve()
    if not target.is_relative_to(WORKSPACE_ROOT):
        raise PermissionError(f"Access denied: {target_path_str} traverses outside workspace root")
    return target

def validate_outbound_url(url: str) -> str:
    parsed = urlparse(url)
    if parsed.scheme not in ("http", "https"):
        raise ValueError(f"Disallowed scheme: {parsed.scheme}")
    hostname = parsed.hostname or ""
    ip_addr = socket.gethostbyname(hostname)
    ip = ipaddress.ip_address(ip_addr)
    if ip.is_private or ip.is_loopback or ip.is_link_local or ip == ipaddress.ip_address("169.254.169.254"):
        raise PermissionError(f"SSRF blocked: Attempted request to private IP {ip_addr}")
    return url
```

---

## 3. SLSA Level 3 & Sigstore Cosign Container Attestation

- **Dependency Pinning**: All Python dependencies must be hash-pinned via `requirements.txt --require-hashes` or `uv.lock`.
- **SBOM Generation**: Generate CycloneDX JSON Software Bill of Materials during container build.
- **Keyless Image Signing**:
  ```bash
  cosign sign --yes "${IMAGE_DIGEST}"
  cosign attest --yes --predicate sbom.cyclonedx.json --type cyclonedx "${IMAGE_DIGEST}"
  ```

---

## 4. OWASP LLM01:2025 Deep Defense & Dual-LLM Guardrail Protocol

### 4.1 Quarantined vs. Privileged Functional Isolation
- **Quarantined Reader**: Consumes raw untrusted inputs (PDFs, scraped web HTML, emails, external tool outputs). Possesses zero tools, zero database connections, and zero shell execution privileges. Produces strictly typed, inert JSON data models.
- **Privileged Planner**: Operates business logic and dispatches tools. Never processes raw, unsanitized external strings directly.
- **Structural Boundaries**: Wrap untrusted text blocks in explicit XML tags (`<untrusted_payload>...</untrusted_payload>`) with parser directives enforcing data-only treatment.

### 4.2 Tool Allowlisting, ABAC & Canary Tripwires
- **Server-Side Allowlisting**: Backend tool registries must strictly validate incoming tool execution calls against user session RBAC/ABAC tokens—never trust the agent's self-reported permissions.
- **Canary Tokens**: Embed unique canary strings inside system prompts; automated egress tripwires trigger immediate alerts and session severance if a canary token appears in outbound payloads.

---

## 5. OWASP Top 10 for Agentic Applications (`ASI01`–`ASI10`) & Fulcio/Rekor Verification

| Risk ID | Agentic Threat | Mandatory Mitigation |
| :--- | :--- | :--- |
| **`ASI01`** | **Agent Goal Hijack** | Dual-LLM quarantine + structural `<untrusted_payload>` boundaries. |
| **`ASI02`** | **Tool Misuse & Exploitation** | Strict Pydantic draft-2020-12 schema validation + destructive HITL gate. |
| **`ASI03`** | **Identity & Privilege Abuse** | Short-lived scoped OAuth 2.1 tokens (`RFC 8707`); zero broad service accounts. |
| **`ASI04`** | **Agent Supply Chain** | Pin MCP servers/plugins + `slsa-framework/slsa-github-generator` Level 3 provenance. |
| **`ASI05`** | **Inappropriate Code Execution** | Ephemeral sandbox containers / WASI capability isolation (`--read-only`). |
| **`ASI06`** | **Memory & State Poisoning** | Sanitize RAG chunks before vector ingestion; bind `tenant_id` predicates. |
| **`ASI07`** | **Insecure Inter-Agent Comms** | Sign/verify A2A envelopes over mTLS with SPIFFE SVIDs. |
| **`ASI08`** | **Cascading Agent Failures** | Orchestrator circuit breakers, loop caps, and rollback checkpoints. |
| **`ASI09`** | **Human-Agent Trust Exploitation** | Out-of-band cryptographic action confirmations showing exact diff/impact. |
| **`ASI10`** | **Rogue Agents** | Enforce **Least Agency** inside ephemeral MicroVM/gVisor/Wasm sandboxes. |

### Downstream Keyless Verification (Sigstore Cosign v3 Bundle & SLSA v1.0/v1.1)
Cosign v3 defaults to the unified **Sigstore Bundle** (`.sigstore.json` packaging signature, Fulcio certificate, and Rekor inclusion proof) paired with `actions/attest-build-provenance` (`buildDefinition` + `runDetails`):

```bash
cosign verify-blob-attestation \
  --bundle bundle.sigstore.json \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  --certificate-identity-regexp="^https://github.com/org/repo/.github/workflows/release.yml.?" \
  artifact.tar.gz
```


