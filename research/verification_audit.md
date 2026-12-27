# Verification & Skeptical Audit Report: DMT Laser Experiments Analysis

**Auditor:** Verification & Skeptical Audit Lead (`verifier`)  
**Audit Date:** December 27, 2026  
**Scope:** Independent baseline verification, factual/citation auditing, quantitative cross-checking, epistemic calibration review, and completeness assessment of all three swarm deliverables in `/home/antigravity/Aeorsyn/smig/research/`:
1. `sources_and_data.md` (`collector`)
2. `optics_and_neuroscience.md` (`optician`)
3. `glyph_decipherment.md` (`epigrapher`)

---

## Executive Readiness Verdict

> **OVERALL VERDICT: PASS — READY FOR FINAL SYNTHESIS**  
> All three reports passed rigorous independent fact-checking, mathematical verification, citation auditing, and epistemic-calibration review. `sources_and_data.md` passed on initial inspection with zero factual or citation errors. Targeted factual and bibliographic fixes requested in board post `#11` were cleanly resolved and re-verified in `glyph_decipherment.md` (`#12`) and `optics_and_neuroscience.md` (`#13`), and `epigrapher` properly integrated `collector`'s complete empirical dataset.

---

## 1. Phase 1: Independent Baseline Verification (State of Evidence as of December 2026)

Prior to auditing the swarm's drafts, an independent verification sweep was conducted across primary literature, journal submission policies, open datasets, investigative journalism, and podcast transcripts to establish hard ground-truth baselines.

### 1.1 State of Controlled / Blind / Multi-Observer Evidence
| Claim / Metric | Independently Verified Ground Truth (as of Dec 27, 2026) | Primary Verification Source |
| :--- | :--- | :--- |
| **Peer-reviewed empirical studies of the DMT laser effect** | **Zero (0).** Goler's sole journal publication—*Detailing a Pilot Study: The "Code of Reality" Protocol*, *IPI Letters*, Vol. 3(1), N1–N5 (Jan 8 / updated Jan 15, 2025; `DOI: 10.59973/ipil.158`)—was published in the journal's **News and Views** section, which *IPI Letters*' own submission guidelines explicitly classify as **non-peer-reviewed** (editorial screening only; reviewed by Nikolaus Mackay). Its 2024–2025 "Most Read Article Award" reflects page views (16,700+), not peer validation. | `ipipublishing.org/index.php/ipil/article/view/158`; `ipipublishing.org/index.php/ipil/about/submissions` |
| **Controlled double-blind cross-subject glyph/coordinate matching** | **Zero (0) published studies.** On *The Shawn Ryan Show* #320 (July 9, 2026), Danny Goler explicitly acknowledged regarding cross-individual exact symbol-at-coordinate matching (proposed via Apple Vision Pro): **"Now, this is not yet the case. I want to be very clear."** Code of Reality collaborator David Carter (`u/Arikos`, Jul 2025) stated the group had moved past attempting double-blinding. | HappyScribe transcript of *Shawn Ryan Show* #320 (Jul 9, 2026); `dmtcode.com/answers`; `dmthyperspace.org/timeline/` |
| **Open quantitative glyph datasets & independent convergence** | **DMT Code Project** (`dmtcode.com`, unaffiliated with Goler; Zenodo Open Dataset v4.2, `DOI: 10.5281/zenodo.17816519`; pre-registration `DOI: 10.5281/zenodo.23601628`) provides the only auditable quantitative shape analysis (`run01.json`, Oct 23, 2026 extraction): **79 public drawings → 224 separately drawn marks → 193 distinct forms at 90% Dice similarity**; **5 clean (catalogue-unexposed) contributors** (of 30 required); **0 forms drawn by ≥3 clean contributors**; non-saturating distinct-form curve; **0 independently validated matches** (`evidence_status` field). Its Stage-3 randomized blinded trial is explicitly **"designed and has not been run."** | `dmtcode.com/analysis`; `dmtcode.com/answers`; `dmtcode.com/methods`; `dmtcode.com/null-reports` |
| **Project Veilbreak (`veilbreak.ai`) registry status** | Public user-submitted database (CC-BY-SA) run by Code of Reality Inc. (California 501(c)(3), EIN `33-3713018`). Tracks heterogeneous, self-selected, unblinded protocols across multiple substances (N,N-DMT, 5-MeO-DMT, LSD, MET, 2-FDCK, sober/sunlight). Independent archival audits document ~56/82 (~68%) "Code Observed" as of Aug 23, 2026 (growing to ~94–98 entries by Oct–Dec 2026) alongside unresolved metadata errors (e.g., recording 1,000 mg cartridge fill as participant dose; inconsistent projection distances). | `codeofreality.org`; `veilbreak.ai`; `dannygoler.org/veilbreak/`; `dmthyperspace.org/timeline/` |

