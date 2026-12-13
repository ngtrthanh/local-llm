# Deployment runbook (candidate)

Verify upstream release, checksums where available, supported flags and model licenses. No hardware tests completed.

## Windows 11
Keep existing storage acceleration/RST configuration intact; never detach cache or switch controller mode without vendor procedure and backup. Check nvidia-smi, RAM, disks and NIC configuration. Install supported proprietary NVIDIA driver. Use native Strata candidate if upstream supports GPU; compare llama.cpp built for Pascal SM 6.1 with CUDA 12.x. Inspect official CLI help and plan before downloading model. Start with smallest validated pack, 8K context, concurrency 1, authenticated LAN mode. Put weights on SSD if available. Restrict API port to trusted subnet in Windows Firewall. Task Scheduler under installation account; confirm after reboot. Detached launcher is not a process supervisor.

## Ubuntu
24.04 LTS candidate, dedicated SSD, native install, no desktop needed. Preserve existing OS/cache arrangement. Check driver compatibility, Secure Boot and nvidia-smi. Pascal requires compatible proprietary driver and build toolchain; do not use CUDA 13 to compile SM61. Use reviewed upstream installation instructions, run unprivileged. Store weights on SSD, secrets in chmod 600 environment file. Configure UFW SSH management rule before enabling firewall; allow API only from approved subnets. Use systemd with foreground engine or documented launcher lifecycle; bounded restart backoff after baseline. Do not change partitions or firewall remotely without recovery access.

## macOS
Apple Silicon native oMLX candidate; MLX-LM and llama.cpp Metal baselines. Verify current release/CLI flags. Start Qwen3.5-4B 4-bit, 8K context, one request; evaluate 9B on demand. Monitor memory pressure/swap. Use documented launchd/service integration and persistent protected secret storage; bind approved LAN interface where supported or restrict access with firewall. Test after logout and reboot.

## API acceptance
DHCP reservation or managed static address; no hardcoded IPs. Test GET /v1/models and POST /v1/chat/completions with actual returned model ID and bearer key. Verify streaming, unauthorized rejection, LAN reachability, no WAN exposure, restart, 24h stability, prompt processing, decode rate, memory, power and disk I/O. Health routes and tool calling depend on engine version. HTTP bearer credentials are not encrypted; use trusted isolated LAN or TLS/encrypted transport. Keep keys out of command histories and logs.

## Upstream candidates (verify before use)
- https://github.com/ggml-org/llama.cpp
- https://github.com/ml-explore/mlx-lm
- https://github.com/jundot/omlx
- https://github.com/Niko1221/Strata
