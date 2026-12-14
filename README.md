# Generic EMT Modeling of Data Center Load (DC-EMT v1)

**Latest update · December 8, 2026.** Version 1 adds `DC_EMT_Case39`, an example that connects the data center to the New England 39-bus system using the PSCAD network model that Pacific Northwest National Laboratory (PNNL) converted with E-TRAN. The new case packages the site as a single PSCAD component and shows how a grid fault and a periodic IT workload affect power at the grid connection.

> [!IMPORTANT]
> **New in v1 — required setup for Case 3**
>
> Extract `DC-EMT_v1.zip` and open `DC-EMT_v1/DC_EMT_ws.pswx` in PSCAD 5.0.2. Before building `DC_EMT_Case39`, verify all three items below.
>
> 1. **E-TRAN library resources.** In the workspace, expand **ETRAN → Resources** (library file `ETRAN46.pslx`). Both `ETRAN_GF46.lib` and `ETRAN_G95.lib` must be listed and point to the copies in the extracted folder. Add or relink either file if needed.
> 2. **Case 3 project resources.** Expand **DC_EMT_Case39 → Resources**. The project needs its own reference to `ETRAN_GF46.lib`. Verify that it points to the extracted copy, and add it here if it is missing.
> 3. **Dynamics data file.** Keep `IEEE39bus_original_Modified5.dyr` in the same folder as `DC_EMT_Case39.pscx`.
>
> 
> The default EMT simulation time step for `DC_EMT_Case39` is **5 µs**.

**Authors:** Xingyu Zhao, Yingyi Tang, and Junbo Zhao · Dartmouth College  
**PSCAD version:** 5.0.2

## Overview

DC-EMT is a modular electromagnetic transient (EMT) model for studying how data center loads interact with the grid. The site includes IT equipment supplied by a centralized uninterruptible power supply (UPS), motor-driven cooling, and static lighting. The component library supports studies of converter control interactions, UPS voltage ride-through, and the propagation of workload fluctuations to the point of common coupling (PCC).

## Workspace and Setup

| Workspace item | Purpose |
| --- | --- |
| `DC_EMT_ws.pswx` | Opens the two libraries and three example projects in one workspace |
| `DC_EMT_lib.pslx` | Contains the data center components and the aggregate site model |
| `ETRAN46.pslx` | Provides the E-TRAN components for the 39-bus network |
| `DC_EMT_demo.pscx` | Case 1. Standalone data center model |
| `DC_EMT_compare.pscx` | Case 2. Comparison of converter model fidelity |
| `DC_EMT_Case39.pscx` | Case 3. Integration with the New England 39-bus system |

**Required setting for all cases.** In **Project Settings → Runtime → Network Solution Accuracy**, leave **Use ideal branches for resistances under** unchecked. Apply the same setting to any new project that uses the data center library. To run a case, select its project in the workspace, then build and run it.

## Component Library

For port connections, parameter defaults and units, and signals to plot in each module, see the [DC-EMT v1 component reference](docs/component-reference.md).

![DC-EMT component library](figures/dc_emt_component_library.png)

*Figure 1. Converter modules, control blocks, and supporting components in `DC_EMT_lib.pslx`.*

### Converter Models

| Module | Average-value model (AVM) | Switching model (SWM) | Reduced-order model (ROM) |
| --- | :---: | :---: | :---: |
| UPS rectifier | Yes | Yes | Yes |
| UPS inverter | Yes | Yes | Yes |
| Battery DC–DC converter | Yes | Yes | Yes |
| Power factor correction (PFC) converter | Yes | Yes | Yes |
| Buck converter | Yes | Yes | Yes |
| Variable-frequency drive (VFD) | Yes | Yes | — |

The AVM represents average converter behavior while retaining circuit and control dynamics. The SWM resolves individual switching events and the resulting pulse-width modulation (PWM) ripple. The ROM simplifies fast dynamics while preserving the outer controls and energy-storage dynamics represented in each module. Parameters retained in the ROM take the same values as in the corresponding SWM.

### Supporting Modules

