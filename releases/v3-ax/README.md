# ITO Controller V3 AX

Editable KiCad project and manufacturing files from the local AX prototype candidate archive.

## Open

Open `project/ito-controller-v3.kicad_pro` in KiCad 10. Keep the project directory and its local libraries together.

## Contents

- `project/` — PCB, hierarchical schematics, project rules, symbols, footprints and available 3D models
- `fabrication/` — four-layer Gerbers and drill files
- `stencil/` — top paste layer
- `assembly/` — BOM and placement files
- `checks/` — AX ERC and DRC reports

## Release traceability

Source archive: ITO-V3-AX-prototype-candidate.zip

PCB SHA-256: 7455af10f97df7c50437733edeb646d01f8be3e7d1eb6ee88b52c94ed332ed0f

AX adds bootstrap diodes D101, D201, D301 and D401 (B160-13-F). The exact correspondence between this archive and the physical PCB order has not been independently verified. Compare the order's Gerber archive before treating this as the as-built release.

The archived AX checks do not replace fabrication review or physical testing. Verify diode orientation, remaining dangling track warnings, power copper, L20 rating and footprint before commissioning. Use current-limited power and dummy loads for initial tests.

Available 3D models were copied from the local project library by matching filenames. Some models are generic or dimensioned approximations. Standard KiCad model paths require the corresponding KiCad library. Third-party models retain their original rights. See the included KiCad library license.
