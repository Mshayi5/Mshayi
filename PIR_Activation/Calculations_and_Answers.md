# Calculations and Worksheet Answers — PIR Activation System

Assumptions:
- Supply VCC = 9.0 V
- Vbe ≈ 0.7 V when transistor is on
- VCE(sat) ≈ 0.2 V when transistor saturated
- LED forward voltage Vf = 2.0 V (typical red/green)
- Base resistor Rb = 1.2 kΩ
- LED series resistor Rled = 470 Ω (recommended)

1) Base current (Ib) when PIR OUT = 9 V:
Ib = (Vout - Vbe) / Rb = (9.0 - 0.7) / 1200 = 8.3 / 1200 ≈ 6.92 mA

2) LED current (I_LED) with Rled = 470 Ω:
I_LED = (VCC - Vf - VCE(sat)) / Rled = (9.0 - 2.0 - 0.2) / 470 ≈ 6.8 / 470 ≈ 14.5 mA

(If using 220 Ω as the worksheet picture suggests: I_LED ≈ 6.8 / 220 ≈ 30.9 mA — which is high; 470 Ω is safer.)

3) Collector current estimate (Ic):
- Assume buzzer current I_buzzer ≈ 30 mA (check buzzer spec). Total Ic ≈ I_buzzer + I_LED ≈ 30 + 14.5 ≈ 44.5 mA.

4) Forced beta in saturation (Ic / Ib):
β_forced ≈ 44.5 mA / 6.92 mA ≈ 6.4 (acceptable for saturation)

5) Voltage readings to record (use a multimeter, measure DC values relative to ground):
- PIR OUT (no motion): ≈ 0 V
- PIR OUT (motion): module-dependent; could be near VCC (9 V) or 3.3–5 V depending on module — measure and record. 
- Base (when triggered): ≈ 0.6–0.8 V
- Collector (when transistor ON/saturated): ≈ 0.1–0.3 V
- LED anode: +9.0 V; LED cathode (ON): ≈ 0.1–0.3 V

6) Short answers (for worksheet):
- Purpose of PIR: Detects motion (infrared) and outputs a digital HIGH on OUT when motion is detected.
- Purpose of 1.2 kΩ resistor: Limit base current to protect PIR output and control transistor base drive.
- Why transistor is used: Acts as a switch to allow higher load currents (buzzer/LED) to be driven using a small control signal from the PIR.
- Purpose of diode: Protect transistor from reverse/inductive spikes from the buzzer (if buzzer is inductive). If diode is in series it can serve as polarity protection.

7) Troubleshooting notes:
- If PIR output is lower than expected (e.g., only 3.3 V), the base current will be lower (Ib ≈ (3.3-0.7)/1.2k ≈ 2.17 mA) but transistor can still switch small loads; for larger loads you may reduce Rb to increase base drive (careful not to overload PIR output).
- If buzzer needs more current than transistor can safely supply, use a MOSFET or a transistor with higher current rating.