| Module group | Available components |
| --- | --- |
| IT workload profiles | Ramp, sinusoidal, and square-wave demand profiles |
| Control blocks | Proportional–integral (PI) controller, UPS supervisory control, and voltage ride-through (VRT) logic |
| Grid components | Grid equivalent and voltage-dip profile |
| Mechanical load | Shaft-load model for motor-driven cooling equipment |

## Control Methods

The AVM and SWM retain explicit inner current loops where the converter uses them. The ROM represents their response through ideal current tracking or an algebraic relation and retains the modeled outer loops.

| Module | Control method |
| --- | --- |
| UPS rectifier | **Grid-following (GFL) control.** A phase-locked loop (PLL) tracks the grid angle. The outer DC-voltage PI controller sets the d-axis current reference, and the q-axis reference is zero. Inner dq current loops regulate the AC current. |
| UPS inverter | **Grid-forming (GFM) control at the UPS output.** Cascaded voltage and current loops establish the protected AC voltage using an internally generated angle. A slower loop aligns this angle with the upstream PLL to reduce phase mismatch during bypass transfers. |
| Battery DC–DC converter | **Mode-dependent DC-link regulation.** Optional voltage droop supports the UPS DC link in online mode. A voltage PI controller regulates the link in battery mode, and a recovery ramp smooths the return to online operation. |
| PFC converter | **DC-voltage regulation and input-current shaping.** The voltage PI controller sets a conductance command. Multiplying this command by the rectified input voltage gives the current reference for near-unity power factor under sinusoidal supply conditions. |
| Buck converter | **Cascaded voltage and current control.** The voltage PI controller sets the inductor-current reference. The current PI controller sets the duty command. A time-varying resistance downstream of the regulated DC supply represents the IT workload. |
| VFD | **Open-loop V/f control.** The drive sets the inverter frequency from the command and adjusts the voltage magnitude according to its V/f profile. Motor slip and mechanical loading determine the resulting rotor speed. |
| UPS supervisory and VRT controls | **Operating-mode selection.** The VRT logic uses grid-voltage conditions to issue mode commands. The UPS supervisor coordinates the rectifier, inverter, and bypass breakers during transfers. |