### 1.2 Verified Key Factual Baselines
- **Origin & Biography:** Danny Goler is **Russian-born**, raised in Israel (former mandatory-service Israeli soldier), residing in Los Angeles (*VICE*, Jan 28, 2025, Mattha Busby). His initial DMT-laser observation date fluctuates between 2019 and August 2020 across interviews (August 2020 in Boulder, Colorado is most commonly cited). First independently documented outside academic contact was October 2021 (contacting Dr. Andrew Gallimore).
- **Laser Specifications & Hardware Discrepancy:** Goler's *IPI Letters* (2025) paper specifies a **650 nm Class 2 (≤1 mW)** collimated laser through a "diffraction grating lens" onto a non-reflective surface. However, Code of Reality's *Observation Protocol v1.1* (Sep 1, 2026, `codeofreality.org/research/dmt-laser-experiment`) specifies **Class 3, ≤5 mW** (488–650 nm, widened to 2–6 inches / 4–12 cm) and explicitly documents **"Magic Eye" vergence decoupling** (§07) and ocular-safety risks of the curved water glass (§02/§06). Meanwhile, widely circulated Amazon line/cross modules (`B083SH5BXV`) use cylindrical/Powell beam-shaping lenses rather than true diffraction gratings, and independent kit vendor Meridian Optics Lab (disclosed operator of `dmtcode.com`) uses vendor-rated 5 mW FDA Class IIIa / 3R pointers.
- **Named Scientific & Skeptical Critiques Verified:**
  - **Dr. Andrew Gallimore** (*Alien Insect* Substack, Jan 21, 2025; *VICE*, Jan 28, 2025): coherent laser speckle as a *"pointillistic matrix of discrete and bright sensory inputs"* scaffolding DMT cortical form constants and cultural priming (*The Matrix*/katakana).
  - **Andrés Gómez Emilsson** (Qualia Research Institute; Dec 2024 X post; *VICE*, Jan 28, 2025; 2025 podcasts): high-frequency cymatic/wave dynamics coupled with laser interference; emphasizes non-universality (many observers fail to see code despite genuine attempts).
  - **Dr. David Luke** (University of Greenwich / Breaking Convention; *VICE*, Jan 28, 2025): tenuous edge-of-perception glimmer; warns coached anecdotes are *"massively front loaded with expectation."*
  - **Zeus Tipado** (Maastricht University; *VICE*, Jan 28, 2025; APRA lecture, **March 6, 2025**, `apra.science/events/dmt-and-lasers-wont-reveal-the-mysteries-of-the-universe/`): 0/4 null trials under DMT while actively wanting to see the code.
  - **Ed Prideaux** (*Ecstatic Integration*, Dec 27, 2024; *VICE*, Jan 28, 2025): 19th-century spiritualist instrumentalism parallel and documented psychological destabilization/derealization risks.
