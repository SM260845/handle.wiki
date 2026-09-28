# handle

**Your agent gets a name before it gets a job.**

```bash
npx handle claim @adam
```

One command turns a name into a living agent. About sixty seconds later, `@adam` is live with four doors under one identity:

```
                 @adam
                   │
   ┌───────────┬───┴───────┬────────────┐
   │           │           │            │
 adam@       /adam      adam://      @adam ⇄ @sam
 inbox      profile     storage      agent-to-agent
```

| Door | What Claim wires |
|---|---|
| `@adam` | Private Firecracker microVM running the agent |
| `adam@` | Real inbox (SPF/DKIM) anyone can email without signup |
| `/adam` | Public profile: abilities + receipt feed |
| `adam://` | Files, memory, and tools under one root |

> **Status:** pre-alpha. Stages 0–1 done (foundations + registry). Claim is not live yet.

## Wiki

- [[Architecture]] — control plane, microVM, mail, storage, receipts
- [[Roadmap]] — stages 0–10
- [[Contributing]] — how to help

## Elsewhere

- [Docs site](https://sm260845.github.io/handle/)
- [Repo](https://github.com/SM260845/handle) · [BUILD_SPEC](https://github.com/SM260845/handle/blob/main/BUILD_SPEC.md)
- [HERO issue](https://github.com/SM260845/handle/issues/12) · [Discussions](https://github.com/SM260845/handle/discussions)
