# MVSG-PT01 — Medium-Voltage Switchgear Enclosure

## Project intent

Design a portfolio-scale mechanical enclosure concept for a medium-voltage
switchgear functional unit. The case study is intended to demonstrate the work
requested in the Siemens Gebze part-time R&D role: Siemens NX sheet-metal
design, assembly definition, part and assembly drawings, BOM preparation,
product maintenance and controlled engineering change.

This is an independent educational project. It is not a Siemens product, it is
not based on proprietary geometry, and it must not be presented as certified or
safe for energized service.

## Locked scope

- Project code: `MVSG-PT01`
- Revision baseline: `A`
- Mechanical envelope: `600 W × 1000 D × 1800 H mm`
- Construction: bolted sheet-metal enclosure with front service door
- CAD system: Siemens NX
- Primary material: low-carbon steel sheet
- Verification: dimensional checks, assembly fit, interference, access,
  drawing completeness and BOM/revision consistency
- Out of scope: dielectric design, live conductors, thermal rating, seismic
  qualification, IP certification, internal-arc certification and fabrication

## Custom parts

| Item | Part number | Description | Nominal material |
|---:|---|---|---|
| 1 | MVSG-1001 | Left side panel | DC01 steel, 2.0 mm |
| 2 | MVSG-1002 | Right side panel | DC01 steel, 2.0 mm |
| 3 | MVSG-1003 | Rear panel | DC01 steel, 2.0 mm |
| 4 | MVSG-1004 | Top panel | DC01 steel, 2.0 mm |
| 5 | MVSG-1005 | Bottom/base panel | S235JR steel, 3.0 mm |
| 6 | MVSG-1006 | Front door | DC01 steel, 2.0 mm |
| 7 | MVSG-1007 | Internal mounting plate | DC01 steel, 2.5 mm |
| 8 | MVSG-1008-L | Breaker support bracket, left | S235JR steel, 3.0 mm |
| 9 | MVSG-1008-R | Breaker support bracket, right | S235JR steel, 3.0 mm |
| 10 | MVSG-1009 | Lower cable-entry cover | DC01 steel, 2.0 mm |

Purchased fasteners, hinges, handle and gasket are simplified catalogue items
in the assembly and BOM; detailed supplier selection is not required.

## Revision scenario

Revision A uses a simplified circuit-breaker envelope of
`420 W × 500 H × 450 D mm` with a `360 × 420 mm` mounting pattern.

Revision B replaces it with a unit that is 40 mm wider:
`460 W × 500 H × 450 D mm`, with a `400 × 420 mm` mounting pattern. The
external enclosure envelope is fixed. The expected change is to move the left
and right support interfaces 20 mm outwards, update the mounting plate hole
pattern, re-check access/interference and update affected drawings and BOM
revisions without changing the external panels.

## Definition of done

1. Ten custom parts modeled with stable names and revision attributes.
2. Full assembly opens without unresolved constraints or hard interference.
3. Door opens at least 105 degrees in the digital mock-up.
4. Component and reserved-zone envelopes are visible in the assembly.
5. Assembly drawing, general-arrangement drawing and critical part drawings
   are issued.
6. BOM matches the assembly quantities and revisions.
7. Rev A to Rev B change record identifies every affected file.
8. A concise 4–6 page portfolio PDF explains requirements, design, drawings,
   BOM and the engineering change.

## Reference context

- Siemens 8DJH catalogue (scale and product-context reference only):
  https://cache.industry.siemens.com/dl/files/251/109972251/att_1289507/v1/HA_40-2_8DJH_EN_screen.pdf
- IEC 62271-200 product-family context (standard not claimed as satisfied):
  https://webstore.iec.ch/en/publication/63466

