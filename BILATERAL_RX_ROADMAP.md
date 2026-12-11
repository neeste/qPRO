# Bilateral Hearing-Aid Prescription Roadmap (`qPRO` — Post-Award `M0` Plan)

**Created:** 2026-12-04  
**Baseline Version:** `qPRO v1.2.0` (`4bc52a1`)  
**Target Milestone:** R01 Start-Up Milestone `M0` (Months 1–6 protocol & software lock, prior to Aim 1 bilateral fittings)

---

## 1. Purpose & Current Scope Guard

`qPRO v1.2.0` currently computes hearing-aid targets (`REAR50`, `REAR65`, `REAR80`, `MPO`, `IG50/65/80`, `CT`, `CR`) **independently for each ear** (two monaural prescriptions stored side-by-side in `earSlots.Right` and `earSlots.Left`).

- **Do not alter `qPRO v1.2.0` target equations during grant review:** Preliminary Studies in the R01 application cite the `qPRO-Rx v1.2.0` benchmark against Audioscan Verifit targets as fitted in the laboratory (`NAL-NL1` for 14 ears, `NAL-NL2` for 5) across 19 archival monaural fittings (`+0.19 dB` pooled bias [`-1.09 ± 0.78 dB`, `MAE 3.47 dB` vs. `NAL-NL1`; `+3.57 ± 1.90 dB`, `MAE 4.37 dB` vs. `NAL-NL2`], `3.72 dB` pooled per-band MAE, `-0.01 dB` 4FA bias, `16/19` [84.2%] within `±5 dB`).
- **When/if funded:** Aim 1 fits **bilateral** study hearing aids against a **bilateral `NAL-NL3`** comparator following the 6-month `M0` protocol lock. This document records what is already in place and the exact layer needed in `M0` to support true bilateral prescription.

---

## 2. What `qPRO v1.2.0` Already Supports (No Schema Rework Needed)

All data-collection apps and `qPRO` storage/export structures already separate and preserve both ears:

1. **Ear-Tagged Upstream Inputs:**
   - `qCLS` exports `qCLS_ELC_<ID>_<L|R|B>_YYYYMMDD_HHMM.csv` and `qCLS_TBT_...csv`.
   - `qVCV` exports `qVCV_<ID>_<L|R|B>[_AIDED][_ADP50|_ADP100]_YYYYMMDD_HHMM.csv` and stores ear-tagged records in `localStorage` (`qVCV_completed_runs_v1`).
   - `qLDM` exports `LM_PSE_<ID>_<L|R>_YYYYMMDD_HHMM.csv`, `LM_TBT_...csv`, and `LM_SES_...json` (with optional separate Left/Right coupler calibration offsets).
2. **Dual-Ear State & Exports in `qPRO` (`index.html`, `qpro_core.js`):**
   - `state.earSlots.Right` and `state.earSlots.Left` hold complete, independent audiogram, `qCLS`, unaided Test+Retest `qVCV`, and aided `qVCV` data simultaneously.
   - Round-trip binaural JSON (`profile_state.earSlots`), 2-row (`Right` + `Left`) summary CSV (`qPRO_<ID>_RL_YYYYMMDD_HHMM.csv`), and a 4-page binaural print report are already implemented.

Because all upstream files and `earSlots` already carry full per-ear contours and speech matrices, **no cohort data collected now will ever need to be reformatted**.

---

## 3. Three Additions Needed in `M0` for Bilateral Prescription (`qPRO v2.0`)

To convert two independent monaural prescriptions into a true **bilateral hearing-aid prescription**, add a joint `(Right, Left)` post-processing / optimization layer on top of `earSlots`:

### A. Binaural Loudness-Summation Gain Adjustment
Fitting two monaural loudness-restoring prescriptions simultaneously without accounting for binaural loudness summation makes medium- and high-level speech roughly `3–5 dB` too loud in symmetric bilateral fittings.

