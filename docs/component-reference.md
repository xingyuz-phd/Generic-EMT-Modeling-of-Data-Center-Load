# DC-EMT v1 component reference

Use this guide to wire a component, look up a parameter by its PSCAD name, or find a signal to plot. It covers all 27 reusable definitions in `DC_EMT_lib.pslx` supplied with DC-EMT v1 for PSCAD 5.0.2. The companion E-TRAN library supplies the 39-bus network. For installation and simulation sequences, see the [project README](../README.md). [Model archive used for this reference](https://github.com/xingyuz-phd/Generic-EMT-Modeling-of-Data-Center-Load/blob/64a7cabfdb97a619c5903bab840a0018a6e3ac5a/DC-EMT_v1.zip)

## Find the right module

| What do you want to do? | Where to look |
| --- | --- |
| Connect an entire site and measure the power seen by the grid. | [Aggregate data center](#site) |
| Follow power from the grid to the protected AC bus. | [UPS rectifier](#afe) → [UPS inverter](#vsi). The [battery converter](#battery) connects to the UPS DC link. |
| Change IT demand or trace it back to the UPS. | [Workload profiles](#workload) → [buck converter](#buck) → [PFC stage](#pfc). This is the order for tracing an upstream disturbance. |
| Change cooling demand or inspect motor speed. | [Cooling drive](#drive) and [mechanical load](#shaft) |
| Apply a standalone voltage sag and understand a UPS transfer. | [Grid equivalent](#grid), [voltage-dip profile](#dip), [ride-through logic](#vrt), and [mode-to-breaker commands](#mode) |
| Inspect a controller’s gains, reset, or output limit. | [Resettable PI controller](#pi) |

**Reading the tables.** A **port** is a connection on the component symbol. A **parameter** is a field in the component configuration dialog. An **internal signal** is a named quantity on the component’s own schematic. The expandable signal lists distinguish PSCAD output-channel blocks from local data labels. Output files depend on project recording settings.

Parameter values below are **library defaults**. A placed instance can override them. Open the instance in the project you are running to check its settings. In a parameter table, a dash in a model column means the definition has no such field. A dash in the unit column means the form specifies no unit. Per-unit values use the bases of the component that declares them.

AVM = average-value model, SWM = switching model, ROM = reduced-order model. In PI tuning fields, `fbw_*` sets the design frequency in Hz and `zt_*` sets the target damping ratio. See [bandwidth-based PI tuning](../README.md#bandwidth-based-pi-tuning) for the conversion to gains.

<a name="site"></a>

## Aggregate data center

`Agg_Data_Center_Load`

Connects the entire site to the network through one three-phase terminal. Inside are a UPS-supplied IT branch, a VFD-driven cooling branch, and static lighting. In Case 3, open this component at Bus 18 to reach the individual models.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `AC` | Electrical · 3 conductors | Grid connection for the aggregate site. |

**Configuration.** The aggregate has an empty parameter form. Open its schematic to edit individual converter and workload instances. The site annotation gives 200 MW at `pload = 1.0 pu` and a fixed reactive-power setpoint of 30 MVAr. These are site setpoints. `mP_pcc` and `mQ_pcc` are measured responses.

To trace a change in total demand, open the site schematic and compare the three branch meters with the PCC meter. During battery operation the UPS input power can drop even while the inverter continues supplying the IT load.

**Example: change the Case 3 workload.** In `DC_EMT_Case39.pscx`, open `Agg_Data_Center_Load`, then open the three `Square_Resistor_Load` instances behind the buck stages. For a balanced change, apply the same profile settings to all three phases. The packaged case uses these values:

| Instance field | Case 3 value | Interpretation |
| --- | --- | --- |
| `Pload_min`, `Pload_ramp` | 0.1 pu, 0.7 pu | The baseline ramps from 0.1 to 0.8 pu beginning at 2 s. |
| `t_wave_start`, `f_data` | 20 s, 0.5 Hz | Modulation begins at 20 s and repeats every 2 s. |
| `ah_sqr`, `DutyRatio` | 0.4 pu, 0.7 | Square-wave amplitude setting and high-state duty fraction. |

For the grid event, the site is at **Bus 18** and the three-phase fault at **Bus 16** runs from 10.0 to 10.1 s. To inspect the timing of the UPS response, open the site’s `VRT_Curve` instance. Its `t_init`, `T_delay`, and `T_recon` settings are 5 s, 0.05 s, and 5 s, respectively.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `Vrms`, `UPS_mode` | Supply-voltage measurement used for ride-through and the resulting UPS operating-mode code. |
| `mP_pcc`, `mQ_pcc` | Site active and reactive power at the PCC. |
| `mP_ups`, `mQ_ups` | UPS input active and reactive power. |
| `mP_vfd`, `mQ_vfd` | Cooling-branch active and reactive power. |
| `mP_static`, `mQ_static` | Static lighting-branch active and reactive power. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Agg_Data_Center_Load` | `Vrms`, `mP_pcc`, `mQ_pcc`, `UPS_mode`, `mP_ups`, `mQ_ups`, `mP_vfd`, `mQ_vfd`, `mP_static`, `mQ_static` | `BRKR`, `BRKI`, `theta_pll`, `BRKBP`, `wm_pu` |

</details>

<a name="afe"></a>

## UPS rectifier (AFE)

AVM `AFE_Avg_Model` · SWM `AFE_Swt_Model` · ROM `AFE_Red_Model`

Transfers grid power into the UPS DC link. A grid-following phase-locked loop (PLL) supplies the angle. The DC-voltage loop sets the d-axis current reference, and the q-axis reference is zero. AVM and SWM include inner current control. The ROM retains the PLL and DC-voltage dynamics.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `AC` | Electrical · 3 conductors | Three-phase rectifier input. |
| `DCp` | Electrical · 1 conductor | Positive UPS DC-link terminal. |
| `DCn` | Electrical · 1 conductor | Negative UPS DC-link terminal. |
| `BRK` | Signal input | Rectifier breaker command from `Mode_Control.BRKR`. |
| `theta_pll` | Signal output | Estimated grid angle for the UPS inverter’s phase-alignment loop. |

**Configuration parameters**

| Parameter | Unit | AVM | SWM | ROM | Meaning |
| --- | --- | --- | --- | --- | --- |
| `Vbase` | kV | 0.48 | 0.48 | 0.48 | Line-to-line RMS AC voltage base |
| `vdc_nom` | kV | 0.8 | 0.8 | 0.8 | Nominal UPS DC-link voltage used by the rectifier controller |
| `Sbase` | MVA | 1.5 | 1.5 | 1.5 | Converter apparent-power base |
| `Fbase` | Hz | 60 | 60 | 60 | Base frequency |
| `c_dc_pu` | pu | 10 | 10 | 10 | DC-link capacitance |
| `l_afe_pu` | pu | 0.05 | 0.05 | — | AFE filter inductance |
| `r_afe_pu` | pu | 0.003 | 0.003 | 0.003 | AFE filter resistance |
| `fbw_pll_afe` | Hz | 15 | 15 | 15 | AFE PLL tuning frequency |
| `zt_pll_afe` | — | 1 | 1 | 1 | AFE PLL damping ratio |
| `fbw_c_afe` | Hz | 400 | 400 | — | AFE current-loop tuning frequency |
| `zt_c_afe` | — | 0.707 | 0.707 | — | AFE current-loop damping ratio |
| `fbw_dc_afe` | Hz | 20 | 20 | 20 | AFE DC-voltage-loop tuning frequency |
| `zt_dc_afe` | — | 0.707 | 0.707 | 0.707 | AFE DC-voltage-loop damping ratio |

Trace DC-link recovery with `vdc_ups` and `id_afe_ref`. In the AVM and SWM, compare `id_afe` and `iq_afe` with their references to inspect current tracking. `wpll` and `theta_pll` describe PLL motion.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `vdc_ups`, `vdc_ups_pu`, `Vdc_nom` | UPS DC-link voltage, its per-unit representation, and the nominal-voltage quantity. |
| `id_afe_ref`, `iq_afe_ref`, `id_afe`, `iq_afe` | AFE current references and feedback in the grid-synchronous frame. |
| `wpll`, `theta_pll` | Estimated grid angular frequency and angle. |
| `v_abc_pcc`, `i_abc_afe` | Three-phase terminal voltage and rectifier current. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `AFE_Avg_Model` | `wpll`, `id_afe`, `iq_afe`, `v_abc_pcc`, `vd_afe_ref`, `vq_afe_ref`, `theta_pll`, `id_afe_ref`, `vdc_ups`, `i_abc_afe`, `iq_afe_ref`, `Vdc_nom`, `vdc_ups_pu` | `Ea_m`, `Eb_m`, `Ec_m`, `u_afe_a`, `u_afe_b`, `u_afe_c`, `m_afe`, `mc`, `mb`, `ma`, `Ic`, `Ib`, `Ia`, `Irec_av`, `vq_pcc`, `vd_pcc`, `w1p`, `T1p`, `ws`, `vq_pll`, `Xf`, `wb`, `l_afe_pu`, `Vbase_LNpk`, `NBRK`, `Ibase`, `Sbase`, `Vbase`, `Ibase_pk`, `Zbase`, `Lbase`, `r_afe_pu`, `r_afe`, `l_afe`, `c_dc_pu`, `c_dc`, `fbw_pll_afe`, `wn_pll_afe`, `zt_pll_afe`, `Kp_pll_afe`, `Ki_pll_afe`, `fbw_c_afe`, `wn_c_afe`, `zt_c_afe`, `Kp_c_afe`, `Ki_c_afe`, `fbw_dc_afe`, `wn_dc_afe`, `zt_dc_afe`, `Kp_dc_afe`, `Ki_dc_afe`, `vdc_ups_ref` |
| `AFE_Swt_Model` | `wpll`, `id_afe`, `iq_afe`, `v_abc_pcc`, `vd_afe_ref`, `vq_afe_ref`, `theta_pll`, `id_afe_ref`, `vdc_ups`, `i_abc_afe`, `iq_afe_ref`, `Vdc_nom` | `vq_pcc`, `vd_pcc`, `w1p`, `T1p`, `ws`, `vq_pll`, `Xf`, `wb`, `l_afe_pu`, `Vbase_LNpk`, `NBRK`, `Ibase`, `Sbase`, `Vbase`, `Ibase_pk`, `Zbase`, `Lbase`, `r_afe_pu`, `r_afe`, `l_afe`, `c_dc_pu`, `c_dc`, `fbw_pll_afe`, `wn_pll_afe`, `zt_pll_afe`, `Kp_pll_afe`, `Ki_pll_afe`, `fbw_c_afe`, `wn_c_afe`, `zt_c_afe`, `Kp_c_afe`, `Ki_c_afe`, `fbw_dc_afe`, `wn_dc_afe`, `zt_dc_afe`, `Kp_dc_afe`, `Ki_dc_afe`, `vdc_ups_ref`, `vdc_ups_pu`, `GG1`, `GG3`, `GG5`, `GG4`, `GG6`, `GG2`, `u_afe_a`, `u_afe_b`, `u_afe_c`, `m_afe`, `vdc_ups2`, `mc`, `mb`, `ma`, `Crr`, `DBLK`, `Fcr`, `NDBLK` |
| `AFE_Red_Model` | `wpll`, `v_abc_pcc`, `theta_pll`, `id_afe_ref`, `vdc_ups`, `Vdc_nom`, `vdc_ups_pu` | `i_afe_a_ref`, `i_afe_b_ref`, `i_afe_c_ref`, `Ic`, `Ib`, `Ia`, `P_rec_av`, `Irec_av`, `vq_pcc`, `vd_pcc`, `w1p`, `T1p`, `ws`, `vq_pll`, `wb`, `Vbase_LNpk`, `NBRK`, `Ibase`, `Sbase`, `Vbase`, `Ibase_pk`, `Zbase`, `Lbase`, `r_afe_pu`, `r_afe`, `c_dc_pu`, `c_dc`, `fbw_pll_afe`, `wn_pll_afe`, `zt_pll_afe`, `Kp_pll_afe`, `Ki_pll_afe`, `fbw_dc_afe`, `wn_dc_afe`, `zt_dc_afe`, `Kp_dc_afe`, `Ki_dc_afe`, `vdc_ups_ref`, `Va`, `Vb`, `Vc` |

</details>

<a name="vsi"></a>

## UPS inverter (VSI)

AVM `VSI_Avg_Model` · SWM `VSI_Swt_Model` · ROM `VSI_Red_Model`

Establishes the protected three-phase AC voltage downstream of the UPS. The inverter uses its own angle and slowly aligns it with the upstream PLL to reduce phase mismatch for a bypass transfer. AVM and SWM implement cascaded voltage and current control. The ROM retains the voltage and phase-alignment loops.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `AC` | Electrical · 3 conductors | Protected three-phase AC output. |
| `DCp` | Electrical · 1 conductor | Positive UPS DC-link terminal. |
| `DCn` | Electrical · 1 conductor | Negative UPS DC-link terminal. |
| `BRK` | Signal input | Inverter breaker command from `Mode_Control.BRKI`. |
| `theta_pll` | Signal input | Upstream grid angle from the AFE. |

**Configuration parameters**

| Parameter | Unit | AVM | SWM | ROM | Meaning |
| --- | --- | --- | --- | --- | --- |
| `Vbase` | kV | 0.48 | 0.48 | 0.48 | Line-to-line RMS AC voltage base |
| `Sbase` | MVA | 1.5 | 1.5 | 1.5 | Converter apparent-power base |
| `Fbase` | Hz | 60 | 60 | 60 | Base frequency |
| `c_vsi_pu` | pu | 1 | 1 | 1 | VSI filter capacitance |
| `l_vsi_pu` | pu | 0.05 | 0.05 | — | VSI filter inductance |
| `r_vsi_pu` | pu | 0.003 | 0.003 | 0.003 | VSI filter resistance |
| `fbw_c_vsi` | Hz | 500 | 500 | — | VSI current-loop tuning frequency |
| `zt_c_vsi` | — | 0.707 | 0.707 | — | VSI current-loop damping ratio |
| `fbw_v_vsi` | Hz | 100 | 100 | 100 | VSI voltage-loop tuning frequency |
| `zt_v_vsi` | — | 1 | 1 | 1 | VSI voltage-loop damping ratio |
| `fbw_pa_vsi` | Hz | 0.5 | 0.5 | 0.5 | VSI phase-alignment tuning frequency |
| `zt_pa_vsi` | — | 1 | 1 | 1 | VSI phase-alignment damping ratio |

Compare `theta_inv` with `theta_pll` during transfer, and `vu_vsi`/`vv_vsi` with their voltage references. In the detailed models, `iu_cv` and `iv_cv` are converter-current feedback signals in the local frame. The v1 schematic uses `u` and `v` in these identifiers.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `theta_inv`, `theta_pll`, `wvsi` | Inverter angle, upstream reference angle, and inverter angular frequency. |
| `vu_vsi`, `vv_vsi`, `vu_vsi_ref`, `vv_vsi_ref` | Protected-bus voltage components and their references in the inverter frame. |
| `iu_cv`, `iv_cv`, `iu_cv_ref`, `iv_cv_ref` | Converter current components and current-loop references. |
| `v_abc_vsi`, `i_abc_cv` | Three-phase output voltage and converter current. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `VSI_Avg_Model` | `iu_cv`, `vu_vsi`, `vv_vsi`, `theta_pll`, `theta_inv`, `iu_cv_ref`, `iv_cv_ref`, `wvsi`, `vu_cv_ref`, `iv_cv`, `vv_cv_ref`, `vu_vsi_ref`, `vv_vsi_ref`, `i_abc_cv`, `v_abc_vsi`, `Iinv_av` | `Ea_m2`, `Eb_m2`, `Ec_m2`, `r_vsi_pu`, `r_vsi`, `l_vsi`, `Zbase`, `Lbase`, `l_vsi_pu`, `c_vsi`, `Cbase`, `c_vsi_pu`, `m_vsi`, `vdc_ups`, `mc2`, `mb2`, `ma2`, `Ic2`, `Ib2`, `Ia2`, `Xf_vsi`, `Xf_vsi2`, `Vbase_LNpk`, `theta_error`, `Ibase`, `Vbase`, `Sbase`, `Ibase_pk`, `wb`, `fbw_c_vsi`, `wn_c_vsi`, `zt_c_vsi`, `Kp_c_vsi`, `Ki_c_vsi`, `fbw_v_vsi`, `wn_v_vsi`, `zt_v_vsi`, `Kp_v_vsi`, `Ki_v_vsi`, `NBRK`, `fbw_pa_vsi`, `wn_pa_vsi`, `zt_pa_vsi`, `Kp_pa_vsi`, `Ki_pa_vsi`, `ws` |
| `VSI_Swt_Model` | `iu_cv`, `vu_vsi`, `vv_vsi`, `theta_pll`, `theta_inv`, `iu_cv_ref`, `iv_cv_ref`, `wvsi`, `vu_cv_ref`, `iv_cv`, `vv_cv_ref`, `vu_vsi_ref`, `vv_vsi_ref`, `i_abc_cv`, `v_abc_vsi`, `RT_66` | `r_vsi_pu`, `r_vsi`, `l_vsi`, `Zbase`, `Lbase`, `l_vsi_pu`, `c_vsi`, `Cbase`, `c_vsi_pu`, `Xf_vsi`, `Xf_vsi2`, `Vbase_LNpk`, `theta_error`, `Ibase`, `Vbase`, `Sbase`, `Ibase_pk`, `wb`, `fbw_c_vsi`, `wn_c_vsi`, `zt_c_vsi`, `Kp_c_vsi`, `Ki_c_vsi`, `fbw_v_vsi`, `wn_v_vsi`, `zt_v_vsi`, `Kp_v_vsi`, `Ki_v_vsi`, `NBRK`, `fbw_pa_vsi`, `wn_pa_vsi`, `zt_pa_vsi`, `Kp_pa_vsi`, `Ki_pa_vsi`, `ws`, `GG1_i`, `GG3_i`, `GG5_i`, `GG4_i`, `GG6_i`, `GG2_i`, `m_vsi`, `vdc_ups2`, `mc2`, `mb2`, `ma2`, `Crr2`, `DBLK2`, `Fcr2`, `vdc_ups`, `NDBLK2` |
| `VSI_Red_Model` | `Iinv_av`, `vu_vsi`, `vv_vsi`, `theta_pll`, `theta_inv`, `iu_cv_ref`, `iv_cv_ref`, `wvsi`, `vu_vsi_ref`, `vv_vsi_ref`, `v_abc_vsi` | `r_vsi_pu`, `r_vsi`, `Zbase`, `c_vsi`, `Cbase`, `c_vsi_pu`, `Ic2`, `Ib2`, `Ia2`, `Ibase`, `Vbase`, `Sbase`, `Lbase`, `Vbase_LNpk`, `Ibase_pk`, `wb`, `fbw_v_vsi`, `wn_v_vsi`, `zt_v_vsi`, `Kp_v_vsi`, `Ki_v_vsi`, `fbw_pa_vsi`, `wn_pa_vsi`, `zt_pa_vsi`, `Kp_pa_vsi`, `Ki_pa_vsi`, `Va2`, `Vb2`, `vdc_ups2`, `Pinv_av`, `i_cv_a_ref`, `i_cv_b_ref`, `i_cv_c_ref`, `Xf_vsi2`, `theta_error`, `NBRK`, `ws`, `vdc_ups`, `Vc2` |

</details>

<a name="battery"></a>

## Battery DC–DC converter

AVM `DCDC_Avg_Model` · SWM `DCDC_Swt_Model` · ROM `DCDC_Red_Model`

Connects the battery-side DC terminals to the UPS DC link. Online operation supports a charging-power setpoint or voltage droop. During battery backup the voltage controller regulates the UPS DC link. The recovery ramp controls the transition back to online operation.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `DCpf` | Electrical · 1 conductor | Positive UPS DC-link terminal (from side). |
| `DCnf` | Electrical · 1 conductor | Negative UPS DC-link terminal (from side). |
| `BRKI` | Signal input | Inverter breaker command, used to determine operating mode. |
| `BRKR` | Signal input | Rectifier breaker command, used to determine operating mode. |
| `DCpt` | Electrical · 1 conductor | Positive battery terminal (to side). |
| `DCnt` | Electrical · 1 conductor | Negative battery terminal (to side). |

**Configuration parameters**

| Parameter | Unit | AVM | SWM | ROM | Meaning |
| --- | --- | --- | --- | --- | --- |
| `VbatKV` | kV | 0.4 | 0.4 | 0.4 | Battery-side DC voltage base |
| `Vups_dcKV` | kV | 0.8 | 0.8 | 0.8 | UPS-side DC voltage base |
| `SbaseMVA` | MVA | 1.5 | 1.5 | 1.5 | Power base |
| `freqBase` | Hz | 60 | 60 | 60 | Base frequency |
| `c_bat_pu` | pu | 0.5 | 0.5 | 0.5 | Converter capacitance on its per-unit base |
| `l_bat_pu` | pu | 0.2 | 0.2 | — | Converter inductance |
| `fbw_v_ups` | Hz | 20 | 20 | 20 | UPS DC-link voltage-loop tuning frequency in battery mode |
| `zt_v_ups` | — | 1 | 1 | 1 | UPS DC-link voltage-loop damping ratio in battery mode |
| `fbw_c_bat` | Hz | 500 | 500 | — | Current-loop tuning frequency |
| `zt_c_bat` | — | 0.707 | 0.707 | — | Current-loop damping ratio |
| `P_ref_pu` | pu | 0 | 0 | 0 | Online battery charging-power command with droop disabled |
| `Kdroop` | AVM pu, SWM pu/pu, ROM pu | 0 | 0 | 0 | Online DC-voltage droop coefficient |
| `ramp_rate_limit` | pu/s | 0.5 | 0.5 | 0.5 | Rate limit during recovery from battery to online operation |

Check `backup_mode` and `online_mode` before interpreting `Il_ref_pu` (inductor-current reference) or `delta_I_pu` (current correction). The AVM and SWM also expose `Il_pu` and `m` on their internal plots. `PWM_up` and `PWM_dw` are switching-model gate signals.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `Il_ref_pu`, `Il_pu` | Battery converter inductor-current command and measured per-unit current. |
| `Vups_dc`, `Vbat` | UPS-side and battery-side measured voltages in the schematic. |
| `m`, `PWM_up`, `PWM_dw` | Modulation command and upper/lower switching pulses. The gate pulses belong to the SWM. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `DCDC_Avg_Model` | `Il_ref_pu`, `backup_mode`, `Il_pu`, `m`, `online_mode`, `delta_I_pu` | `SbaseMVA`, `VbatKV`, `IbatBaseKA`, `VbatkV`, `Zbatbase`, `Lbase`, `wb`, `l_bat_pu`, `l_bat`, `c_bat_pu`, `c_bat`, `fbw_v_ups`, `wn_v_ups`, `zt_v_ups`, `c_ups_pu`, `Kp_v_ups`, `Ki_v_ups`, `fbw_c_bat`, `wn_c_bat`, `zt_c_bat`, `Kp_c_bat`, `Ki_c_bat`, `Vups_dc`, `Il`, `Vups_dcKV`, `IupsBaseKA`, `c_ups`, `Vups_dc_pu`, `Vups_dc_error_pu`, `BRKI`, `NBRKI`, `IL_ref_pu_raw`, `BRKR`, `NBRKR`, `P_ref_pu`, `IL_ref_pu_online` |
| `DCDC_Swt_Model` | `Il_ref_pu`, `backup_mode`, `Il_pu`, `m`, `online_mode`, `delta_I_pu`, `PWM_up`, `PWM_dw` | `SbaseMVA`, `VbatKV`, `IbatBaseKA`, `VbatkV`, `Zbatbase`, `Lbase`, `wb`, `l_bat_pu`, `l_bat`, `c_bat_pu`, `c_bat`, `fbw_v_ups`, `wn_v_ups`, `zt_v_ups`, `c_ups_pu`, `Kp_v_ups`, `Ki_v_ups`, `fbw_c_bat`, `wn_c_bat`, `zt_c_bat`, `Kp_c_bat`, `Ki_c_bat`, `Vups_dcKV`, `IupsBaseKA`, `c_ups`, `cr`, `Il`, `Vups_dc`, `Vups_dc_pu`, `Vups_dc_error_pu`, `BRKI`, `NBRKI`, `IL_ref_pu_raw`, `BRKR`, `NBRKR`, `P_ref_pu`, `IL_ref_pu_online` |
| `DCDC_Red_Model` | `Il_ref_pu`, `backup_mode`, `online_mode`, `delta_I_pu` | `SbaseMVA`, `VbatKV`, `IbatBaseKA`, `VbatkV`, `Zbatbase`, `Lbase`, `wb`, `c_bat_pu`, `c_bat`, `fbw_v_ups`, `wn_v_ups`, `zt_v_ups`, `c_ups_pu`, `Kp_v_ups`, `Ki_v_ups`, `Vups_dcKV`, `IupsBaseKA`, `c_ups`, `Vups_dc`, `Vups_dc_pu`, `Vups_dc_error_pu`, `BRKI`, `NBRKI`, `IL_ref_pu_raw`, `BRKR`, `NBRKR`, `P_ref_pu`, `IL_ref_pu_online`, `Il_pu`, `Il` |

</details>

<a name="pfc"></a>

## Server power supply (PFC stage)

AVM `PFC_PSU_Avg_Model` · SWM `PFC_PSU_Swt_Model` · ROM `PFC_PSU_Red_Model`

Regulates the PSU DC-link voltage and shapes AC input current. The voltage controller generates a conductance command. Multiplying the command by rectified input voltage gives the current reference. The aggregate contains one PFC representation per phase.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `AC` | Electrical · 1 conductor | Single-phase electrical input from the protected AC supply. |
| `DCp` | Electrical · 1 conductor | Positive PSU DC-link terminal feeding the buck stage. |
| `DCn` | Electrical · 1 conductor | Negative PSU DC-link terminal feeding the buck stage. |

**Configuration parameters**

| Parameter | Unit | AVM | SWM | ROM | Meaning |
| --- | --- | --- | --- | --- | --- |
| `VbaseKV` | kV | 0.48 | 0.48 | 0.48 | AC RMS voltage base for the PFC per-unit conversion |
| `VDCKV` | kV | 0.8 | 0.8 | 0.8 | Nominal PSU DC-link voltage used as the DC base |
| `SbaseMVA` | MVA | 0.05 | 0.05 | 0.05 | Power base |
| `freqBase` | Hz | 60 | 60 | 60 | Base frequency |
| `c_dc_pu` | pu | 10 | 10 | 10 | DC-link capacitance |
| `l_pfc_pu` | pu | 0.1 | 0.1 | — | PFC filter inductance |
| `r_pfc_pu` | pu | 0.003 | 0.003 | 0.003 | PFC filter resistance |
| `fbw_v_pfc` | Hz | 10 | 10 | 10 | PFC voltage-loop tuning frequency |
| `zt_v_pfc` | — | 1 | 1 | 1 | PFC voltage-loop damping ratio |
| `fbw_c_pfc` | Hz | 5000 | 5000 | — | PFC current-loop tuning frequency |
| `zt_c_pfc` | — | 0.707 | 0.707 | — | PFC current-loop damping ratio |

Start with `Vpsu_a_pu`, `Vpsu_a_ref`, and `g_psu_a` (conductance command). The AVM and SWM also provide `I_rec_a_ref`, `Irec_a_pu`, `Vrec_a`, and `d_a` for current tracking and duty-command inspection. The `_a` suffix is local to the reusable component. Select the instance on the phase of interest.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `Vpsu_a_pu`, `Vpsu_a_ref` | Measured PSU DC-link voltage in per unit and its controller reference. |
| `g_psu_a`, `I_rec_a_ref` | Commanded input conductance and the shaped rectifier-current reference. |
| `Vrec_a`, `Irec_a`, `Irec_a_pu`, `d_a` | Rectified voltage, rectified current, per-unit current, and duty command. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `PFC_PSU_Avg_Model` | `g_psu_a`, `Vpsu_a_pu`, `Vpsu_a_ref`, `I_rec_a_ref`, `Irec_a_pu`, `Vrec_a`, `Irec_a`, `d_a` | `Vpsu_a`, `d_prime_a`, `VbasekV`, `SbaseMVA`, `Zbase`, `Lbase`, `wb`, `r_pfc_pu`, `l_pfc_pu`, `r_psu`, `l_psu`, `c_dc_pu`, `c_psu`, `Vrec_a_pu`, `VDCKV`, `fbw_v_pfc`, `wn_v_pfc`, `zt_v_pfc`, `Kp_v_pfc`, `Ki_v_pfc`, `fbw_c_pfc`, `wn_c_pfc`, `zt_c_pfc`, `Kp_c_pfc`, `Ki_c_pfc`, `Ibase`, `VbaseKV`, `Ibase_pk`, `Vbase_LNpk` |
| `PFC_PSU_Swt_Model` | `g_psu_a`, `Vpsu_a_pu`, `Vpsu_a_ref`, `I_rec_a_ref`, `Irec_a_pu`, `Vrec_a`, `Irec_a`, `d_a` | `cr`, `PWM_a`, `d_prime_a`, `Vrec_a_pu`, `Vpsu_a`, `VDCKV`, `fbw_v_pfc`, `wn_v_pfc`, `zt_v_pfc`, `c_dc_pu`, `wb`, `Kp_v_pfc`, `Ki_v_pfc`, `fbw_c_pfc`, `wn_c_pfc`, `zt_c_pfc`, `l_pfc_pu`, `r_pfc_pu`, `Kp_c_pfc`, `Ki_c_pfc`, `r_psu`, `l_psu`, `c_psu`, `SbaseMVA`, `VbasekV`, `Zbase`, `Lbase`, `Ibase_pk`, `Vbase_LNpk`, `Ibase`, `VbaseKV` |
| `PFC_PSU_Red_Model` | `g_psu_a`, `Vpsu_a_pu`, `Vpsu_a_ref` | `P_eq_a`, `Vpsu_a`, `VbasekV`, `SbaseMVA`, `Zbase`, `Lbase`, `wb`, `r_pfc_pu`, `r_psu`, `c_dc_pu`, `c_psu`, `VDCKV`, `fbw_v_pfc`, `wn_v_pfc`, `zt_v_pfc`, `Kp_v_pfc`, `Ki_v_pfc`, `r_eq_a`, `I_eq_a`, `Ea`, `Ibase`, `VbaseKV`, `Ibase_pk`, `Vbase_LNpk` |

</details>

<a name="buck"></a>

## Server DC–DC converter (buck stage)

AVM `Buck_Avg_Model` · SWM `Buck_Swt_Model` · ROM `Buck_Red_Model`

Steps the PSU DC voltage down to the computing-load supply. The voltage loop sets the inductor-current reference. The AVM and SWM model the inner current loop. The ROM retains the voltage loop and output capacitance.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `DCpt` | Electrical · 1 conductor | Positive regulated load-side output. |
| `DCnt` | Electrical · 1 conductor | Negative regulated load-side output. |
| `DCpf` | Electrical · 1 conductor | Positive PSU-side input. |
| `DCnf` | Electrical · 1 conductor | Negative PSU-side input. |

**Configuration parameters**

| Parameter | Unit | AVM | SWM | ROM | Meaning |
| --- | --- | --- | --- | --- | --- |
| `VpsuKV` | kV | 0.8 | 0.8 | 0.8 | Input DC voltage base on the PSU side |
| `VloadKV` | kV | 0.048 | 0.048 | 0.048 | Output DC voltage base on the computing-load side |
| `SbaseMVA` | MVA | 0.05 | 0.05 | 0.05 | Power base |
| `freqBase` | Hz | 60 | 60 | 60 | Base frequency |
| `c_dc_pu` | pu | 0.5 | 2.5 | 0.5 | Output capacitance |
| `l_buck_pu` | pu | 1 | 5 | — | Buck inductance |
| `fbw_v_buck` | Hz | 20 | 20 | 20 | Buck voltage-loop tuning frequency |
| `zt_v_buck` | — | 1 | 1 | 1 | Buck voltage-loop damping ratio |
| `fbw_c_buck` | Hz | 500 | 500 | — | Buck current-loop tuning frequency |
| `zt_c_buck` | — | 0.707 | 0.707 | — | Buck current-loop damping ratio |

Compare `Vdcdc_a_pu` with `Vdcdc_a_pu_ref` for output-voltage regulation. `Idcdc_ref_a_pu` is the current demand. For a fidelity comparison, match the placed instances’ passive parameters explicitly. The library SWM has different default inductance and capacitance from the AVM.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `Vdcdc_a_pu`, `Vdcdc_a_pu_ref` | Regulated load-side DC voltage and its reference, both in per unit. |
| `Idcdc_a_pu`, `Idcdc_ref_a_pu` | Inductor current and its reference, both in per unit. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Buck_Avg_Model` | `Vdcdc_a_pu`, `Idcdc_a_pu`, `Idcdc_ref_a_pu`, `Vdcdc_a_pu_ref` | `Idcdc_a`, `m_a`, `Vpsu_a`, `SbaseMVA`, `VpsuKV`, `IpsuKA`, `Zbase`, `Lbase`, `wb`, `l_buck_pu`, `l_dcdc`, `c_dc_pu`, `c_dcdc`, `IBaseKA`, `fbw_v_buck`, `wn_v_buck`, `zt_v_buck`, `Kp_v_buck`, `Ki_v_buck`, `fbw_c_buck`, `wn_c_buck`, `zt_c_buck`, `Kp_c_buck`, `Ki_c_buck`, `Vdcdc_a`, `VloadKV`, `Kd`, `VloadkV`, `kd` |
| `Buck_Swt_Model` | `Vdcdc_a_pu`, `Idcdc_a_pu`, `Idcdc_ref_a_pu`, `Vdcdc_a_pu_ref` | `m_a`, `SbaseMVA`, `VpsuKV`, `IpsuKA`, `Zbase`, `Lbase`, `wb`, `l_buck_pu`, `l_dcdc`, `c_dc_pu`, `c_dcdc`, `IBaseKA`, `Idcdc_a`, `fbw_v_buck`, `wn_v_buck`, `zt_v_buck`, `Kp_v_buck`, `Ki_v_buck`, `fbw_c_buck`, `wn_c_buck`, `zt_c_buck`, `Kp_c_buck`, `Ki_c_buck`, `Vdcdc_a`, `VloadKV`, `Kd`, `VloadkV`, `kd`, `PWM_a`, `cr` |
| `Buck_Red_Model` | `Vdcdc_a_pu`, `Idcdc_ref_a_pu`, `Vdcdc_a_pu_ref` | `Idcdc_a`, `SbaseMVA`, `VpsuKV`, `IpsuKA`, `Zbase`, `Lbase`, `wb`, `c_dc_pu`, `c_dcdc`, `fbw_v_buck`, `wn_v_buck`, `zt_v_buck`, `Kp_v_buck`, `Ki_v_buck`, `Vdcdc_a`, `VloadKV`, `IBaseKA`, `Kd`, `VloadkV`, `Vpsu_a` |

</details>

<a name="workload"></a>

## Computing workload profiles

Ramp `Ramp_Resistor_Load` · Sine `Sin_Resistor_Load` · Square `Square_Resistor_Load`

Applies a ramp, sinusoidal modulation, or square-wave modulation to a resistive load on the buck output. Each profile converts per-unit demand to a power command on `SbaseMVA`, then uses `VloadKV` to calculate a resistance. At a fixed resistance, instantaneous absorbed power varies with the actual terminal voltage.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `DCp` | Electrical · 1 conductor | Positive computing-load DC terminal. |
| `DCn` | Electrical · 1 conductor | Negative computing-load DC terminal. |

**Configuration parameters**

| Parameter | Unit | Ramp | Sine | Square | Meaning |
| --- | --- | --- | --- | --- | --- |
| `SbaseMVA` | MVA | 0.05 | 0.05 | 0.05 | Power base for converting the per-unit load profile |
| `VloadKV` | kV | 0.048 | 0.048 | 0.048 | Load-side DC voltage base used to calculate resistance |
| `t_start` | s | 3 | — | — | Time when the ramp begins |
| `Pload_ramp` | pu | 0.6 | 0.4 | 0.5 | Magnitude of the ramp contribution above the minimum load |
| `Pload_min` | pu | 0.1 | 0.1 | 0.1 | Minimum baseline load offset |
| `k_ramp` | pu/s | 2 | — | — | Start-up ramp-rate setting |
| `t_base_start` | s | — | 2 | 2 | Start time of the baseline ramp |
| `t_wave_start` | s | — | 5 | 4 | Start time of periodic workload modulation |
| `f_data` | Hz | — | 2 | 0.5 | Workload modulation frequency |
| `ah` | pu | — | 0.1 | — | Sinusoidal modulation amplitude |
| `DutyRatio` | pu | — | 1 | 0.5 | Scales sinusoidal modulation in the sine model and sets the high-state fraction in the square model |
| `ah_sqr` | pu | — | — | 0.1 | Square-wave modulation amplitude |

Set `SbaseMVA` and `VloadKV` for the load being represented. `Pload_pu` is the per-unit profile, `Pload` its scaled power quantity, and `Rload` the resistance command. To trace propagation, compare that local command with `mP_ups` and `mP_pcc` at the site. The converter chain and other site loads affect those measurements.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `Pload_pu`, `Pload` | Per-unit power command and the command after multiplication by `SbaseMVA`. |
| `Rload` | Time-varying resistance sent to the load element. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Ramp_Resistor_Load` | `Pload`, `Rload`, `Pload_pu` | `t_start`, `VloadKV`, `Pload_ramp`, `Pload_min`, `k_ramp` |
| `Sin_Resistor_Load` | `Pload`, `Rload` | `Pload_min`, `Pload_pu`, `VloadKV`, `f_data`, `t_wave_start`, `t_base_start`, `Pload_ramp`, `ah`, `DutyRatio` |
| `Square_Resistor_Load` | `Pload` | `Pload_min`, `Pload_pu`, `VloadKV`, `Rload`, `t_base_start`, `Pload_ramp`, `f_data`, `ah_sqr`, `DutyRatio`, `BRK1`, `t_wave_start` |

</details>

<a name="drive"></a>

## Cooling variable-frequency drive (VFD)

AVM `VFD_AVM_Model` · SWM `VFD_Swt_Model`

Supplies the cooling induction motor from the site AC network. Open-loop V/f control sets electrical frequency and voltage magnitude. The motor’s actual rotor speed also depends on slip and shaft loading.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `ACm` | Electrical · 3 conductors | Three-phase motor-side output. |
| `ACg` | Electrical · 3 conductors | Three-phase grid-side input. |

**Configuration parameters**

| Parameter | Unit | AVM | SWM | Meaning |
| --- | --- | --- | --- | --- |
| `Vg_base` | kV | 0.48 | 0.48 | Grid-side line-to-line RMS voltage base |
| `Vbase` | kV | 0.32 | 0.32 | Motor-side line-to-line RMS voltage base |
| `Sbase` | MVA | 0.5 | 0.5 | Power base |
| `Fbase` | Hz | 40 | 40 | Base frequency for the motor-side V/f drive |
| `c_dc_pu` | pu | 10 | 10 | DC-link capacitor |
| `wm_pu_ref` | pu | 0.98 | 0.98 | Per-unit speed command used by the open-loop V/f drive |
| `Vmax` | pu | 1.2 | 1.2 | Maximum converter voltage command |
| `t_init` | s | 2 | 2 | Time to remove the initialization DC source |

Use `vdc_vfd` to inspect the drive DC link, `v_abc_vsi` for inverter output voltage, and `V_inv_pu` for the inverter voltage command. Read rotor speed at the motor/mechanical-load interface. The VFD’s `Fbase` is the drive base frequency and defaults to 40 Hz.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `vdc_vfd`, `V_inv_pu`, `theta_inv` | Drive DC-link voltage, per-unit voltage command, and generated inverter angle. |
| `v_abc_vsi`, `i_abc_cv` | Motor-side inverter voltage and converter current in phase coordinates. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `VFD_AVM_Model` | `Iinv_av`, `V_inv_pu`, `theta_inv`, `v_abc_vsi`, `i_abc_cv`, `vdc_vfd` | `Vbase`, `Sbase`, `Zbase`, `Lbase`, `Vbase_LNpk`, `wb`, `Cbase`, `c_dc`, `c_dc_pu`, `Ea_m2`, `Eb_m2`, `Ec_m2`, `m_vsi`, `mc2`, `mb2`, `ma2`, `Ic2`, `Ib2`, `Ia2`, `wvsi`, `BRK`, `NBRK`, `Vg_base` |
| `VFD_Swt_Model` | `m_vsi2`, `V_inv_pu`, `theta_inv`, `v_abc_vsi`, `i_abc_cv`, `vdc_vfd` | `Vbase`, `Sbase`, `Zbase`, `Lbase`, `Vbase_LNpk`, `wb`, `Cbase`, `GG1_i`, `GG3_i`, `GG5_i`, `GG4_i`, `GG6_i`, `GG2_i`, `m_vsi`, `vdc_vfd2`, `mc2`, `mb2`, `ma2`, `Crr2`, `DBLK2`, `Fcr2`, `NDBLK2`, `c_dc`, `c_dc_pu`, `wvsi`, `BRK`, `NBRK`, `Vg_base` |

</details>

<a name="shaft"></a>

## Cooling mechanical load

`Mechanical_Load`

Calculates the shaft-load torque applied to the cooling induction motor from measured per-unit rotor speed. The torque law is quadratic in speed.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `T` | Signal output | Shaft-load torque command in per unit. |
| `w_pu` | Signal input | Measured motor speed in per unit. |

**Configuration parameters**

| Parameter | Unit | Default | Meaning |
| --- | --- | --- | --- |
| `w_rate` | pu | 0.98 | Rated motor speed used to normalize the torque characteristic |
| `p_shaft` | pu | 0.1 | Shaft power at rated speed |

The schematic implements $T=p_{\mathrm{shaft}}w_{\mathrm{pu}}^2/w_{\mathrm{rate}}^3$. Set `w_rate` to a positive rated speed. At `w_pu = w_rate`, shaft power equals `p_shaft` in per unit.

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Mechanical_Load` | `w_pu` | `p_shaft`, `w_rate` |

</details>

<a name="grid"></a>

## AC grid equivalent

`AC_Grid_Eq`

Represents the upstream network as a three-phase Thévenin voltage source behind series resistance and inductance. The block uses the grid voltage, power, and frequency bases to scale the source and impedance.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `AC` | Electrical · 3 conductors | Three-phase terminal of the grid equivalent. |

**Configuration parameters**

| Parameter | Unit | Default | Meaning |
| --- | --- | --- | --- |
| `Fbase` | Hz | 60 | Grid base frequency |
| `Sbase_g` | MVA | 100 | Three-phase apparent-power base |
| `Vbase_g` | kV | 35 | Terminal line-to-line RMS voltage base |
| `Lg` | pu | 0.000001 | Series grid inductance on the grid base |
| `Rg` | pu | 0.000001 | Series grid resistance on the grid base |
| `Vg` | pu | 1 | Source voltage magnitude relative to the voltage base |
| `Fg` | pu | 1 | Source frequency relative to the frequency base |

Set `Rg` and `Lg` on the `Sbase_g`, `Vbase_g`, and `Fbase` bases. Both `Vg` and `Fg` are per-unit source commands. A value of 1 for `Fg` gives 60 Hz with the default `Fbase`. Local quantities `Zbase_g`, `Rg_ohm`, and `Lg_H` show the base impedance and converted branch values.

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `AC_Grid_Eq` | — | `Vbase_g`, `Sbase_g`, `Zbase_g`, `wb`, `Lbase_g`, `Rg`, `Lg`, `Rg_ohm`, `Lg_H`, `Vg`, `Fg` |

</details>

<a name="dip"></a>

## Voltage-dip profile

`Voltage_Dip_Generator`

Generates a scalar voltage-magnitude command for a standalone grid disturbance. It commands the dip at `t_dip`, commands recovery at `t_clear`, and applies separate fall and recovery rates.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `Vgrid` | Signal output | Rate-limited grid-magnitude command in per unit. |

**Configuration parameters**

| Parameter | Unit | Default | Meaning |
| --- | --- | --- | --- |
| `t_dip` | s | 0.2 | Voltage dip start time |
| `t_clear` | s | 0.25 | Voltage dip clear time |
| `V_set` | pu | 1 | Undisturbed grid-voltage magnitude |
| `V_dip` | pu | 0.5 | Target voltage during the dip (residual magnitude) |
| `rate_dip` | pu/s | 10 | Maximum downward rate of voltage change |
| `rate_rec` | pu/s | 1 | Maximum upward recovery rate |

Use `V_dip` for the target voltage during the dip. With finite `rate_dip` and `rate_rec`, the voltage can still be ramping after a command changes. Case 3 instead produces its dip by applying a network fault.

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Voltage_Dip_Generator` | — | `Vgrid`, `t_dip`, `t_clear`, `V_set`, `V_dip` |

</details>

<a name="vrt"></a>

## Voltage ride-through logic

`VRT_Curve`

Compares measured RMS voltage with the normal operating band and time-dependent high- and low-voltage ride-through limits. A timer tracks the abnormal-voltage interval. Delays govern entry into backup and reconnection. The automatic voltage path issues online/battery commands.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `UPS_mode` | Signal output | Mode command for `Mode_Control`. |
| `Vrms` | Signal input | Per-unit RMS voltage used for ride-through decisions. |

**Configuration parameters**

| Parameter | Unit | Default | Meaning |
| --- | --- | --- | --- |
| `NORMAL_high` | pu | 1.1 | Online mode upper voltage limit |
| `NORMAL_low` | pu | 0.9 | Online mode lower voltage limit |
| `HV_t1` | s | 0 | High-voltage curve, time coordinate 1 |
| `HV_t2` | s | 0.2 | High-voltage curve, time coordinate 2 |
| `HV_t3` | s | 1 | High-voltage curve, time coordinate 3 |
| `HV_t4` | s | 2 | High-voltage curve, time coordinate 4 |
| `HV_v1` | pu | 1.3 | High-voltage curve, voltage coordinate 1 |
| `HV_v2` | pu | 1.3 | High-voltage curve, voltage coordinate 2 |
| `HV_v3` | pu | 1.2 | High-voltage curve, voltage coordinate 3 |
| `HV_v4` | pu | 1.1 | High-voltage curve, voltage coordinate 4 |
| `LV_t1` | s | 0 | Low-voltage curve, time coordinate 1 |
| `LV_t2` | s | 0.5 | Low-voltage curve, time coordinate 2 |
| `LV_t3` | s | 1.5 | Low-voltage curve, time coordinate 3 |
| `LV_t4` | s | 2 | Low-voltage curve, time coordinate 4 |
| `LV_v1` | pu | 0.5 | Low-voltage curve, voltage coordinate 1 |
| `LV_v2` | pu | 0.5 | Low-voltage curve, voltage coordinate 2 |
| `LV_v3` | pu | 0.7 | Low-voltage curve, voltage coordinate 3 |
| `LV_v4` | pu | 0.9 | Low-voltage curve, voltage coordinate 4 |
| `t_init` | s | 1 | Initialization interval before ride-through decisions are enabled |
| `T_delay` | s | 0.2 | Delay before issuing the backup command |
| `T_recon` | s | 0.5 | Delay before returning to online operation |

Inspect `NORMAL`, `ABN`, the timer `tau`, and `VRT_low`/`VRT_high` when diagnosing a transfer. The four `HV_t*`/`HV_v*` pairs and four `LV_t*`/`LV_v*` pairs define the two curves. `T_delay` applies to the backup transition and `T_recon` to the return transition.

**Signal dictionary**

| Local identifier | Meaning |
| --- | --- |
| `NORMAL`, `ABN`, `tau` | Normal-band status, abnormal-voltage status, and elapsed-time signal used to evaluate the curves. |
| `VRT_high`, `VRT_low`, `UPS_mode0`, `UPS_mode` | Upper/lower ride-through limits, intermediate mode request, and outgoing mode after the delay logic. |

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `VRT_Curve` | — | `Vrms`, `NORMAL`, `ABN`, `tau`, `VRT_high`, `VRT_low`, `UPS_mode0`, `UPS_mode`, `t_init` |

</details>

<a name="mode"></a>

## UPS mode and breaker selection

`Mode_Control`

Converts the integer UPS mode into breaker commands. Use the state table below when wiring this block to the AFE, inverter, battery converter, and bypass breaker.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `UPS_mode` | Signal input | Requested mode code (0 online, 1 battery backup, 2 bypass). |
| `BRKR` | Signal output | Rectifier breaker command. |
| `BRKI` | Signal output | Inverter breaker command. |
| `BRKBP` | Signal output | Bypass breaker command. |

| `UPS_mode` | Operating mode | `BRKR` | `BRKI` | `BRKBP` |
| --- | --- | --- | --- | --- |
| 0 | Online | 0 | 0 | 1 |
| 1 | Battery backup | 1 | 0 | 1 |
| 2 | Bypass | 0 | 1 | 0 |

**Configuration.** This definition has no user-entered parameters. Its outputs are determined by the mode input.

At these command outputs, 0 requests closed and 1 requests open. For example, `UPS_mode = 1` opens the rectifier path while keeping the inverter connected to the protected load.

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Mode_Control` | — | `UPS_mode`, `BRKBP`, `BRKI`, `BRKR` |

</details>

<a name="pi"></a>

## Resettable PI controller

`Reset_PI`

Implements a proportional–integral controller with an enable input, integrator reset, a specified frozen output, and output limits.

| Port | Interface | Connection or purpose |
| --- | --- | --- |
| `error` | Signal input | Control error driving the proportional and integral paths. |
| `enable` | Signal input | Enables the PI path. When disabled the reset path acts on the integrator and the selector uses `fz_output`. |
| `output` | Signal output | Controller output after selection and limiting. |

**Configuration parameters**

| Parameter | Unit | Default | Meaning |
| --- | --- | --- | --- |
| `Kp` | — | 1 | Proportional gain |
| `Ki` | — | 0.2 | Integral gain |
| `upp_lim` | — | 1000000 | Upper output limit |
| `low_lim` | — | -1000000 | Lower output limit |
| `fz_output` | — | 0 | Value sent to the limiter when the PI is disabled |

Use the local `int_out` and `reset` signals to distinguish an integral response from a disabled controller. The output limiter applies to the selected value.

<details>
<summary>Look up output channels and local signal names</summary>

| Definition | Output-channel names | Additional schematic data labels |
| --- | --- | --- |
| `Reset_PI` | — | `error`, `reset`, `output`, `enable`, `Ti`, `fz_output`, `int_out` |

</details>

## Library navigation

`Main` is the library palette page. It contains instances of the 27 components documented above. `DS` is the station definition that contains `Main`. Open one of the three case projects in `DC_EMT_ws.pswx` to run a simulation.

