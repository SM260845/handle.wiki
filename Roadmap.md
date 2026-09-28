# Roadmap

Stages are ship gates. Do not start N+1 until N's exit is green. Spec: [BUILD_SPEC.md §4](https://github.com/SM260845/handle/blob/main/BUILD_SPEC.md).

| Stage | Name | Gate | Issue |
|---|---|---|---|
| **0** ✓ | Foundations | CI + quota denies over-limit; ADR + secrets | [#1](https://github.com/SM260845/handle/issues/1) **done** |
| **1** ✓ | Registry | Claim unique + rate limited | [#2](https://github.com/SM260845/handle/issues/2) **done** |
| 2 | MicroVM | Cold start ≤ 8s P95 + idle suspend | [#3](https://github.com/SM260845/handle/issues/3) |
| 3 | Storage | Quota reject | [#4](https://github.com/SM260845/handle/issues/4) |
| 4 | Mail | Round-trip + send cap | [#5](https://github.com/SM260845/handle/issues/5) |
| 5 | Runtime | Chaos loop kills | [#6](https://github.com/SM260845/handle/issues/6) |
| 6 | Receipts + profile | Public redaction | [#7](https://github.com/SM260845/handle/issues/7) |
| 7 | A2A ping | Hop + rate limits | [#8](https://github.com/SM260845/handle/issues/8) |
| 8 | Move | Bundle cutover | [#9](https://github.com/SM260845/handle/issues/9) |
| 9 | CLI + bridge stub | 60s claim demo | [#10](https://github.com/SM260845/handle/issues/10) |
| 10 | Soft launch | Prepaid freeze | [#11](https://github.com/SM260845/handle/issues/11) |

**Hero (v0.1):** [`npx handle claim @name`](https://github.com/SM260845/handle/issues/12) → reachable `/@name` in ≤ 60s P95, with mail + receipts, fail-closed and prepaid-checked.

Milestone: [v0.1](https://github.com/SM260845/handle/milestone/1) (stages 0–9).
