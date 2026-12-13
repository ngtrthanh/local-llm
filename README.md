# Local LLM — Hybrid AI Infrastructure

Baseline: 2026-12-13. Design proposal; no hardware deployment or benchmark has been verified.

## Strategy
Local-first, frontier-assisted, hardware-last. Use existing compute before buying more. Build reusable, provider-independent datasets and evaluation rather than tying applications to one model.

## Nodes
| Node | Proposed engine/model | Purpose |
|---|---|---|
| Apple Silicon, 16 GB | oMLX / MLX, Qwen3.5 4B and 9B quantized | Always-on light extraction, classification, translation, embedding |
| Pascal GPU 11 GB, host RAM 32 GB | Strata candidate / llama.cpp baseline, Qwen4-35B-A3B candidate | Heavy local tasks; hybrid offload |
| Claude Pro | Official Claude Code workflow | Implementation |
| ChatGPT Plus | Official Codex / ChatGPT workflow | Architecture, analysis |
| Google AI Pro | Official supported Gemini agent workflow | Independent review, multimodal |

Model names, availability, runtime flags and Pascal compatibility require upstream verification before deployment. Consumer subscriptions are not general-purpose API entitlements; use official authorized workflows and separate paid API credentials where required.

## Documents
- [Architecture and rollout](docs/architecture.md)
- [Deployment and acceptance](docs/deployment.md)
- [Homelab inventory and rollout](docs/homelab.md)
- [Investment analysis](docs/economics.md)
- [Learning engine](docs/learning.md)
- [Example shared configuration](config.example.yaml)

## Security
This repository is public. Do not commit real IPs, keys, personal records, business data, training examples containing confidential information, or proprietary source. Examples are synthetic. LAN access only for authorized clients; TLS or encrypted transport for sensitive traffic. No cloud fallback without explicit policy approval.

## Status
Documentation baseline only. Runtime installation, gateway implementation, model validation and training are not yet completed.
