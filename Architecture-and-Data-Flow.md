# Architecture and data flow

The implementation has four boundaries: a standalone launcher, NVIDIA's host Resource Manager, a bounded protected-memory transport, and firmware-owned power-policy objects in the GSP heap.

```mermaid
flowchart TB
    subgraph Userspace
      S[systemd oneshot] --> L[C launcher]
      L --> N[NVML trigger and readback]
    end
    subgraph Open NVIDIA kernel module
      R[RM control dispatch] --> A[V11 owner adapter]
      A --> T[4 KiB protected-memory transport]
      A --> X[Portable semantic resolver]
      A --> W[Transactional writer]
    end
    subgraph GSP firmware
      H[RM heap] --> P[Policy pointer array]
      P --> B[Board / TOTAL policy]
      P --> E13[Type07 Entry 13]
      P --> E14[Type07 Entry 14]
      C1[CONFIGURE_TURBO_V2]
      C2[CONFIGURE_TGP_MODE]
    end
    N --> R
    T <--> H
    X --> H
    W --> H
    W --> C1 --> C2
```

## WPR2 is a boundary, not a wattage register

The GB100-family helper resolves HUBMMU and reads WPR2 lower and upper boundary registers. The register fields contain address bits: bits 31:4 are shifted left by 12, and the implementation adds `0x20000` to the upper boundary. LO and HI are independent lower and upper addresses. They do not encode minimum and maximum watts and do not grant arbitrary access to protected contents.

The live RM heap began 16 KiB after the WPR start on the tested boot. Earlier attempts that treated WPR start as the heap source were rejected. V11 uses the transport shape already proven by V5: owned host memory, 4 KiB transfers, bounded calls, and poison-on-uncertain-transfer behavior.

## Transaction sequence

```mermaid
sequenceDiagram
    participant U as C launcher
    participant RM as NVIDIA RM adapter
    participant G as GSP heap
    participant P as GSP PMGR controls
    U->>RM: INSPECT
    RM->>G: bounded snapshot
    RM->>RM: resolve exactly one stock contract
    U->>RM: ARM
    RM->>G: re-resolve and verify stock state
    U->>RM: ACTIVATE 250000
    RM->>G: write 16 guarded fields
    RM->>P: cTGP offset = 225000 - 80000
    RM->>P: cTGP mode = enabled
    RM->>G: snapshot and resolve active state
    RM-->>U: CURRENT=225000, MAX=250000
```

Every stage checks the embedded firmware result, not only the outer ioctl return. Any ambiguous topology, unexpected old value, failed readback, call-budget exhaustion, or uncertain transfer stops the transaction. Completed writes are tracked for reverse-order rollback when the transport state is still known.

## Linux and Windows writer counts

The supplied Windows resolver guide describes 19 host-runtime targets: seven core fields and six members in each of two Type07 objects. V11 modifies the corresponding GSP representation with 16 protected-heap writes and then uses two legitimate GSP controls to derive CURRENT. These are different object models and APIs. Equal intent does not imply equal writer count or interchangeable numeric offsets.
