# Magnetic-moment energy estimator: training cuts and training variables

This note explains which events the magnetic-moment transformer is trained on and what
information it sees. It covers the ND FHC model configured in
`transformer_ee/config/input_nova_magMomentAna.json` and trained by `train_script_nova.py`.

The selections are applied when the CSV training samples are made from CAFs. That is done by
the CAFAna macros in `nova_data_extractor/mag_moment/`. The variable lists come from the JSON
config. The variable and cut names below (`nuone::...`) refer to `CAFAna/Vars/NuoneVars.cxx`
and `CAFAna/Cuts/NuoneCuts.h` in novasoft.

---

## 1. What the model predicts

The model estimates two energies for each slice:

| Target     | Meaning                                    | Definition                                            |
|------------|--------------------------------------------|-------------------------------------------------------|
| `trueLepE` | True energy of the primary electron (GeV)  | `nuone::kTrueElectronE`: energy of the primary e±; −0.5 if there is none |
| `trueE`    | True incoming neutrino energy (GeV)        | `mc.nu[0].E`                                          |

For ν–e elastic scattering signal, `trueLepE` is the recoil electron. The magnetic-moment
signal shows up at low recoil energy, so this is the target that matters most for the
analysis. For νe CC, `trueLepE` is the outgoing CC electron. For NC and νμ CC background
there is usually no primary electron, so `trueLepE` is −0.5. Section 5 explains how training
handles that.

---

## 2. Samples

There are three extractor macros. All three apply the **same reco selection** and write the
**same 53 columns in the same order**, so their CSVs can be merged.

| Macro                           | Input (SAM definition)                                                             | Truth requirement |
|---------------------------------|------------------------------------------------------------------------------------|-------------------|
| `enhanced_nu_on_e_extractor.C`  | `prod_caf_R20-11-25-prod5.1reco.g_nd_genie_N1810j0211a_nonswap_fhc_nova_v08_full_v1_nuone_overlay` | Signal: fiducial ν–e elastic scattering (`nuone::kNuoneSigFid` ‖ `nuone::kOverlaidNuoneSigFid`, i.e. GENIE mode 5 with a primary electron, or overlaid mode 10005), **and** a true primary electron (`trueLepE > 0`) |
| `nd_bg_extractor.C`             | `prod_caf_R20-11-25-prod5.1reco.a_nd_genie_N1810j0211a_nonswap_fhc_nova_v08_full_v1` (nominal ND MC) | Background: a true neutrino is present (`kHasNu`) and the event is **not** fiducial ν–e signal (`nuone::kNuoneBkg`). Mostly NC π⁰, νμ CC with a π⁰, and νe CC. No electron requirement. |
| `mec_extractor.C`               | `YiwenXiao_NueCCMEC_Single_NJobs7500_CAF_NonSwap_filematch` (dedicated νe CC MEC sample) | νe/ν̄e CC, GENIE mode 10 (MEC), not ν–e signal, with a primary electron and `trueE > 0` |

All three also apply the standard spill cuts (`kStandardSpillCuts`).

**Caution about mixing samples:** the MEC sample is a "singles" sample, so its rate relative
to the nominal MC is arbitrary. The nominal background sample also already contains some
νe CC MEC events. If you merge naively, νe CC MEC ends up over-represented. Normalise the
samples before mixing them.

The file used for training is `transformer_ee/data/nova/magMomentAna/mag_moment_data.csv.xz`.
Which of the three samples it was built from, and in what proportions, is not recorded in the
repository. Record it alongside any result.

---

## 3. Training selection (reco cuts)

The training selection is a **loosened version of the analysis preselection**. The analysis
values are in Table 12 of `sarahTechNote.pdf`. The cuts are loosened for two reasons:

- the model gets more training events, including events near the edges of the selected region;
- the model is not trained only on events that a hard cut has already shaped, which would bias
  its energy predictions near those cut edges.

Every cut is computed on the elastic-vertex FuzzyK prongs (`vtx.elastic.fuzzyk`). Where a cut
uses "the leading prong", that is `png[0]`.

