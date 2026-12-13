# Homelab deployment inventory

Scope: existing machines first. Inventory below is a planning baseline, not a live discovery result. Actual IPs, credentials, hostnames, disk paths and network topology stay in private runtime config.

| Role | Existing platform | Deployment |
|---|---|---|
| Light inference | Mac mini M4, 16 GB | native oMLX/MLX, 4B default, 9B on demand |
| Heavy inference | i9-9900K, 32 GB RAM, GTX 1080 Ti 11 GB | native Windows 11 initially; Ubuntu alternative on separate SSD; Strata candidate, llama.cpp baseline |
| Gateway/control plane | Existing Proxmox host | small unprivileged Linux LXC or VM; Rust gateway, SQLite, optional Web UI |
| Development/client | Existing Windows/macOS desktops | IDE and official frontier CLI sessions; local API client |
| Mobile clients | iPhone/iPad | authenticated browser/API through LAN or authorized Tailscale |
| Other homelab nodes | Inventory pending | assign only after CPU/RAM/GPU/storage/network audit |

No requirement for new hardware. Do not install GPU workloads on Proxmox without confirmed passthrough and resource headroom; gateway needs no GPU. Do not assume spare capacity or permission to change existing services.

## Rollout
1. Inventory each host: OS, CPU, RAM, GPU/driver, disk/free space, IP/subnet, current services, UPS, backup and availability.
2. Reserve IPs via DHCP, configure private DNS aliases if available, isolate inference network. Preserve current Windows Optane/RST pairing.
3. Deploy Mac native inference and validate endpoint from another LAN host.
4. Deploy Windows heavy inference; benchmark HDD/cache vs SSD if available. Ubuntu comparison only after backup and dedicated storage.
5. Deploy gateway on existing Proxmox LXC/VM (initial sizing proposal 2 vCPU, 2 GB RAM, 20 GB disk, adjust after measurement). Optional Open WebUI separate service; pin tested image and keep secrets in protected config.
6. Configure official Claude/Codex/Gemini workflows on authorized development host; separate human approval and data boundary.
7. Add Tailscale for authorized remote access, restrict ACL/grants to required hosts and ports; no broad subnet advertisement unless explicitly needed. No internet port forwarding.
8. Add backup of configuration, SQLite and curated datasets to existing private backup destination; test restore. Keep model files re-downloadable by pinned revision where possible.
9. Collect node status and quality-adjusted throughput, power, queue delay, memory pressure. Test reboot, failure, failover policy and rollback.

## Deployment priority
Mac always-on for light workload; PC on demand for heavy workload; existing Proxmox for always-on control plane, if capacity confirmed. Avoid duplicating workloads or buying a dedicated gateway. Additional hosts remain unassigned until inventory is verified.
