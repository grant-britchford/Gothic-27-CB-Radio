<!-- Gothic-27 controlled document; revision 0.1 draft -->

# MECHANICAL DESIGN & DRAWING REGISTER

**Gothic-27 | Custom CB Radio Enclosure**

Document ID: G27-CAD-001  |  Revision: 0.1  |  Status: DRAFT  |  Date: 28 December 2026

Project owner: Grant Britchford  |  Approval: Pending

## 1. Purpose

Establish the controlled drawing list, CAD deliverables, drafting conventions and mechanical design review gates for the Gothic-27 enclosure. This is a planning register: no geometry, dimensions or material selections have yet been approved.

## 2. Mechanical scope

- Outer enclosure: base, lid/cover and removable service panels as required.

- Front panel: controls, indicators, labels and Gothic styling features.

- Internal architecture: mounting points, supports, circuit board locations and cable routing.

- Interfaces: microphone, antenna, power and other connectors, subject to electrical architecture.

- Fabrication: flat patterns, bends, drilling/cut-outs, finishing and assembly sequence.

## 3. Drawing register (proposed)

| Drawing ID | Description | Type | Status |
| --- | --- | --- | --- |
| G27-DRW-001 | General arrangement | Assembly | Not started |
| G27-DRW-002 | Enclosure base / folded body | Part | Not started |
| G27-DRW-003 | Top cover / access panel | Part | Not started |
| G27-DRW-004 | Front panel and cut-out layout | Part | Not started |
| G27-DRW-005 | Rear panel and connector layout | Part | Not started |
| G27-DRW-006 | Internal chassis and mounting brackets | Assembly / parts | Not started |
| G27-DRW-007 | Exploded assembly and fasteners | Assembly | Not started |
| G27-DRW-008 | Fabrication flat patterns | Manufacturing | Not started |
| G27-DRW-009 | Final as-built arrangement | Release | Not started |

Drawing identifiers are reserved, not evidence that a drawing exists. Individual sheets will receive their own revision and approval history.

## 4. CAD and drafting standards (project conventions)

- Working units: millimetres (mm). Use one declared drawing scale per sheet; never infer manufacturing dimensions from printed scale.

- Views: orthographic views plus isometric view where helpful; section and detail views for hidden interfaces.

- Dimensions: specify functional sizes and locations explicitly; do not dimension solely from pictorial views.

- Tolerances: define only after manufacturing method and fit requirements are known.

- Title block: project, drawing ID, part name, material (if known), units, scale, sheet, revision, date and status.

- Source files: retain native editable CAD plus a neutral exchange file where supported; issue PDF prints for approved revisions.

- Revision control: drafts 0.x; first approved issue 1.0; never silently replace an issued drawing.

## 5. Preliminary mechanical requirements

- Enclosure shall be serviceable without destructive disassembly.

- Provide clearance and secure retention for all electrical assemblies and connectors.

- Account for ventilation and heat sources once the electrical design is established.

- Avoid sharp exposed edges and provide safe cable protection at sheet-metal penetrations.

- Design for the available small bench hand folder, drill, grinder and workshop tooling where practicable.

- Treat Gothic ornamentation as a removable or non-obstructive feature until ergonomic and clearance checks are complete.

## 6. Open parameters / design inputs

- Overall width × depth × height: TBD.

- Enclosure sheet material and thickness: TBD.

- Control quantity, position and cut-out sizes: TBD.

- PCB/component envelopes, connectors and internal mounting pattern: TBD.

- Bend radii, allowances, fastener selection and finish: TBD.

- CAD authoring tool and exchange formats: TBD (BeckerCAD 14 3D is an available learning context, not yet a confirmed project choice).

## 7. Mechanical design workflow and release gates

- M1: Approve requirements, reference dimensions and electrical interface envelopes.

- M2: Create concept sketches and select enclosure configuration.

- M3: Model parts and assembly; complete interference and serviceability review.

- M4: Produce dimensioned drawings and flat patterns; review bend feasibility and safety.

- M5: Approve prototype drawings before cutting or drilling.

- M6: Record fabrication deviations and publish as-built revisions after inspection.

## 8. Drawing review checklist

☐ Drawing ID, title, revision, status and units present

☐ Views sufficient to manufacture and inspect part

☐ Dimensions and datum references complete

☐ Material, thickness, finish and tolerances specified or explicitly TBD

☐ Holes, cut-outs, bends and clearances checked

☐ Interfaces reconciled with electronics register

☐ Review result, reviewer and date recorded

## 9. Dependencies and linked records

G27-REQ-001: Project Requirements Specification; G27-EL-001: Electronics Architecture Register; G27-BOM-001: Parts and Tools Register; G27-FAB-001: Fabrication Log; G27-DEC-001: Decision Log.

## 10. Revision history

0.1 | 28 December 2026 | Initial drawing register and mechanical design controls | Draft

