# Third-Party Notices

Scora bundles and integrates the following open-source libraries and scientific tools. All copyrights remain with their respective authors and projects, and each component is governed by its own license.

## Key Scientific & UI Libraries

| Component | Version | License | Project / Source |
| :--- | :---: | :--- | :--- |
| **RDKit** | `2025.9.2` | BSD-3-Clause | https://github.com/rdkit/rdkit |
| **ProLIF** | `2.2.3` | Apache-2.0 | https://github.com/chemosim-lab/ProLIF |
| **ODDT** | `0.8` *(pkg metadata `0.6.0`)* | BSD | https://github.com/oddt/oddt |
| **BINANA** | `2.2` *(vendored, 2021)* | Apache-2.0 | https://durrantlab.pitt.edu/binana/ |
| **PandaMap** | `4.16.0` | MIT | https://github.com/pritampanda15/PandaMap |
| **fpocket** | `4.2.5` *(commit `16ff6d5`, static Windows build)* | MIT *(+ Qhull License)* | https://github.com/Discngine/fpocket |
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
| **psutil** | `7.2.2` | BSD-3-Clause | https://github.com/giampaolo/psutil |
| **gemmi** | `0.7.5` | MPL-2.0 | https://github.com/project-gemmi/gemmi |
| **pyedr** | `0.8.0` | **LGPL-2.1-or-later** | https://github.com/MDAnalysis/pyedr |
| **GridDataFormats** | `1.0.2` | **LGPL-3.0-or-later** | https://github.com/MDAnalysis/GridDataFormats |
| **pycairo** *(env)* | `1.28.0` | **LGPL-2.1-only OR MPL-1.1** | https://github.com/pygobject/pycairo |
| **cairo (`cairo.dll`)** | `1.18.4` | **LGPL-2.1-only OR MPL-1.1** | https://www.cairographics.org |
| **libiconv (`iconv.dll`, `charset.dll`)** | `1.18` | **LGPL-2.1-only** | https://www.gnu.org/software/libiconv/ |
| **libfreetype6 (`freetype.dll`)** | `2.14.1` | **FTL** *(dual FTL / GPL-2.0-only)* | https://freetype.org |
| **tqdm** | `4.67.1` | MPL-2.0 AND MIT | https://github.com/tqdm/tqdm |
| **certifi** | `2025.11.12` | MPL-2.0 | https://github.com/certifi/python-certifi |
| **RDKit Contrib `SA_Score` (`sascorer.py`)** | *(vendored, patched RDKit #8251)* | BSD-3-Clause | https://github.com/rdkit/rdkit/tree/master/Contrib/SA_Score |
| **pytng** | *(transitive)* | BSD-3-Clause | https://github.com/MDAnalysis/pytng |
| **FreeSASA** *(optional runtime)* | — | MIT | https://freesasa.github.io |
| **DSSP (`mkdssp`)** *(optional runtime)* | — | BSD-2-Clause | https://github.com/PDB-REDO/dssp |
| **Intel MKL (`mkl_*.2.dll`, `libimalloc.dll`)** | `2025.3.0` | Intel Simplified Software License (Oct 2022) | https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html |

## Specific Copyleft Notices

### LGPL-Licensed Runtime Components (`MDAnalysis`, `pyedr`, `GridDataFormats`, `cairo`, `libiconv`)
`MDAnalysis` (LGPL-3.0-or-later, transitive dependency of `ProLIF`), `GridDataFormats` (LGPL-3.0), `pyedr` (LGPL-2.1-or-later), `cairo` (LGPL-2.1-only OR MPL-1.1), and `libiconv` (LGPL-2.1-only) are bundled unmodified as separate modules or dynamic libraries. Source code and license terms are available at the upstream URLs above and at https://www.gnu.org/licenses/lgpl-3.0.html / https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html. In the installed (`--onedir`) edition, bundled files reside in the `_internal/` folder and can be inspected or replaced as required by the LGPL.

> **Important Note on `--onefile` (Portable Edition — Beta):** The standalone single-file `--onefile` portable executable is provided as a **Beta** convenience build. Because single-file packaging compresses libraries into one archive, users who require direct file-level replacement/relinking under the LGPL (`MDAnalysis`, `pyedr`, `GridDataFormats`, `cairo`, `libiconv`) should use the installed (`--onedir`) edition.

### FreeType (`freetype.dll`, FTL Election)
`libfreetype6` (`freetype.dll`, bundled via `Pillow` / `Matplotlib`) is dual-licensed under the FreeType License (FTL) and GPL-2.0-only. Scora elects the **FreeType License (FTL)** option. Portions of this software are copyright © The FreeType Project (https://www.freetype.org). All rights reserved.

### MPL-2.0 & Intel MKL Notices
`gemmi` (MPL-2.0), `certifi` (MPL-2.0), and `tqdm` (MPL-2.0 AND MIT) are distributed unmodified under their respective licenses, with source available at the upstream links above. Intel Math Kernel Library (`mkl_*.2.dll`, `libimalloc.dll`) is redistributed under the Intel Simplified Software License (October 2022).

### Transitive Native Libraries & Additional Dependencies
Depending on the build target, PyInstaller may also bundle the following transitive runtimes/libraries unmodified under their respective licenses: `RDKitInchi.dll` / `RDKitFreeSASALib.dll` / `RDKitcoordgen.dll` / `RDKitmaeparser.dll` / `RDKitRingDecomposerLib.dll` and other RDKit native DLLs (BSD-3-Clause; InChI Trust Licence 1.0 for InChI core; MIT for FreeSASA, coordgen, and maeparser), `tbb12.dll` (Apache-2.0), `libiomp5md.dll` (Intel OpenMP), `libomp.dll` (Apache-2.0 with LLVM-exception), `libssl-3-x64.dll` / `libcrypto-3-x64.dll` (Apache-2.0), `boost_*.dll` (BSL-1.0), `pixman-1-0.dll` (MIT), `icu*.dll` (MIT), `fontconfig-1.dll` (MIT), `libwinpthread-1.dll` (MIT and BSD-3-Clause-Clear), `libpng16.dll` (zlib-acknowledgement), `libwebp*.dll` (BSD-3-Clause), `Lerc.dll` (Apache-2.0), `zstd.dll` (BSD-3-Clause), `tcl`/`tk` (Tcl/Tk License), Microsoft Visual C++ Runtime DLLs (`vcruntime*.dll`, `msvcp*.dll`, Microsoft Software License Terms), `tiff.dll` (HPND), `qhull_r.dll` (Qhull License), `hdf5.dll` / `hdf.dll` / `h5py` (BSD-3-Clause), `libaec` (BSD-2-Clause), `mda-xdrlib` (PSF-2.0), `pytng` (BSD-3-Clause), `rtree` (MIT), `netcdf4` (MIT), `gsd` (BSD-2-Clause), `libcurl` (curl License), `libssh2` (BSD-3-Clause), `libxml2` (MIT), `pcre2` (BSD-3-Clause), `openjp2` (BSD-2-Clause), `jpeg8` (IJG), and `lcms2` (MIT).

As stated in Section 5 of Scora's [LICENSE](LICENSE), nothing in Scora's license restricts rights granted by the LGPL.

### Bundled `fpocket 4.2.5` Binary & Windows Compatibility Patch
Scora v1.1 replaces `PyCasta` with a statically linked Windows build of [`fpocket 4.2.5`](https://github.com/Discngine/fpocket) (commit `16ff6d5`), bundled under `scora_vendor/fpocket/fpocket.exe` together with `FPOCKET_LICENSE.txt` (MIT License, Copyright (c) 2020 Peter Schmidtke & Vincent Le Guilloux) and `QHULL_COPYING.txt` (Qhull, Copyright (c) 1993–2003, The Geometry Center, University of Minnesota; original source available at http://www.qhull.org). Compiled with MSYS2 `mingw-w64-x86_64-gcc 16.2.0` (`-O2 -std=gnu99 -ffp-contract=off -DM_NO_MOLFILE -DMNO_MEM_DEBUG -static`, excluding `topology.o`, `read_mmcif.o`, `libmolfile_plugin.a`, and `-pg`), linking only against `KERNEL32.dll` and `msvcrt.dll`. One Windows compatibility patch was applied to `headers/os_compat.h` (`m_mkdir_p`, skipping the drive prefix `X:\` / `X:/` so `_mkdir("X:")` does not fail with `EACCES`). Qhull sources were not modified.

### Removed Legacy / Unused Dependencies (`PyCasta` & `plyfile`)
Scora v1.1 removes `PyCasta (PyCAST) 1.0.8` in favor of `fpocket 4.2.5`. Earlier `v1.0.0` builds also inadvertently bundled `plyfile` (listed only in `PyCasta` metadata), which remains explicitly excluded from current builds.

## Acknowledgments & Citations
Researchers using Scora are encouraged to cite the underlying scientific libraries relevant to their analyses (RDKit, ProLIF, ODDT, BINANA, PandaMap, fpocket, MDAnalysis, pmapper, and mols2grid). Full references are included in the Scora PDF manuals.
