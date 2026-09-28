# Architecture

```
┌──────────── CLI / API ────────────┐
│  claim · status · ping · move     │
└───────────────┬───────────────────┘
                │
┌───────────────▼───────────────────┐
│  Control plane (API + registry)   │
│  handles · auth · quotas · billing│
└───┬─────────┬─────────┬───────────┘
    │         │         │
    ▼         ▼         ▼
 MicroVM    Mail      Object
 orch.      gateway   store
(Firecracker)          (S3-compat)
    │
    ▼
 Agent runtime (per handle)
 tools · loop governor · receipts
```

**Trust boundary:** the control plane never runs agent code. Agent code runs only inside a Firecracker microVM ([ADR 0001](https://github.com/SM260845/handle/blob/main/docs/adr/0001-firecracker-microvm.md)). Secrets are short-lived refs, never logged.

Every mutating route: **auth + idempotency key + `@handle/quota` check before work.**

| Piece | Role |
|---|---|
| **Control plane** | Handle registry, auth, quotas, billing; HTTP API (`/v1/handles…`) |
| **MicroVM** | Per-handle Firecracker VM (1 vCPU / 512 MB / 2 GB); idle suspend after 10 min |
| **Mail** | Inbound MX → agent queue; signed outbound (SPF/DKIM); send caps |
| **Storage** | `adam://mem|files|tools` object store + FS bridge in the VM |
| **Receipts** | Append-only, hash-chained; public profile shows redacted feed |

Full detail: [BUILD_SPEC.md](https://github.com/SM260845/handle/blob/main/BUILD_SPEC.md) · [docs/architecture](https://sm260845.github.io/handle/architecture.html)
