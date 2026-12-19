# Production LLM Inference Optimization: Speculative Decoding, KV-Quant & Model Cascading

Authoritative guide for breaking memory-bandwidth bottlenecks in LLM inference using Speculative Decoding (EAGLE-3), KV Cache Quantization, TensorRT-LLM/SGLang, and Semantic Model Cascading.

---

## 1. Speculative Decoding (EAGLE-3)

Autoregressive token decoding is strictly memory-bandwidth bound because the GPU reloads model weights from HBM for every single generated token. **Speculative Decoding** runs a tiny draft head (2%–5% of target model size, e.g., **EAGLE-3**) to predict `k` candidate tokens, then verifies all `k` tokens in **one parallel forward pass** of the target model—yielding `2x–6x` throughput speedups with mathematically identical output distributions.

---

## 2. KV Cache Compression, RadixAttention & Chunked Prefill

| Optimization | Mechanism | Production Benefit |
| :--- | :--- | :--- |
| **RadixAttention / Prefix Caching** | Stores KV states in a radix tree keyed by prompt prefix | Skips prefill compute entirely for shared system prompts & few-shot templates. |
| **Chunked Prefill** | Splits long input prompts into fixed-size chunks interleaved with decode steps | Prevents 32k-token prompts from stalling latency-sensitive streaming users. |
| **KV-Quant (`INT4`/`INT8`/`FP8`)** | Quantizes cached Key/Value tensors (`--kv-cache-dtype fp8`) | Doubles maximum concurrent batch size within identical GPU VRAM. |
| **AWQ / GPTQ / GGUF** | Salient-weight-preserving INT4 weight compression | Fits 70B-class models onto fewer GPUs or runs 8B models locally at `@vram8`. |

---

## 3. Compiled Engines (`TensorRT-LLM`, `SGLang`, `vLLM`)

Never serve raw Hugging Face `model.generate()` loops in production. Compile and serve via **vLLM**, **SGLang** (RadixAttention), or **TensorRT-LLM** (FlashAttention-3 kernel fusion + in-flight continuous batching).

---

## 4. Semantic Routing & SLM-to-MoE Model Cascading

Avoid paying frontier-model latency and cost for trivial classification or extraction tasks. Route incoming prompts through a fast embedding/SLM classifier:

```python
from __future__ import annotations

from enum import StrEnum

class ModelTier(StrEnum):
    SLM_LOCAL = "qwen-8b-fp8"      # Fast, cheap: formatting, routing, simple RAG
    FRONTIER_MOE = "frontier-moe"  # Deep reasoning, complex multi-file synthesis

def route_by_complexity(prompt: str, intent_confidence: float, requires_multi_hop: bool) -> ModelTier:
    """Cascades simple requests to an 8B SLM and escalates complex reasoning to frontier MoE."""
    if requires_multi_hop or len(prompt) > 4000 or intent_confidence < 0.80:
        return ModelTier.FRONTIER_MOE
    return ModelTier.SLM_LOCAL
```

---

## 5. Prefill-Decode (P/D) Disaggregation (`vLLM` & `SGLang`)

On long-context RAG and multi-turn agentic workloads, collocating prefill and decode causes massive prompts to stall streaming Inter-Token Latency (ITL). **P/D Disaggregation** splits compute-heavy prefill nodes from memory-bandwidth-heavy decode nodes:
- **vLLM Modular Connectors (`NixlConnector` / `MooncakeConnector`)**: Supports flexible peer-to-peer KV cache transfer and bi-directional multi-turn KV reuse across tensor/context-parallel pools.
- **SGLang (`RadixAttention` + Push Routing)**: Prefill workers compute prefix-cached KV blocks and push tensors over RDMA/InfiniBand (`NIXL`) to decode-only workers.
- **FP8 KV Transport Acceleration**: Quantizing KV caches to `FP8` halves HBM storage and **doubles effective RDMA/RoCEv2 interconnect throughput** between prefill and decode pools. *(Keep collocated chunked prefill for short uniform prompts where network hops add unnecessary overhead.)*

