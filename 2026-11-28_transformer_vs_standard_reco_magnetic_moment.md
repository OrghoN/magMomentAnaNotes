# A transformer electron-energy estimator for the NOvA ND ν–e magnetic-moment search: status and comparison with the standard reconstruction


**Bottom line.** A transformer regression trained on ND FHC MC estimates the recoil-electron
energy with a median bias of **−0.7 %** over 0.3–1.5 GeV on the analysis selection. Both
standard estimators read about **+10 %** high there. That offset is close to constant, though,
and a single calibration factor removes it. **After that factor, the standard estimators have
the better resolution: 5.0 % against the transformer's 6.3 %** (IQR/2). Where the transformer
does help:
- near the 0.3 GeV selection threshold;
- below ~0.5 GeV on unselected events;
- above ~2 GeV, where the bias of the standard reconstruction changes with energy.

It does not yet improve the resolution in the region that drives the magnetic-moment
sensitivity. An ablation series aimed at exactly that region is running. All numbers are on
the MC validation set; there are no systematics and no data/MC comparison yet.

---

## 1. Physics context

### 1.1 The signal

A neutrino magnetic moment μ_ν adds an electromagnetic term to ν–e elastic scattering. As a
function of the electron recoil kinetic energy T, the two cross sections are (helicity-flip
and helicity-conserving amplitudes do not interfere for m_ν → 0):

    SM:  dσ/dT = (G_F² m_e / 2π) [ (g_V + g_A)² + (g_V − g_A)² (1 − T/E_ν)² + (g_A² − g_V²) m_e T / E_ν² ]

    MM:  dσ/dT = (π α² / m_e²) (μ_ν / μ_B)² (1/T − 1/E_ν)

For νμ, g_V = −1/2 + 2 sin²θ_W and g_A = −1/2. For ν̄ the sign of g_A flips; for νe the CC
contribution shifts both couplings by +1.

The SM spectrum is roughly flat in T. The magnetic term rises as **1/T**. So the signal is an
excess at **low recoil energy**, and the sensitivity comes from the lowest T bins that can be
selected cleanly. For a GeV-scale beam the relevant region is a few hundred MeV.

For orientation (check the references before quoting): the strongest laboratory limits on an
effective magnetic moment come from reactor, solar and dark-matter experiments, at the
~10⁻¹¹ μ_B level. For a νμ-dominated accelerator beam, the reference is LSND's
~7 × 10⁻¹⁰ μ_B. The NOvA ND has a high-statistics νμ beam and fine-grained EM calorimetry,
so it can test the νμ flavour directly.

### 1.2 Kinematics and selection

Elastic scattering on an electron is extremely forward: E_e θ² ≲ 2 m_e ≈ 1 MeV·rad². The
analysis (tech note , Tables 7 and 12) selects:
- a single, contained, forward EM shower in the fiducial volume;
- a leading-shower calorimetric energy **0.3 < shwCalE < 5 GeV**;
- a ν–e CNN score > 0.73 and an e/π⁰ CNN score > 0.92;
- **E θ² < 0.005 GeV·rad²**.

This document calls that full selection **passAnaFull**. The main backgrounds are NC π⁰
production (a single photon shower that looks like an electron), νe CC (quasi-elastic, MEC)
and νμ CC with a π⁰.

Lowering the shower threshold from 0.5 to 0.3 GeV opened the 0.3–0.5 GeV region, which
carries most of the magnetic-moment sensitivity. **The quantity to estimate is the
recoil-electron energy T ≈ E_e in roughly 0.2–1.5 GeV, on passAnaFull events.**

### 1.3 What the energy estimator has to deliver

The fit compares the reconstructed recoil spectrum with the SM prediction. Three properties
of the estimator matter, in this order:

1. **Resolution at low T.** Smearing moves the 1/T-shaped signal upwards into bins where the
   SM dominates. This is the lever on sensitivity.
2. **A stable, smooth response.** A constant scale offset is harmless: the MC models it, and
   it is calibrated away. A response that changes with energy in 0.3–0.5 GeV reshapes the
   spectrum exactly where signal and SM differ. It also makes the result more sensitive to
   calibration systematics.
3. **Behaviour across the 0.3 GeV threshold.** Migration across the cut edge decides which
   true energies populate the lowest bin.

### 1.4 The standard estimators

