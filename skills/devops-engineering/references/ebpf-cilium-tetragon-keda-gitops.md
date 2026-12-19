# eBPF Kernel Enforcement (Cilium + Tetragon), KEDA GPU Scaling & Google SRE Multi-Burn Rate Alerting

Authoritative engineering manual on eBPF runtime container security, event-driven KEDA GPU autoscaling, and Google SRE multi-window multi-burn-rate alerting.

---

## 1. eBPF Kernel-Level Enforcement (Cilium + Tetragon)

### 1.1 Cilium Network Policy (L7 HTTP & DNS Allowlisting)
Enforces zero-trust egress and ingress at the Linux kernel eBPF layer:

```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: fastapi-pytorch-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: fastapi-pytorch-service
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: ingress-gateway
      toPorts:
        - ports:
            - port: "8000"
              protocol: TCP
          rules:
            http:
              - method: "GET"
                path: "/health/.*"
              - method: "POST"
                path: "/v1/inference"
  egress:
    - toEndpoints:
        - matchLabels:
            app: postgresql
      toPorts:
        - ports:
            - port: "5432"
              protocol: TCP
```

### 1.2 Tetragon TracingPolicy (Process & Binary Execution Lockout)
Blocks execution of unauthorized shells or network binaries (`/bin/sh`, `curl`, `wget`) inside production containers:

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: block-shell-execution
  namespace: production
spec:
  kprobes:
    - call: "sys_execve"
      syscall: true
      args:
        - index: 0
          type: "string"
      selectors:
        - matchArgs:
            - index: 0
              operator: "In"
              values:
                - "/bin/sh"
                - "/bin/bash"
                - "/usr/bin/curl"
                - "/usr/bin/wget"
          matchActions:
            - action: Sigkill
```

---

## 2. KEDA GPU Inference Auto-Scaling

Scales GPU worker pods based on real-time Prometheus queue metrics from vLLM:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: vllm-gpu-scaler
  namespace: production
spec:
  scaleTargetRef:
    name: vllm-inference-worker
  minReplicaCount: 1
  maxReplicaCount: 8
  cooldownPeriod: 300
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 300
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus-k8s.monitoring.svc:9090
        metricName: vllm_num_requests_waiting
        query: sum(vllm:num_requests_waiting{namespace="production"})
        threshold: "4"
```

---

## 3. Google SRE Multi-Window Multi-Burn-Rate Alerts

| Alert Class | Time Window | Burn Rate | Error Budget Consumed | Severity | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1 Page** | 1 Hour | 14.4x | 2.0% | Critical | Automated Rollback + On-Call Page |
| **P1 Page** | 6 Hours | 6.0x | 5.0% | High | On-Call Page |
| **P2 Ticket** | 3 Days | 1.0x | 10.0% | Medium | SRE Incident Ticket |

---

## 4. Production KEDA GPU Event Scaler & Tetragon Process Lockout

### 4.1 KEDA vLLM Queue-Driven ScaledObject (Scale-to-Zero)
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: vllm-gpu-scaler
  namespace: ai-workloads
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: vllm-server
  minReplicaCount: 0  # Eliminates idle GPU spend
  maxReplicaCount: 8
  cooldownPeriod: 300
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus-k8s.monitoring.svc:9090
        metricName: vllm_num_requests_waiting
        query: sum(vllm:num_requests_waiting{namespace="ai-workloads"})
        threshold: "4"
```

### 4.2 Tetragon Kernel-Level Syscall Block (`sys_execve`)
```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: block-unauthorized-container-exec
  namespace: ai-workloads
spec:
  kprobes:
    - call: "sys_execve"
      syscall: true
      args:
        - index: 0
          type: "string"
      return: false
      selectors:
        - matchArgs:
            - index: 0
              operator: "Prefix"
              values:
                - "/bin/sh"
                - "/bin/bash"
                - "/usr/bin/curl"
          matchActions:
            - action: Sigkill
```

### 4.3 Production Tetragon & Cilium Hardening Rules
- **Writable Path Binary Block**: Also match `sys_execve` prefix paths `/tmp/`, `/var/tmp/`, and `/dev/shm/` with `Sigkill` and `rateLimit` (`limit: 10`, `timeWindow: 1s`) to neutralize in-memory/tmp payload staging.
- **Safe Rollout Discipline**: Deploy new `TracingPolicy` rules in **observability-only mode** (log-only) for 48–72 hours to audit false positives before enabling inline `Sigkill` enforcement.
- **Immutable Node OS & Cilium DSR**: On immutable OS nodes (e.g., Talos Linux), mount `/sys/kernel/tracing` into Tetragon DaemonSets; enable Cilium **Direct Server Return (DSR)** and multi-pool IPAM for low-CPU Gateway API ingress throughput.


