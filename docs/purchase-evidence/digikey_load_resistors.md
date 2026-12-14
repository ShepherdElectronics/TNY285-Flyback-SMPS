# Digi-Key Load Resistor Evidence

The local Digi-Key shopping-cart records identify the purchased load options used during SMPS testing.

| Value | Manufacturer part | Digi-Key part | Rating | Use in this repository |
|---:|---|---|---|---|
| 47 ohm | TE Connectivity ROX5SSJ47R | A142768CT-ND | 5 W | First load step; also used in clamp |
| 10 ohm | Yageo SQP500JB-10R | 10W-5-ND | 5 W | Intermediate load step; also paralleled with the 5.6 ohm resistor for the final load configuration |
| 5.6 ohm | Yageo SQP500JB-5R6 | 5.6W-5-ND | 5 W | Scope-captured output load; also paralleled with the 10 ohm resistor for the final load configuration |
| 16.2 ohm | KOA Speer MF1/4DCT52R16R2F | 2019-MF1/4DCT52R16R2FCT-ND | 0.25 W | Purchased resistor candidate |

The stepped sequence was 47 ohm -> 10 ohm -> 5.6 ohm, followed by the final parallel configuration described below. At the measured 4.94 V scope result, the calculated currents for the first three steps were approximately 105 mA, 494 mA, and 882 mA respectively. The documented scope capture therefore uses the 5.6 ohm, 5 W resistor and represents approximately 0.882 A calculated load current and 4.36 W calculated load power. It does not claim certified or sustained 1 A operation.

The load resistors were the last parts changed during development. The final load configuration used the two 5 W resistors in parallel so the dissipation was shared and they stayed cool: 5.6 ohm in parallel with 10 ohm = (5.6 x 10) / (5.6 + 10) = about 3.59 ohm. The output voltage on this configuration was written down on the bench at about 4.89 V but was not photographed. At that voltage, the calculated load current is approximately 1.36 A and the calculated load power approximately 6.66 W (about 4.27 W in the 5.6 ohm resistor and 2.39 W in the 10 ohm resistor, each within its 5 W rating). These values are calculated from V/R and are not a claim of certified, sustained, or validated operation.

The 47 ohm TE Connectivity ROX5SSJ47R (A142768CT-ND) is documented separately as the drain-clamp series resistor, not as the final output load.

