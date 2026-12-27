# README

Source: `README.docx`

## Extracted Text

# Offline Flyback SMPS (Custom Transformer)

Bench-validated offline flyback switch-mode power supply using a **custom hand-wound RM10/I transformer** and a **Power Integrations TinySwitch (TNY285)** controller.

Designed and built from first principles, with emphasis on **correct magnetics design, drain-stress control, and measurement-verified operation** on the dead-bug prototype.

The deadbug prototype was used for unrestricted probing and bring-up. The design includes a **four-layer PCB** (fabricated; assembly and bring-up in progress) for the cleaned-up power-stage implementation, with the transformer and PCB treated as prototype hardware rather than a certified production supply.

Input

- 120 VAC → ~170 VDC bulk

Output (bench prototype)

- 10 Ohm load step: **approximately 4.94 V output and approximately 494 mA calculated load current**. An additional 5.6 Ohm characterization captured approximately 882 mA calculated load current. The final load configuration was 5.6 Ohm in parallel with 10 Ohm (about 3.59 Ohm), approximately 1.36 A calculated from an output voltage of about 4.89 V that was written down on the bench but not photographed.

- Output voltage: **~4.94 V**


Transformer (measured, assembled; characterized with a DE-5000 LCR meter)

- Saturation: **16% of Bmax at 5W**, estimated 48W limit

- Lm: **2.476 mH** (design value 2.557 mH +/-10%; 3.2% low)

- Ls: **26.64 µH**

- Laux: **26.77 µH**

- Turns ratio (Np/Ns): **~9.64**

- Leakage inductance: **~53 µH**

- Coupling factor: **~0.989**

- Hi-pot: **~1.5 kVAC and ~2.0 kVAC, each for 60 s**, documented as pre-compliance dielectric-strength evidence against the applicable insulation requirements; not certification
- Insulation testing: winding and insulation construction reviewed, with insulation testing performed at 600 V and 1 kV, as part of the transformer pre-compliance evidence record

Drain–source stress

- Drain Vp-p: **~298–308 V**

- Ringing amplitude: **~98 Vp-p**

- Ringing frequency: **~339–392 kHz**

- Peak drain voltage: **344 V (max)**

Status

- Dead-bug bench validation complete

- Four-layer PCB fabricated; assembly and bring-up in progress

The transformer and four-layer PCB design establish a prototype platform for further controlled validation, design review, and potential productization. Production release, certification, and regulatory approval remain separate activities.
