# GitOps (Argo CD), OpenTofu, Shift-Left FinOps & Automated Chaos Engineering

Authoritative manual for declarative Kubernetes GitOps delivery, OpenTofu policy gates, shift-left cloud/AI FinOps cost governance, and automated Chaos Engineering fault injection.

---

## 1. Pull-Based GitOps & Progressive Delivery (Argo CD + Argo Rollouts)

Replace fragile CI push scripts (`kubectl apply` from CI runners) with pull-based **Argo CD** reconciliation inside the cluster:
- **Zero-Trust Cluster Boundary**: CI runners never hold cluster-admin kubeconfigs; Argo CD pulls signed manifests from Git and continuously corrects configuration drift.
- **Progressive Canary Delivery (`Argo Rollouts`)**: Shift traffic `5% -> 25% -> 50% -> 100%` automatically, aborting and rolling back if Prometheus error budgets or P99 latency thresholds breach.

---

## 2. OpenTofu & Pre-Apply Policy-as-Code

Standardize on open-source **OpenTofu** with automated **Kyverno / OPA** validation in pull requests so IAM wildcards (`*`), unencrypted buckets, or public RDS instances fail *before* `tofu apply` runs.

---

## 3. Shift-Left FinOps & AI Token Cost Attribution

Track infrastructure and LLM inference expenditure directly per team, tenant, and endpoint:
- **Kubernetes Cost Hygiene**: Eliminate idle GPU/CPU waste using KEDA scale-to-zero, Karpenter spot/right-sized node provisioning, and automated unattached EBS/PVC sweeps.
- **LLM Token FinOps**: Emit `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` into Prometheus/OpenTelemetry, enforcing per-tenant budget caps and caching static prefixes.

---

## 4. Automated Chaos Engineering in Staging/Pre-Prod

Verify resilience mathematically rather than assuming failover works. Run automated fault injection (`Chaos Mesh` / `LitmusChaos`) in staging CI gates:

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: inject-postgres-latency
  namespace: staging
spec:
  action: delay
  mode: one
  selector:
    namespaces: ["staging"]
    labelSelectors:
      app: postgresql-primary
  delay:
    latency: "250ms"
    jitter: "50ms"
    correlation: "25"
  duration: "2m"
```

---

## 5. Production GitOps Governance, OpenTofu 1.8–1.10 Encryption & OpenCost

- **Argo CD `ApplicationSet` Scale**: Use `Git` and `Cluster` generators across multi-region clusters with `selfHeal: true` and carefully scoped `prune` guards (protecting stateful PVCs/databases), keeping source code repos decoupled from deployment manifest repos.
- **OpenTofu 1.8 / 1.9 / 1.10 State Encryption**: Configure native `encryption` blocks using input variables (1.8+), `encrypted_metadata_alias` for seamless KMS key-provider rotation (1.9+), native S3 state locking, and hardened custom CI runner images (1.10+).
- **External Secrets Operator (ESO) & CNCF OpenCost**: Never store secrets in Git—sync them dynamically at runtime via ESO/Vault, and map OpenTofu `team`, `environment`, and `cost-center` labels directly into **OpenCost** (Prometheus-backed Kubernetes cost allocation).