| Cut | Variable (novasoft) | What it is | Training value | Analysis value |
|-----|---------------------|------------|----------------|----------------|
| Valid vertex | `vtx.elastic.IsValid` | An elastic-arms vertex was reconstructed | required | required |
| Has a prong | `nuone::knpng` | Number of FuzzyK prongs | > 0 | > 0 |
| Slice timing | `nuone::ktimeCut` | Closest other slice is more than about 25 ns away (removes pile-up) | same as analysis | −24 / +25 ns window vetoed |
| Longest prong | `nuone::kfLongestProng` | Length of the longest prong | 0 ≤ L < **800 cm** | < 600 cm |
| Planes | `nuone::kNPlane` | Number of planes crossed by the longest prong | < **120** | < 95 |
| Cells | `nuone::kNCell` | Total hits in all prong showers | < **600** | < 200 |
| Fiducial | `nuone::knuoneFiducial` | Vertex inside the ν–e fiducial box (tech note Table 7) | same as analysis | same |
| Containment | `nuone::kcontainment` | All prongs inside the containment box (tech note Table 7) | same as analysis | same |
| Shower energy fraction | `nuone::kShwEFrac` | Fraction of slice energy in the leading shower | > **0.5** | > 0.8 |
| Vertex energy | `nuone::kEvtx` | Energy deposited near the vertex (GeV) | < **0.05 GeV** | < 0.016 GeV |
| Gap | `nuone::kGap` | Distance from the vertex to the start of the leading shower | < **20 cm** | < 10 cm |
| Shower energy | `nuone::kShowerE` | Calorimetric energy of the leading shower (GeV) | **0.1 – 10 GeV** | 0.3 – 5 GeV |
| νe-on-e CNN | `nuone::knuoneid` | ν–e classifier score | **not applied** | > 0.73 |
| e/π⁰ CNN | `nuone::kepi0id` | Electron vs π⁰ classifier score | **not applied** | > 0.92 |
| E·θ² | `nuone::ketheta2` | Leading-shower energy × (angle to beam)² | **not applied** | < 0.005 GeV·rad² |

Values in **bold** are where training is looser than the analysis. These thresholds are
proposed starting points, not tuned or validated values.

### Analysis cut flags (for evaluation)

The analysis cuts are also computed and written to the CSV as pass/fail columns, so results
can be shown on exactly the events the analysis uses:

- `passAnaPresel`: the full Table 12 preselection (analysis column above, without the CNN and
  E·θ² cuts).
- `passAnaFull`: preselection **and** both CNN cuts **and** E·θ² < 0.005.

These two columns are not model inputs. To compare with the standard estimator, use the test
events that have `passAnaFull == 1`.

---

## 4. Training variables (model inputs)

The model sees two kinds of input:

- a **set of prongs**, with the same 27 numbers for each prong;
- **11 per-slice numbers**.

### 4a. Per-prong ("vector") inputs: 27 per prong

These are read from the elastic-vertex FuzzyK prongs. The model uses up to
`max_num_prongs = 10` prongs per slice, in the order they are stored in the CAF. Slices with
fewer prongs are padded and the padding is masked out. Prongs beyond the tenth are dropped.

**Geometry**

| Variable | Meaning |
|----------|---------|
| `png.dir.x`, `png.dir.y`, `png.dir.z` | Prong direction (unit vector, detector coordinates) |
| `png.start.x`, `png.start.y`, `png.start.z` | Prong start point (cm) |
| `png.len` | Prong length (cm) |

**Hits and energy**

| Variable | Meaning |
|----------|---------|
| `png.calE` | Calorimetric energy of the prong (GeV) |
| `png.nhit` | Number of hits in the prong |
| `png.nhitx`, `png.nhity` | Hits in the X-view and Y-view planes |
| `png.nplane` | Number of planes the prong spans |

**Break-point fitter (BPF) track fits.** Each prong is fitted three times, under a different
particle hypothesis each time: index **0 = proton**, **1 = pion**, **2 = muon**. For each
hypothesis k:

| Variable | Meaning |
|----------|---------|
| `png.bpf[k].energy` | Fitted particle energy under that hypothesis (GeV) |
| `png.bpf[k].overlapE` | Energy shared with other prongs |
| `png.bpf[k].momentum.x/y/z` | Fitted momentum components |

