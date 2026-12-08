# Generic EMT Modeling of Data Center Load (DC-EMT v1)

**Authors:** Xingyu Zhao, Yingyi Tang, and Junbo Zhao  
**Affiliation:** Dartmouth College  
**PSCAD version:** 5.0.2  
**Last updated:** December 8, 2026  
**Contact:** [xingyu.zhao.th@dartmouth.edu](mailto:xingyu.zhao.th@dartmouth.edu)

## Overview

This project provides a modular electromagnetic transient (EMT) simulation model of data center loads supplied by a centralized uninterruptible power supply (UPS). It is intended for power system studies of control interactions among power electronic modules and dynamic interactions between the data center and the grid.

The PSCAD library, `DC_EMT_lib.pslx`, includes power electronic converters, IT load profiles, control blocks, grid components, and a mechanical load model. **New in v1:** A third example connects the data center to the New England 39-bus system. The two original examples cover standalone site dynamics and model fidelity.

## Workspace

Extract `DC-EMT_v1.zip` and open `DC-EMT_v1/DC_EMT_ws.pswx` in PSCAD 5.0.2. The workspace loads two libraries and three example projects.

| Workspace item | Purpose |
| --- | --- |
| `DC_EMT_lib.pslx` | Data center components, including the aggregate site model used in Case 3 |
| `ETRAN46.pslx` | E-TRAN library for the 39-bus network |
| `DC_EMT_demo.pscx` | Case 1. Standalone data center with average-value converter models |
| `DC_EMT_compare.pscx` | Case 2. Comparison of average, switching, and reduced-order models |
| `DC_EMT_Case39.pscx` | Case 3. Data center at Bus 18 of the New England 39-bus system |

## PSCAD Version and Required Settings

> [!IMPORTANT]
> In **Project Settings → Runtime → Network Solution Accuracy**, leave **Use ideal branches for resistances under** unchecked for all three example projects and any new project using these library modules.

For Case 3, keep `IEEE39bus_original_Modified5.dyr`, `ETRAN_GF46.lib`, and `ETRAN_G95.lib` in the extracted workspace folder. If PSCAD reports a missing E-TRAN library after you move the project, check **Resources** under `ETRAN` for both `.lib` files and under `DC_EMT_Case39` for `ETRAN_GF46.lib`. Each reference should point to the corresponding file in that folder.

Select the example project in the workspace, then build and run it.

## Component Library

![DC-EMT component library](dc_emt_component_library.png)

*Figure 1. Power electronic modules and supporting components in `DC_EMT_lib.pslx`.*

### Power Electronic Modules

| Module | Average model (AVM) | Switching model (SWM) | Reduced-order model (ROM) |
| --- | :---: | :---: | :---: |
| Rectifier | Yes | Yes | Yes |
| Inverter | Yes | Yes | Yes |
| Battery DC–DC converter | Yes | Yes | Yes |
| Power factor correction (PFC) converter | Yes | Yes | Yes |
| Buck converter | Yes | Yes | Yes |
| Variable frequency drive (VFD) | Yes | Yes | — |

- **AVM:** Represents average converter behavior while retaining circuit and control dynamics.
- **SWM:** Represents switching devices and PWM operation, including switching ripple.
- **ROM:** Simplifies fast dynamics while retaining the outer controls and energy-storage dynamics represented by each module.

Parameters retained in the ROM use the same values as in the corresponding SWM.

### Supporting Modules

- **IT load profiles:** Ramp, sinusoidal, and square-wave demand variations.
- **Control blocks:** PI controller, UPS supervisory control, and voltage ride-through (VRT) control.
- **Grid components:** Grid equivalent and voltage-dip profile.
- **Mechanical load:** Shaft-load model for motor-driven cooling loads.

## Control Methods

The following table summarizes the control objectives and structures. AVM and SWM retain the explicit current loops where used; ROM replaces these fast dynamics with ideal current tracking or an algebraic current response while retaining the represented outer controls.