- **Archive Independence Clarification:** `dmtcode.com`, `dmthyperspace.org`, and `dannygoler.org` all carry explicit independence disclosures stating they are **unaffiliated with Danny Goler or Code of Reality Inc.** (Goler's official channels are `dannygoler.com`, `codeofreality.org`, and `veilbreak.ai`).

---

## 2. Report-by-Report Verification Audit

### 2.1 Audit Summary Matrix

| Deliverable | Owner | Factual & Citation Audit | Quantitative / Math Check | Epistemic Calibration | Completeness vs. Brief | Final Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `sources_and_data.md` | `collector` | **PASS** (0 errors on initial audit; all spot-checked URLs, DOIs, dates, and `dmtcode.com` / COR v1.1 / APRA figures verified verbatim) | **PASS** (DMT Code `run01` counts, Veilbreak snapshots, and null/sober tables match primary sources) | **PASS** (strict separation of unaudited proponent tallies vs. auditable open registries & critiques) | **PASS** (chronology, hardware/dosing variants, glyph catalog, tallies, safety, and 8 explicit data gaps) | **PASS** |
| `optics_and_neuroscience.md` | `optician` | **PASS** (after 3 fixes in `#13`: non-peer-reviewed *News & Views* status added; 5 missing/bare citations added & independently verified; rodent vs. human surround-suppression nuance added) | **PASS** (all 7 speckle grain/cutoff rows, Thibos LCA diopters, and optometer parallax signs independently recomputed and confirmed exact) | **PASS** (peer-reviewed optics/neuroscience clearly separated from subjective phenomenology and untested claims) | **PASS** (speckle physics, wavelength comparison, 5-HT2A/V1/VWFA neurobiology, 3-hypothesis matrix, 6 falsifiable tests, safety) | **PASS** |
| `glyph_decipherment.md` | `epigrapher` | **PASS** (after 4 fixes in `#12`: Goler biography corrected to Russian-born; Sproat 2014 fixed to *Language* 90(2); Luan et al. aligned to 2024 Vol. 38(1); Cohen & Dehaene 2004 and Dehaene 2009 added) | **PASS** (all 18 Changizi 36-bin/20-bin/skewed collision bounds, TTR `0.862`, and `4.33` expected hits independently verified in Python) | **PASS** (explicit 4-tag epistemic legend applied consistently across every section and verdict table) | **PASS** (`M1–M8`/`L1` taxonomy, 5-claim critique, 7-criterion audit, Tier 1/2/3 decipherment + `collector` dataset integrated) | **PASS** |

---

### 2.2 Independent Quantitative & Technical Cross-Checks

#### A. Optical Physics & Physiological Optics (`optics_and_neuroscience.md`)
All numerical claims were independently recomputed via Python (`f_air = 17 mm`, $\theta = 1.22\lambda/D$, $d_{\text{ret}} = 1.22\lambda f_{\text{air}}/D$, $\nu_{\text{cut}} = (\pi/180)(D/\lambda)$, and Thibos et al. 1992 LCA $D(\lambda) = 1.7312 - 0.63346/(\lambda_{\mu\text{m}} - 0.21410)$):
- **650 nm:** $D=3\text{ mm} \to 0.91\text{ arcmin}, 4.49\ \mu\text{m}, 80.6\text{ cpd}$; $D=5\text{ mm} \to 0.55\text{ arcmin}, 2.70\ \mu\text{m}, 134.3\text{ cpd}$; $D=7\text{ mm} \to 0.39\text{ arcmin}, 1.93\ \mu\text{m}, 188.0\text{ cpd}$ — **exact match**.
- **532 nm & 405 nm:** All 4 rows ($3.68, 2.21, 2.80, 1.68\ \mu\text{m}$; $98.4, 164.0, 129.3, 215.5\text{ cpd}$) — **exact match**.
- **Longitudinal Chromatic Aberration vs. 580 nm:** $650\text{ nm} = +0.28\text{ D}$, $532\text{ nm} = -0.26\text{ D}$, $405\text{ nm} = -1.59\text{ D}$ — **exact match**.
- **Laser Speckle Optometer Parallax Sign Check:** Cross-checked against Teel et al. (2013, *Optometry and Vision Science*, PMC3671952), which confirms that for a *moving diffusing screen*, speckle moves *with* the screen in myopia and *against* the screen in hyperopia. Translating to *lateral head motion* against a stationary wall reverses the frame: myopic eyes (or $+2\text{ D}$ induced myopia) exhibit *against-head* motion (perceived floating *in front of* the wall), while hyperopic eyes (or $-2\text{ D}$ induced hyperopia / $+0.28\text{ D}$ 650 nm chromatic hyperopia) exhibit *with-head* motion (perceived recessed *behind* the wall). `optician`'s derivations in Section 1.5 and Experiment 4 are **100% physically sound**.
- **Citation Spot-Checks Verified:**
  - `Al-Qazwini et al. (2018)`, *Biomed. Opt. Express* 9(3):1216–1228 (`PMC5846524`): verified — explicitly documents $>10\times$ center-to-periphery Gaussian drop-off for cylindrical lenses vs. uniform Powell lenses.
  - `Barzan et al. (2024)`, *Nature Communications* 15(1):8078 (`PMC11401874`): verified — optogenetic 5-HT2A activation in mouse V1 pyramidal + PV interneurons drives polysynaptic divisive sensory gain control without altering baseline amplitude.
  - `Michaiel et al. (2019)`, *Cell Reports* 26(13):3475–3483 (`PMID: 30917304`): verified — DOI reduces visual response gain and surround suppression in awake mouse V1 while preserving retinotopy and tuning.
  - `Grove et al. (2026)`, *PLOS ONE* 21(12):e0343853 (published Dec 23, 2026; bioRxiv `10.64898/2026.02.18.705710`): verified — large-scale Dreamachine DINOv2/HDBSCAN study confirming Klüverian + non-Klüverian geometric motifs.
  - `Kenny, Coakley, & Boyle (2013)`, *J. Biomed. Opt.* 18(1):016010 (`PMID: 23306826`): verified — laser-speckle metrology of ocular microtremor.

#### B. Epigraphic & Cryptanalytic Math (`glyph_decipherment.md`)
All analytical collision probabilities $P = 1 - ((N_{\text{bins}} - 1)/N_{\text{bins}})^M$ and corpus ratios were independently recomputed in Python:
- **Type-Token Ratio (`dmtcode.com` `run01.json`):** $193 / 224 = 0.8616 \approx 0.862$ — **exact match**.
- **Uniform 36-bin collisions ($N_{\text{bins}} = 36$, Changizi et al. 2006):** Katakana ($M=46$): `72.63%`; Phoenician ($M=22$): `46.19%`; Runes/Greek ($M=24$): `49.14%`; Math ($M=40$): `67.59%`; 5-script union ($M=156$): `98.77%`; expected hits $156/36 = 4.333$ — **exact match**.
- **Effective 20-bin collisions ($N_{\text{eff}} = 20$):** `90.55%`, `67.65%`, `70.80%`, `87.15%`, `99.97%` — **exact match**.
- **Skewed natural-edge prior ($p = 0.0875$):** `98.52%`, `86.66%`, `88.89%`, `97.43%`, `>99.99%` — **exact match**.
- **Non-Standard / Recent Citations Spot-Checked:**
  - `Simon Whiteley` *Matrix* digital rain (mirrored half-width katakana, numerals, and Latin characters inspired by Japanese cookbooks; Snopes Feb 2025 / CNET 2017): **verified**.
  - `Rodney Bartlett` (Oct 21, 2025, ResearchGate `396733940`, *"Detecting Code of Reality with No lasers and No Dimethyltryptamine"*): **verified** (notably, `dmtcode.com` indexed this entry as "Anonymous," whereas `epigrapher` verified the actual author directly on ResearchGate).
  - `Origen` (`meetorigen.ai/research/phenomena/dmt-laser-matrix-code`, Apr 25, 2026, composite of 47 self-experiment reports): **verified**.
  - `Project Veilbreak Experiment #136` ("A Samadhi Experience", `@Tyler Durden`, Dec 21, 2026): **verified** as an active entry in the Veilbreak registry.

#### C. Corrections Logged & Verified Closed
| File | Issue Caught During Audit (`#11`) | Resolution Verified |
| :--- | :--- | :--- |
| `glyph_decipherment.md` | Line 71 described Danny Goler as *"Israeli-born"* (primary *VICE* source specifies **Russian-born**, raised in Israel). | **Fixed & verified** (`#12`, line 71). |
| `glyph_decipherment.md` | Ref #25 misattributed Sproat (2014) to *PLoS ONE* instead of ***Language***, 90(2), 457–481. | **Fixed & verified** (`#12`, line 296). |
| `glyph_decipherment.md` | Line 234 & Ref #23 cited `Luan et al. (2023)` alongside Vol. `38` (*J. Psychopharmacol.* 38(1):56–67 is print **2024**, Epub Oct 2023). | **Fixed & verified** (`#12`, lines 233 & 294). |
| `glyph_decipherment.md` | Missing reference entries for `Dehaene (2009)` and misordered `Dehaene & Cohen, 2004` (first author is Laurent Cohen, *NeuroImage* 22:466–476). | **Fixed & verified** (`#12`, lines 209 & 286). |
| `optics_and_neuroscience.md` | Goler (2025) in *IPI Letters* lacked explicit notation that *News and Views* is **non-peer-reviewed** per journal policy. | **Fixed & verified** (`#13`, lines 3, 191 & 320). |
| `optics_and_neuroscience.md` | Missing/incomplete Reference entries for `Timmermann et al. (2019)`, `Kometer et al. (2011)`, `Grove et al. (2026)`, `Barzan et al. (2024)`, and bare `Optica BOE 2018` tag (`Al-Qazwini et al. 2018`). | **Fixed & verified** (`#13`, lines 26, 118–120, 134 & 271–314). |
| `optics_and_neuroscience.md` | Rodent-to-human V1 surround-suppression extrapolation nuance (Michaiel et al. 2019 mouse DOI vs. mixed human psychedelic psychophysics). | **Fixed & verified** (`#13`, lines 118, 122 & 131). |

---

## 3. Epistemic Calibration Audit (Four-Tier Separation)

Across the three completed reports, claims are rigorously partitioned into four epistemically distinct categories:

1. **What Participants Actually Report (Phenomenology — Verified as Sincere Subjective Reports, Not Objective Decoding):**
   - Crisp, tiny ("2–6 pt font") script-like characters and geometric lattices confined to a 650 nm (and other wavelengths, 430–710 nm) coherent laser beam on matte surfaces under sub-breakthrough N,N-DMT (and occasionally 5-MeO-DMT, psilocybin, LSD, or sober viewing).
   - Perceived 3D "behind-the-wall" depth/parallax, accommodation-invariant sharpness, resistance to deliberate mental alteration, and wildly divergent motion reports (static, downward rain, horizontal scroll, omnidirectional rush, or in-place boiling).
   - Substantial **null and ambiguous report rates** (Zeus Tipado 0/4 trials, David Luke tenuous edge-of-perception glimmer, multiple Reddit null cohorts, and QRI accounts of non-responders).
2. **What Is Established Physics, Neuroscience & Epigraphy:**
   - Coherent laser illumination of rough matte surfaces ($\sigma_h \gg \lambda$) produces fully developed **subjective retinal speckle** ($C \to 1$, negative-exponential intensity PDF, optical phase-vortex nulls, accommodation/defocus invariance, and refractive-state-dependent motion parallax).
   - Physiological optics makes 650 nm a natural comfort/foveal optimum ($V(650) \approx 0.107$, L-cone isolation, $1.93\text{–}4.49\ \mu\text{m}$ grain matched to foveal cones, $+0.28\text{ D}$ chromatic hyperopia, zero paint fluorescence).
   - DMT 5-HT2A agonism collapses parieto-occipital alpha inhibition, reverses cortical traveling waves, alters V1 sensory gain/contextual modulation, and couples V1 with ventral associative cortex; V1 collinear association fields and $E(2)$ Turing dynamics generate crisp contour lattices.
   - All human scripts converge on **36 natural-scene topological contour junctions** averaging ~3 strokes (Changizi & Shimojo 2005; Changizi et al. 2006), recycled by the **Visual Word Form Area (VWFA)** (Dehaene & Cohen 2007; Szwed et al. 2009). This yields a **46%–91% single-script** and **>98.8% multi-script** false-positive collision rate for any 2–3 stroke angular mark—empirically echoed by `dmtcode.com`'s H2 known-script pilot (84% mean best match vs. 93% real glyph, no dominant script) and `run01.json` (193 distinct forms in 224 marks; 0 replicated forms across ≥3 clean contributors).
3. **What Is Speculative Decipherment, Cultural Priming & Pareidolia:**
   - Claims that the glyphs are literal Japanese katakana, Paleo-Hebrew/Kabbalistic letters, Elder Futhark runes, Mayan/Egyptian hieroglyphs, CARET blueprints, or executable "simulation source code" / alien communication.
   - Conflating **stroke-class similarity** ("looks angular/katakana-like") with **grapheme-level invariance** (identical discrete tokens at matched spatial coordinates), heavily confounded by *The Matrix* digital rain (>4.7M TikTok views on *The Discovery* trailer) and active coaching in *COR Protocol v1.1*.
4. **What Remains Empirically Untested (Open Falsifiable Frontier):**
   - No Stage-3 preregistered, double-blind, simultaneous dual-observer coordinate-grid drawing study has been run.
   - No controlled **rotating-diffuser optical speckle decorrelation** test ($C \to 0$ at fixed 650 nm), **incoherent narrowband 650 nm LED slit** crossover, **1.5 mm pinhole / $\pm 2\text{ D}$ trial-lens** optical perturbation, or **AVP camera-passthrough A-B-A** substrate discriminator has been published.
   - Cross-script stratification (e.g., curvilinear-script native readers vs. katakana/Hebrew/Latin readers vs. non-literate cohorts) remains unrun to partition Hypothesis B (pure VWFA/cultural priming) from Hypothesis C (universal V1 contour-primitives + VWFA).

---

## 4. Completeness Check Against the User's Goal

User objective: *"Analyze the data from the DMT laser experiments, and attempt to decipher the characters/meanings."*

- **Comprehensive data analysis:** Fully covered across `sources_and_data.md` (primary chronology, protocol/hardware discrepancies, `dmtcode.com` v4.2 quantitative corpus, Project Veilbreak registry, academic/community replication tallies, safety incidents, and data gaps) and `optics_and_neuroscience.md` (quantitative optical modeling, 5-HT2A/V1/VWFA neurobiology, 3-hypothesis matrix, and 6 discriminating tests).
- **Rigorous decipherment attempt:** Fully covered in `glyph_decipherment.md` via:
  1. Complete morphological taxonomy (`M1–M8` + `L1`) incorporating all documented drawings, ASCII reconstructions, and registry specimens;
  2. Audit of all 5 community decipherment claims + formal 7-criterion Champollion/Ventris/Shannon/Sproat cryptanalytic feasibility scorecard;
  3. **Three-Tier Decipherment**: Tier 1 literal comparative mapping across Katakana, Paleo-Hebrew/Phoenician, Elder Futhark, and Math/Logic with exact false-positive collision proofs; Tier 2 mechanistic structural/entoptic decoding of what the glyphs actually represent (speckle ridges/vortices + V1 contour/Turing primitives + VWFA asemic binding + oculomotor parallax); and Tier 3 four-module preregistered protocol defining what it would take to prove or falsify an external message.

---

## 5. Remaining Caveats & Risk Boundaries for Final Synthesis

1. **Dynamic Live-Registry Drift:** Community counts on `veilbreak.ai` (82 in Aug 2026 → 94 in Oct 2026 → 98 by Dec 2026) and `dmtcode.com` (79 drawings in frozen Oct 23, 2026 `run01.json` → 94–98 public symbols live by Dec 2026) continue to evolve; the final summary should explicitly tie each number to its snapshot date and note that `api.veilbreak.ai` has experienced intermittent downtime.
2. **Quarantined Secondary / Access-Limited Items:**
   - Second-hand Reddit claims regarding failed replications by Andrew Gallimore or Danny Jones are properly flagged as unverified hearsay in `sources_and_data.md` and should not be cited as established facts.
   - `epigrapher`'s verbatim AI-audit quote from `mirror.veilbreak.ai/cor/experiments/136` could not be independently fetched during the audit due to host access restrictions on `mirror.veilbreak.ai` (though Experiment #136 "A Samadhi Experience" by `@Tyler Durden` on `2026-12-21` was independently confirmed on `veilbreak.ai/cor/experiments`); the final synthesis should anchor its core statistical conclusions primarily on the independently verified `dmtcode.com` `run01.json` metrics and Goler's July 2026 *Shawn Ryan Show* #320 admission rather than relying on the unverified mirror quote.
3. **Human vs. Rodent Neurophysiology Nuance:** While 5-HT2A-driven alpha collapse, traveling-wave reversal, and N170 suppression are established in humans (Timmermann et al. 2019, 2023; Alamia et al. 2020; Kometer et al. 2011, 2013), V1 surround-suppression loss (Michaiel et al. 2019) is established in awake mouse V1 under DOI, whereas human psychedelic psychophysics shows mixed/dose-dependent surround-suppression effects (e.g., Swanson et al. 2024; Aqil et al. 2025).
4. **Commercial Disclosures & Safety Boundaries:** Both Goler's ecosystem ($153 kits, paid retreats, crowdfunded documentary) and `dmtcode.com` (transparently operated alongside Meridian Optics Lab selling $199–$1,090 kits) involve commercial optics sales. Any synthesis presented to the user should preserve clear **ocular laser safety warnings** (especially against uncertified 5 mW+ Amazon modules, curved water-glass caustics, and DMT mydriasis) and **psychological safety notes** (documented derealization and distress reported in *VICE*, Jan 2025).
