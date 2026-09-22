# Installation and operation

The public build path is intentionally separated from installation. Build and inspect before creating a dedicated boot entry.

## 1. Record the baseline

```sh
lspci -nnk -d 10de:
nvidia-smi -q -d POWER
uname -r
modinfo nvidia | sed -n '1,40p'
```

The only live-validated configuration is listed on [[Home]]. A matching marketing name alone is not a compatibility result.

## 2. Run offline tests

```sh
git clone https://github.com/noteMASTER11/Mechrevo-GPU-Power-Limit-Unlock.git
cd Mechrevo-GPU-Power-Limit-Unlock
make test
```

The tests cover topology relocation, stock and target states, the active CURRENT shape, ambiguous duplicate selectors, damaged source tags, and the portable contract core.

## 3. Prepare and build

Install the compiler, Git, matching kernel headers, and systemd development headers, then run:

```sh
python scripts/build_unified_v11.py --prepare-only
python scripts/build_unified_v11.py
```

The script checks out the pinned NVIDIA source, applies the exact production patch, builds five modules and the C launcher, verifies the module marker, and creates `build/unified-v11/build.json`. It performs no installation.

## 4. Create an isolated boot path

Install the built modules and launcher into a dedicated initramfs/boot entry. Add this kernel token only to that entry:

```text
codex.semantic_tgp=250-v11
```

Use verbose boot arguments: remove `quiet` and `splash`, disable Plymouth, and enable systemd status output. Install `src/runtime/mechrevo-semantic-tgp.service`. Install `src/runtime/nvidia-powerd-semantic-tgp.conf` as a drop-in for `nvidia-powerd.service`; it disables Dynamic Boost only when the dedicated V11 token is present.

Install `src/runtime/uccd-wait-nvml-v11` as `/usr/local/libexec/uccd-wait-nvml-v11` and `src/runtime/uccd-v11-nvml-order.conf` as an `uccd.service` drop-in. UCC otherwise may start before NVIDIA's driver is ready, receive `NVML_ERROR_DRIVER_NOT_LOADED`, and keep temperature, clock, and power telemetry empty for that daemon session. The guard waits only in a V11 boot and leaves ordinary boots unchanged.

Keep a stock boot entry that uses distribution modules and no V11 token.

## 5. Yield TGP ownership

Before booting V11, configure software that writes GPU TGP to stop doing so. Do not disable unrelated platform controls. On the tested host UCC remained active and **Max TGP** yielded GPU TGP ownership while system profiles, fans, and water-cooler support continued to work.

`nvidia-powerd` is the Dynamic Boost policy daemon, not the provider of NVML telemetry. It has no supported read-only mode. GPU readings remain available through the driver when UCC initializes NVML after the driver becomes ready.

## 6. Verify before load

The boot console must show green `[SUCCESS]` lines and a five-second hold. After login:

```sh
systemctl status mechrevo-semantic-tgp.service
journalctl -b -u mechrevo-semantic-tgp.service --no-pager
nvidia-smi -q -d POWER
dmesg | grep -E 'NVRM: Xid|PMU.*halt'
```

Expected semantic state is `CURRENT=225000`, `MAX=250000`, base 225000, Entry 13 at 250000, Entry 14 at 100000, 16 writes, zero rollback writes, and successful post-resolution. Stop if any of those values differ.

## 7. Load test

Begin with a short monitored workload. Record average and instantaneous power, utilization, temperature, clock, performance-limit reason, and kernel errors. A policy limit of 225 W is a controller target, not a promise that every workload draws exactly 225 W.