| Module | Control method |
| --- | --- |
| Rectifier | **Grid-following (GFL) control.** A PLL tracks the grid angle. An outer DC-voltage PI generates the d-axis current reference, while the q-axis reference is zero. Inner dq current loops regulate the AC current. |
| UPS inverter | **Grid-forming (GFM) control at the UPS output.** Cascaded voltage and current loops establish the protected AC voltage using an internally generated angle. A slow phase-alignment loop aligns this angle with the upstream PLL to reduce phase mismatch during transfers involving the bypass. |
| Battery DC–DC converter | **Mode-dependent control.** Optional DC-voltage droop provides support during online operation. In battery mode, a voltage PI takes over regulation of the UPS DC link. A recovery ramp smooths the return to online operation. |
| PFC converter | **DC-voltage regulation and input-current shaping.** The voltage PI produces a conductance command. Multiplying it by the rectified input voltage generates the current reference, targeting near-unity power factor under sinusoidal supply conditions. |
| Buck converter | **Cascaded voltage and current control.** The voltage PI generates an inductor-current reference, and the current PI produces the duty command. A time-varying load resistance represents workload changes downstream of the regulated DC supply. |
| VFD | **Open-loop V/F control.** The drive sets the inverter frequency from the command and adjusts voltage magnitude according to a V/F profile. Rotor speed is not fed back for speed regulation, so the actual speed depends on motor slip and mechanical loading. |
| UPS supervisory and VRT controls | **Operating-mode selection.** Grid-voltage conditions and the ride-through logic determine mode commands; the UPS supervisor coordinates the rectifier, inverter, and bypass breakers. |

