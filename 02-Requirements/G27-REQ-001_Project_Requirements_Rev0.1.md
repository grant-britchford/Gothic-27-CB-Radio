<!-- Gothic-27 controlled document; draft revision 0.1. Update revision history when editing. -->

# PROJECT REQUIREMENTS SPECIFICATION

**Gothic-27 | Custom CB Radio**

Document: G27-REQ-001    Revision: 0.1    Issue: DRAFT    Date: 28 December 2026

Project owner: Grant Britchford   |   Approval: Pending

## 1. Purpose and scope

This specification records the initial functional, aesthetic, mechanical, electrical, manufacturing and verification requirements for the Gothic-27 personal engineering project. It is a planning baseline, not a released construction specification. Unresolved parameters are explicitly identified as TBD (to be determined).

## 2. Design intent

The proposed product is a custom Gothic-inspired 27 MHz Citizens Band radio, with an individually fabricated enclosure and electronics designed or assembled from first principles where practical. The design shall prioritise safety, maintainability, traceable engineering decisions and a documented build process.

## 3. Requirement classification

P = proposed requirement requiring confirmation; H = mandatory project hold point before the indicated activity. Verification: I = inspection, D = document review, T = test, A = analysis.

## 4. Initial requirements register

| ID | Class | Requirement | Verify |
| --- | --- | --- | --- |
| G27-FUN-001 | P | Provide user-accessible radio controls; final channel/mode functions TBD. | D/T |
| G27-FUN-002 | P | Provide clear operating-state indication; display and indicators TBD. | I/T |
| G27-AES-001 | P | Use a distinctive Gothic-inspired appearance without obstructing controls or service access. | I |
| G27-MEC-001 | P | Develop a dimensioned CAD model and fabrication drawings before cutting material. | D |
| G27-MEC-002 | P | Enclosure shall permit secure component mounting and access for inspection and repair. | I |
| G27-MEC-003 | P | Material, thickness, finish, overall dimensions and tolerances TBD after concept review. | D |
| G27-ELC-001 | P | Document power architecture, protection, wiring and grounding before energising. | D/I |
| G27-ELC-002 | H | Do not connect experimental circuitry directly to mains; define safe isolated low-voltage bench supply and test method first. | D/I |
| G27-RF-001 | H | No on-air transmission until applicable UK equipment and spectrum requirements are verified and documented. | D |
| G27-RF-002 | P | Select operating modes, channel plan, RF architecture and compliance route after regulatory review. | D |
| G27-MFG-001 | P | Prefer fabrication methods compatible with the available home workshop where safe and practical. | D/I |
| G27-MFG-002 | P | Maintain a bill of materials and purchased/available tools list with costs and sources. | D |
| G27-VER-001 | P | Create inspection and bench-test records with objective acceptance criteria before testing. | D/T |
| G27-DOC-001 | P | Maintain versioned editable records, released print copies and photographic evidence. | D |

## 5. Design constraints and resources

Available workshop equipment reported: hand tools, soldering iron, electric/cordless drills, pillar drill, small gasless MIG welder, blade saw, grinder and small bench hand folder. No 3D printer is currently available. Additional electronic test equipment and sourced parts will be considered separately. No project deadline has been set.

## 6. Regulatory and safety gate

Ofcom states that UK CB radio is licence-exempt only where equipment is operated within applicable technical requirements; only equipment meeting specified requirements may be used. Relevant source documents include UK Interface Requirements IR 2027 and IR 2027.2. This document does not establish that a home-built transmitter is compliant or permitted for on-air operation. Confirm the current rules and equipment conformity route before any RF transmission. Conduct initial electronic development using non-radiating bench methods as appropriate.

## 7. Verification strategy

- Requirements review: approve measurable specifications and remove TBD items before detailed design release.

- Mechanical verification: compare CAD, fabrication drawings and completed enclosure; record fit and accessibility.

- Electrical verification: review power, insulation, protection and wiring before first energisation.

- RF verification: define lawful testing arrangements and objective measurements before any transmission.

- Release review: archive as-built drawings, final bill of materials, results and deviations.

## 8. Outstanding decisions

- Radio architecture and whether a compliant prebuilt RF module will be needed.

- Channel plan and modes; exact operating requirements.

- External dimensions, enclosure materials, thickness and finish.

- Front-panel controls, display and lighting.

- Power input and internal supply requirements.

- Budget and procurement priorities.

## 9. References

Ofcom, Citizens Band (CB) radio spectrum use: https://www.ofcom.org.uk/siteassets/resources/documents/spectrum/spectrum-enforcement/citizens-band.pdf

Ofcom, UK Interface Requirement 2027: https://www.ofcom.org.uk/siteassets/resources/documents/spectrum/interface-requirements/ir_2027.pdf

Ofcom, UK Interface Requirement 2027.2: https://www.ofcom.org.uk/siteassets/resources/documents/spectrum/interface-requirements/ir_2027.2.pdf

## 10. Revision history

0.1 | 28 December 2026 | Initial requirements baseline | Draft for owner review
