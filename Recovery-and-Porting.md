# Recovery and porting

## Recovery model

Keep the distribution's stock boot entry. V11 is selected only by its dedicated kernel token. A reboot into stock modules discards the runtime GSP policy state.

```mermaid
stateDiagram-v2
    [*] --> StockBoot
    StockBoot --> V11Preflight: select dedicated entry
    V11Preflight --> StockBoot: any guard fails / reboot
    V11Preflight --> Active: unique contract + successful transaction
    Active --> StockBoot: reboot stock entry
    Active --> Unknown: uncertain RPC, GPU reset, or suspend anomaly
    Unknown --> StockBoot: immediate stock reboot
```

If a transfer or RPC becomes uncertain, the adapter marks the session poisoned and refuses further experimental DMA. Do not hot-unload the module to reclaim a page that firmware may still reference. Reboot into the stock entry. Do not delete the one-attempt journal and retry in the same boot.

UCC should remain available for system profile, fan, and water-cooler control. Use its Max TGP ownership-yield mode so it does not overwrite GPU TGP. The V11 drop-in suppresses `nvidia-powerd` only in the dedicated boot because Dynamic Boost would otherwise become another writer.

## Porting boundary

Dynamic discovery removes live addresses and the private member offsets of the tested topology. A port must still validate:

- NVIDIA open-module source and private RM/GSP control ABI;
- Blackwell WPR2 and ACR/RM heap conventions;
- protected-memory transfer descriptor and ownership rules;
- policy-array/object semantics and unit interpretation;
- stock and target state envelopes;
- suspend, reset, and reinitialization behavior.

```mermaid
flowchart TD
    A[New GPU or driver] --> B[Read-only public policy capture]
    B --> C[Prove protected-memory transport]
    C --> D[Resolve one semantic topology]
    D --> E[Add positive and ambiguity fixtures]
    E --> F[Inspect-only live boot]
    F --> G[Guarded transaction with readback]
    G --> H[Short monitored load]
    H --> I[Publish sanitized evidence]
```

Never repair a discovery failure by hard-coding the observed VA, selecting the first integer that resembles watts, weakening uniqueness checks, or copying Windows numeric offsets into the GSP heap. A change in driver version is a new adapter validation even when the resolver algorithm remains unchanged.

The tested result is for `10de:2c19 / 1d05:6041`. RTX 5090 Laptop and `2c18` are not live-validated by this repository.
