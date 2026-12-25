# Changelog

All notable updates to the **Scora v1.0.0** release are documented here.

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
