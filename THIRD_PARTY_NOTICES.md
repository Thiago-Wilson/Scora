# Third-Party Notices

Scora bundles and integrates the following open-source libraries and scientific tools. All copyrights remain with their respective authors and projects, and each component is governed by its own license.

## Key Scientific & UI Libraries

| Component | Version | License | Project / Source |
| :--- | :---: | :--- | :--- |
| **RDKit** | `2025.9.2` | BSD-3-Clause | https://github.com/rdkit/rdkit |
| **ProLIF** | `2.0.3` | Apache-2.0 | https://github.com/chemosim-lab/ProLIF |
| **ODDT** | `0.8` *(pkg metadata `0.6.0`)* | BSD | https://github.com/oddt/oddt |
| **BINANA** | *(vendored, 2021)* | Apache-2.0 | https://durrantlab.pitt.edu/binana/ |
| **PandaMap** | `4.14.1` | MIT | https://github.com/pritampanda15/PandaMap |
| **PyCasta (PyCAST)** | `1.0.8` | MIT | *(vendored with Scora)* |
| **MDAnalysis** | `2.10.0` | **LGPL-3.0-or-later** *(contributions LGPL-2.1+)* | https://www.mdanalysis.org |
| **pmapper** | `1.1.3` | BSD | https://github.com/DrrDom/pmapper |
| **mols2grid** | `2.1.0` | Apache-2.0 | https://github.com/cbouy/mols2grid |
| **py3Dmol** | `2.5.4` | MIT | https://3dmol.org |
| **CustomTkinter** | `5.2.2` | CC0-1.0 | https://customtkinter.tomschimansky.com |
| **openpyxl** | `3.1.5` | MIT | https://openpyxl.readthedocs.io |
| **Biopython** | `1.86` | Biopython License | https://biopython.org/ |
| **BioPandas** | `0.5.1` | BSD-3-Clause | https://github.com/rasbt/biopandas |
| **NumPy** | `2.3.4` | BSD-3-Clause | https://numpy.org |
| **SciPy** | `1.16.3` | BSD-3-Clause | https://scipy.org/ |
| **pandas** | `2.3.3` | BSD-3-Clause | https://pandas.pydata.org |
| **scikit-learn** | `1.7.2` | BSD-3-Clause | https://scikit-learn.org |
| **Matplotlib** | `3.10.7` | PSF-based (Matplotlib) | https://matplotlib.org |
| **seaborn** | `0.13.2` | BSD-3-Clause | https://github.com/mwaskom/seaborn |
| **NetworkX** | `3.5` | BSD-3-Clause | https://networkx.org/ |
| **Pillow** | `12.0.0` | MIT-CMU | https://github.com/python-pillow/Pillow |
| **trimesh** | `4.8.3` | MIT | https://github.com/mikedh/trimesh |
| **anywidget** | `0.9.21` | MIT | https://github.com/manzt/anywidget |
| **darkdetect** | `0.8.0` | BSD-3-Clause | https://github.com/albertosottile/darkdetect |

## Specific Copyleft Notices

### MDAnalysis (LGPL-3.0-or-later)
`MDAnalysis` is used as a transitive dependency of `ProLIF`. Source code and license terms (GNU Lesser General Public License v3.0 or later) are available at https://www.mdanalysis.org and https://www.gnu.org/licenses/lgpl-3.0.html. In the installed (`--onedir`) edition, bundled files reside in the `_internal/` folder. As stated in Section 5 of Scora's [LICENSE](LICENSE), nothing in Scora's license restricts rights granted by the LGPL.

### Unused Dependency Note: `plyfile` (GPL-3.0-or-later)
The current `v1.0.0` compiled builds inadvertently included `plyfile` `1.1.3` (https://github.com/dranjan/python-plyfile, GPL-3.0-or-later) because it was listed as a PyInstaller hidden import due to `PyCasta`'s package metadata. Neither Scora nor `PyCasta` nor `trimesh` imports or invokes `plyfile` at runtime, and it is scheduled to be removed from the build specifications in the next update. Full GPL v3 text: https://www.gnu.org/licenses/gpl-3.0.html.

## Acknowledgments & Citations
Researchers using Scora are encouraged to cite the underlying scientific libraries relevant to their analyses (RDKit, ProLIF, ODDT, BINANA, PandaMap, PyCAST, MDAnalysis, pmapper, and mols2grid). Full references are included in the Scora PDF manuals.
