# Changelog

All notable updates to **Scora** are documented here.

## v1.3.2 (December 2026)

Maintenance, accuracy, and visualization upgrade bundling **`PandaMap 4.18.0`**, standalone sub-panel exports for **Publication Plate (`A`–`D`)** and **Full Graphical Report (`A`–`E`)**, end-to-end **Base Engine** propagation across every Excel sheet, and **8 fully audited multilingual PDF manuals**.

### Added & Upgraded
- **`PandaMap 4.17.5 → 4.18.0` (MIT, zero new dependencies):** Realistic solvent-accessibility calculation now ignores explicit hydrogens (PR #31) for more consistent solvent halos on protonated docked complexes, and adds `save_panels=True`.
- **Standalone sub-panel exports (`pandamap_adapter.py`, `html_report_writer.py`):** Enabling *Publication Plate* or *Full Graphical Report* now also writes `<stem>_plate_panel_a..d.png` / `<stem>_report_panel_a..e.png` with ligand name and pose, exposed via `(A)`–`(D)` and `(A)`–`(E)` buttons in the offline `_PandaMap_Viewer.html` (guarded by explicit-parameter `inspect.signature` check).

### Fixed & Hardened (Independent Code & MedChem Audits)
- **Base Engine propagation (`excel_report_writer.py`, `report_writers/main_sheets.py`):** Fixed a silent fallback where `Best Poses`, `SAR`, `Physchem`, `MPO`, `Dashboard`, and custom charts always used the first active engine (`RDKit`) even when another base engine (e.g., `PandaMap`) was chosen for `Strategic Index`.
- **Atomic partial-failure cleanup & Windows filename safety (`pandamap_adapter.py`):** Mid-panel exceptions clean up the composite PNG and all sub-panels; `_safe_pose_stem()` now guards Windows reserved stems (`CON.`, `NUL.`, `COM1.`…); `PANDAMAP_NO_UPDATE_CHECK=1` moved to module scope.
- **`fpocket` stale cleanup & MPO disclaimer (`fpocket_adapter.py`, `report_writers/advanced_sheets.py`, all 8 `locales/*.json`):** Explicit `Rank == 1` selection and stale PyMOL pocket cleanup even when no pocket matches; dynamic MPO ref-only fallback disclaimer properly localized inside `"strings"` across all 8 languages; clearer `N=5` fallback log for invalid `Top N`.
- **8 refreshed PDF manuals (`44–50` pages, `12.04–12.62 MB`):** Fixed §3.1 `PFE` default description (enabled by default alongside `OVL (%)` and pocket coverage `%`), synced `PandaMap 4.18.0` + sub-panels + PR #31 + `fig_pipeline_architecture.png`, standardized `v1.3.1` historical MPO default notes across all 8 languages, and resolved every grammar, escaping, ordering (`Le Guilloux` before `Leach`), and cross-manual parity finding.
- **Verified:** `363/363` unit tests `OK`, live checkbox & feature E2E verification passing (`include_ref_in_mpo`, `base_engine=PandaMap`, `18` sub-panels, `0` formula errors), `check_locales.py` (`0` errors, `1,123` strings × `8` locales, `817/817` literal keys), PE checksums (`verify=True`), `8/8` JSON & PDF SHA-256 parity in `_internal/locales/`, bundled `fpocket.exe` (`rc=0`, 21 pockets on `2H44`), `pandamap-engine.exe` (`rc=0`), and clean GUI launch/exit for both `Scora.exe` and `Scora_v1.3.2_Portable.exe`.

## v1.3.1 (December 2026)

Polish patch adding user control over reference-ligand inclusion in **MPO**, clarifying GUI labels flagged by the academic review, replacing single static animation frames in all 8 manuals with **3-frame sequence strips**, and syncing §2.2 bundle sizes.

### Added & Improved
- **MPO reference-ligand toggle (`gui_state.py`, `gui_components/mpo_tab.py`, `report_writers/advanced_sheets.py`):** Added checkbox *Include reference ligand in μ and σ calculation (MPO)* (**unchecked by default**, matching Strategic Index: excludes `REF` from `μ`/`σ` and displays `REF` projected on row 1). Checking it restores full-pool `μ`/`σ` scaling; the Excel disclaimer updates automatically in both modes.
- **Clearer GUI & viewer labels across all 8 locales (`1,122` strings each):** Renamed *Cooperative Cliques* → *Contact Cliques / Clusters* (`Agrupamentos (Cliques) de Contatos`), *Secondary Structure Wiring* → *Secondary Structure Network* (`Rede de Estrutura Secundária`), and clarified the Custom Charts scope label to *All Ligands (best pose; all poses in box plot)*.
- **8 refreshed PDF manuals (`44–50` pages, `12.04–12.62 MB`):** Replaced the `G3b`/`G3d`/`G3f` static middle frames with wide horizontal **3-frame animation strips** (`0% → ~50% → 100%` for Stratigraphy and Peel-Back; `Floor → Core → Roof` for X-Ray Z-scan), synced the MPO toggle and renamed labels, and updated §2.2 bundle sizes (`~402 MB` / `~300 MB` / `~902 MB`).
- **Verified:** `358/358` unit tests passing (including new `include_ref_in_mpo=False` vs `True` regression test), `check_locales.py` (`0` errors, `1,122` strings × `8` locales, `817/817` literal keys), PE checksums (`verify=True`), `8/8` JSON & PDF SHA-256 parity in `_internal/locales/`, bundled `fpocket.exe` (`rc=0`, 21 pockets on `2H44`), `pandamap-engine.exe` (`rc=0`), and clean GUI launch/exit smoke tests.

## v1.3.0 (December 2026)

Major visualization expansion, independent code/academic auditing, and stress-tested hardening adding **27 new `PandaMap 4.17.5` post-docking visualizations** (`42` total selectable outputs), resolving a raw-mode `RingInfo` bug caught across `167` real ligands, and polishing all **8 multilingual PDF manuals (`44–50` pages, `49` cited references)**.

### Added (`PandaMap 4.17.5` Groups 3 & 4 — 42 Total Outputs)
- **Group 3 (7 new outputs — pocket stratigraphy, animated GIFs & 3D Cinema):** `3D Pocket Stratigraphy` (PNG + interactive HTML), `Stratigraphy Layers Animation` (offline GIF), `Azimuthal Peel-Back Dome` (PNG), `Peel-Back Dome Animation` (offline GIF), `X-Ray / Z Tomography` (PNG + interactive HTML), `Z-Scan Tomography Animation` (offline GIF), and `Interactive Three.js 3D Cinema` (online HTML opened safely in a new tab, preserving the offline viewer CSP).
- **Group 4 (20 new offline outputs):** `360° Pocket Origami`, `Pocket Cartesian Lattice`, `3-View Orthographic Atlas`, `360° Mollweide Projection`, `Chord / Circos Diagram`, `Cooperative Cliques`, `Secondary Structure Wiring`, `Escape Tunnel / Bottleneck`, `Mechanical Forces & Torque`, `Covalent Audit / Bürgi–Dunitz`, `Biophysical SAR Spectrum`, `ΔΔE & Steric Delta vs. Ref.`, `Ligand Contour Map`, `2D Pharmacophore Map`, `Bubble Contact Matrix`, `Sequence Track`, `Sankey Contact Flow`, `Geometry Check`, `Full Graphical Report`, and global `Campaign SAR Landscape` (sorted to top of `_PandaMap_Viewer.html`).
- **Clean output naming:** Complex PDB stems carry `<ligand>_p<pose>` (guarded against Windows reserved names and `..`) so `report_figure` and all outputs never show `tmp*` names.

### Fixed & Hardened (Stress Matrix + Independent Code Audit)
- **Raw-mode `ref_fp` `RingInfo` bug (`pipeline_setup.py`):** Fixed `RingInfo not initialized` during 2D Morgan fingerprint generation on `8HDH` (`CANAcocristalizada`) under `Raw Mode` (`preserve_protonation=True`).
- **Lightweight `campaign_sar` extraction (`pandamap_adapter.py`):** Eliminated keeping up to 24 full `HybridProtLigMapper` objects and temp PDB directories in RAM/disk simultaneously; added chain-qualified multichain labels, GOLD/lower-is-better polarity guard, ASCII PNG title (prevents CJK tofu), and `<2` / `>24` pose warnings.
- **Stale-output cleanup & cancellation:** Unlinks previous PNG/HTML/GIF files before each render, checks `draw_campaign_sar` return value, checks `cancel_event` before every renderer, passes `include_multipose=False` to `write_cinema_html`, and logs explicit `INFO`/`WARNING` messages for skipped prerequisites (ProLIF barcode without ProLIF, `metallo_map` without metals, `difference_diagram`/`diff_energy` without reference).
- **UI & HTML polish:** Removed dead `.camp-btn` CSS from the ProLIF viewer, enforced `Object.hasOwn(files, currentMode)` in the PandaMap viewer, and balanced `report_export_tab.py` checkbox grid columns to full width.
- **Portuguese terminology polish:** Standardized `Tensão Torsional` (with parenthetical note `tensão torcional`) and replaced `explode o bolso` / `explodida` wording with `divide o bolso` / `em camadas` / `separação das camadas`.

### Documentation & Verification
- **Independent medicinal chemistry review across all 8 PDF manuals (`44–50` pages):** Synced 21 verified scientific, chemical, statistical, and bibliographic improvements (including `ChemPLP/PLP`, linear angle scoring note, exact `constants.py` H-bond/metal/amidines/`F⁻` rules, `Status ADMET` 2D-only warning, `LE_dock` caveat, Morgan `radius=2, 1,024 bits`, `rdFreeSASA` `1.4 Å` probe with explicit Hs, pseudoreplication warnings, `Mecozzi & Rebek (1998)` capsule origin, inorganic `SO₄²⁻` & `ATP`, exact `pymol_writer.py` colors with `CYM` in `marine`, `Edelsbrunner & Mücke (1994)`, `Liang et al. (1998)`, `Kyte & Doolittle (1982)`, `Eisenberg et al. (1984)`, and alphabetical `Segall` before `Shrake & Rupley`), plus 26 new optimized PandaMap example plates (`41/41` images referenced, `0` bold tags, `0` em-dashes).
- **Verified:** `358/358` unit tests passing, `check_locales.py` (`0` errors, `1,121` strings × `8` locales), 5-scenario real stress matrix across all **3 test complexes and all 167 ligands** (`2H44` = 121, `8HDH` = 27, `6OB6` = 19; `0` exceptions, `0` Excel formula errors, `0` `tmp*` leaks, `0` leftover `scora_pm_*` dirs), PE checksums/timestamps (`verify=True`), `8/8` JSON & PDF SHA-256 parity in `_internal/locales/`, bundled `fpocket.exe` (`rc=0`, 21 pockets on `2H44`), `pandamap-engine.exe` (`rc=0`), and clean GUI launch/exit smoke tests for both `Scora.exe` and `Scora_v1.3.0_Portable.exe`.

## v1.2.1 (December 2026)

Minor patch release adding a customizable ranking-metric selector for **`PandaMap` offline diagram `Ref + Top N` selection**, matching the flexibility already available in `ProLIF` Barcode, Clustering, and PyMOL exports.

### Added & Improved
- **`PandaMap` `Top N Criterion` selector:** Added `top_n_criterion` in `PandaMapVisualOptions` (default `'Score Ponderado Final'`, auto-persisted in `.ini`) and a **`Top N Criterion:`** dropdown under `Scope:` / `Top N:` on the *Report & Export* tab exposing all `44` metrics in `constants.ALL_AVAILABLE_METRICS` (enabled only when diagrams are active and `Scope = Ref + Top N`, synced automatically on `.ini` load).
- **Refactored `select_pandamap_poses(...)`:** Respects automatic `Dock Score` direction (higher for GOLD, lower for AutoDock/Vina/Carsidock etc.), dynamic `PFE (Ligand Pocket Rank X) (%)` (target `55%`), `Total Hotspot Frequency` (from `hotspot_master`), deterministic tie-breaking, warning fallback for invalid criteria, and log reporting of the active criterion.
- **8 refreshed PDF manuals (`34–41` pages) & locales:** Updated version markers to `v1.2.1`, documented the `Top N Criterion` selector in all 8 languages (`1,046` strings × `8` locales, `0` errors in `check_locales.py`), and verified `355/355` unit tests, PE checksums/timestamps (`verify=True`), bundle SHA-256 parity, `fpocket.exe` (`rc=0`), `pandamap-engine.exe` (`rc=0`), and clean GUI launch/exit smoke tests.

## v1.2.0 (December 2026)

Feature and visualization upgrade introducing pocket lining residues, configurable consensus base-engine selection, official `ProLIF` interaction barcode plots with Top N / palette controls, **`PandaMap 4.17.5`** (with 5 new offline diagrams), and expanded 34–41 page multilingual PDF manuals featuring a 15-figure interpretation guide.

### Cavity Lining & Consensus Control
- **Pocket lining residues (`fpocket 4.2.5`):** Appended `"Pocket Residues"` as column `AA` in `Pocket Details` (omitting chain prefix for single-chain proteins, preserving `CHAIN:` for multichain, retaining promoted `MSE`, metals, and cofactors) and added a wrapped `A:I` card row below `Ligand Pocket Profile` with dynamic row height.
- **Base Engine selector (`Strategic Index` / `MPO` / Reports):** Added `Base Engine` dropdown in the configuration tab (`Automatic (first active)` default, or explicit `RDKit`/`ProLIF`/`ODDT`/`BINANA`/`PandaMap`) with `WARNING` log + automatic fallback if the chosen engine is inactive or yields no valid poses. The active base engine is recorded in `Strategic Summary` row `A15`.

### `ProLIF` Interaction Barcode Plot
- **Native barcode without re-running ProLIF:** Added `generate_prolif_barcode` (default `True`) using `prolif.plotting.barcode.Barcode` directly from existing ProLIF results, displaying `REF` first, localized Scora legend labels, subtle `#CBD5E1` residue dividers, saved to `hotspot_plots/prolif_barcode.png` and embedded in `Hotspots (ProLIF)`.
- **Dedicated GUI controls:** Pose mode (`All poses`, `Best pose per ligand`, `Ref + Top N poses`, `Top N per ligand`), `Top N` count, ranking criterion (respecting `higher`/`lower`/`target` direction + dynamic `PFE` and `Total Hotspot Frequency`), top residue limit (`30` default), and 14 color palettes (`ProLIF (Default)` + 13 matplotlib/seaborn palettes), with input validation and dynamic Excel subtitles (handling `no reference` cleanly).

### `PandaMap 4.17.5` Integration & Visual Guide
- **Upgraded `PandaMap` `4.16.0 → 4.17.5`:** Fixes duplicate PDB/PDBQT atom-name handling and adds formal-charge-aware electrostatics in `energy`/`esp` maps (MIT license, zero new runtime dependencies).
- **5 new optional offline diagrams (default `False`):** `Energy Attribution`, `Growth Map`, `ESP Map`, `Desolvation Map`, and `Bioisostere Map`, each generating a high-resolution `.png` plus companion offline `.html` data table linked from `<name>_PandaMap_Viewer.html`.
- **15-figure interpretation guide across all 8 PDF manuals:** Expanded §5.3 with a 15-row guide covering every PandaMap diagram (with honest empirical/heuristic caveats) and 11 new real example plates (`Fig. 4a–4d` and `Fig. 5a–5k`, clickable table links, preserving `Fig. 6–17` numbering). Updated §2.2 bundle sizes (`~375 MB` / `~274 MB` / `~873 MB`) and remaining `4.17.5` rule references.

### Bug Fixes & Verification
- Synced barcode widget states on `.ini` config load (`_sync_all_tabs`), validated `barcode_top_n` and `barcode_top_n_residues >= 1`, added missing `"Volume"` / `"Flexibility"` keys across all 8 locales, adjusted no-reference barcode subtitles, and fixed French colon spacing (`Moteur de base :` / `Résidus de la Poche :`).
- **Installer (`Scora_v1.2.0_Setup.exe`, `273.5 MB`)** and **Portable (`Scora_v1.2.0_Portable.exe`, `374.7 MB`)**, both verified with PE checksums/timestamps (`Scora.exe` and `Portable.exe` `verify=True`), zero `plyfile`/`pycasta`/`msms` leftovers, 8/8 JSON & PDF SHA-256 parity inside `dist/Scora/_internal/locales/`, bundled `fpocket.exe` (`rc=0`, 21 pockets on `2H44`) and `pandamap-engine.exe` (`rc=0`), and clean GUI launch/exit smoke tests.
- Verified with `354/354` unit tests passing, `check_locales.py` (`0` errors, `1,044` strings × `8` languages), and a `9/9` real-complex validation matrix (`2H44`, `8HDH`, `6OB6`, `1HVR`, `1AZM`, `3NXU`, `1CX2`, `2W26`).

## v1.1.0 (December 2026)

Major cavity-analysis upgrade replacing `PyCasta` with a statically linked Windows build of **`fpocket 4.2.5`** (MIT + Qhull), reducing unpacked bundle size by ~52 MB (~851 MB total) while adding spatial pose–pocket metrics, configurable Hotspots palettes, Best Poses selectors, and updated multilingual manuals.

### Cavity Detection & Pose–Pocket Metrics (`fpocket 4.2.5`)
- **Replaced `PyCasta` with `fpocket 4.2.5`:** Static Windows binary (`0.71 MB`, `KERNEL32.dll`/`msvcrt.dll` only) runs on the full protein even in Active Site `10 Å` mode, promoting `MSE`, expanded metals, and intact organometallic cofactors (`HEM`, `SF4`, `B12`) to `ATOM` records while excluding water and non-metallic organic buffers.
- **Full native descriptor table + `% Apolar SASA`:** `Pocket Details` lists reference `PFE (%)` and `OVL (%)` first (highlighting the matched **Ligand Pocket** in green), followed by all 19 native `fpocket` descriptors, derived `% Apolar SASA` (`Shrake & Rupley, 1973`), and a **Ligand Pocket Profile** summary block in the top banner and bottom card (with independent number formats and autofilter stopping cleanly before the card).
- **Hypothetical `PFE` note (`OVL = 0%`):** Clarified in the spreadsheet banner and all 8 manuals that `PFE` on cavities without the reference ligand represents the theoretical `Ligand Volume / Pocket Volume` ratio (useful to gauge fit in alternative/allosteric cavities).
- **5 Pocket × Pose metrics (per ligand/pose):**
  - `OVL (%)` (*on by default*): % of pose heavy atoms inside ≥ 1 pocket alpha sphere (`d ≤ r`).
  - `Pocket Coverage (%)` (*on by default*): % of pocket alpha spheres occupied by pose heavy atoms.
  - `Polar/Apolar Compatibility (%)` (*off by default*): polarity match between covered atoms and covering alpha spheres.
  - `Ligand/Pocket Length Ratio` (*off by default*, target `0.7`): max 3D heavy-atom span divided by max alpha-sphere pair distance.
  - `Charge Complementarity` (*off by default*): `q_lig × (−Pocket Charge Score)` based on explicit ligand formal charges.
- **Updated defaults & Target Snapshot:** `PFE` (target `55%`, Mecozzi & Rebek 1998), `OVL (%)`, and `Pocket Coverage (%)` start checked in MPO, Strategic Index (`W3`), Dashboard, and R-Group (`16` default Strategic Index metrics across `W1–W4`). Fixed receptor descriptors (`Normalized Flexibility`, `Pocket Polar Atoms (%)`, `Pocket Charge Score`, `Druggability Score`, `Volume`) display as context in `Target Snapshot` without entering single-run Z-Scores.

### GUI, Reporting & Visual Polish
- **`Best Poses` selectors:** Added optional unchecked criteria (`Ligand Efficiency`, `PFE [Ligand Pocket Rank X]`, `PFE [Rank 1]`, `OVL (%)`, `Pocket Coverage (%)`, `ΔG [PandaMap]`) plus clearer deduplication label (`Group into 1 row per ligand (tie-breaker: Final Weighted Score)`).
- **Hotspots color palette selector:** Choose from 13 palettes (`tab20c` default, `tab20b`, `tab20`, `Paired`, `Set2`, `Set3`, `colorblind`, `muted`, `deep`, `viridis`, `plasma`, `cividis`, `rocket`).
- **Strategic Summary layout & formatting fixes:** Removed blank columns in `Z × W` Decomposition (`A=Rank`, merged `B:C=Ligand`, `D=Pose`, `E=Super Score`, `F+=metrics`), increased wrapped header height (`48 pt`), removed redundant `Ligand Pocket Rank` column from `SAR Analysis`, fixed `+0` → `0` neutral `Pocket Charge Score`, and fixed integer regex rounding of `Volume ... (Rank X)` columns (`0.00` preserved).
- **Updated `W3` label & i18n:** Renamed `W3` weight label to `Volumetric / Pocket (PFE, OVL...)` noting `Charge Complementarity`, fixed `Pocket Details` row 1 banner i18n regex across all 7 non-Portuguese languages, and bumped About tab, window title, and installer to `v1.1`.
- **8 refreshed PDF manuals:** Added `fpocket` ranking formula (`Score` ≠ `Druggability Score`) and fixed-metrics interpretation table with clickable DOIs (`Schmidtke & Barril, 2010`; `Shrake & Rupley, 1973`), `PFE` vs. `OVL (%)` worked example, `Best Poses` curation guide, updated v1.1 Dashboard figures (Figures 7 & 9 with `OVL`, `Pocket Coverage`, and `PFE 46–64%` band), honest `_MEI*` portable DLL note, and `v1.1` cover badges.

### Packaging & Testing
- **Installer (`Scora_v1.1.0_Setup.exe`, `254.0 MB`)** and **Portable (`Scora_v1.1.0_Portable.exe`, `354.8 MB`)**, both verified lighter than `v1.0.0`, excluding `plyfile`/`pycasta`/`msms`.
- Verified with `346/346` unit tests passing, `check_locales.py` (`0` errors, `997` strings × `8` languages), and an 8-scenario real-complex validation matrix (`2H44`, `8HDH`, `6OB6`, `1HVR` charged `q=0/−1/+1`, `1A2I` native dianion `q=−2`, `1AZM` edge cases).

## v1.0.0 (Updated Release — December 2026)

This major refresh replaces the original separate Portuguese/English executables from March 2026 with **unified multilingual packages** containing all **8 languages**, **8 complete PDF manuals**, license notices, and extensive scientific, stability, and performance improvements.

### Packaging & Distribution
- **Windows Installer (`Scora_v1.0.0_Setup.exe`, 254.5 MB):** Inno Setup installer (`--onedir` layout) in 7 wizard languages (incl. Italian) that launches in seconds, requires no administrator rights by default, displays/bundles `LICENSE` and `THIRD_PARTY_NOTICES.md`, and eliminates portable temp-directory warnings.
- **Portable One-File (`Scora_v1.0.0_Portable.exe`, 355.3 MB):** Updated standalone executable containing all 8 languages, all 8 PDF manuals, `LICENSE`, and `THIRD_PARTY_NOTICES.md` in one file.
- **Clean dependency footprint:** Explicitly excluded the unused `plyfile` (GPL-3.0-or-later) package from both builds.
- **Direct PDF Manuals & Checksums:** All 8 user manuals (`pt_BR`, `en`, `es`, `fr`, `de`, `it`, `ja`, `zh_CN`) and `SHA256SUMS.txt` are published directly as release assets.

### Scientific & Calculation Fixes
- **Ring normal via SVD:** Aromatic ring normals now use least-squares SVD across all ring atoms instead of only the first 3 atoms.
- **Strict distance cutoffs:** `Gaussian` and `Lennard-Jones-like` curves decay smoothly from `ideal` to `cutoff` and return `0.0` strictly beyond the user cutoff (no hidden `1.5x` tail).
- **Updated SMARTS chemistry rules:** Refined metal-coordination donors (excluding `N+`, keeping `-COO⁻`, `C=O`, neutral heterocycles, thiols/thiolates), salt-bridge charges (`±1, ±2` on `N/O/P/S`), quaternary ammonium cations, and halogen-bond donors (`Cl/Br/I` bonded to `C`, removing `F`).
- **IFP similarity:** Switched to `oddt.fingerprints.dice` element-wise Dice similarity on float vectors.
- **3D shape similarity:** Computed `ShapeTanimotoDist` after O3A alignment (previously measured on unaligned copies).
- **Ligand Efficiency (LE):** Reads heavy-atom count directly from the molecule; explicitly distinguishes thermodynamic LE (`-ΔG / N_heavy`) from normalized GOLD fitness efficiency (`+score / N_heavy`).
- **Lipinski & SA Score:** Computed directly from molecular structure even when individual descriptor columns are unchecked; guarded 3D volume calculation when no conformer is present.
- **Butina clustering:** Switched to **in-place RMSD** (no artificial alignment prior to clustering) with symmetry handling and exact `mol_index` tracking for both single-pose and multi-pose files.
- **Reference exclusion in Z-Score:** Excluded the co-crystallized reference ligand from dataset-level Z-Score normalization to avoid bias.
- **Reference-first workbook ordering:** Co-crystallized Reference ligand now consistently appears first across `Best Poses`, `Clusters & Pharmacophores`, `Final Ranking (MPO)` (radar plots and normalized data table kept aligned), `Hotspots (<engine>)` (before A–Z ligands and `All Ligands`), and `R-Group Analysis` ligand lists.
- **`Ignore angles` across all 5 engines:** When checked, `ProLIF 2.2.3`, `ODDT 0.8`, `BINANA 2.2`, and `PandaMap 4.16.0` keep their native detection rules while omitting H-bond angles (`Pi-Alkyl` reports no angle in PandaMap 4.16.0 and always scores by distance) and scoring strictly by distance (`100% score_dist`), matching RDKit's distance-only scoring.
- **PyMOL 3.1.8 cross-validated scoring consistency:** Out-of-cutoff angles (`score_angle = 0` in H-Bond, π–π, or Halogen Bond) and `0 H × 0 H` H-bond pairs (possible in `PandaMap` and `BINANA`) remain listed with `Score: 0.00` without altering native detection rules; genuine `-OH···-OH` contacts continue scoring normally.
- **Audit hardening (Rounds 1–13 + closing diff audit):** Unified Excel formula/XML sanitization, PyMOL `.pml` collision-safe loading, protein formal-charge global toggle (`off` by default), refined `BINANA`/`PandaMap`/`ODDT`/`RDKit` residue typing (`HIP`/`HSP`, `ASH`/`GLH`, `PTR`/`TYS`, `SEC.SE`), `PFE` unchecked by default in Z-Score/Dashboard/R-Group, and Excel number-format polish.
- **Consistent crystal-water handling in ProLIF & BINANA:** Ligand–water H-bonds detected natively by ProLIF or BINANA are checked against non-water polar protein atoms within the `Water Bridge` cutoff (`3.5 Å` default); bridging waters are promoted to the `Water Bridge` column (scored as `score_lig × score_prot`, deduplicated across ProLIF `HBAcceptor`/`HBDonor`), isolated waters are discarded, and water residues are excluded from non-bridge columns such as `Halogen Bond`.
- **Engine isolation:** PandaMap-only interaction types and diagnostic columns stay exclusively in PandaMap sheets and hotspot tabs.

### Interaction Engines & Visualizations
- **PandaMap 4.16.0 integration:** Configurable weights for **Electrostatic Repulsion** (default `-1.0`) and **Covalent Bond** (default `0.0`), diagnostic validation columns (`Steric Clashes`, `Severe Clashes`, `Closest Approach`, `Burial Fraction`, `Unsatisfied Polar`), empirical ΔG breakdown, and **100% offline** visualizations (publication plates, difference diagrams vs. reference, hydration/metallo/torsion/pocket-section maps, and HTML networks).
- **Hybrid R-Group SAR:** 2D core/substituent previews aligned with box plots (LogP, Dock Score, QED), scaffold ligand-name labels, and reference-first ordering in Structure Analysis.
- **Explainable Strategic Summary:** Highlights top positive and negative metric contributors driving each ligand's weighted Z-Score.

### Docking Input Expansion
- Added initial parser support (validated on synthetic test files) for **AutoDock Vina / AutoDock4 / AutoDock-GPU / Smina / Gnina / QuickVina / Meeko**, **Schrödinger Glide**, **UCSF DOCK 6** (multi-block MOL2), **DockThor**, **DiffDock / DiffDock-L / SurfDock**, **rDock / RxDock**, **PLANTS**, **Discovery Studio CDOCKER** (raw vs. negated sign detection), **OpenEye FRED / HYBRID**, **CCG MOE**, **FlexX / LeadIT / SeeSAR**, and **LeDock**, alongside real-output-validated **CCDC GOLD** and **Carsidock**.
- Fixed RDKit parsing of `.mol2` blocks missing a trailing newline after `@<TRIPOS>BOND`.
- Added **automatic per-ligand pose renumbering** (`1, 2, 3...`) for mixed multi-ligand `.sdf`/`.mol2` files using collision-free pose identity keys across all engines (preserving original pose numbers for single-pose files like GOLD and DiffDock).

### Performance & Internationalization
- **Single reused worker pool** across all interaction engines with per-pose property caching.
- **Active Site bubble mode** (`10 Å` default around the reference ligand) keeping complete intact residues while running PyCasta on the full protein.
- **External SMILES & R-Group core fixes:** Fixed external Pmapper `.smi`/`.json` loading without a Reference Ligand; explicit `Sim. Pmapper vs <name>` header even for a single external molecule; smart `MolFromSmiles` / `MolFromSmarts` selection for user-supplied R-Group cores (fixing `[nH]` heterocycles such as xanthines while preserving `[*:1]` attachment points); UTF-8 BOM and `#` comment support in `.smi`/`.txt` files; and a highlighted yellow notice banner in `R-Group Analysis` displaying the exact external core provided.
- **Normalized 0–100% Hotspot Frequency chart:** In `Frequency (%)` mode, stacked bars are now proportionally rescaled so each residue's total length matches Excel's `Total Frequency (%)` (0–100%, union of poses) while preserving relative per-class composition; Excel keeps raw per-type percentages.
- **8 built-in languages** (`pt_BR`, `en`, `es`, `fr`, `de`, `it`, `ja`, `zh_CN`) covering GUI, logs, Excel tabs/headers, HTML viewers, charts (automatic CJK font selection), and **8 complete PDF manuals** (30–34 pages each, high-resolution Scora emblem cover, clean inline typography with no bold-looking code spans in prose/captions, humanized prose free of SMARTS/code jargon, unified `segmento` water-bridge phrasing, vertical miniglossary, expanded Section 9.1–9.3 Hotspots metrics & Figure 10 reading guide, docking format guides, PandaMap diagnostic columns table, external SMILES/invariance notes, scoring consistency rules, and Freeware licensing).
- **UX polish:** File dialogs default to the user's Documents folder (remembering the last chosen folder per session instead of the install directory), and the results spreadsheet field explicitly guides users to name a new `.xlsx` file (pre-filled as `Scora_Resultados.xlsx` in the Save dialog).

## v1.0.0 (Initial Public Release — March 2026)
- First public Windows standalone release (`Scora_v1.0_br.exe` and `Scora_v1.0_en.exe`).
- Automated protein–ligand interaction profiling, structural descriptors, and structured Excel reporting.
