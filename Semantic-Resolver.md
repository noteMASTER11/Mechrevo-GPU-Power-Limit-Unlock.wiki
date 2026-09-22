# Semantic resolver

The production entry point receives only a bounded reader and heap size. User space does not provide a heap address, object address, relative member offset, stock wattage, PCI-specific layout table, or target writer address.

```mermaid
flowchart TD
    A[Snapshot current GSP arena] --> B[Find selector-shaped records]
    B --> C[Find cTGP lower/upper tuples]
    C --> D[Find 20-slot pointer-array candidates]
    D --> E[Derive live VA base]
    E --> F[Prove one common index member]
    F --> G[Bind slot 2 to board selector and cTGP tuple]
    G --> H[Find base/internal field]
    H --> I[Prove Entry 13 type 0x12 / ID 0x1b]
    I --> J[Prove Entry 14 type 0x12 / ID 0x1c]
    J --> K[Find three selector states per Type07 object]
    K --> L[Find stock or active CURRENT record]
    L --> M{One complete solution?}
    M -- yes --> N[Authorize contract]
    M -- no --> O[Reject with zero writes]
```

## Independent witnesses

The resolver requires all of the following relationships at once:

1. A 20-slot policy pointer array with at least eight active objects and a live pointer in slot 2.
2. Exactly one common member that identifies every active object by its array index.
3. A board selector with mode 0, source `0xfe`, and coherent effective/reference/source values.
4. A cTGP tuple whose lower and upper values are independently represented by selectors.
5. A unique slot-2 board ownership link.
6. One base/internal field in the accepted stock or target state.
7. Unique Type07 Entry 13 and Entry 14 objects, each with three coherent selectors and two writer members per selector.
8. One CURRENT selector in either the stock or verified active shape.

The active CURRENT record captured after V11 is:

```text
[0x00000300, 225000, 80000, 0x000000fe, 0xffffffff]
```

The corresponding stock shape used count 2, effective 80000, reference 80000, source `0xfe`, and source value 80000. Supporting both exact shapes allows the resolver to verify the post-activation state instead of mistaking a successful change for an unknown layout.

## Write plan

| Group | Writes | Stock | Target |
|---|---:|---:|---:|
| Board effective/source MAX | 2 | 175000 | 250000 |
| Platform cTGP upper | 1 | 175000 | 250000 |
| Base/internal | 1 | 150000 | 225000 |
| Entry 13 selectors | 6 | 210000 | 250000 |
| Entry 14 selectors | 6 | 60000 | 100000 |

After those 16 writes, `CONFIGURE_TURBO_V2` receives offset `225000 - 80000 = 145000`, and `CONFIGURE_TGP_MODE` enables the selected state. The offset is arithmetic relative to the lower bound; it is not a 145 W power target.

## What “universal” means here

V11 does not persist the live absolute addresses or private member offsets. Relocation tests change the heap VA and still resolve the same semantic topology; ambiguity and damaged-source tests reject the fixture. The current adapter is not independent of every driver generation: it still depends on the pinned open-module source, the current private control ABI, the Blackwell WPR/ACR conventions, and the validated policy semantics.
