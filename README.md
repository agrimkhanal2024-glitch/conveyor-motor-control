# Conveyor Motor Control

I used **AutoCAD Electrical** to draft the power and control schematic for a three-phase conveyor motor and lay out the operator station and control cabinet. Seven device tags connect the two drawings.

**[View both drawings (PDF)](drawings/conveyor-motor-control.pdf)** · [101 — Schematic (DXF)](cad/101-motor-schematic.dxf) · [102 — Panel layout (DXF)](cad/102-panel-layout.dxf)

## From the schematic to the operator station

On line 120, the **Start** pushbutton `PB120` appears before **Stop** `PB120A`. On the operator station, Stop is on the left and Start is in the middle. The tags identify the same devices in both views. The green running light `LT121` appears on the right.

![Start and stop circuit with starter coil M120 and running light LT121 above the matching operator station layout.](images/control-detail.png)

## Motor power and PLC input

Each phase passes through a 5 A fuse. The three conductors continue through cable `CBL108`, connector `PL108` and disconnect `DISC108` to motor `MTR109`.

![Motor branch with three fuses, numbered wires, cable conductors, disconnect and motor. The separate contact below has wire references 126 and 126A.](images/motor-detail.png)

The wire numbers also link two parts of the schematic. Follow `126` from breaker `CB126` on line 126 to the contact on line 112. The other side, `126A`, returns to the 1771-ID input module on line 126, where `I:0101/00` is labeled **Conveyor motor start**.

## Device locations

| Location on drawing 102 | Tags from drawing 101, left to right |
| --- | --- |
| Operator station | `PB120A` Stop · `PB120` Start · `LT121` Running light |
| Control cabinet | `CB100` Main breaker · `CB126` 15 A breaker · `PLC126` Input module · `M120` Motor starter |

This drafting study covers the electrical drawings and component layout. The DXF files are editable exports. PLC programming, hardware testing and commissioning are outside the scope of this drawing set.
