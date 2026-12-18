# Datum Protection and Inspection Continuity Across the Machining-to-Finishing Boundary

Inspection on a robot housing uses a short set of faces and bores as the measurement spine. Those features locate covers, joint modules, and sensor windows. When finish coats a datum that was open at first article, later checks either invent a new spine or measure through coating. Both break continuity with the machined record.

This document keeps the spine continuous under a single-factory contract that coordinates machining and surface-treatment quality.

## 1. Protect the datum spine on purpose

Mark on the drawing (or on a datum-protection note that shares the drawing revision) which datums must remain bare through finish, and which may be transferred by a written secondary method after finish.

| Datum role | Protection question | Preferred answer on the print |
| --- | --- | --- |
| Primary | Does the first locating face or axis stay bare so pre-finish and post-finish setups share it? | Keep bare when the joint or cover stack depends on that face; otherwise name the secondary method |
| Secondary | Does the second locator stay bare, or is it allowed to take colour with a documented transfer? | Prefer bare on thick lands that accept a mask edge cleanly |
| Tertiary | Does clocking or stop rotation stay measurable after finish? | Keep the clocking feature bare, or name an alternate clocking feature that survives the rack |
| Surviving as-machined reference | Is there at least one as-machined reference that finish leaves untouched? | Require one surviving reference so the two reports can talk to each other |

Prefer datums on thick lands that can take a mask plug or tape edge without wrecking cosmetics on nearby styled walls.

## 2. Same spine for pre-finish and post-finish records

Pre-finish and post-finish inspection records share:

| Shared field | Why it matters |
| --- | --- |
| Part number and drawing revision | Both reports argue about the same released design |
| Mask-map revision | The keep-outs that protect datums are frozen with the lot |
| Datum reference frame IDs | Primary, secondary, and tertiary labels match across both reports |
| Feature balloon IDs for protected datums | A coated datum is visible as a failed keep-out, not as a silent plan change |
| Lot, serial, or nest ID | Before/after evidence packages under the same part identity |
| Units and setup language | Reports stay comparable without translation |

When a finished report changes the datum labels without a written transfer, continuity is already lost. Lock the labels with the order.

## 3. Secondary datum transfer when a face must be coated

Some housings need colour on a face that also sat in the machined datum scheme. Transfer is allowed only when the print (or the attached datum-protection note) states it before metal moves to finish.

| Transfer rule | What to write |
| --- | --- |
| Trigger | Which coated face loses its datum role after finish |
| Replacement feature | Which bare feature becomes the secondary (or tertiary) locator after unmask |
| Relationship check | Which geometric relationship between the old and new features was verified in the as-machined state so the transfer is grounded |
| Inspection note | How the finished report cites the replacement feature and the transfer revision |
| Authority | Who on the single-factory order may approve a transfer change mid-lot (default: design authority only) |

A transfer invented at the rack is a new inspection plan. Treat it as a drawing change: revise, balloon, and freeze before the next lot.

## 4. Keep-out isolation bands near cosmetic walls

When a cosmetic wall must carry colour and a datum land sits beside it, isolate the datum on the print.

| Isolation item | Drawing action |
| --- | --- |
| Datum land boundary | Closed keep-out outline with its own balloon |
| Cosmetic wall | Separate note or hatch that allows finish |
| Edge between them | Clear keep-out band so the mask edge has a defined stop |
| Section view | Add a section when the land is hard to see in the main view |
| Rack note | Call out rack-contact risk on thin styled edges next to the band |

The isolation band exists so the rack operator sees two jobs, not one blended wall.

## 5. Revision-freeze rules

1. Freeze the mask map revision with the machining lot before parts leave the cut state.
2. Freeze the datum-protection note with the same drawing revision as the STEP and PDF.
3. A change to a protected datum, a transfer rule, or a keep-out balloon after blanks are cut requires a new revision and a stop-lot decision under the single-factory order.
4. Twin features on one housing share the same keep-out intent; asymmetric masking on twins is a revisioned exception that must be released on the print.
5. Archive the frozen mask map and datum note with the as-machined evidence package so the finished gate can reopen the same files.

## 6. Continuity checklist

- [ ] Primary, secondary, and tertiary datums used for the housing are named on the drawing or the datum-protection note.
- [ ] Each protected datum is ballooned as a keep-out, or carries a written transfer rule.
- [ ] At least one as-machined reference is required to survive finish.
- [ ] Pre-finish and post-finish reports use the same datum IDs and balloon IDs.
- [ ] Transfer rules, if any, name the trigger face, the replacement feature, and the approval authority.
- [ ] Cosmetic walls next to datum lands have a defined isolation band on the print.
- [ ] Mask-map revision and datum-note revision are frozen with the machining lot.
- [ ] Mid-lot changes to protected datums stop the lot until a new revision is released.

## 7. Relation to the other documents

Keep-out categories and legend conventions are in [MASKING_LEGEND_AND_KEEPOUTS.md](MASKING_LEGEND_AND_KEEPOUTS.md). The QC evidence that proves the spine survived finish is in [PRE_POST_FINISH_QC_EVIDENCE.md](PRE_POST_FINISH_QC_EVIDENCE.md).