| Name | What it is |
|------|------------|
| **shwCalE** (`nuone::kShowerE`) | Calorimetric energy of the leading shower. This is the analysis' own electron-energy estimator, and the variable its 0.3 GeV cut is applied to. |
| **nueRecoLepE** (`kEME_2024`) | The EM (lepton) energy component of NOvA's 2024 νe energy estimator. |

The truth target is `trueLepE`, the true energy of the primary electron. For signal, that is
the recoil electron.

---

## 2. The ML estimator

### 2.1 What it sees

The estimator is **transformer_ee**: a transformer encoder over the reconstructed prongs of
the slice (FuzzyK prongs of the elastic vertex). Each event is a **set of up to 10 prongs**
plus **11 slice-level numbers**.

- **Per prong (27 numbers):**
  - direction and start point, length;
  - calorimetric energy and hit counts (per view, number of planes);
  - three break-point-fitter track fits (proton, pion and muon hypotheses), each with
    energy, overlap energy and momentum.
- **Per slice (11 numbers):** total calE, energy not in prongs, orphan-hit energy, nHit,
  low-gain flag, **shwCalE**, shower angle to the beam, nPng, shower energy fraction, vertex
  energy and vertex–shower gap.

So the network gets the standard estimator as an input, together with what the standard
estimator ignores: energy deposited outside the leading shower, its topology, and the
consistency of the track fits. The physics bet is that this extra information can correct the
shower energy event by event. Examples: leakage into secondary prongs, energy lost to
thresholds, and an overlapping hadronic deposit.



### 2.2 Architecture

- Each prong is projected to a d_model = 288 token (Linear + GELU + LayerNorm).
- A 12-layer pre-norm transformer encoder follows (9 heads, feed-forward width 1152,
  dropout 0.1), with no positional encoding.
- The prong tokens are **sum-pooled**, so the output does not depend on the order of the
  prongs, as befits a set.
- The slice scalars go through a separate 2-layer MLP (width 16) and are concatenated with the
  pooled vector.
- A 3-layer head (width 24) outputs both targets, `trueLepE` and `trueE` (the neutrino energy).
- ≈ 12 M parameters.

### 2.3 Training (baseline run "R0")

| Item | Setting |
|------|---------|
| Sample | ND FHC prod5.1 MC (GENIE N1810j0211a): an enhanced ν–e signal overlay sample, nominal ND background, and a νe CC MEC sample. The mixing proportions are the whole nominal sample for all three. |
| Selection | A *looser* version of the analysis preselection: shwCalE 0.1–10 GeV, looser cuts on shower fraction, vertex energy and gap, and no CNN or E θ² cuts. The network is not trained only on events already shaped by the hard cuts. Performance is always quoted on passAnaFull. |
| Split | 76 / 4 / 20 % train / validation / test, seed 0. The validation set has ≈ 770 k events, 224 k of them with a primary electron. |
| Loss | 0.5 × masked MAPE on `trueLepE` (events without an electron are skipped) + 0.5 × MAPE on `trueE` |
| Event weights | Flat-spectrum weights in `trueLepE`, 0.1–10 GeV, 50 bins |
| Augmentation | Gaussian ±20 % noise on the energy-like inputs, including shwCalE |
| Optimiser | AdamW, lr 1e-4, batch 2048, 20 epochs (~69 min each on an A100 MIG 2g.20gb slice on the EAF) |
| Epoch selection | Lowest validation loss (epoch 19; the numbers below are for epoch 20 and practically identical) |

---

## 3. Performance (R0, MC validation set)

**Metrics.** Events are binned in *true* `trueLepE`. Per bin and per estimator:
- **bias:** the median of the percent error 100 (E_est − E_true)/E_true;
- **resolution:** **IQR/2**, half the interquartile range of the same quantity (≈ σ for a
  Gaussian core, robust to tails). It is the event-by-event spread, not a statistical error.

Statistical precision: with ~2000 events per 0.1 GeV bin, both quantities are known to
~0.2 percentage points.

**Summary score:** mean IQR/2 + mean |median| over 0.1 GeV bins in 0.3–1.5 GeV, on
passAnaFull. Lower is better.

### 3.1 The analysis region, passAnaFull (≈ 25 k events in 0.3–1.5 GeV)

"Calibrated shwCalE" is shwCalE ÷ 1.0953, the median response over the bins. Percentiles
transform exactly under this rescaling, so it is computed from the binned quantiles without
new data.