All 15 BPF values for a prong are set to **0 unless all three fits are valid** for that prong.
That is the same rule as the standard novasoft transformer helper
(`3FlavorAna/Vars/TransformerEHelperVars`).

### 4b. Per-slice ("scalar") inputs: 11

| Variable | Meaning | Source |
|----------|---------|--------|
| `calE` | Total calorimetric energy of the slice (GeV) | `slc.calE` |
| `remPngCalE` | Slice energy not assigned to any prong: `slc.calE − Σ png.calE` | computed |
| `orphCalE` | Energy of hits not attached to the vertex (orphaned hits) | `vtx.elastic.fuzzyk.orphCalE` |
| `nHit` | Number of hits in the slice | `kNHit` |
| `lowGain` | Low-gain-channel indicator, from the novasoft transformer helper | `transformer_cafana::kLowGain` |
| `shwCalE` | Calorimetric energy of the leading shower (GeV). The analysis uses this directly as its electron-energy estimate. | `nuone::kShowerE` |
| `theta` | Angle between the leading prong and the NuMI beam direction (rad) | `nuone::kMyAngle` |
| `nPng` | Number of prongs | `nuone::knpng` |
| `shwEFrac` | Fraction of slice energy in the leading shower | `nuone::kShwEFrac` |
| `vtxE` | Energy near the vertex (GeV) | `nuone::kEvtx` |
| `gap` | Vertex-to-shower gap (cm) | `nuone::kGap` |

The last four are also cut variables (section 3). They are given to the model as inputs
because the training cuts on them are loose, so they still vary enough to carry information.

### 4c. Columns that are *not* inputs

These are carried through to the test-set output (`test_eval_columns.parquet`) for evaluation
only:

- **Standard estimators, for comparison:** `nueRecoLepE` (`kEME_2024`, the 2024 NOvA
  electromagnetic-energy estimator), `nueRecoE` (`kNueEnergy2024`, the 2024 νe energy
  estimator), and `shwCalE`.
- **Cut flags:** `passAnaPresel`, `passAnaFull`.
- **Truth category:** `isNuoneSig`, `isNueCC`, `isNumuCC`, `isNC`, `mode` (GENIE interaction
  mode).
- **Event identifiers:** `run`, `subrun`, `evt`, `subevt`.

Variables available in the CAF but deliberately not used include the CVN particle scores
(`png.cvnpart.*`, empty in these prod5.1 files) and `coarseTiming` (always 0 in the ND).

---

## 5. How the data are used in training

- **Split:** the events are shuffled with seed 0, then 76% go to training, 4% to validation
  and 20% to test.
- **Normalisation:** each input is standardised to zero mean and unit spread. The mean and
  standard deviation come from the **training set only** and are then applied to the
  validation and test sets.
- **Event weights:** `FlatSpectraWeights` is applied to the first target, `trueLepE`
  (50 bins, 0.1–10 GeV, α = 0.05). Events in densely populated energy bins are weighted down,
  so the model does not just learn the most common energy. Results should still be evaluated
  on the natural, unweighted spectrum.
- **Loss:** both targets get equal weight (0.5 each). The loss is the mean absolute
  percentage error, |pred − true| / true:
  - for `trueLepE` the *masked* version is used, which skips events with `trueLepE ≤ 0`, so
    background events with no electron contribute nothing to the electron-energy loss;
  - for `trueE` the plain version is used.
- **Noise augmentation:** during training only, the energy-like inputs are multiplied by a
  random factor of about 1 ± 0.2 (Gaussian, mean 0, σ = 0.2). These inputs are `png.calE`,
  the three `png.bpf[k].overlapE`, `calE`, `orphCalE`, `remPngCalE` and `shwCalE`. This makes
  the model less sensitive to the detector's energy scale. See `docs/noise.md`.

---

## 6. Points to keep in mind

- These samples are from **prod5.1** reconstruction. Using the model on a different
  production requires checking that the inputs have the same distributions.
- The model is trained on a looser selection than the analysis uses. Always quote its
  performance on `passAnaFull` events, compared with `nueRecoLepE` / `shwCalE` on the same
  events.
- The training thresholds in section 3 have not been optimised. Changing them means editing
  **all three** extractor macros together.
