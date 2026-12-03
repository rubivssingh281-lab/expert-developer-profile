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

## 2. Decoupled Authorization via Policy-as-Code (OPA / Rego)

Keep authorization rules out of scattered `if/else` endpoint branches. Evaluate centralized **Open Policy Agent (OPA)** Rego policies on every API and microservice boundary:

```rego
package authz.api

default allow := false

# Enforce tenant isolation (anti-BOLA) + role verification on every request
allow if {
    input.jwt.verified == true
    input.jwt.tenant_id == input.resource.tenant_id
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
