# GOTHIC-27 | PROJECT PROGRESS REGISTER

**Document ID:** G27-PROG-001  
**Revision:** 0.1  
**Last updated:** 31 December 2026  
**Status:** Living document / design in progress  
**Project owner:** Grant Britchford  
**Primary tools:** FreeCAD 26.3, KiCad (planned), GitHub  

> **Handover instruction for a new Copilot chat:** Read this register first. Preserve confirmed decisions, distinguish provisional dimensions from approved fabrication drawings, and guide FreeCAD one verified operation at a time. Ask for a screenshot when an interface detail is uncertain.

## 1. Project purpose
Design and fabricate a custom Gothic cathedral-inspired CB radio enclosure and, as far as practical, its electronics. Produce a professional engineering-style record suitable for GitHub and printing. No fixed completion deadline.

## 2. Design direction
- Cathedral-inspired appearance: one prominent central arch and two smaller arches.
- Gunmetal and copper visual treatment; winged gargoyle and decorative corner details.
- Hybrid construction with removable access panels, including a removable top panel.
- Fabrication to use practical home-workshop processes; no 3D printer currently available.

## 3. Dimensional and material register
| Item | Value | Status / qualification |
|---|---|---|
| Original enclosure envelope | 300 × 260 × 150 mm | Superseded as working target |
| Revised enclosure envelope | **350 × 280 × 150 mm** | **Provisional**; PCB, wiring, thermal and clearance design may change it |
| Bottom frame angle | **20 × 20 × 3 mm steel angle** | Chosen |
| Frame joints | **45° mitres** | Chosen; CAD cuts not yet verified |
| Angle leg orientation | Facing inward | Chosen |
| Cross-bracing | **16 × 3 mm flat bar, X-shaped, flush welded** | Chosen concept; detailed lengths pending |
| Brace construction | One diagonal in two pieces meeting the other | Chosen concept; joints pending |
| First long frame member | **350 mm** pad/extrusion | Modelled, square ends; intended outside-to-outside length subject to mitre verification |
| Short frame members | 280 mm overall external frame dimension | Provisional; member cut lengths and mitre layout to calculate |

**Important:** Overall enclosure dimensions are not automatically identical to frame outside dimensions. Confirm wall thickness, panel overlaps, clearances and the frame datum before releasing cut lengths.

## 4. CAD file register
| Reference | File | State |
|---|---|---|
| G27-BASE-001 | `G27-BASE-001_Angle_Frame.FCStd` | Saved locally in FreeCAD; 20 × 20 × 3 mm section padded to 350 mm |
| G27-PROG-001 | `G27-PROG-001_Project_Progress_Register.md` | This living progress register |

## 5. Work completed
- [x] Project visual direction discussed and concept approved.
- [x] Fabrication approach and home-workshop capabilities reviewed.
- [x] Decided to move from BeckerCAD 14 to FreeCAD for mechanical CAD, and to use KiCad for PCB design.
- [x] FreeCAD 26.3 configured with English, metric units and CAD navigation.
- [x] Created a Part Design Body and an L-section sketch on the YZ plane.
- [x] Constrained angle section to **20 × 20 × 3 mm**.
- [x] Padded the section **350 mm** and saved the native FreeCAD file.
- [x] Restored FreeCAD Properties panel by expanding the divider beneath the Model tree.
- [x] Created `Sketch001` attached to `Origin.XY_Plane`, with attachment offsets confirmed at **0 mm** and rotation **0°**.
- [x] Drew a nominal closed triangular mitre profile with points **(0,0), (20,0)/(0,20) as applicable to orientation, and (20,20)**; **verify actual geometry in FreeCAD before using it**. The recorded diagonal is **28.284 mm at 45°** and a 20 mm vertical dimension was visible.
- [x] Exited Sketcher to Part Design. The last screenshot showed `Pad` and `Sketch001` in the Body tree.

## 6. Current exact handover point
**FreeCAD state at last screenshot:** Part Design workbench; file `G27-BASE-001_Angle_Frame`; Body contains `Origin`, `Pad`, `Sketch001`. A long, uncut steel angle is visible in Top view. `Sketch001` contains the intended triangle, but no Pocket has been created or accepted.

**Next technical objective:** Confirm that the triangular sketch represents the *waste* at the left-hand mitre and that the cutting plane passes through both horizontal and upright legs. A physical saw cut mitres both legs in one plane. Do not assume a pocket depth/direction without inspecting a preview from an isometric view. If the XY sketch or Pocket cannot produce the correct single planar mitre, reconsider the cutting-plane setup rather than repeatedly editing arbitrary lines.

**Immediate next action:** Open `Sketch001` or inspect it in an appropriate view and verify the closed triangle and its placement relative to the **actual solid**, then restore `Pad` visibility if hidden. Only after that, preview a Pocket with a depth/direction sufficient to cross the whole section; check both legs and preserve the intended outside tip. **Do not accept a cut until the preview is correct.**

## 7. Open design decisions / risks
- [ ] Verify whether 350 × 280 mm refers to the outer frame or outer enclosure skin.
- [ ] Verify the first member's outside-tip length after mitring.
- [ ] Produce the first valid 45° mitre through both angle legs.
- [ ] Mirror/construct the second mitre and check handedness.
- [ ] Calculate and model the remaining three frame members.
- [ ] Model and check the X-brace, weld clearance and base plate seating.
- [ ] Develop enclosure wall, removable top, panel fasteners and service access.
- [ ] Plan PCB envelopes, power supply, RF shielding, connectors, cooling and wiring in KiCad.
- [ ] Produce fabrication drawings, cutting list, bill of materials and inspection record.

## 8. Workshop resources and constraints
User is an experienced welder/fabricator working at home. Available equipment includes hand tools, soldering iron, electric/cordless drills, small pillar drill, grinder, blade saw, small 240 V gasless MIG welder, and bench folder for sheet up to about **1.2 mm**, bending approximately **0–120°**. No 3D printer. Confirm material availability and tolerances before fabrication.

## 9. Session log
| Date | Stage | Result | Next action |
|---|---|---|---|
| 28–30 Dec 2026 | Concept, frame planning, BeckerCAD | Design direction and frame approach established; BeckerCAD proved cumbersome | Move to FreeCAD and KiCad |
| 31 Dec 2026 | FreeCAD base angle | 20 × 20 × 3 mm section, 350 mm Pad, XY triangular sketch prepared; **mitre not cut** | Verify triangle/plane and preview first mitre |

## 10. Update template (copy after each session)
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
1. Label every specification **Chosen**, **Provisional**, **Superseded**, or **Open**.
2. Do not overwrite historical decisions silently; record the change and reason.
3. Save the native FreeCAD file after successful features and before risky operations.
4. Keep one small, verifiable CAD instruction per interaction; use the exact interface labels shown in screenshots.
5. Update this register at the end of each session and commit it with the CAD work to GitHub when appropriate.
6. Do not describe a sketch as a completed mitre until the 3D cut is previewed and verified.
