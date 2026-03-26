# currentblocks

Modular high-current source board platform.

The project is structured so multiple hardware and firmware variants can coexist.
This keeps a common architecture while allowing different BOMs, layouts, and control tuning per module.

## Repository Structure

```
currentblocks/
├── hardware/
│   ├── kicad/
│   │   ├── common/
│   │   │   ├── symbols/
│   │   │   ├── footprints/
│   │   │   └── 3dmodels/
│   │   └── modules/
│   ├── bom/
│   │   └── variants/
│   └── production/
├── firmware/
│   ├── common/
│   ├── modules/
│   └── tools/
├── simulation/
│   ├── spice/
│   └── thermal/
├── docs/
│   ├── requirements/
│   ├── architecture/
│   └── decisions/
├── scripts/
└── licenses/
```

## Licensing

Two licenses are used — one for hardware, one for software. This is the standard split for open hardware projects because GPL (a software license) does not map cleanly to hardware-specific concepts like schematic source and manufactured output. CERN-OHL-S-2.0 was designed specifically as the hardware equivalent of GPL.

| What | License | Why |
|------|---------|-----|
| `hardware/` | CERN-OHL-S-2.0 | KiCad source, BOMs, production files |
| `simulation/` | CERN-OHL-S-2.0 | SPICE/thermal files describe hardware behaviour |
| `docs/` | follows subject | hardware docs: CERN-OHL-S-2.0, firmware docs: GPL-3.0-or-later |
| `firmware/` | GPL-3.0-or-later | Embedded C source code |
| `scripts/` | GPL-3.0-or-later | Build and tooling scripts |

Full license texts are in `licenses/`.

## Status

Initial scaffold created. Requirements and module definitions are still in brainstorming phase.
