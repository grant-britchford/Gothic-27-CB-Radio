# GOTHIC-27 | PROJECT PROGRESS REGISTER

**Document ID:** G27-PROG-001  
**Revision:** 0.2  
**Updated:** 31 December 2026  
**Status:** Living document / CAD mitre reset planned  
**Project owner:** Grant Britchford  
**Primary tools:** FreeCAD 26.3; KiCad (planned); GitHub

> **Handover for next session (1 January 2027):** Restart the *mitre modelling*, not the enclosure design. Use the saved original uncut 350 mm angle as the baseline. Work one verified operation at a time. Do not reuse the unsuccessful Pocket as a fabrication-approved mitre. Ask for screenshots whenever orientation or UI behaviour is uncertain.

## 1. Project purpose
Design and fabricate a custom Gothic cathedral-inspired CB radio enclosure and, as far as practical, its electronics. Maintain professional engineering records for GitHub and printing. No fixed completion deadline.

## 2. Approved design direction
- Cathedral appearance: one prominent central arch and two smaller arches.
- Gunmetal and copper treatment, winged gargoyles and decorative corners.
- Hybrid fabrication with removable access panels, including a removable top.
- Home-workshop processes; no 3D printer.

## 3. Dimensions and materials
| Item | Value | Status |
|---|---|---|
| Original enclosure envelope | 300 x 260 x 150 mm | Superseded as working target |
| Revised enclosure envelope | **350 x 280 x 150 mm** | **Provisional**; subject to electronics, clearance, thermal and panel design |
| Bottom frame | **20 x 20 x 3 mm steel angle** | Chosen |
| Frame corner joints | **45-degree mitres** | Chosen; CAD not fabrication-approved |
| Angle leg orientation | Facing inward | Chosen; assembly orientation still to verify in CAD |
| Cross-bracing | **16 x 3 mm flat bar, X-shaped, flush-welded** | Chosen concept; lengths pending |
| Brace construction | One diagonal split into two pieces meeting the other | Chosen concept; joint detail pending |
| First long member | **350 mm Pad along X-axis** | Verified in Pad properties; uncut baseline to retain |
| Short frame dimension | **280 mm overall external target** | Provisional; cut lengths pending |

**Datum caution:** Enclosure outer envelope and frame outside dimensions are not automatically identical. Confirm panel thickness, overlap, base plate seating and datum before final cut lengths.

## 4. CAD file register
| Reference | Filename | State |
|---|---|---|
| G27-BASE-001 | `G27-BASE-001_Angle_Frame.FCStd` | Original FreeCAD file; 20 x 20 x 3 mm angle section, 350 mm Pad. Verify file contents when reopening. |
| G27-BASE-001-BK | `G27-BASE-001_Angle_Frame_Backup.FCStd` | Saved backup/working copy; contains Pad, Sketch001 and a Pocket with an incomplete mitre. A later empty corrective sketch may be open or saved; verify on reopen. |
| G27-PROG-001 | `G27-PROG-001_Project_Progress_Register_Rev0.2.md` | This updated progress register. |

## 5. Work completed
- Approved Gothic-27 visual direction and workshop fabrication approach.
- Switched from BeckerCAD 14 to FreeCAD for mechanical design; KiCad planned for electronics.
- Configured FreeCAD 26.3 for English, metric and CAD navigation.
- Created original L-section on YZ plane and padded **350 mm** along **X = 1, Y = 0, Z = 0**.
- Original angle section observed as a normal L: horizontal leg to the right, vertical leg upwards in section sketch.
- Created `Sketch001` on Origin XY plane for a 45-degree triangular waste profile; recorded diagonal **28.284 mm**.
- Discovered an overhanging vertical sketch line; removed and redrew it. Sketch Validation subsequently reported no errors, and Sketch001 was reported **fully constrained**.
- Created a Pocket from Sketch001. It produced a diagonal cut but left a narrow protrusion of the **horizontal leg** towards the original square end. The upright leg's mitre appeared correct to the fabricator; complete cut remains unapproved.
- Pocket settings observed across checks: `Through all`, reversed checked, sketch normal / reference axis `Sketch N_Axis`, direction `(0,0,-1)`, start `Profile plane`, start offset `0 mm`; later Data properties showed Side Type `Symmetric`. Length fields varied but did not resolve the protrusion.
- Confirmed Pad length **350 mm**. Corrected visibility overlap during inspection: Pad hidden, Pocket visible.
- Ran **Part > Check Geometry** on Pocket with Boolean check: **0 invalid shapes / No errors**. Shape content showed **1 solid**, **1 shell**, **10 faces**, **24 edges**, **16 vertices**, reported as a compound. **Valid topology does not mean the mitre meets the drawing intent.**
- Saved a backup copy before further experimentation.
- Started a separate corrective sketch on the horizontal leg; External Geometry repeatedly selected the wrong horizontal edge. Incorrect reference was deleted. At session end, an empty sketch was open with Polyline activated; no successful corrective cut recorded.