| True `trueLepE` (GeV) | N | transformer bias / IQR/2 (%) | shwCalE bias / IQR/2 (%) | nueRecoLepE bias / IQR/2 (%) | calibrated shwCalE bias / IQR/2 (%) |
|---|---|---|---|---|---|
| 0.2–0.3 | 521 | **+3.1** / 6.8 | +22.9 / 4.1 | +22.3 / 4.5 | (selection-driven, see §3.3) |
| 0.3–0.4 | 2146 | −2.2 / 7.3 | +11.2 / 7.0 | +10.2 / 7.6 | +1.5 / **6.4** |
| 0.4–0.5 | 2547 | −1.3 / 6.9 | +9.7 / 6.7 | +9.8 / 6.7 | +0.2 / **6.1** |
| 0.5–0.6 | 2549 | −1.4 / 6.7 | +9.7 / 6.4 | +10.1 / 6.3 | +0.1 / **5.9** |
| 0.6–0.7 | 2459 | −1.0 / 6.8 | +9.0 / 6.1 | +9.3 / 6.0 | −0.5 / **5.5** |
| 0.7–0.8 | 2389 | −0.3 / 6.5 | +9.5 / 5.7 | +9.8 / 5.6 | 0.0 / **5.2** |
| 0.8–0.9 | 2251 | −0.4 / 6.4 | +9.4 / 5.6 | +9.6 / 5.5 | −0.1 / **5.1** |
| 0.9–1.0 | 2207 | −0.5 / 6.2 | +9.6 / 5.1 | +9.8 / 4.9 | 0.0 / **4.6** |
| 1.0–1.1 | 1976 | −0.4 / 5.9 | +9.5 / 4.8 | +9.8 / 4.7 | 0.0 / **4.3** |
| 1.1–1.2 | 1879 | −0.5 / 5.5 | +9.5 / 4.6 | +9.9 / 4.5 | 0.0 / **4.2** |
| 1.2–1.3 | 1677 | −0.2 / 6.0 | +9.4 / 4.6 | +9.6 / 4.5 | −0.1 / **4.2** |
| 1.3–1.4 | 1590 | +0.1 / 5.7 | +9.5 / 4.5 | +9.8 / 4.3 | 0.0 / **4.1** |
| 1.4–1.5 | 1453 | −0.2 / 5.5 | +9.7 / 4.5 | +9.8 / 4.4 | +0.1 / **4.1** |
| **0.3–1.5 (mean)** | 25 123 | −0.7 / 6.3 | +9.6 / 5.5 | +9.8 / 5.4 | 0.3 (mean abs.) / **5.0** |
| **score** | | **7.0** | 15.1 | 15.2 | **≈ 5.3** |

A calibrated nueRecoLepE (÷ 1.0977) behaves the same: mean |bias| 0.2 %, IQR/2 4.9 %.

### 3.2 All validation events (no analysis selection)

These are the events after the loose training preselection only, so the energy range and
background content are much wider.

| True `trueLepE` (GeV) | transformer | shwCalE | calibrated shwCalE (÷ 1.105) |
|---|---|---|---|
| 0.2–0.3 | −3.5 / 8.9 | +9.1 / 11.9 | – |
| 0.3–0.4 | −3.2 / **8.7** | +9.3 / 10.3 | −1.1 / 9.3 |
| 0.4–0.5 | −2.0 / **8.0** | +10.0 / 9.0 | −0.4 / 8.1 |
| 0.5–0.6 | −1.6 / 7.6 | +10.4 / 8.3 | −0.1 / 7.5 |
| 1.0–1.1 | −0.4 / 6.5 | +10.9 / 6.2 | 0.0 / **5.6** |
| 1.4–1.5 | 0.0 / 6.0 | +10.5 / 5.5 | 0.0 / **5.0** |

(bias / IQR/2, in %.) Without the analysis selection the transformer resolves better than
calibrated shwCalE **below ~0.5 GeV**, and worse above. At 0.2–0.3 GeV, nueRecoLepE is
unusable on these events: it is zero for more than a quarter of them.

### 3.3 At and below the threshold

On passAnaFull, the 521 events with true energy 0.2–0.3 GeV pass only because their shwCalE
fluctuated above the 0.3 GeV cut. The standard estimators read **+23 %** high there by
construction: the selection is applied to the estimator itself. The transformer reads
**+3 %**. It uses shwCalE as an input but also other information, so it is only partly
correlated with the variable the selection cuts on. This is a real, if small, physics
advantage. These are exactly the events that migrate into the lowest analysis bin, and the
transformer places them closer to their true energy.

