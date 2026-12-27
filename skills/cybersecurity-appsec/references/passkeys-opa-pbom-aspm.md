# Passkeys (WebAuthn), OPA Policy-as-Code, PBOMs & API Posture (ASPM)

Authoritative manual for phishing-resistant WebAuthn/Passkeys authentication, decoupled Open Policy Agent (OPA) authorization, Pipeline Bills of Materials (PBOMs), and API Security Posture Management.

---

## 1. Phishing-Proof Authentication: Passkeys & WebAuthn (FIDO2)

Passwords and SMS OTPs are vulnerable to phishing and SIM-swapping. **WebAuthn Passkeys** bind asymmetric ECDSA/EdDSA keys directly to the verified TLS origin (`rp_id`), ensuring the private key never leaves the user's secure enclave:

```python
from __future__ import annotations

import base64
import secrets
from pydantic import BaseModel

class WebAuthnChallenge(BaseModel):
    challenge_b64: str
    rp_id: str
    user_verification: str = "required"
    timeout_ms: int = 60_000

def issue_passkey_challenge(rp_id: str) -> WebAuthnChallenge:
    """Generates a cryptographically random 32-byte single-use WebAuthn challenge."""
    raw = secrets.token_bytes(32)
    return WebAuthnChallenge(
        challenge_b64=base64.urlsafe_b64encode(raw).decode("ascii").rstrip("="),
        rp_id=rp_id,
    )
```

---

## 2. Decoupled Authorization via Policy-as-Code (OPA / Rego v1 + Envoy `ext_authz`)

Keep authorization rules out of scattered `if/else` endpoint branches. Co-locate an **Open Policy Agent (OPA)** sidecar (`127.0.0.1:9191`, `< 2ms` gRPC latency) behind Envoy's `ext_authz` filter with **`failure_mode_allow: false`** (fail closed) and fetch signed policy bundles dynamically via the OPA Bundle API:

```rego
package envoy.authz

import rego.v1

default allow := false

# Enforce tenant isolation (anti-BOLA) + SPIFFE mTLS SAN + role verification
allow if {
    input.jwt.verified == true
    input.jwt.tenant_id == input.resource.tenant_id
    spiffe_id := input.attributes.source.certificate.uri_sans[_]
    startswith(spiffe_id, "spiffe://prod.internal/ns/production/sa/")
    input.action == "read"
}

allow if {
    input.jwt.verified == true
    input.jwt.tenant_id == input.resource.tenant_id
    "admin" in input.jwt.roles
    input.action in ["write", "delete"]
}
```

---

## 3. PBOMs, MLSecOps & API Security Posture Management (ASPM)

- **Pipeline Bills of Materials (PBOMs)**: Go beyond static dependency SBOMs by recording every CI build step, runner identity, base container digest, and AI model weight hash (`safetensors` + SHA-256) to block upstream maintainer poisoning.
- **MLSecOps Model Provenance**: Reject arbitrary `pickle`/`torch.load(..., weights_only=False)` artifacts; enforce `safetensors` and Cosign attestations for weights.
- **API Posture Governance (ASPM)**: Continuously diff live OpenAPI routes against gateway logs to detect undocumented *"shadow APIs"* and correlate runtime behavior anomalies (automated scraping, multi-step business logic abuse, credential stuffing).

---

## 4. SPIFFE / SPIRE Workload Identity + Passkey Tiered Assurance

Combine human **FIDO2 Passkeys** with non-human **SPIFFE/SPIRE** cryptographic workload attestation to eliminate static API keys and implicit east-west network trust:
- **Human Assurance Tiers**: Use synced passkeys for standard workforce access (**NIST AAL2**) and device-bound hardware security keys for privileged production/admin consoles (**NIST AAL3**).
- **SPIFFE SVIDs (`spiffe://trust-domain/path`)**: **SPIRE** attests container/Kubernetes properties and rotates short-lived X.509/JWT **SVIDs** (e.g., 60-minute TTL) for automatic mTLS between services.
- **Unified OPA Rego Evaluation**: OPA inspects *both* the human Passkey-backed JWT claims and the calling microservice's SPIFFE SVID extracted from the mTLS client certificate before allowing any request.

