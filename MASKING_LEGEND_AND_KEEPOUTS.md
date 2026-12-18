# Drawing Masking Legend and Keep-Out List for CNC Robot Aluminum Housings

A mask map that lives only in tribal knowledge fails at the rack. Put the legend, the finish system, and every keep-out on the same PDF that carries the balloons. This document is the working list for that map under a single-factory contract that coordinates machining and surface-treatment quality.

## 1. Finish-system callout

Name the finish system on the drawing or on an attached finish note that shares the drawing revision. Use one clear line, then point every keep-out balloon to that line.

| Callout field | What to state |
| --- | --- |
| Finish family | Anodize or powder coat, as the design requires |
| Anodize type | Type II or Type III when anodize is specified |
| Appearance | Clear or dyed for anodize; colour target and gloss class for powder, as the design names them |
| Mask rule | Every ballooned keep-out stays free of film or powder unless a later note explicitly releases it |
| Drawing revision | The revision that freezes both the finish callout and the mask map |

A note that says only “mask as needed” leaves the rack operator to invent the map. Replace it with balloons and the table in section 2.

## 2. Keep-out feature categories

Balloon each feature that must stay bare. Group balloons by category so a reviewer can scan the print once.

| Category | Typical features on a robot housing | Why the keep-out exists |
| --- | --- | --- |
| Threads | Internal threads, thread starts, thread reliefs that must accept fasteners after finish | Film or powder in the thread changes engagement and may force chase or re-tap |
| Press-fit and bearing lands | Press-fit diameters, bearing seats, shoulder faces that locate a ring | Film growth changes interference or clearance at the seat |
| Electrical ground pads | Conductive contact lands, bonding pads, shield contact faces | Coating that covers the pad breaks the conductive path |
| Sliding and guide bores | Guide bores, pin holes, sliding fits, linear-bearing lands | Oxide growth or powder creep turns clearance into scrape |
| Sealing and gasket lands | Seal grooves, gasket faces, O-ring lands | Film changes crush height or leak path |
| Datum faces | Primary, secondary, and tertiary measurement datums used before and after finish | Coating on a datum breaks continuity with the machined inspection record |
| Rack-contact zones | Edges and faces that will see rack or fixture contact during finish | Contact marks read as cosmetic rejects when the design expected a clean wall |

Mark cosmetic-only faces as cosmetic. Mark structural clamp faces as clamp. When one face is both cosmetic and a datum, decide which job wins on the print before the first blank is cut. See [DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md](DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md).

## 3. Legend conventions

Use a short legend block on the PDF. Keep symbols consistent across the housing family so later revisions do not invent a new code.

| Legend item | Recommended use |
| --- | --- |
| Keep-out hatch or outline | Closed boundary around each bare land |
| Balloon number | Unique ID per keep-out feature or keep-out group |
| Category letter | Optional letter keyed to the table in section 2 (T threads, B bearing/press-fit, G ground, S slide/guide, K seal/gasket, D datum, R rack-contact) |
| Finish note ID | Pointer to the finish-system callout |
| Mask method note | Plug, tape, cap, or fixture mask, as the process plan chooses; the drawing names intent, the plan names the method |
| Release note | Only when a previously masked land is intentionally finished on a later revision |

## 4. Ballooning rules

1. Every keep-out that finish can hide or damage gets a balloon before metal is cut.
2. One balloon may cover a continuous land; split balloons when two lands share an edge but have different jobs (for example a cosmetic wall next to a datum band).
3. Balloon IDs stay stable across revisions. Retired balloons are marked obsolete; their numbers are not reused for a different feature on the same part number.
4. The STEP, the PDF, and the mask map share the same drawing revision. A silent PDF change after blanks are cut is how one twin face gets coated while the other stays bare.
5. When a keep-out sits inside a pocket or on a deep face, add a section view so the rack setup can see the land without guessing.

## 5. Drawing-review checklist (mask map)

Use this list before the drawing package is released into an RFQ or a machining lot.

- [ ] Finish family is named (anodize or powder coat).
- [ ] Anodize type is named as Type II or Type III when anodize applies.
- [ ] Clear or dyed (anodize) or colour/gloss target (powder) is named as the design requires.
- [ ] Every thread that must assemble after finish is ballooned as a keep-out.
- [ ] Every press-fit diameter and bearing land that cannot take film is ballooned.
- [ ] Every electrical ground pad that must stay conductive is ballooned.
- [ ] Every sliding or guide bore that cannot take powder or oxide growth is ballooned.
- [ ] Every sealing or gasket land that finish would change is ballooned.
- [ ] Every measurement datum that must stay bare, or that follows a written transfer rule, is ballooned and cross-referenced to the datum-protection note.
- [ ] Rack-contact edges that the design treats as cosmetic risk are noted.
- [ ] Cosmetic-only faces and structural clamp faces are distinguished in notes or in the legend.
- [ ] Balloon IDs are unique and match the mask map attached to the order.
- [ ] Drawing revision on the mask map matches the STEP and the PDF.

## 6. Relation to the other documents

Datum spine protection and revision freeze are detailed in [DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md](DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md). The as-machined and finished QC gates that inherit this legend are in [PRE_POST_FINISH_QC_EVIDENCE.md](PRE_POST_FINISH_QC_EVIDENCE.md).
