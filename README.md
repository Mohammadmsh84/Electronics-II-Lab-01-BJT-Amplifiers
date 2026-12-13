# Input resistance and gain in three BJT amplifiers

**Electronics II Laboratory · Experiment 01 · Sharif University of Technology**  
Mohammad Mahdi Shamsaei

A common-base stage and a common-emitter stage respond very differently to the same generator. The first loads the source with a few ohms, while the second presents several kilohms. The pre-lab also covers a complementary pair. The bench report covers circuits 1 and 2.

[Handout](docs/handout.pdf) · [Pre-lab](docs/prelab.pdf) · [Lab report](docs/report.pdf)

[Reproduction](#reproduction) · [Raw data](#simulation-data) · [Complete file index](FILES.md)

## Theory, simulation and measurement

| Circuit | Quantity | Hand estimate | Simulation cited in report | Bench estimate |
| :--- | :--- | ---: | ---: | ---: |
| 1 · Common base | Voltage gain (V/V) | +400 | +171.6¹ | ≈ +500 |
| | Input resistance | 2.5 Ω | 2.91 Ω¹ | ≈ 2.5 Ω |
| | Output resistance | 1 kΩ | 916 Ω | ≈ 1 kΩ |
| | Swing | 0.80 Vpp | Sweep only | ≈ 0.80 Vpp |
| 2 · Common emitter | Voltage gain (V/V) | −14.3 | −13.82 unloaded | −13 to −14 |
| | Input resistance | 3.58 kΩ | 3.61 kΩ | ≈ 3.6 kΩ |
| | Output resistance | 1.80 kΩ | 1.793 kΩ | ≈ 1.8 kΩ |
| | Swing | 2.28 Vpp | Sweep only | ≈ 1.24 Vpp |

¹ The first simulation interchanged emitter and collector. The 916 Ω output result used the corrected PLAB connection. Mixing these runs into a single fitted device model would give misleading results. The bench gain is sensitive to the small, noisy input trace.

## 1. Common-base PNP stage

| Handout · ±10 V stage | Breadboard and wiring |
| :--- | :--- |
| ![Handout · ±10 V stage](docs/figures/handout-76.png) | ![Breadboard and wiring](report/assets/photos/c1/circuit.jpg) |

The equal 5 kΩ resistors set the upper base near 5 V. With a 0.6 V junction drop, the 440 Ω resistor carries about 10 mA. At a thermal voltage of 25 mV, this gives a transconductance near 0.4 S. The emitter input sees roughly 1/gₘ and the collector load sets the voltage gain. A 1 kΩ external load in parallel with the 1 kΩ resistor would approximately halve the gain.

The collector operates close to 0 V. With 0.4 V available on the tighter side of the swing, a symmetric sine wave has about 0.8 Vpp available. A flat peak signals that this limit has been reached.

### Pre-lab tests

| DC circuit | Operating point |
| :--- | :--- |
| ![DC circuit](ltspice/c1/c1c1.png) | ![Operating point](ltspice/c1/c1s1.png) |

| Transient drive | Small-signal trace |
| :--- | :--- |
| ![Transient drive](ltspice/c1/c1c2.png) | ![Small-signal trace](ltspice/c1/c1s2.png) |

| Port-test circuit | Frequency response |
| :--- | :--- |
| ![Port-test circuit](ltspice/c1/c1c4.png) | ![Frequency response](ltspice/c1/c1s3.png) |

| Input-port trace | Output-port trace |
| :--- | :--- |
| ![Input-port trace](ltspice/c1/c1s41.png) | ![Output-port trace](ltspice/c1/c1s42.png) |

| Amplitude sweep circuit | Large-signal response |
| :--- | :--- |
| ![Amplitude sweep circuit](ltspice/c1/c1c5.png) | ![Large-signal response](ltspice/c1/c1s5.png) |

### Bench readings

The meter reads 4.15 V across 440 Ω. Dividing by 440 Ω gives approximately 9.43 mA. Convert each scope channel to volts using its own vertical scale before taking a ratio.

| Upper device · 5.06 V | Lower device · 6.58 V | Resistor drop · 4.15 V |
| :--- | :--- | :--- |
| ![Upper device · 5.06 V](report/assets/photos/c1/VCE4.jpg) | ![Lower device · 6.58 V](report/assets/photos/c1/VCE5.jpg) | ![Resistor drop · 4.15 V](report/assets/photos/c1/ic.jpg) |

| Input signal | Collector output |
| :--- | :--- |
| ![Input signal](report/assets/photos/c1/VIN.jpg) | ![Collector output](report/assets/photos/c1/Vout.jpg) |

| Gain and phase | Input divider | Output injection |
| :--- | :--- | :--- |
| ![Gain and phase](report/assets/photos/c1/Gain.jpg) | ![Input divider](report/assets/photos/c1/Rin.jpg) | ![Output injection](report/assets/photos/c1/ROUT.jpg) |

| Swing capture in circuit 1 folder | Reference circuit used in report |
| :--- | :--- |
| ![Swing capture in circuit 1 folder](report/assets/photos/c1/Swing.jpg) | ![Reference circuit used in report](report/assets/circuit1-original.png) |

## 2. Common-emitter stage with partial bypass

| Handout · 5.2 V amplifier | Bench circuit and probe placement |
| :--- | :--- |
| ![Handout · 5.2 V amplifier](docs/figures/handout-74.png) | ![Bench circuit and probe placement](report/assets/photos/c2/CIRCUIT.jpg) |

The divider sets the base near 2.6 V and the emitter near 2.0 V. Both emitter resistors establish the DC current. The bypass capacitor shunts the 1.9 kΩ section at midband, leaving 100 Ω of local feedback. With β ≈ 100 and rπ ≈ 2.5 kΩ, the unloaded gain is about −100 × 1800 / (2500 + 101 × 100) = −14.3. A connected 1.8 kΩ load changes the effective collector resistance to 900 Ω.

### Pre-lab tests

| First DC setup | First DC listing |
| :--- | :--- |
| ![First DC setup](ltspice/c1/c2c1.png) | ![First DC listing](ltspice/c1/c2s1.png) |

| Second DC setup | Second DC listing |
| :--- | :--- |
| ![Second DC setup](ltspice/c2/c2c1.png) | ![Second DC listing](ltspice/c2/c2s1.png) |

| Transient circuit | Time response |
| :--- | :--- |
| ![Transient circuit](ltspice/c2/c2c2.png) | ![Time response](ltspice/c2/c2s2.png) |

| AC circuit | Gain versus frequency |
| :--- | :--- |
| ![AC circuit](ltspice/c2/c2c3.png) | ![Gain versus frequency](ltspice/c2/c2s3.png) |

| Impedance test | Input impedance |
| :--- | :--- |
| ![Impedance test](ltspice/c2/c2c4.png) | ![Input impedance](ltspice/c2/c2s41.png) |

| Output impedance | Swing sweep setup |
| :--- | :--- |
| ![Output impedance](ltspice/c2/c2s42.png) | ![Swing sweep setup](ltspice/c2/c2c5.png) |

![Output family at increasing input amplitudes](ltspice/c2/c2s5.png)

*Output family at increasing input amplitudes*

### Bench readings

The measured collector drop of 1.742 V implies 0.968 mA through 1.8 kΩ. The measured collector–emitter voltage is 1.559 V. The output inverts, and the practical swing falls below the simple headroom estimate.

| Collector resistor drop | Collector–emitter voltage | Inverting voltage gain |
| :--- | :--- | :--- |
| ![Collector resistor drop](report/assets/photos/c2/IC.jpg) | ![Collector–emitter voltage](report/assets/photos/c2/VCE.jpg) | ![Inverting voltage gain](report/assets/photos/c2/GAIN.jpg) |

| Input resistance | Output resistance | Swing capture in circuit 2 folder |
| :--- | :--- | :--- |
| ![Input resistance](report/assets/photos/c2/Rin.jpg) | ![Output resistance](report/assets/photos/c2/Rout.jpg) | ![Swing capture in circuit 2 folder](report/assets/photos/c2/SWING.jpg) |

The supplied swing files for circuits 1 and 2 contain the same photograph. The two numerical estimates above follow the report and cannot both be independently read from that shared frame.

<details>
<summary>Additional figures used in the written report</summary>

| Reference circuit | Unloaded AC test |
| :--- | :--- |
| ![Reference circuit](report/assets/circuit2-original.png) | ![Unloaded AC test](report/assets/simulation/c2/c2c3.png) |

| Unloaded gain | Swing sweep in the report |
| :--- | :--- |
| ![Unloaded gain](report/assets/simulation/c2/c2s3.png) | ![Swing sweep in the report](report/assets/simulation/c2/c2s5.png) |

</details>

## 3. Complementary PNP–NPN stage

![The 3 V stage uses a PNP input and an NPN emitter follower](docs/figures/handout-75.png)

*The 3 V stage uses a PNP input and an NPN emitter follower*

At 1 kHz, the generic model gives a gain magnitude of 3.2839 V/V with about −179.94° phase. This corresponds to an inverting gain of −3.28 V/V, or 10.33 dB in magnitude. Its source-side input impedance is about 1483.5 − j1.59 Ω. The custom-model output test gives 15.66 Ω. The pre-lab discusses the separate model assumptions on pages 21–26. The largest clipped trace spans roughly 1.1–1.2 Vpp and does not establish a clean swing limit.

| DC setup | Operating point |
| :--- | :--- |
| ![DC setup](ltspice/c3/c3c1.png) | ![Operating point](ltspice/c3/c3s1.png) |

| Sine-wave drive | Transient trace 1 |
| :--- | :--- |
| ![Sine-wave drive](ltspice/c3/c3c2.png) | ![Transient trace 1](ltspice/c3/c3s21.png) |

| Transient trace 2 | Small-signal sweep |
| :--- | :--- |
| ![Transient trace 2](ltspice/c3/c3s22.png) | ![Small-signal sweep](ltspice/c3/c3c3.png) |

| Gain versus frequency | Output test circuit |
| :--- | :--- |
| ![Gain versus frequency](ltspice/c3/c3s3.png) | ![Output test circuit](ltspice/c3/c3c4.png) |

| Input impedance | Output impedance |
| :--- | :--- |
| ![Input impedance](ltspice/c3/c3s41.png) | ![Output impedance](ltspice/c3/c3s42.png) |

![Large-signal curves and asymmetric limiting](ltspice/c3/c3s5.png)

*Large-signal curves and asymmetric limiting*

## Reproduction

Open [c1.asc](ltspice/c1/c1.asc), [c2.asc](ltspice/c2/c2.asc) or [c3.asc](ltspice/c3/c3.asc) in LTspice. [Draft1.asc](ltspice/c1/Draft1.asc) preserves the extra setup in the first folder. The saved directives represent individual runs. The gallery documents the source settings and test connections used between runs.

1. Check DC bias first. For gain, use the actual voltage at the amplifier port to account for source loading.
2. With a series test resistor, calculate input resistance as Rs × Vin / (Vs − Vin) when the two voltages are in phase. Use phasors if the divider is reactive.
3. For output resistance, retain DC bias, set the small-signal input to zero and inject a test signal at the output. Divide the resulting port voltage by the test current.
4. Increase sine amplitude until the first peak compresses. Quote peak or peak-to-peak values explicitly.

The [report source](report/Lab1-final.tex) uses XeLaTeX with local fonts. Run it twice from the report directory. The supplied pre-lab is available as a PDF.

## Simulation data

The [data directory](data) contains 7 files in lossless archives. From the repository root, use Python 3.9 or later.

```bash
python restore.py --check
python restore.py
```

The first command verifies the archives against the [SHA-256 manifest](data/extracted.sha256) in memory. The second restores the files beside their matching circuits or numerical results. It stops before overwriting a different local file. Open a restored `.raw` in LTspice and select a node or branch current. The companion `.op.raw` records the operating point.

The PDFs retain the Persian explanations. The galleries include the original captures and figures extracted from the documents. Publication copies omit student numbers and personal file paths. The lab handout credits Abolfazl Rajaiyan and Soheil Moradi.
