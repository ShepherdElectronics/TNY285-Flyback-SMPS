# 5 V Offline Flyback SMPS (TNY285)

Bench-validated 5 V offline flyback switch-mode power supply using a custom hand-wound RM10/I transformer and a Power Integrations TNY285 TinySwitch controller. The transformer is documented as a prototype component, and the hardware package includes the four-layer PCB design (board fabricated; assembly and bring-up in progress). The scope-captured result is approximately 4.94 V at the output, with about 494 mA calculated at a 10 ohm load and about 882 mA calculated at 5.6 ohm. The final load configuration, 5.6 ohm in parallel with 10 ohm, was recorded by hand at about 4.89 V, about 1.36 A calculated.

The transformer was custom programmatically calculated and designed with internally developed software. The detailed design inputs, construction recipe, and calculation tools are retained privately; this public repository presents the resulting system and bench validation at a portfolio-safe level.

This repository is organized for GitHub viewing: CSVs, Markdown, PDFs, and JPG images are first-class. Original scope captures, photo originals, and build guides are preserved under `archive/`.

## Bench Validation Images

### Dead-bug Prototype

![Dead-bug flyback prototype](validation/deadbug-images/deadbug_annotated.jpg)

### Output Waveform

![Output waveform under load](validation/output-waveforms/output_4p94v_5p6ohm_load.jpg)

### Drain Waveform

![Drain waveform](validation/drain-waveforms/drain_stress_waveform.jpg)

## Project Highlights

- Designed and hand-wound a prototype RM10/I flyback transformer
- Characterized the transformer with a DE-5000 LCR meter (inductance, leakage inductance, and winding resistance)
- Designed and fabricated a four-layer power-stage PCB; assembly and bring-up in progress
- Custom transformer calculated and designed programmatically with internally developed software
- Built and debugged offline flyback prototype from first principles
- Hi-potential tested at approximately 1.5 kVAC and 2.0 kVAC / 60 s, and insulation tested at 600 V and 1 kV, documented as pre-compliance evidence against the applicable insulation and dielectric-strength requirements; this is not certification
- 10 ohm load step: approximately 4.94 V output across a 10 ohm load with approximately 494 mA calculated load current.
- Additional characterization at 5.6 ohm captured approximately 882 mA calculated load current; this is not a sustained or validated 1 A operating claim.
- Final load configuration: 5.6 ohm in parallel with 10 ohm (about 3.59 ohm), using the two 5 W resistors; output voltage recorded by hand at about 4.89 V; approximately 1.36 A calculated load current from 4.89 V / 3.59 ohm; this is a calculated value, not a sustained or validated operating claim.
- Measured output behavior and drain stress under bench load
- Captured drain waveform behavior and output waveform behavior
- Preserved the original scope captures and curated technical source assets
- Added isolation transformer and Middlebrook injector as first-class tools

## Electrical Summary

| Item | Value |
|---|---:|
| Input | 120 VAC nominal |
| Bulk bus | about 170 VDC |
| Controller | Power Integrations TNY285PG |
| Transformer | Prototype custom hand-wound RM10/I |
| PCB | Four-layer power-stage PCB designed and fabricated; assembly and bring-up in progress |
| 10 ohm load step | 10 ohm |
| Bench output at 10 ohm | about 4.94 V |
| Calculated load current at 10 ohm | about 494 mA from measured 4.94 V / 10 ohm |
| Additional characterization | 5.6 ohm; about 882 mA calculated |
| Final load configuration | 5.6 ohm in parallel with 10 ohm (about 3.59 ohm); about 4.89 V recorded by hand (not photographed); about 1.36 A calculated |
| Stepped load sequence | 47 ohm -> 10 ohm -> 5.6 ohm -> 5.6 ohm in parallel with 10 ohm (about 3.59 ohm); approximately 105 mA -> 494 mA -> 882 mA at 4.94 V, then about 1.36 A at about 4.89 V |
| Peak drain voltage observed | about 344 V max |
| Insulation / dielectric testing | Transformer insulation review, insulation testing at 600 V and 1 kV, and approximately 1.5 kVAC and 2.0 kVAC / 60 s HiPot pre-compliance evidence; not certification |

## Measured versus calculated

The approximately 4.94 V value is the measured scope result. Each load current is calculated from V/R. The 10 ohm condition is a load step at approximately 494 mA calculated current. The 5.6 ohm condition is additional load characterization at approximately 882 mA calculated current, not a claim of certified, sustained, or validated 1 A operation. The final load configuration was the 5.6 ohm and 10 ohm 5 W resistors in parallel (about 3.59 ohm), approximately 1.36 A calculated from an output voltage of about 4.89 V that was written down on the bench but not photographed, and likewise not a claim of certified, sustained, or validated operation.

## Viewable Asset Indexes

- [CSV file index](docs/csv_exports_index.md)
- [Image index](docs/image_index.md)
- [Full file index](docs/full_file_index.md)
- [Digi-Key load evidence](docs/purchase-evidence/digikey_load_resistors.md)

## Repository Structure

- `hardware/` - schematic, BOM CSVs, PCB images, and system hardware files
- `validation/` - dead-bug photos, output captures, drain waveforms, and measurement CSVs
- `tools/` - isolation transformer, Middlebrook injector, and supporting scripts
- `docs/` - notes, purchase evidence, and indexes
- `archive/` - original scope captures, photo originals (HEIC), and original build guides

## Spreadsheet Format

Public folders use CSV files as the spreadsheet format because CSVs are browser-viewable, searchable, diffable, and lightweight on GitHub. Public spreadsheets are exported as CSV for browser viewing.

## Safety Notice

This project involves offline mains voltage and isolated switch-mode power supply design. The files are provided for portfolio and educational documentation only. Mains-powered circuits can be lethal. Use proper isolation, fusing, grounding, probing technique, and supervision where appropriate.
