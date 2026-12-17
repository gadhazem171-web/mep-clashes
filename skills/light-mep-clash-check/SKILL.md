---
name: "light-mep-clash-check"
description: "Find clashes between ceiling light fixtures and MEP services above the ceiling (ducts, PPR, CDP, FCU, copper, drainage) from a folder of datasheets, MEP, RCP and architectural drawings; mark the clashes on the drawing and give solutions."
---

# Light fixture vs MEP clash check

Reply to the engineer in simple Egyptian Arabic. Write the formal PDF report and the drawing remarks in English. Never modify the original files; work on copies.

The job: MEP services run above the false ceiling (ducts, PPR water pipes, CDP condensate, FCUs, copper, drainage) and can clash with the electrical light fixtures. The engineer drops everything in one folder and wants: where each clash is, a solution for it, and the drawing back with the clashes marked and remarked. Follow the engineer's own order of work below, because each step feeds the next: fixture depth, then service levels, then ceiling/slab levels, then the comparison.

## Step 0 - Sort the folder
Go through every file in the folder (PDF, DWG/DXF, images, Excel) and sort it into four groups:
- **Lighting**: fixture schedule, lighting layout, datasheets.
- **MEP above ceiling**: HVAC (ducts, plenums, diffusers, FCU/IDU), plumbing (PPR supply/hot water, drainage, WP), CDP condensate, copper refrigerant, coordination plans and sections.
- **RCP**: reflected ceiling plan / ceiling shop drawing (FCL tags, ceiling types).
- **Architectural**: plans and sections with FFL, slab levels, beams.
Tell the user in a short list what you found per group and what is missing. If a group is missing, say which step it blocks and ask for it rather than guessing.

## Step 1 - Light fixture: datasheet, serial number, height and housing
For each light type, take the model/serial number from the schedule or layout and open its datasheet from the folder. If the datasheet is not in the folder, search the manufacturer online by the model number. Extract for each type: overall body height, housing/recess depth, cut-out size, driver (integrated or remote, and the extra height or side space it needs), and any minimum clearance the maker states. Show the table to the user and ask them to confirm it before the clash comparison, because every result depends on these depths. If no datasheet can be found, say so and ask for the value.

## Step 2 - Everything above the ceiling: service levels (do not guess)
Read every service over or within ~350 mm of each light:
   - ducts SAD/RAD/FAD/EAD/KED: BOD and the duct depth as drawn; top = BOD + depth
   - plenums: size, BOD, height
   - PPR water BCWS/HWS/HWR: bottom = COP - ~25 mm
   - condensate CDP: IL
   - copper REF pipes: COP
   - FCU/IDU: BOU and casing outline
   - WP/drainage at high level: IL
Make a table showing that each service type was checked against every light, so nothing (like the CDP) is skipped.

**Diffusers and plenums.** Confirm from BOTH the MEP tag text (e.g. "1SLOT-SFBD 2000 mm", "SA PLENUM 2250x250x400") and the RCP symbol before saying a plenum is tied to a diffuser.

## Step 3 - Ceiling and slab: RCP + architectural
1. **FCL per light from the RCP.** Every FCL tag must be traced by its LEADER to the room it points to. A nearby tag is not enough, and the tag colour/material (e.g. PT-01) does not mean the level. Quote the exact tag text (e.g. "+2.70 m FCL / PT-01 / GB-01") for every light you report. If a tag can't be traced, ask the user before using a value.
2. **Ground to slab from the architectural drawings.** From the architectural plans/sections get the FFL of each floor and the height from FFL to the slab soffit, plus any downstand beams over the lights. If no written level exists and you scale it, say clearly that it is SCALED, from which sheet/section, from which level marks, the cross-check used, and the accuracy (about +/-25 mm). Ask the user to accept it.
3. **Ceiling void.** For each area: void above ceiling = soffit (or beam bottom) - FCL. This is the total space the light and the services share.

## Step 4 - Find the clashes
- void = service bottom - FCL
- CLASH if void < fixture recess depth
- TIGHT if the light fits but void < 160 mm (typical MEP note), or the service is right beside the light
- Lights only beside a service (plan gap > ~50 mm) are not clashes, but note "do not shift toward the service"

For every clash, point to exactly where it is: floor, room, nearest grid lines, light ID/type, service and its tag, and the numbers (FCL, service bottom, void, recess needed, shortfall).

## Step 5 - Solution for each clash (check before saying NO)
For every clash, before declaring that a service "cannot be raised", compute:
- required new bottom = FCL + 160 (or + recess depth)
- new top = new bottom + drawn depth
- space left under the soffit / beam (needs ~50 mm minimum for hangers)
- crossings with other services above (pipes, ducts)

Then pick ONE final solution, in this order:
1. raise the service
2. resize the duct (keep area / airflow; HVAC velocity check)
3. extend the diffuser neck for plenums
4. shift the light

Give the other options as alternatives. A plenum on a slot diffuser CAN usually be raised with a longer neck; do not reject it only because the diffuser is in the ceiling.

## Step 6 - Outputs
1. **The drawing back with remarks.** A copy of the RCP (and the lighting layout if the user gave one) with a cloud/circle at each clash and tight point, an ID (C1, C2... / T1, T2...) and a short remark: service, levels, shortfall, final solution. Add a summary page/table and a legend. If the drawing came as DWG/DXF, also return a DXF copy with the clouds and remarks on a separate layer named CLASH-REMARKS, so the engineer can open it in AutoCAD.
2. Clash report PDF (landscape A4):
   - cover with documents reviewed, clash rule, how the soffit was found, confirmed inputs, and a summary table (ID, location, light, FCL, service, level, void, need, shortfall, raise possible?, FINAL solution)
   - a page of services checked, tight points with solutions, and the FCL tags quoted
   - one page per clash: fixture, ceiling, service, clearance check, space above ceiling, can it be raised, reason, FINAL SOLUTION, other options, RCP + MEP crops, sign-off boxes
   - each clash page must fit on one page
3. In the chat, a short Arabic summary: number of clashes and tight points, and a table of ID, location, service and final solution.
4. When the user corrects a value or removes an item, update the drawing AND the report, renumber the clashes consecutively, and fix cross-references in the text (e.g. "same fix as C3").

## Lessons learned (T5-3 villa)
- A wrong FCL (2.90 used instead of 2.70) created a false clash. Trace the leaders.
- A plenum was wrongly called "not raisable" while 235 mm was free to the slab. Always check the soffit first.
- Condensate drains (CDP) were detected but not compared at first. Evaluate every service type explicitly.
- Tell the user when a level is scaled rather than written.

## Technical tips
- PyMuPDF on rotated pages: `get_drawings()` and `get_text('words')` give unrotated coordinates, so multiply by `page.rotation_matrix`. Annotations use `derotation_matrix`.
- DWG lights: convert with LibreDWG `dwg2dxf`, then ezdxf. Inserts with extrusion -Z need OCS->WCS.
- Map DWG to PDF with a linear transform per axis from two grid lines.
- Allow ~150 mm offset between DWG light positions and the MEP sheet; verify each hit visually with a high-dpi crop.