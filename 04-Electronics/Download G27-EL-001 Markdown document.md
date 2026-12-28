<!-- Gothic-27 controlled document | Draft revision 0.1 -->

# ELECTRICAL & ELECTRONICS ARCHITECTURE REGISTER

**Gothic-27 | Custom CB Radio**

Document ID: G27-EL-001  |  Revision: 0.1  |  Status: DRAFT  |  28 December 2026

Project owner: Grant Britchford  |  Approval: Pending

## 1. Purpose and status

Define the proposed electrical subsystems, interfaces, schematic deliverables, design constraints and safety gates. This register is a planning document only. No transmitter circuit, voltage rating, power level, channel plan or compliance status has been approved.

## 2. Proposed system architecture

- Power input and protection: safe low-voltage source, switching and protective devices, all TBD.

- Radio receiver: antenna input, RF reception and demodulation functions, architecture TBD.

- Radio transmitter: modulation, frequency control and RF output, subject to legal/compliance review before implementation.

- Audio: microphone input, audio processing, receive audio amplifier and speaker/headset interfaces, TBD.

- User interface: channel/mode selection, volume, squelch, indicators and optional display, TBD.

- Interconnection: harnesses, connectors, grounding, shielding and mechanical interfaces, TBD.

## 3. Subsystem and schematic register

| Reference | Deliverable | Status |
| --- | --- | --- |
| G27-SCH-001 | System block diagram | Not started |
| G27-SCH-002 | Power input, protection and distribution | Not started |
| G27-SCH-003 | Receiver functional schematic | Not started |
| G27-SCH-004 | Transmitter functional schematic | Hold: compliance review |
| G27-SCH-005 | Microphone and audio signal chain | Not started |
| G27-SCH-006 | Controls, display and indicators | Not started |
| G27-SCH-007 | Wiring harness and connector schedule | Not started |
| G27-SCH-008 | Grounding, shielding and chassis interfaces | Not started |
| G27-SCH-009 | Final as-built electrical schematic | Not started |

These references reserve document numbers. They do not indicate that circuits have been designed or validated.

## 4. Electrical requirements and design inputs

- Input supply voltage, current budget and connector: TBD.

- Component and circuit protection requirements: to be derived from the chosen supply and architecture.

- Receive/transmit modes, frequencies, power limits and conformity pathway: to be verified against current UK rules.

- Audio output, microphone type, speaker impedance and display requirements: TBD.

- Harness routing, cable sizes, connector pinouts and grounding strategy: TBD.

- Test equipment, measuring range and calibration status: to be documented before testing.

## 5. Electrical and RF safety hold points

- E1: No experimental circuitry connected directly to mains power. Establish a suitable isolated low-voltage bench supply and protective arrangements first.

- E2: Review polarity, overcurrent protection, insulation, strain relief and exposed conductive parts before first energisation.

- E3: No on-air RF transmission until UK regulatory and equipment conformity requirements have been confirmed and documented.

- E4: Develop an appropriate non-radiating bench test method and equipment plan before evaluating RF circuitry.

- E5: Record deviations and failures; do not treat a successful power-on as evidence of electrical or RF compliance.

## 6. Design and verification workflow

- Approve functional requirements and system boundaries.

- Select candidate architecture and document component interfaces.

- Create block diagram, power budget and preliminary schematics.

- Review safety, buildability, mechanical fit and regulatory constraints.

- Approve controlled bench test plans before powering experimental assemblies.

- Record measured results and update as-built electrical documentation.

## 7. Dependencies

G27-REQ-001 Project Requirements; G27-CAD-001 Mechanical Design and Drawing Register; G27-BOM-001 Parts and Tools; G27-TST-001 Test Log; G27-RSK-001 Risk Register; G27-DEC-001 Decision Log.

## 8. Outstanding decisions

- Confirm radio architecture and scope of custom electronics.

- Determine compliant RF approach before transmitter design.

- Select safe bench power supply and essential test instruments.

- Determine user controls, audio interfaces and enclosure connector locations.

- Select schematic capture software and file formats.

## 9. Regulatory reference

Ofcom states that licence-exempt UK CB operation is conditional on applicable technical requirements. Refer to Ofcom Citizens Band guidance and UK Interface Requirements IR 2027 and IR 2027.2. This draft makes no claim that a home-built transmitter may be used on air.

https://www.ofcom.org.uk/siteassets/resources/documents/spectrum/spectrum-enforcement/citizens-band.pdf

## 10. Revision history

0.1 | 28 December 2026 | Initial electrical architecture and schematic register | Draft