The rising standard-reco bias in 0.3–0.4 GeV (+11.2 % against +9.5 % elsewhere) is the same
threshold effect. The transformer does not show the rise, but it has a dip of its own
(−2.2 %). Both are an energy-dependent response right where the signal is.

### 3.4 Above 1.5 GeV

Bins are coarse (1.8 GeV) and statistics on passAnaFull are low.

| True `trueLepE` (GeV) | N (passAnaFull) | transformer | shwCalE | nueRecoLepE |
|---|---|---|---|---|
| 1.8–3.6 | 8440 | −1.1 / 5.2 | +7.9 / 3.9 | +8.2 / 3.8 |
| 3.6–5.3 | 1679 | −1.7 / 5.5 | +3.6 / 4.3 | +3.7 / 4.4 |

(bias / IQR/2, in %.) Here the standard response is **not** constant: it drops from +10 % to
+4 % (to −1 % above 5 GeV on all events), while the transformer stays within 2 % of zero. One
global factor cannot calibrate shwCalE over the full 0.3–5 GeV range. This matters less for
the magnetic moment (the region is SM-dominated) than for the high-T normalisation and flux
constraint. The standard estimators still have the narrower spread here.

### 3.5 Stability of the result between epochs

From epoch 2 to epoch 20, the transformer's mean bias over 0.3–1.5 GeV on passAnaFull
swings between **−2.7 % and +1.2 %**. The whole curve moves up and down together, so the
score moves between 6.6 and 8.8, while IQR/2 stays at 6.0–6.5 %. Selecting the epoch on the
validation loss does not control this. This is a training systematic far larger than the
statistical precision. Any comparison between training configurations has to allow for
~±1.5 in score.

### 3.6 The neutrino-energy target

`trueE` is poor at low energy: R0 overestimates it by ~+200 % at 0.3–0.5 GeV, and the
overall bias is −17 % with 46 % resolution. That is expected and does not matter for this
analysis. For ν–e elastic and NC events the outgoing neutrino is invisible, so E_ν is not
measurable event by event, and the network falls back on the beam prior. NOvA's νe-CC energy
estimator (`nueRecoE`) does no better, because its formula assumes a CC topology. The
magnetic-moment fit does not use `trueE`.


## 4. Interpretation

### 4.1 Physics

- **The headline "transformer 7.0 against shwCalE 15.1" overstates the gain.** On the
  analysis selection, almost all of the difference is a constant +10 % offset of the standard
  reconstruction. The analysis already absorbs that offset through the MC. Against a
  calibrated shwCalE, the transformer is **~25 % worse in resolution** on passAnaFull
  (6.3 % against 5.0 %), in every bin from 0.3 to 1.5 GeV.
- **The transformer's real advantages are second-order effects:**
  - a smaller response distortion at the threshold (§3.3);
  - better resolution below 0.5 GeV when there is no selection (§3.2);
  - a flat response over the whole 0.3–5 GeV range (§3.4).

  The first could matter for modelling migration into the lowest bin. None of them yet
  improves the resolution in 0.3–0.5 GeV on selected events, which is what drives the
  sensitivity.
- **The selection does much of the work.** On passAnaFull, the CNN and E θ² cuts keep clean,
  isolated, forward showers. For those, the shower calorimetry is already close to all the
  information there is. The extra inputs (energy outside the shower, track fits) help mostly
  on messier events, i.e. those that the analysis cuts away.
- **Any gain must survive systematics.** An ML estimator that uses more of the event is,
  in principle, more exposed to data/MC differences in those extra inputs: hadronic activity
  near the vertex, prong reconstruction, low-gain channels. A resolution gain of ~1 point
  would have to be weighed against this. That has not been studied yet.

### 4.2 Machine learning: why the network does not yet beat calibrated calorimetry

The configuration contains several features that, by their construction, work against
low-energy resolution. Each is now being tested on its own (§5).

1. **The loss biases low where the resolution is wide.** MAPE is minimised by a
   1/E-weighted median, which lies below the median. The persistent −1 to −2 % dip at
   0.3–0.6 GeV, and the −17 % on `trueE`, fit this. An L1 loss on log E is median-unbiased.
