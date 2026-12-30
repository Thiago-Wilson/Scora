<div align="center">

<img src="docs/scora_logo.png" alt="Scora Logo" width="96" height="96">

# Scora

**Structural Characterization of Receptor–Ligand Assemblies**

Automated post-docking analysis, multi-engine protein–ligand interaction profiling, medicinal chemistry descriptors, SAR exploration, and publication-ready reporting for Windows.

[![Release](https://img.shields.io/badge/release-v1.3.2-1e4e79?style=for-the-badge)](https://github.com/Thiago-Wilson/Scora/releases/tag/v1.3.2)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20(64--bit)-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Thiago-Wilson/Scora/releases/tag/v1.3.2)
[![Languages](https://img.shields.io/badge/languages-8%20(PT%20%7C%20EN%20%7C%20ES%20%7C%20FR%20%7C%20DE%20%7C%20IT%20%7C%20JA%20%7C%20ZH)-0f766e?style=for-the-badge)](#languages--user-manuals-pdf)
[![License](https://img.shields.io/badge/license-Freeware%20(All%20Rights%20Reserved)-1e4e79?style=for-the-badge)](LICENSE)
[![Donate](https://img.shields.io/badge/support-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=DEJQPDZNZVGCC)

<p>
  <a href="#download"><strong>Download</strong></a> ·
  <a href="#visual-showcase"><strong>Showcase</strong></a> ·
  <a href="#multi-engine-interaction-analysis"><strong>Engines</strong></a> ·
  <a href="#docking-software-support"><strong>Docking Formats</strong></a> ·
  <a href="#languages--user-manuals-pdf"><strong>Manuals (PDF)</strong></a> ·
  <a href="#quick-start"><strong>Quick Start</strong></a> ·
  <a href="#citation"><strong>Citation</strong></a>
</p>

</div>

<p align="center">
  <img src="docs/scora_walkthrough.gif" alt="Scora Workflow Tour" width="840"><br>
  <sub><b>26-second tour of Scora</b>: from inputs and 5 interaction engines to normalized 0–100% hotspots, offline PandaMap plates, interactive 3D ProLIF viewer, R-Group SAR, Butina clustering, and <code>mols2grid</code> gallery. (Preview captured on v1.0.0; v1.3.2 upgrades to <code>PandaMap 4.18.0</code> with 42 selectable post-docking outputs plus standalone sub-panel exports, <code>fpocket 4.2.5</code> lining residues, end-to-end base-engine selection, and <code>ProLIF</code> barcode plots.)</sub>
</p>

---

## Download

Choose between the **Windows Installer** (recommended) and the **Portable** single-file edition. Both packages include all **5 interaction engines**, all **8 interface languages**, all **8 complete PDF user manuals**, and license notices (`LICENSE`, `THIRD_PARTY_NOTICES.md`), with **no Python installation required**.

| Package | File | Size | Best for |
| :--- | :--- | :---: | :--- |
| **Installer (Recommended)** | [**Scora_v1.3.2_Setup.exe**](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Setup.exe) | `299.3 MB` | Daily use. Starts in seconds, installs without administrator rights by default (per-user), and creates Start Menu / Desktop shortcuts. |
| **Portable (One-File)** | [**Scora_v1.3.2_Portable.exe**](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Portable.exe) | `400.8 MB` | USB drives or locked-down workstations where you prefer not to install. Unpacks on launch (~30–60+ s startup time). |
| **Checksums** | [**SHA256SUMS.txt**](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/SHA256SUMS.txt) | `< 1 KB` | Integrity verification for both executables and all 8 PDF manuals. |

> **Windows SmartScreen notice:** Because Scora is a free academic tool without a paid code-signing certificate, Windows may display *"Windows protected your PC"* on first run. Click **More info → Run anyway**. No system security setting needs to be disabled.

> **Startup time:** The **Installer** edition launches in a few seconds. Only the **Portable** single-file edition takes up to ~1 minute to unpack its scientific libraries into a temporary folder on startup.

---

## Why Scora?

Post-docking analysis across large virtual screening or congeneric series campaigns is slow and error-prone when done manually. **Scora** unifies interaction extraction, physicochemical profiling, clustering, pharmacophore analysis, SAR decomposition, and strategic prioritization into one configurable desktop workflow:

- **5 Interaction Engines in One Run:** Combine `RDKit` (Scora's customizable geometric engine), `ProLIF 2.2.3`, `ODDT 0.8`, `BINANA 2.2`, and `PandaMap 4.18.0` with a shared multiprocessing pool, per-pose property caching, and a configurable **Base Engine** selector propagated consistently across `Strategic Index`, `MPO`, `Best Poses`, `SAR`, `Physchem`, `Dashboard`, and custom charts.
- **Structured Excel Reports (up to 22 tabs):** Dedicated per-engine sheets, Best Poses, Properties & SAR, R-Group Decomposition, Butina Clusters, Multi-Engine Hotspots (including `ProLIF` interaction barcode plots with Top N / palette controls), MPO Radar Scores, and Explainable Strategic Z-Score ranking.
- **Rich Interactive & Offline Visualizations:** Interactive `ProLIF` 2D/3D HTML viewer (loads `vis-network`/`3Dmol.js` online), `mols2grid` filterable compound gallery, PyMOL `.pml` scripts, and **PandaMap 4.18.0 diagrams, animations & viewer** (**42 selectable post-docking outputs**: 41 offline including publication plates with standalone `(A)`–`(D)` sub-panels, full graphical reports with standalone `(A)`–`(E)` sub-panels, pose-vs-reference difference maps, hydration/metallo/torsion/pocket-section maps, energy/growth/ESP/desolvation/bioisostere maps, 3D pocket stratigraphy/peel-back/X-ray + 3 animated GIFs, origami/lattice/atlas/Mollweide, chord/cliques/wiring/tunnel/force/covalent/SAR-spectrum/ΔΔE/contour/pharmacophore/matrix/sequence/Sankey/geometry/report/campaign-SAR, plus online Three.js 3D Cinema opened in a new tab).
- **Medicinal Chemistry & SAR Toolkit:** Physicochemical descriptors (MW, LogP, TPSA, HBD, HBA, RotB, FractionCSP3, QED, SA Score, Lipinski, structural alerts), Ligand Efficiency (thermodynamic ΔG and GOLD normalized variants), 2D/3D shape/IFP/pharmacophore similarities, and **`fpocket 4.2.5`** cavity metrics (`PFE`, `OVL %`, `Pocket Coverage %`, `Polar/Apolar Compatibility %`, `Length Ratio`, `Charge Complementarity`, `Druggability Score`, and **pocket lining residues**).
- **Multilingual & Well-Documented:** Full UI, Excel outputs, charts (including automatic CJK font selection and customizable Hotspots palettes), and detailed PDF manuals in **8 languages**.
- **Built for Speed:** Optional **Active Site bubble mode** (default `10 Å` around the reference ligand, keeping intact residues and running `fpocket 4.2.5` on the full protein) plus a **single reused worker pool** across all engines.

<p align="center">
  <img src="docs/pipeline_architecture.png" alt="Scora v1.0 Pipeline Architecture" width="900">
</p>

---

## Interface

<p align="center">
  <img src="docs/scora_interface.png" alt="Scora v1.0 Main Interface" width="900"><br>
  <sub><b>Main Analysis tab</b> (English UI shown): configurable Active Site scope, 5 detection engines, geometric parameters, and per-interaction weights including PandaMap-specific terms.</sub>
</p>

---

## Visual Showcase

Actual outputs generated by Scora on molecular docking complexes:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/pandamap_plate.png" alt="PandaMap Publication Plate" width="100%"><br>
      <sub><b>PandaMap 4.18.0 Publication Plate (100% offline)</b><br>2D pocket contour, contact matrix, distance validation, and B-factor rigidity.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/pandamap_diff.png" alt="PandaMap Difference Diagram" width="100%"><br>
      <sub><b>Pose vs. Co-crystallized Reference Comparison</b><br>Highlights shared, lost, and newly formed interactions side by side.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/prolif_3d.png" alt="ProLIF 3D HTML Viewer" width="100%"><br>
      <sub><b>Interactive ProLIF 2D / 3D HTML Viewer</b><br>Inspect individual poses and residue-level contacts directly in your browser.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/rgroup_3metrics.png" alt="R-Group SAR Analysis" width="100%"><br>
      <sub><b>R-Group SAR Decomposition</b><br>2D substituent structures aligned alongside LogP, Dock Score, and QED distributions.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/hotspots_prolif.png" alt="Multi-Engine Hotspots" width="100%"><br>
      <sub><b>Multi-Engine Interaction Hotspots</b><br>Total residue frequencies normalized to 0–100% with proportional segments per interaction class.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/cluster_butina.png" alt="Butina Clustering" width="100%"><br>
      <sub><b>Butina Clustering (in-place RMSD)</b><br>Groups binding modes without artificial alignment across 100 docking poses.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/mols2grid_filters.png" alt="mols2grid Interactive Gallery" width="880"><br>
  <sub><b>Interactive <code>mols2grid</code> Compound Gallery</b>: filter poses dynamically by Final Weighted Score, Dock Score, Ligand Efficiency, QED, SA Score, and SMARTS substructure search.</sub>
</p>

---

## Multi-Engine Interaction Analysis

Scora lets you cross-validate binding modes across five complementary interaction engines in the same run:

| Engine | Detection Rules | Scoring & Cutoff Behavior | Extras |
| :--- | :--- | :--- | :--- |
| **RDKit (Scora Custom)** | User-defined distances, angles, and curated SMARTS directly from the GUI | Strict user cutoff (`Linear`, `Gaussian`, or `Lennard-Jones-like`); zero score beyond cutoff | Full user control; `Ignore angles` disables both angular filter and scoring; dedicated water-bridge detection |
| **ProLIF 2.2.3** | Native ProLIF rules (`count=True`) | Scora quality scoring applied to detected contacts (`Ignore angles` omits H-bond angle/scoring); out-of-cutoff angle scores `0.00` | Interactive 2D/3D HTML viewer (online libs); promotes bridging waters to `Water Bridge`, drops isolated waters & water halogen contacts |
| **ODDT 0.8** | Native ODDT rules | Scora quality scoring applied to detected contacts (`Ignore angles` omits H-bond angle/scoring); out-of-cutoff angle scores `0.00` | Interaction Fingerprint (IFP) Dice similarity; ignores water molecules natively |
| **BINANA 2.2** | Native BINANA rules | Scora quality scoring applied to detected contacts (`Ignore angles` omits H-bond angle/scoring); out-of-cutoff angle and `0 H × 0 H` H-bond pairs stay listed with `Score: 0.00` | Classic AutoDock-ecosystem definitions; promotes bridging waters to `Water Bridge`, drops isolated waters & water halogen contacts |
| **PandaMap 4.18.0** | Native PandaMap rules | Scora quality scoring; `Ignore angles` omits H-bond angle/scoring (`Alkyl-Pi` reports no angle in PandaMap 4.18.0 and always scores by distance); out-of-cutoff angle and `0 H × 0 H` H-bond pairs stay listed with `Score: 0.00`; configurable **Electrostatic Repulsion** (`-1.0`) and **Covalent Bond** (`0.0`) weights | Carbon-π, Donor-π, Amide-π, empirical ΔG, steric/severe clash diagnostics, burial, unsatisfied polar counts, native multi-water bridges, explicit-H-free realistic solvent-accessibility halos, and **42 selectable post-docking outputs** (41 offline PNG/GIF/HTML + standalone `(A)`–`(D)`/`(A)`–`(E)` sub-panels + online 3D Cinema) |

> **Scoring consistency & scientific isolation:** Native detection rules of external engines are never altered. When a measured angle falls outside the configured cutoff (`score_angle = 0` in H-Bond, π–π, or Halogen Bond), or when both heavy atoms of an H-bond lack explicit and implicit hydrogens (`0 H × 0 H`, possible in `PandaMap` and `BINANA`), the interaction remains listed with `Score: 0.00`. Genuine hydroxyl–hydroxyl (`-OH···-OH`) contacts carry hydrogens on both sides and score normally. PandaMap-only interaction classes and diagnostic columns appear strictly on PandaMap outputs and never leak into RDKit, ProLIF, ODDT, or BINANA tables or hotspot tabs.

---

## Docking Software Support

Scora reads `.sdf` and `.mol2` ligand files (both single-pose and multi-molecule files). When multiple ligands share the same `.sdf` or `.mol2`, Scora automatically restarts pose numbering (`1, 2, 3...`) per ligand across all engines while preserving original pose IDs for single-pose files (such as GOLD and DiffDock).

| Status | Software / Format | Score Direction | Key Tags / Notes |
| :---: | :--- | :--- | :--- |
| **Validated** *(real outputs)* | **CCDC GOLD** | Higher is better | `Gold.PLP.Fitness`, `Chemscore`, `Goldscore`, `ASP`, `Gold.Score`; internal strain couples compatible terms (`torsion + clash` in PLP, `torsion + vdw` in GoldScore) |
| **Validated** *(real outputs)* | **Carsidock** | Lower is better | `S-Score`, `affinity`, `score` |
| **Initial support** *(synthetic-tested)* | **AutoDock Vina / AutoDock4 / AutoDock-GPU / Smina / Gnina / QuickVina / Meeko** | Lower is better | `vina_result`, `minimizedAffinity`, `free_energy`, `REMARK VINA RESULT:`, `REMARK ESTIMATED FREE ENERGY OF BINDING =` |
| **Initial support** *(synthetic-tested)* | **Schrödinger Glide** | Lower is better | `r_i_docking_score`, `r_i_glide_gscore`, `r_i_glide_emodel`, `r_i_glide_energy`, `r_i_glide_einternal` |
| **Initial support** *(synthetic-tested)* | **UCSF DOCK 6** | Lower is better | Multi-block MOL2 headers (`########## Name:`), `Grid_Score`, `Amber_Score`, `Hawkins_GBSA_Score`, `Internal_energy_repulsive` |
| **Initial support** *(synthetic-tested)* | **DockThor (LNCC)** | Lower is better | `Affinity`, `DockTScore`, `Total_Energy`, `Intermolecular_Energy`, `Compound` |
| **Initial support** *(synthetic-tested)* | **DiffDock / DiffDock-L / SurfDock** | Higher is better | Parses `rank<N>_confidence` at filename start or after `_`/`-` (optional separator & `_<tag>`/`-<tag>` suffix; uncompressed `.sdf`) or `diffdock_confidence` / `surfscore` |
| **Initial support** *(synthetic-tested)* | **rDock / RxDock** | Lower is better | Prioritizes `SCORE.INTER` (does not apply `SCORE.INTRA` when score comes from total `SCORE`, avoiding double penalty) |
| **Initial support** *(synthetic-tested)* | **PLANTS** | Lower is better | `PLANTS_SCORE`, `TOTAL_SCORE`, `SCORE` |
| **Initial support** *(synthetic-tested)* | **Discovery Studio CDOCKER** | Auto-detected | Raw tags (`lower is better`) vs. negated `-CDOCKER_*` tags (`higher is better`) |
| **Initial support** *(synthetic-tested)* | **OpenEye FRED / HYBRID** | Lower is better | `FRED Chemgauss4 Score`, `HYBRID Chemgauss4 Score`, `Chemgauss4` |
| **Initial support** *(synthetic-tested)* | **CCG MOE** | Lower is better | `S`, `E_refine`, `E_score2`, `E_score1` (requires MOE signature) |
| **Initial support** *(synthetic-tested)* | **BioSolveIT FlexX / LeadIT / SeeSAR** | Lower is better | `Hyde`, `flexx_score`, `docking_score` |
| **Initial support** *(synthetic-tested)* | **LeDock** | Lower is better | Convert `.dok` to uncompressed `.sdf`/`.mol2` first (`score`, `energy`, `affinity`) |
| **Fallback** | **Other tools** | Auto | `GenericParser` reads common `docking_score`, `score`, `affinity`, and `energy` tags |

<details>
<summary><strong>Important file-format notes (PDBQT, Glide <code>_pv.sdf</code>, and validation status)</strong></summary>

- **`.pdbqt` and `.dlg` files:** Scora scans `.sdf` and `.mol2` only, because RDKit loses bond order and aromaticity when parsing raw PDBQT files. Convert AutoDock4/Vina/Smina poses to `.sdf` first using **Meeko** (`mk_export.py`, which writes `> <free_energy>`) or **OpenBabel**.
- **Glide Pose Viewer (`_pv.sdf`):** Some exports include the receptor protein as the first entry of the `_pv.sdf` file. Export ligand poses only before running Scora.
- **Validation transparency:** Only GOLD and Carsidock have been validated end-to-end with real docking outputs so far. Additional software parsers are based on official documentation and synthetic test files; bug reports and anonymized sample outputs are very welcome in [Issues](https://github.com/Thiago-Wilson/Scora/issues).

</details>

---

## Languages & User Manuals (PDF)

All **8 languages** are built into the same executable (switch anytime in **Settings** and restart). Complete, undergraduate-friendly PDF manuals (44–50 pages each, hyperlinked index, equations, 42-output PandaMap guide, examples, and 49 literature references) are bundled inside the app and also available for direct download below:

| Language | Code | Direct PDF Manual | Pages | Size |
| :--- | :---: | :--- | :---: | :---: |
| **Português (Brasil)** | `pt_BR` | [Scora_v1.3.2_Manual_pt_BR.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_pt_BR.pdf) | `49` | `12.06 MB` |
| **English** | `en` | [Scora_v1.3.2_Manual_en.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_en.pdf) | `48` | `12.04 MB` |
| **Español** | `es` | [Scora_v1.3.2_Manual_es.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_es.pdf) | `49` | `12.07 MB` |
| **Français** | `fr` | [Scora_v1.3.2_Manual_fr.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_fr.pdf) | `49` | `12.07 MB` |
| **Deutsch** | `de` | [Scora_v1.3.2_Manual_de.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_de.pdf) | `50` | `12.08 MB` |
| **Italiano** | `it` | [Scora_v1.3.2_Manual_it.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_it.pdf) | `49` | `12.06 MB` |
| **日本語 (Japanese)** | `ja` | [Scora_v1.3.2_Manual_ja.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_ja.pdf) | `44` | `12.55 MB` |
| **简体中文 (Chinese)** | `zh_CN` | [Scora_v1.3.2_Manual_zh_CN.pdf](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Manual_zh_CN.pdf) | `44` | `12.62 MB` |

<sub>*Note: translated manuals keep the original Portuguese screenshots and figures, while all text, equations, captions, and links are translated. Chart generation automatically selects installed CJK fonts on Windows for Japanese and Chinese.*</sub>

---

## Quick Start

1. **Download** [`Scora_v1.3.2_Setup.exe`](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Setup.exe) (recommended) or [`Scora_v1.3.2_Portable.exe`](https://github.com/Thiago-Wilson/Scora/releases/download/v1.3.2/Scora_v1.3.2_Portable.exe).
2. **Launch Scora** (for the installer, finish the wizard and use the Start Menu / Desktop shortcut).
3. **Select your inputs** on the *Main Analysis* tab:
   - **Ligands Folder** (`.sdf` / `.mol2` docking outputs)
   - **Protein File** (`.pdb`)
   - **Reference Ligand** (optional, e.g. co-crystallized ligand for similarity, Active Site bubble, and `fpocket 4.2.5` pocket metrics)
   - **Results Spreadsheet** (output `.xlsx` path)
4. **Choose your interaction engines** (`RDKit`, `ProLIF`, `ODDT`, `BINANA`, and/or `PandaMap`) and adjust optional tabs (SAR, R-Group, MPO, Clusters, Hotspots, Visualizations).
5. **Click *Start Analysis***. Open the generated Excel workbook, HTML viewers, PNG figures, and PyMOL `.pml` script from the output folder.

---

## What's New in v1.3.2

See [CHANGELOG.md](CHANGELOG.md) for full details — `v1.3.2` upgrades to **`PandaMap 4.18.0`** (explicit-H-free realistic solvent-accessibility halos + zero new dependencies), automatically exports standalone sub-panels for **Publication Plate (`A`–`D`)** and **Full Graphical Report (`A`–`E`)** with buttons in the offline HTML viewer, propagates the **Base Engine** selector consistently across all Excel tabs (fixing a silent RDKit fallback outside Strategic Summary), hardens partial-failure cleanup and Windows reserved stems, updates all **8 multilingual PDF manuals** (`PFE` default accuracy, `4.18.0`, sub-panels, §11.1 MPO notes, refreshed `fig_pipeline_architecture.png`), and passes **4 rounds of independent code & medicinal-chemistry academic review**.

---

## Support & Contributing

Scora is completely free for academic and personal research. Feedback, bug reports, feature suggestions, and anonymized sample docking outputs (to help validate additional docking engines) are very welcome through [GitHub Issues](https://github.com/Thiago-Wilson/Scora/issues).

If Scora helps your research and you would like to support ongoing development:

[![Donate via PayPal](https://img.shields.io/badge/Donate%20via%20PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=DEJQPDZNZVGCC)

Developed at the **Laboratory of Molecular Modeling & QSAR (ModMolQSAR)**, Faculty of Pharmacy, Federal University of Rio de Janeiro (**UFRJ**), Brazil.  
Contact: `thiagowrc@gmail.com`

---

## License

Scora is distributed **free of charge** in compiled form under the [Scora Freeware License](LICENSE) (All Rights Reserved, attribution/citation requested, no resale or redistribution of modified builds).  
Bundled open-source libraries are credited under their respective licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

## Citation

If you use Scora in your research, please cite the software repository (and the accompanying manuscript once published):

```text
Costa, T. W. R. (2026). Scora: Structural Characterization of Receptor-Ligand Assemblies (v1.3.2).
https://github.com/Thiago-Wilson/Scora
```

<sub>Costa, T. W. R. et al. <em>Scora: an Integrated Tool for Automated Post-Docking Analysis and Multi-Criteria Ligand Prioritization.</em> 2026.</sub>
