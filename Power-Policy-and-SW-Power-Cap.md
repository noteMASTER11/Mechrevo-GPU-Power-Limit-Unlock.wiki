# Power policy and SW Power Cap

Several different values appear in NVIDIA's stack. Treating all of them as one “TGP” value caused the early failed designs.

```mermaid
flowchart TD
    U[Platform upper ceiling 250 W] --> T[TOTAL policy]
    B[Base/internal 225 W] --> T
    C[cTGP selected CURRENT 225 W] --> T
    R13[Entry 13 envelope 250000] --> T
    R14[Entry 14 envelope 100000] --> T
    T --> A[Clock/voltage arbitration]
    A --> D[Observed board power]
```

`MAX` or UPPER says what the policy may request. `CURRENT` is the selected total policy limit. The Type07 entries are separate envelopes associated with NVIDIA's internal power topology. Actual draw depends on workload, voltage/frequency points, conversion loss, sampling, transient control, and other firmware arbitration.

## What was established under load

Four 22-second FurMark variants produced:

| Workload | Mean active | Peak instantaneous | Max temperature |
|---|---:|---:|---:|
| FurMark OpenGL | 194.28 W | 203.76 W | 60 °C |
| Knot OpenGL | 199.52 W | 209.63 W | 66 °C |
| FurMark Vulkan | 196.03 W | 202.32 W | 63 °C |
| Knot Vulkan | 201.54 W | 209.54 W | 66 °C |

All active samples reported `SW Power Cap`. None reported hardware brake or board-limit events.

Synchronized policy STATUS captures showed total/board dynamic values of 202430–202785 while Entry 13 dynamic was 107127–119753 under a 250000 limit and Entry 14 dynamic was 48001–49741 under a 100000 limit. Therefore the raised Entry 13 and Entry 14 envelopes had substantial headroom. The limiting contour was the aggregate TOTAL policy, not either observed rail envelope.

## What SW Power Cap means here

`SW Power Cap` is a coarse NVML performance-limit reason. It establishes that NVIDIA's software/firmware power controller is participating in clock arbitration. It does not identify a single source field, rail, equation, or hidden 175 W cap.

The evidence rules out the old 175 W MAX as the active limit: live readback is CURRENT 225 W and MAX 250 W, and measured power exceeds 175 W. It also rules out the two observed rail envelopes as the immediate bottleneck. The remaining 203–210 W versus 225 W gap is inside the aggregate regulator's model, filtering, transient allowance, guard band, or sensor-domain accounting. Those mechanisms are plausible interpretations, not a vendor-confirmed subreason. The open NVML/RM interfaces used here do not expose a narrower cause.

Consequently, the precise answer is: we can determine **which policy contour** produces `SW Power Cap` (TOTAL), but cannot yet determine **which internal term of that controller** triggers it.