2. **The augmentation scrambles the most informative input.** ±20 % coherent noise on all
   calorimetric inputs, *including shwCalE*, with the target fixed, is a scale uncertainty
   about four times the actual calibration uncertainty. It teaches the network to distrust
   the energy scale of the one input that, on selected events, already reaches 5 % resolution.
3. **Capacity and weights are spread over 0.1–10 GeV and over two targets.** The
   flat-spectrum weights give 2–10 GeV as much total weight as 0.1–2 GeV. Half of the loss
   goes to `trueE`, which cannot be measured here.
4. **There is an architectural bottleneck for slice-level inputs.** shwCalE and the other
   10 slice variables reach the output only through a 16-wide MLP and a 24-wide head. The
   288-wide prong representation has no direct access to them.
5. **The training and evaluation populations differ.** The network is trained on the loose
   preselection (all events) and evaluated on passAnaFull. §3.2 shows it does relatively
   better on the population it is trained on.
6. **Epoch selection is not on the metric that matters.** Validation loss is an average over
   all energies and both targets. It is blind to the ±2 % bias swings of §3.5.

---

## 5. Ongoing work: low-energy ablation series

Eleven runs on the EAF, each 20 epochs (~23 h). Each run changes one item, then the
winners are combined. All runs are compared with R0 on the score of §3, on passAnaFull at
0.3–1.5 GeV, per bin.

| Run | Change from R0 | Addresses |
|-----|----------------|-----------|
| R1 | log-energy output + L1 on log E | 4.2 (1) |
| R2, R3 | target-spectrum weights focused on 0.1–1.5 GeV (two tail weights) | 4.2 (3) |
| R4 | loss weights 0.8 / 0.2 for `trueLepE` / `trueE` | 4.2 (3) |
| R5 | `trueLepE` only | 4.2 (3) |
| R6, R7 | input noise 5 % / off | 4.2 (2) |
| R8 | R1 + R2 + R4 + R6, epoch selection on the low-energy score | 4.2 (6) |
| R9 | R8 + log-transformed energy inputs | input representation |
| R10 | R8 with another seed | run-to-run spread |

**Status:** R0 has finished. R1 is running: 9 of 20 epochs, expected to end on 2026-11-29.
At epoch 9, R1 has score 7.8 against R0's 7.05 at the same epoch, which is within the
epoch-to-epoch noise. R1 cannot be ranked before it finishes. R2–R10 will follow
automatically, finishing around 2026-12-07.

**Success criterion (proposed):** on passAnaFull at 0.3–1.5 GeV, IQR/2 below **calibrated**
shwCalE in every bin (i.e. below ≈ 6.4 % at 0.3–0.4 GeV, ≈ 4.1 % at 1.4 GeV), with |bias| ≤ 1 %
per bin and stable across epochs. Performance above 1.5 GeV must not degrade.

Not in this series, but candidates if the ablations stall:
- training on, or fine-tuning to, a selection closer to passAnaFull;
- removing the scalar bottleneck (scalars as a token, wider head);
- predicting a residual on shwCalE instead of the absolute energy.

---

## 6. Caveats

- All numbers are from the **MC validation set** (4 %). It is used to pick the epoch, so the
  numbers are slightly optimistic. Test-set (20 %) numbers for R0 are computed by
  `lowE_eval.py summary` on the EAF; they are not yet in this note.
- MC only: prod5.1, ND FHC. There is no data/MC comparison of the inputs or of the output,
  and no detector systematics (calibration, light model) have been propagated.
- IQR/2 is a resolution, not an uncertainty. The calibrated-reco comparison uses one factor
  fitted on the same events; it is a single number, so this hardly matters, but the factor
  should be taken from an independent sample for the final comparison.
- No sensitivity study yet. The step from "per-bin resolution" to "expected limit on μ_ν"
  needs the analysis fit with the transformer as the energy variable.

---

## 7. Next Steps

1. Finish the ablations. Report the best configuration against **calibrated** shwCalE, on the
   test set, per bin.
2. Run the analysis' Asimov sensitivity with each estimator as the recoil-energy variable
   (shwCalE, calibrated shwCalE, transformer). This is the metric that matters, and it
   captures the threshold effect of §3.3, which the per-bin resolution misses.
3. Robustness: evaluate the trained network with the calorimetric inputs shifted by the
   calibration uncertainty (±5 %). Compare the response shift with that of shwCalE.
4. Data/MC: compare the inputs and the transformer output in an ND control sample (e.g. the
   νe/π⁰ sidebands used in the analysis).
