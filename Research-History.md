# Research history

```mermaid
timeline
    title Route to V11
    VBIOS override : Booted with severe artifacts : Abandoned
    V1-V2 : WPR boundaries found : Wrong heap source rejected
    V3 : First successful 256-byte RM-heap read
    V4 : 4 KiB reader : Policy ownership and INFO emulation verified
    V5 : Reversible ceiling writes : MAX raised but CURRENT incomplete
    V6 : Original cTGP controls : 225 W CURRENT first achieved
    V8r4 : Address-free topology discovery succeeded
    V8r5 : Invalid SET ABI caused PMU halt : Recorded and rejected
    V8r6 : Correct NVML SET wire format reconstructed
    V9-V10 : Coordinated base and Type07 contract : Active-state gap found
    V11 : 16 writes plus GSP controls : Post-state resolver and load tests pass
```

## Important turns

The VBIOS substitution path produced display corruption and was removed. The successful method changes runtime GSP policy state after driver initialization; no EEPROM flash is involved.

WPR2 register reading only established protected-memory boundaries. It did not locate watt limits. Startup NVLOG evidence distinguished the accessible RM heap from WPR start, which enabled V3 reads and V4 object analysis.

V5 proved that narrow protected-memory writes could raise and restore ceilings, but MAX alone did not select a higher CURRENT. V6 added NVIDIA's original cTGP controls and first produced a 225 W enforced policy.

The initial semantic resolver eliminated captured addresses but still lacked the coordinated base and Type07 contract. V8r5 also demonstrated that a successful GET does not validate a guessed SET buffer: the wrong private wire format returned reset-required and halted PMU. Capturing NVIDIA's own packer established the corrected SET header.

V11 combines address-free topology discovery, the 16-field GSP contract, original cTGP calls, and active-state re-resolution. It is the maintained implementation.

## External references

- [NVIDIA open GPU kernel modules](https://github.com/NVIDIA/open-gpu-kernel-modules) provide the host driver source and architecture helpers.
- [RTX 5070 Ti laptop power-limit reference](https://github.com/LevinAi-arch/rtx-5070ti-laptop-160w-power-limit) helped identify the Windows-side control flow. Its implementation is not directly portable.
- [mVolt](https://github.com/b00nz/mVolt) informed the distinction between board power and rail overcurrent limits.
- [nvidia-tools](https://github.com/Loong0x00/nvidia-tools) supplied Linux NvAPI examples used during read-only exploration.
- [Uniwill laptop driver](https://github.com/nanomatters/uniwill-laptop-driver) is the companion platform-control project used on the tested Tongfang/Uniwill system.

The old checkpoints remain available through Git history. They were removed from the working tree so the main branch contains the maintained implementation rather than an archive of superseded experiments.