## 6. Current handover point
**At stop:** FreeCAD Sketcher, in the backup file, with a new empty corrective sketch on the horizontal leg and Polyline active (as last reported). User could not reliably place the first point and chose to stop.

**First safe action tomorrow:** Press `Esc` to leave Polyline if still active, exit Sketcher without creating geometry, and inspect the Model tree. Preserve the backup. Open the original uncut 350 mm angle or a new working copy for a clean mitre attempt. Verify the source Pad and its 350 mm length before editing.

**Next technical objective:** Design a single 45-degree mitre cutting plane that intersects **both legs** of the angle, preview and inspect from multiple views, and only accept when the horizontal protrusion is gone. Prefer a clean, independently verified workflow over modifying the failed Pocket repeatedly. No mitre is approved yet.

## 7. Open decisions and risks
1. Confirm whether 350 x 280 mm is frame outside dimension or enclosure skin envelope.
2. Establish assembly-facing orientation and outside-tip datum.
3. Produce and verify first complete 45-degree mitre through both legs.
4. Produce second mitre and check handedness and final outside-tip length.
5. Calculate/model other three members and X-bracing.
6. Develop base plate, removable top, walls, fasteners and access.
7. Plan PCB envelopes, power, RF shielding, connectors, cooling and wiring in KiCad.
8. Release drawings, cutting list, BOM and inspection record only after geometry is verified.

## 8. Workshop resources
Experienced welder/fabricator working at home. Tools include hand tools, soldering iron, electric/cordless drills, small pillar drill, grinder, blade saw, small 240 V gasless MIG welder, and bench folder for sheet up to about **1.2 mm**, bending approximately **0-120 degrees**. No 3D printer.

## 9. Session log
| Date | Stage | Outcome | Next action |
|---|---|---|---|
| 28-30 Dec 2026 | Concept, frame planning, BeckerCAD | Design direction and frame approach established; BeckerCAD cumbersome | Move to FreeCAD and KiCad |
| 31 Dec 2026 (initial) | FreeCAD angle and first mitre sketch | 20 x 20 x 3 mm section, 350 mm Pad, XY triangular sketch | Verify cut |
| 31 Dec 2026 (continued) | Pocket troubleshooting and geometry verification | Corrected overhang in Sketch001; Pocket created valid solid but left horizontal leg protruding; backup saved; corrective sketch attempted but not completed | **Stop for day. Restart mitre from original uncut section on 1 Jan 2027.** |

## 10. Session update template
### Session: YYYY-MM-DD
- **Software / file / revision:**
- **Starting state:**
- **Operations completed:**
- **Verified dimensions and screenshots:**
- **Changes to previous decisions:**
- **Problems / unresolved questions:**
- **Saved files / backup location:**
- **Next single action:**

## 11. Change-control rules
- Mark each specification **Chosen**, **Provisional**, **Superseded**, or **Open**.
- Preserve historical decisions and explain revisions.
- Save native FreeCAD files before risky operations.
- One small, verifiable CAD instruction at a time; use the exact UI labels visible.
- Do not call a mitre finished until both legs are visibly cut on the intended plane and dimensions are checked.
- Update this register after each session and commit with CAD files to GitHub when appropriate.