The VFD's V/F profile aims to maintain approximately constant motor flux in its constant-ratio operating region. For background, see Texas Instruments' [Scalar (V/f) Control of 3-Phase Induction Motors](https://www.ti.com/lit/an/sprabq8/sprabq8.pdf).

## Bandwidth-Based PI Tuning

The PI-regulated loops use a second-order target to relate response speed and damping to controller gains. Instead of selecting gains independently, specify a tuning frequency $f_{\mathrm{bw}}$ in hertz and a damping ratio $\zeta$.

For a first-order plant approximation and a parallel PI controller,

$$
G(s)=\frac{K}{as+b},\qquad C_{\mathrm{PI}}(s)=K_p+\frac{K_i}{s},
$$

where $a>0$ and $K>0$, negative unity feedback gives the characteristic polynomial

$$
a s^2+(b+K K_p)s+K K_i.
$$

Matching this to $a(s^2+2\zeta\omega_n s+\omega_n^2)$ gives

$$
\omega_n=2\pi f_{\mathrm{bw}},\qquad
K_p=\frac{2\zeta\omega_n a-b}{K},\qquad
K_i=\frac{a\omega_n^2}{K}.
$$

A higher tuning frequency gives faster target dynamics; the damping ratio sets the damping of the target poles. The coefficients $a$, $b$, and $K$ must represent the particular loop, including its per-unit scaling and operating point.

For example, a capacitor voltage loop with ideal inner current tracking has $a=C_{\mathrm{pu}}/\omega_b$, $b=0$, and $K=1$, when the controller commands capacitor-side current and load current is treated as a disturbance. With physical time in seconds and $\omega_b=2\pi f_{\mathrm{base}}$,

$$
K_p=\frac{2\zeta\omega_n C_{\mathrm{pu}}}{\omega_b},\qquad
K_i=\frac{\omega_n^2 C_{\mathrm{pu}}}{\omega_b}.
$$

Tune inner current loops first, then choose slower outer voltage loops so that the fast-current-loop approximation is reasonable. Verify the resulting response with the connected converter chain, including filters, switching delays, and limits.

**Interpretation of bandwidth:** The parameter labeled “bandwidth” sets the target natural frequency through $\omega_n=2\pi f_{\mathrm{bw}}$. It is not generally equal to the measured closed-loop −3 dB bandwidth: the PI zero and additional dynamics also affect the response. ROM uses the same tuning values as SWM for every retained controller; tuning inputs for removed loops are omitted.

## Example Cases

### Case 1: Complete Data Center Model (`DC_EMT_demo`)

This case demonstrates how to use the modules in `DC_EMT_lib.pslx` to build a complete data center model for power system dynamic studies. It uses average converter models and includes disturbances on both the grid and workload sides.

![Example data center load model](dc_emt_data_center_example.png)

*Figure 2. Example data center model with UPS-supplied IT loads, VFD-driven cooling loads, and static lighting loads.*

The simulation sequence is as follows:

1. **Initialization (t = 0–5 s):** The IT load is initialized to 0.6 pu. The cooling load, represented by an induction motor, accelerates toward steady operation under the commanded V/F profile.

2. **Grid-side disturbance (t = 5 s):** A voltage dip is applied at 5 s. In the result shown below, the voltage begins to recover at approximately 6 s. This event illustrates the responses of the data center components, particularly the UPS, to the voltage dip and recovery according to the implemented voltage ride-through logic.

3. **Workload-side disturbance (t = 12 s onward):** A periodic square-wave variation is applied to the IT workload to represent power demand fluctuations associated with AI training tasks.

#### Example Results

![Case 1 simulation results](dc_emt_case1_results.png)

*Figure 3. Case 1 responses: active and reactive power at the PCC, UPS input, cooling loads, and static loads, together with RMS supply voltage and UPS operating mode.*

The UPS input active power falls close to zero during battery operation and ramps back up after the return to online operation. The subsequent workload changes appear in both the UPS input power and the total power at the PCC. The bottom panel shows the supply voltage and the UPS mode (0: online; 1: battery).

### Case 2: Model Fidelity Comparison (`DC_EMT_compare`)

This case compares the responses of the power electronic modules in `DC_EMT_lib.pslx` at different modeling fidelity levels.

![Case 2 model fidelity comparison setup](dc_emt_case2_model.png)

*Figure 4. Case 2 configuration comparing AVM, SWM, and ROM representations of IT loads and AVM and SWM representations of cooling loads.*

#### IT Loads

The average, switching, and reduced-order models are compared under the following simulation sequence:

1. **Initialization (t = 0–2 s):** The IT load is initialized to 0.6 pu.

2. **Grid-side disturbance (t = 2 s):** A voltage dip is applied at 2 s, and the voltage begins to recover at 2.5 s.

3. **Workload-side disturbance (t = 6 s onward):** A periodic square-wave variation is applied to the IT workload to represent power demand fluctuations associated with AI training tasks.

These disturbances allow the three model variants to be compared under both grid-side and workload-side changes.

#### Cooling Loads

The cooling-load model is initialized during the first 5 s. At 5 s, the voltage-dip profile used for the IT-load comparison is applied to the cooling-load supply. This test compares the responses of the average and switching models to a grid-side disturbance.

#### Example Results

![Case 2 simulation results](dc_emt_case2_results.png)

*Figure 5. Case 2 responses. The upper three panels compare supply voltage and UPS input active and reactive power for SWM (green), AVM (blue), and ROM (red). The lower three panels compare supply voltage and cooling-load active and reactive power for SWM (green) and AVM (blue).*

The IT-load models follow similar UPS input power trajectories in this example, with differences during transients and in steady operation. The cooling-load comparison also shows differences in ripple and power levels between AVM and SWM.

Together, these comparisons illustrate how modeling fidelity affects simulated dynamic responses and support model selection for different study objectives.

### Case 3: New England 39-Bus Integration (`DC_EMT_Case39`)

The data center connects at **Bus 18** of the New England 39-bus system. Pacific Northwest National Laboratory (PNNL) converted the network model to PSCAD using E-TRAN. [PNNL 39-bus model repository](https://github.com/pnnltestsystem/Enhanced-IEEE-39-Bus-System-with-Inverter-based-Resources-on-Multi-Time-Scale-Platforms)

For large-system studies, the site is packaged as a single PSCAD component, `Agg_Data_Center_Load`, in `DC_EMT_lib.pslx`. Open this component to inspect the average-value converter models for the UPS, IT power supplies, and cooling drive, together with the static lighting load. The specified active power setpoint is 200 MW at `pload = 1.0 pu`, and the reactive power setpoint is fixed at 30 MVAr.

The default simulation runs for 30 s.

| Time | Event |
| --- | --- |
| 0–10 s | The IT load starts at 0.1 pu and ramps to 0.8 pu beginning at 2 s. The cooling induction motor accelerates under the VFD's open-loop V/f control. |
| 10.0–10.1 s | A three-phase-to-ground fault at **Bus 16** produces a voltage dip at the data center. Observe the Bus 18 voltage, UPS operating mode, and UPS input power during the fault and after clearing. |
| 20–30 s | A 0.5 Hz square-wave variation in IT demand represents a periodic AI training workload. Compare the UPS input power with the active power at the point of common coupling (PCC) to see how the workload variation reaches the grid. |

## Citation

If you use this model in your research, please cite the following paper:

> X. Zhao, Y. Tang, and J. Zhao, “Open-Source Multi-Fidelity EMT Modeling of Data Center Loads for Power System Studies,” arXiv:2611.10179, 2026. Available: https://arxiv.org/abs/2611.10179.

### BibTeX

```bibtex
@misc{zhao2026dcemt,
  author        = {Zhao, Xingyu and Tang, Yingyi and Zhao, Junbo},
  title         = {Open-Source Multi-Fidelity {EMT} Modeling of Data Center Loads for Power System Studies},
  year          = {2026},
  eprint        = {2611.10179},
  archivePrefix = {arXiv},
  primaryClass  = {eess.SY},
  doi           = {10.48550/arXiv.2611.10179},
  url           = {https://arxiv.org/abs/2611.10179}
}
```

## Contact

For questions about the model, please contact Xingyu Zhao at [xingyu.zhao.th@dartmouth.edu](mailto:xingyu.zhao.th@dartmouth.edu).