In its constant V/f region, the drive varies voltage in proportion to frequency to maintain approximately constant motor flux. [Texas Instruments application note on scalar V/f control](https://www.ti.com/lit/an/sprabq8/sprabq8.pdf)

## Bandwidth-Based PI Tuning

The PI tuning procedure matches the closed-loop characteristic polynomial to a second-order target. Specify a tuning frequency $f_{\mathrm{bw}}$ in hertz and a damping ratio $\zeta$.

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

The tuning frequency sets the natural frequency of the target poles, and the damping ratio sets their damping. The coefficients $a$, $b$, and $K$ must represent the particular loop, including its per-unit scaling and operating point.

For example, a capacitor voltage loop with ideal inner current tracking has $a=C_{\mathrm{pu}}/\omega_b$, $b=0$, and $K=1$, when the controller commands capacitor-side current and load current is treated as a disturbance. With physical time in seconds and $\omega_b=2\pi f_{\mathrm{base}}$,

$$
K_p=\frac{2\zeta\omega_n C_{\mathrm{pu}}}{\omega_b},\qquad
K_i=\frac{\omega_n^2 C_{\mathrm{pu}}}{\omega_b}.
$$

Tune inner current loops first, then choose slower outer voltage loops so that the fast-current-loop approximation is reasonable. Verify the resulting response with the connected converter chain, including filters, switching delays, and limits.

**Interpreting the tuning frequency.** The model parameter labeled “bandwidth” specifies the target natural frequency. The PI zero and additional converter dynamics can shift the measured closed-loop −3 dB bandwidth away from this value. Each controller retained in the ROM uses the same tuning as its SWM counterpart.

## Example Cases

### Case 1. Standalone Data Center (`DC_EMT_demo`)

This case uses average-value converter models to study how a standalone site responds to a supply-voltage dip and a change in IT demand.

![Standalone data center schematic](figures/dc_emt_data_center_example.png)

*Figure 2. Standalone site with UPS-supplied IT equipment, VFD-driven cooling, and static lighting.*

| Time | Event |
| --- | --- |
| 0–5 s | The IT load initializes to 0.6 pu. The cooling induction motor accelerates under the commanded V/f profile. |
| 5 s | The supply voltage dips. In Figure 3, recovery begins at approximately 6 s. The UPS responds according to its VRT logic. |
| 12 s onward | A periodic square wave in IT demand represents workload fluctuations during AI training. |

![Standalone data center response](figures/dc_emt_case1_results.png)

*Figure 3. Active and reactive power at the PCC, UPS input, cooling load, and static load. The bottom panel shows the RMS supply voltage and UPS operating mode (0 = online, 1 = battery).*

During battery operation, UPS input active power drops close to zero. It ramps back up when the UPS returns to online operation. After 12 s, the square-wave workload appears in both the UPS input power and the total active power at the PCC.

### Case 2. Model Fidelity Comparison (`DC_EMT_compare`)

This case applies the same disturbance to different representations of each load. The IT comparison uses the AVM, SWM, and ROM. The cooling comparison uses the AVM and SWM.

![Model fidelity comparison schematic](figures/dc_emt_case2_model.png)

*Figure 4. Parallel model configurations for the IT-load and cooling-load comparisons.*

| Time | Event |
| --- | --- |
| 0 s | Both load groups begin initialization. The IT load initializes to 0.6 pu over the first 2 s. The cooling models initialize over the first 5 s. |
| 2 s | The IT supply voltage dips and begins to recover at 2.5 s. |
| 5 s | The cooling supply is subjected to the voltage-dip profile used in the IT comparison. |
| 6 s onward | A periodic square wave in IT demand represents workload fluctuations during AI training. |

![Model fidelity comparison results](figures/dc_emt_case2_results.png)

*Figure 5. The upper panels show supply voltage and UPS input active and reactive power. The lower panels show supply voltage and cooling-load active and reactive power. Green denotes the SWM, blue the AVM, and red the ROM.*

The three IT models give similar UPS input power trajectories, with differences during transients and in steady operation. For the cooling load, the AVM and SWM also differ in power ripple and steady-state power.

### Case 3. New England 39-Bus Integration (`DC_EMT_Case39`)

This case connects the data center at **Bus 18** of the New England 39-bus system. The network uses PNNL’s E-TRAN conversion. [PNNL 39-bus model repository](https://github.com/pnnltestsystem/Enhanced-IEEE-39-Bus-System-with-Inverter-based-Resources-on-Multi-Time-Scale-Platforms)

For integration into a larger network, the site is packaged as a single component, `Agg_Data_Center_Load`, in `DC_EMT_lib.pslx`. It contains average-value converter models for the UPS, IT power supplies, and cooling drive, along with the static lighting load. To measure site active power at `pload = 1.0 pu`, hold all three IT load profiles at that level and average `mP_pcc` (MW) in steady state.

| Time | Event |
| --- | --- |
| 0–10 s | The IT load starts at 0.1 pu and ramps to 0.8 pu between 2.0 and 2.5 s. The cooling induction motor accelerates under open-loop V/f control. |
| 10.0–10.1 s | A three-phase-to-ground fault at **Bus 16** causes a voltage dip at the data center. The fault clears at 10.1 s. |
| 20–30 s | A 0.5 Hz square wave modulates IT demand until the end of the simulation. |

Observe the Bus 18 voltage, UPS operating mode, and UPS input power during the fault and recovery. During the workload disturbance, compare UPS input active power with total active power at the PCC to see how much of the workload variation reaches the grid.

## Citation

If you use DC-EMT in your research, please cite the model paper.

> X. Zhao, Y. Tang, and J. Zhao, “Open-Source Multi-Fidelity EMT Modeling of Data Center Loads for Power System Studies,” arXiv:2611.10179, 2026. [arXiv preprint](https://arxiv.org/abs/2611.10179) · [Paper PDF](docs/Open_Source_Multi_Fidelity_EMT_Modeling_of_Data_Center_Loads_for_Power_System_Studies.pdf)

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
