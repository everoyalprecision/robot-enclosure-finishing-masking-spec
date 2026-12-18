# Pre-Finish and Post-Finish QC Evidence Under a Single-Factory Contract

Under a single-factory contract, machining does not throw the part over the wall. It closes a machined-state gate with evidence the finish route can inherit. Finish work closes its own gate after unmask. Both gates speak the same language: part identity, drawing revision, mask-map revision, and the protected datums.

This document is the printable evidence checklist for CNC robot aluminum housings that receive anodize or powder coat after machining.

## 1. Traceability fields (shared by both gates)

Fill these fields once per part, lot, or nest, and carry them on every evidence sheet.

| Field | What to record |
| --- | --- |
| Record ID | Unique ID of this evidence package |
| Part number | Housing part number |
| Drawing revision | Released drawing revision |
| Mask-map revision | Revision of the mask legend and keep-out list |
| Datum-protection note revision | Revision of the datum spine / transfer note, if separate |
| Finish-system callout | Anodize Type II / Type III (clear or dyed) or powder colour target, as named on the print |
| Lot ID | Manufacturing lot |
| Serial or nest ID | Piece identity or nest identity when parts share a rack load |
| Material grade and condition | As stated on the drawing and confirmed before finish |
| Single-factory order ID | The coordinating order that owns machining and finish QC |
| Machined-gate signer | Name and date for the as-machined release |
| Finished-gate signer | Name and date for the post-unmask release |

## 2. Outbound gate — as-machined evidence before finish

Complete before parts move to anodize or powder coat.

### 2.1 Identity and revision freeze

- [ ] Part number, drawing revision, and mask-map revision match the STEP and PDF released for this lot.
- [ ] Datum-protection note revision matches the drawing revision.
- [ ] Finish-system callout is present and matches the order.
- [ ] Lot ID and serial or nest ID are marked on the travellers and on the evidence sheet.

### 2.2 Material and machined-state checks

- [ ] Material grade and heat-treat or temper condition match the print.
- [ ] As-machined sizes are recorded on every masked fit that finish can change or hide.
- [ ] Thread engagement or thread-class checks are recorded for ballooned threads that must assemble after finish.
- [ ] Datum relationships required by the drawing are recorded against the protected spine.
- [ ] Surface texture results, when required, name the parameter specified on the drawing and use the drawing units.

### 2.3 Mask-intent visual sign-off

- [ ] Physical mask intent (plugs, caps, tape, fixture masks) is photographed or marked against the drawing balloons.
- [ ] Every ballooned keep-out has a corresponding mask action on the part or on the rack setup sheet.
- [ ] Rack-contact edges called out on the print are noted on the setup sheet.
- [ ] Twin features share the same mask intent unless a revisioned exception is attached.

### 2.4 Release to finish

- [ ] Open deviations have a written agreement from the design authority.
- [ ] The as-machined evidence package is filed under the part number, lot, and revisions above.
- [ ] The machined-gate signer releases the lot to finish.

## 3. Return gate — post-unmask finished evidence

Complete after strip, unmask, and clean-up.

### 3.1 Keep-out and conductivity verification

- [ ] Every ballooned keep-out is still bare metal.
- [ ] No bleed under tape or mask edges onto protected lands.
- [ ] No powder in threads or in sliding/guide bores.
- [ ] No dyed film or powder on electrical ground pads; conductivity or continuity check completed where the print requires a bare conductive land.
- [ ] Sealing and gasket lands are free of film or powder as ballooned.

### 3.2 Datum continuity after finish

- [ ] Protected datums remain bare, or the written secondary transfer was applied and cited.
- [ ] Finished inspection uses the same datum IDs and balloon IDs as the as-machined report, or cites the approved transfer revision.
- [ ] The surviving as-machined reference required by the datum note is still usable.

### 3.3 Cosmetic and clean-up checks

- [ ] Cosmetic faces show the agreed clear, dyed, or powder appearance without treating a masked land as a colour defect.
- [ ] Chase, spot-face clean-up, or plug removal did not raise a burr into a sealing land or sliding bore.
- [ ] Rack-contact marks on noted edges are recorded; escapes that violate the print are flagged.

### 3.4 Package and close

- [ ] Before/after evidence shares the same part identity fields from section 1.
- [ ] Finish records refer to the same drawing revision and mask-map revision.
- [ ] Open non-conformances are linked to stop-lot or deviation records (section 4).
- [ ] The finished-gate signer closes the return package.

## 4. Non-conformance stop-lot triggers

Under the single-factory contract, the following conditions stop the lot until the design authority or the named order owner decides rework, scrap, or a revisioned concession.

| Trigger | Typical evidence |
| --- | --- |
| Protected datum returns coated | Finished photo or inspection note against the datum balloon |
| Ground pad returns insulated | Failed continuity check on a ballooned pad |
| Powder or film in a ballooned thread or sliding bore | Visual or functional check after unmask |
| Mask-map revision mismatch between travellers and PDF | Traveller vs drawing comparison |
| Twin features masked asymmetrically without a revisioned exception | Side-by-side photo against balloons |
| Burr raised into a sealing land or sliding bore during unmask | Post-clean-up inspection |
| Transfer rule applied without a released note | Finished report citing an unreleased replacement datum |

Stopping the lot is a quality action. Record the trigger, the affected serials or nests, and the decision authority on the order.

## 5. Roles on the single-factory order

Name these roles on the order so masking ownership is not split by assumption.

| Role | Responsibility |
| --- | --- |
| Mask-map owner | Freezes the legend and keep-out balloons with the drawing revision |
| Thread-plug / mask setup owner | Applies plugs, caps, tape, or fixture masks to match balloons |
| Machined-gate signer | Releases the as-machined evidence package |
| Finished-gate signer | Releases the post-unmask evidence package |
| Stop-lot authority | Halts the lot when a trigger in section 4 appears |
| Design authority | Approves deviations, concessions, and datum-transfer revisions |

## 6. Relation to the other documents

The keep-out legend and finish-system callouts are in [MASKING_LEGEND_AND_KEEPOUTS.md](MASKING_LEGEND_AND_KEEPOUTS.md). Datum spine protection and transfer rules are in [DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md](DATUM_PROTECTION_AND_INSPECTION_CONTINUITY.md).