- **UI Control:** Add `Fitting Mode: Bilateral (auto-selected when both Right & Left have audiogram/qCLS) | Unilateral Right | Unilateral Left`.
- **Track 1 — Empirical Contour Prescription (`qPRO-Rx`):**
  - Apply a level- and interaural-asymmetry-dependent bilateral gain reduction $\Delta G_{\text{bin}}(f, L_{\text{in}}, |\Delta \text{HL}_{LR}(f)|)$ analogous to the NAL-NL2/NL3 bilateral correction:
    - Roughly `-2 dB` at `50 dB SPL` and `-5 to -6 dB` at `65–80 dB SPL` when thresholds/loudness contours are symmetric ($|\Delta \text{HL}_{LR}(f)| \le 5\text{ dB}$).
    - Taper smoothly toward `0 dB` on the better ear when interaural threshold or `CU 25` asymmetry exceeds `15–20 dB` (where binaural loudness summation diminishes).
  - Keep `MPO(f)` strictly bounded by each ear's measured `CU 50` contour (plus safety guardrails) and enforce monotonicity (`REAR50 <= REAR65 <= REAR80 <= MPO`).
- **Track 2 — NEA Loudness-Model Inverse Prescription (once validated offline):**
  - Solve jointly across `(Left, Right)` WDRC parameters so predicted **binaural loudness** of speech at `50, 65, 80 dB SPL` matches the normal-hearing *binaural* reference, subject to per-ear `MPO <= CU 50` and upward-spread-of-masking constraints.

### B. Coordinated Interaural WDRC & Feature Coupling
Independent per-ear rules can inadvertently prescribe slow-acting WDRC in one ear and fast syllabic WDRC in the other, distorting interaural level differences (ILDs) and spatial localization.

- **WDRC Speed Synchronization:** When `Fitting Mode = Bilateral`, synchronize WDRC release time constants across ears (if either ear triggers the suprathreshold clarity guardrail requiring slow-acting WDRC `>= 400 ms`, apply slow-acting WDRC bilaterally unless overridden by the clinician).
- **Directionality & Binaural Link:** Coordinate `dirCode` across both aids (e.g., binaurally linked adaptive beamformer or remote-microphone recommendation driven by the listener's binaural/better-ear clarity deficit).
- **Acoustic Venting (`ventCode`):** Continue allowing ear-specific vent sizing based on each ear's low-frequency threshold (`<= 500 Hz`), flagging a clinical note when asymmetric low-frequency loss calls for different dome/vent styles between ears.

### C. One-Page Side-by-Side Bilateral Verifit Programming Sheet & CSV Metadata
- **Side-by-Side Fitting Sheet:** Add a compact 1-page printable Verifit programming sheet placing **Right** and **Left** `REAR50`, `REAR65`, `REAR80`, `MPO`, `IG50/65/80`, `CT`, `CR`, `Vent`, and `WDRC Speed` side-by-side on a single page, clearly badged **`BILATERAL TARGETS (Binaural Summation Applied)`** vs. **`UNILATERAL TARGETS`**.
- **Export Provenance:** Append `fitting_mode` (`bilateral` | `unilateral`) and `binaural_offset_65_db` to `formatSummaryCsv()` and the exported profile JSON.

---

## 4. Verification Checklist Prior to `M0` Lock

1. **Unilateral Regression Parity:** With `Fitting Mode = Unilateral`, `qPRO v2.0` reproduces `qPRO v1.2.0` (`4bc52a1`) to `0.00 dB` across all 98 archival ears and all 19 Verifit benchmark ears.
2. **Symmetric Bilateral Check:** On identical Left/Right profiles, `IG50`, `IG65`, and `IG80` reflect the exact specified binaural summation offsets, `CR` recomputes consistently from `(IG50, IG80)`, and `REAR50 <= REAR65 <= REAR80 <= MPO` holds across all 10 bands (`250–8000 Hz`).
3. **Asymmetric Loss Taper Check:** Sweeping interaural asymmetry from `0` to `40 dB` transitions the better ear smoothly from bilateral gain to unilateral gain without discontinuities.
4. **Coupler & Verifit Bench Check:** Verify real-ear-to-coupler / Verifit speechmap agreement against bilateral `NAL-NL3` reference fittings on study hardware before enrolling Experiment 1b participants.
