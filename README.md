# Robot Enclosure Finishing Masking Spec: Drawing Masking, Datum Protection, and Single-Factory QC Handoff

Open working documents for CNC robot aluminum housings that move from machining into anodize or powder coat under one coordinating contract. The documents cover how to put a masking legend and keep-out list on the drawing, how to protect the measurement datums across the machining-to-finishing boundary, and which QC evidence to lock before finish and to return after unmask.

Readers are mechanical designers releasing a housing drawing, and the contract team that machines, finishes, and inspects that housing under a single-factory order.

License: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

## Contents

| File | Purpose |
| --- | --- |
| [MASKING_LEGEND_AND_KEEPOUTS.md](MASKING_LEGEND_AND_KEEPOUTS.md) | Drawing masking legend conventions, keep-out feature categories, ballooning rules, finish-system callouts (Type II / Type III anodize, clear or dyed, powder coat), and a drawing-review checklist. |
| [DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md](DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md) | Protecting primary, secondary, and tertiary measurement datums across the machining-to-finishing boundary; keeping pre-finish and post-finish records on the same datum spine; secondary datum transfer when a face must be coated; keep-out isolation near cosmetic walls; revision-freeze rules. |
| [PRE_POST_FINISH_QC_EVIDENCE.md](PRE_POST_FINISH_QC_EVIDENCE.md) | Outbound as-machined gate and return post-unmask finished gate: evidence checklists, part/lot/nest traceability fields, mask-intent visual sign-off, unmask bleed and conductivity checks, and stop-lot triggers under a single-factory contract. |
| [CITATION.md](CITATION.md) | How to cite or adapt this repository under CC-BY-4.0. |
| [LICENSE.md](LICENSE.md) | License notice. |

## Scope

- A narrow reference for one process bridge: masking and QC handoff on CNC robot aluminum housings that receive anodize or powder coat after machining.
- A record-keeping aid. The keep-out legend, datum-protection notes, and gate checklists can be copied into a drawing package or an RFQ attachment and filled in for the actual part.
- A companion to the open repositories `humanoid-robot-enclosure-dfm-checklist`, `small-batch-robotics-process-matrix`, and `robot-joint-housing-gdt-dfm-guide`. Those cover enclosure design review, process selection, and joint-housing bearing-bore detail. This repository stays on the finishing-mask and QC-handoff bridge and does not repeat their content.
- Framing is a **single-factory contract** that coordinates machining and surface-treatment quality under one accountable order. The same package travels with the metal from the cut state through finish and unmask.

Where these documents and a released drawing differ, the released drawing governs. Values that belong on the drawing or the agreed process plan — sizes, fits, film targets, acceptance limits — stay there; these documents name the fields and gates, not substitute numbers.

## How to use it in an RFQ or drawing package

1. Freeze the STEP and the PDF with balloons against the same drawing revision.
2. Use [MASKING_LEGEND_AND_KEEPOUTS.md](MASKING_LEGEND_AND_KEEPOUTS.md) to name the finish system and balloon every keep-out that must stay free of film or powder.
3. Use [DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md](DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md) to mark which datums stay bare, which may be transferred after finish, and how pre-finish and post-finish reports share the same spine.
4. Attach [PRE_POST_FINISH_QC_EVIDENCE.md](PRE_POST_FINISH_QC_EVIDENCE.md) to the order so the as-machined gate and the finished gate are agreed before metal moves to finish.
5. Name on the order who freezes the mask map, who plugs threads, who signs the machined-state report, who signs the finished-state report, and who stops the lot if a protected datum returns coated.

## Related live references

- Enclosure DFM checklist: https://github.com/everoyalprecision/humanoid-robot-enclosure-dfm-checklist
- Small-batch robotics process matrix: https://github.com/everoyalprecision/small-batch-robotics-process-matrix
- Joint-housing GD&T and DFM guide: https://github.com/everoyalprecision/robot-joint-housing-gdt-dfm-guide
- Humanoid robot enclosure service context: https://everoyalprecision.com/services/humanoid-robot-enclosure-china/

## Publisher

Suzhou Everoyal Precision Co., Ltd. is a build-to-print contract manufacturer in Suzhou, Jiangsu, China. Technical and RFQ inquiries: Sales Desk · sales@everoyalprecision.com · https://everoyalprecision.com/

Publication is intended to let other engineers reuse and adapt the working documents.
