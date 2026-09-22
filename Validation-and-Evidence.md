# Validation and evidence

## V11 boot transaction

The successful transaction reported:

```text
result=0 stage=100 resolver=0 post_resolver=0
calls=10286 armed=1 active=1 poisoned=0
writes=16 rollback=0
stock=175000 current=250000 base=225000
entry13=250000 entry14=100000
tgp_current=225000 ctgp_offset=145000 ctgp_active=1
```

The post-activation CURRENT record was `[0x00000300,225000,80000,0x000000fe,0xffffffff]`. NVIDIA SMI reported Current Power Limit 225 W, Max Power Limit 250 W, and Default Power Limit 80 W. The service completed successfully and the kernel log contained no Xid or PMU halt.

## Evidence matrix

| Observation | Establishes | Does not establish |
|---|---|---|
| V11 unique semantic resolution | No saved power-object addresses/member offsets are needed on the tested heap | Compatibility with every future GSP ABI |
| 16 writes and readback | Complete GSP-side contract reached target state | Atomic hardware enforcement at every instant |
| Original cTGP calls | CURRENT derived through NVIDIA firmware controls | Dynamic Boost is active; it was deliberately disabled |
| Post-resolution of active record | Resolver recognizes its own applied state | Persistence through reset or suspend |
| NVML CURRENT 225 / MAX 250 | Driver-visible policy accepted | 225 W physical draw in every workload |
| FurMark 202–210 W | Draw exceeds stock 175 W under several workloads | Long-duration stability or external electrical measurement |
| STATUS rail headroom | Entry 13/14 were not the observed bottleneck | Proprietary meaning of every internal status field |

## Regression tests

`make test` builds the portable C cores with warnings as errors. The semantic fixture tests a moved virtual base, complete target values, the live active CURRENT form, duplicate valid selector rejection, and damaged-source rejection. The production NVIDIA module was rebuilt after packaging the resolver within the driver source tree.

Raw protected-memory dumps are deliberately excluded. They may contain unrelated machine state and are not needed to verify the published algorithms.
