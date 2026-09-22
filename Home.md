# NVIDIA Laptop GPU Power Policy on Linux

V11 is the first live-validated implementation in this project that discovers the active NVIDIA GSP power-policy topology without stored heap addresses or member offsets, applies the complete Linux-side contract, and resolves the modified state again after activation.

On the tested MECHREVO YAOSHI Series-X6AR55xY with an RTX 5080 Laptop GPU, V11 produced:

| Field | Stock | Active V11 |
|---|---:|---:|
| Total ceiling / MAX | 175000 mW | 250000 mW |
| Base/internal | 150000 mW | 225000 mW |
| CURRENT | 80000 mW in the captured boot | 225000 mW |
| Type07 Entry 13 | 210000 | 250000 |
| Type07 Entry 14 | 60000 | 100000 |

The transaction made 16 protected-heap writes, invoked NVIDIA's original cTGP offset and mode controls, performed zero rollback writes, and passed post-activation semantic resolution. FurMark peaked at 209.63 W across the recorded workload set. There were no Xid errors, PMU halt, hardware brake, or board-limit events.

```mermaid
flowchart LR
    A[Dedicated V11 boot] --> B[Open NVIDIA module + GSP]
    B --> C[Bounded protected-memory snapshot]
    C --> D[Semantic topology resolver]
    D --> E{Exactly one coherent contract?}
    E -- no --> F[Fail closed: zero writes]
    E -- yes --> G[16 guarded writes]
    G --> H[Original GSP cTGP controls]
    H --> I[Post-state semantic resolution]
    I --> J[CURRENT 225 W / MAX 250 W]
```

## Tested configuration

| Component | Value |
|---|---|
| GPU | NVIDIA GeForce RTX 5080 Laptop GPU |
| PCI / subsystem | `10de:2c19` / `1d05:6041` |
| Kernel | `7.2.6-1-cachyos` |
| NVIDIA open module and GSP | `615.71.09` |
| NVIDIA source | `61dcc93722ecb418bb5f2e00923f05b4b8051dd1` |
| VBIOS | `98.03.5E.00.5C` |
| BIOS | `N.1.13MRO16` |

## Read next

- [[Architecture-and-Data-Flow]] explains the host, RM, GSP, and policy layers.
- [[Semantic-Resolver]] documents address-free discovery and the write contract.
- [[Installation-and-Operation]] contains the reproducible workflow.
- [[Power-Policy-and-SW-Power-Cap]] explains CURRENT, MAX, rails, and the remaining 203–210 W observation.
- [[Validation-and-Evidence]] separates observed facts from inference.
- [[Research-History]] records the discarded and successful approaches.
- [[Recovery-and-Porting]] defines failure handling and compatibility boundaries.

The [main repository](https://github.com/noteMASTER11/Mechrevo-GPU-Power-Limit-Unlock) contains only maintained code, build tooling, tests, and the production patch. Raw GPU heap pages, private logs, firmware, credentials, modules, and initramfs images are not published.
