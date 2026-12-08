# 🧬 BindView Batch — Protein–ligand interaction figures for many complexes at once

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sbolivar16/BindView-Batch-Colab/blob/main/BindView_Batch_PDBs_Key_Amino_Acids_Colab_EN.ipynb)

A **Google Colab** notebook that turns protein–ligand complexes (**molecular docking poses**, AlphaFold 3 / Boltz-2 / ColabFold models or crystal structures) into **publication-ready 2D and 3D interaction figures** and a **table of the key amino acids** in the binding site, for **many complexes in a single run**.

It is built on the excellent [**bindview**](https://github.com/jakob-steuer/bindview) library by Jakob Steuer, and adds batch processing, ligand comparisons, amino acid tables and optional Spanish output.

## ✨ What it does

1. **Load** all your `.pdb` / `.cif` / `.mmcif` files (or a `.zip`) from your computer or Google Drive. The ligand, its SMILES (from your input or the RCSB PDB) and the pLDDT confidence are detected automatically.
2. **Detect interactions** — hydrogen bonds, hydrophobic contacts, salt bridges, π–π stacking, π–cation, halogen bonds, water bridges, metal coordination — with [PLIP](https://github.com/pharmai/plip) or bindview's distance-based detector.
3. **Draw** 2D diagrams and 3D views for every complex.
4. **Compare** ligands that share a receptor (consensus, *what differs*, several ligands in 3D).
5. **Rank the key residues** across all complexes in an Excel/CSV table, a residue × complex matrix and a summary chart.
6. **Download** everything (SVG, PNG, HTML gallery, CSV, Excel) in one `.zip` — in **English** (paper-ready) and, optionally, **Spanish**.

No installation needed: open it in Colab, run the cells 1 → 6, download the results.

## 🖼️ Example output

All images below were produced by the notebook's built-in **demo** (Step 2 → *Demo example*): four glucocorticoid receptor complexes from the PDB — budesonide (5NFP), ciclesonide (4UDD), dexamethasone (1M2Z) and mometasone furoate (4P6W).

### 2D interaction diagram
![2D interaction diagram](docs/images/01_2D_diagram.png)

### 3D: the pocket opened like a book
![3D opened like a book](docs/images/02_3D_opened_like_a_book.png)

### 3D: the ligand enclosed in its pocket
![3D enclosed pocket](docs/images/03_3D_enclosed_pocket.png)

### 3D sticks
![3D sticks](docs/images/04_3D_sticks.png)

### Consensus contacts of several ligands
![Consensus](docs/images/05_consensus.png)

### What differs between two ligands
![What differs](docs/images/06_what_differs.png)

### Several ligands in one pocket, in 3D
![Several ligands in 3D](docs/images/07_several_ligands_3D.png)

### Key amino acids: frequency and interaction map
![Key residues summary](docs/images/08_key_residues_summary.png)

Plus the **Master Table of Key Amino Acids** (Excel/CSV): residue, chemical class, frequency across complexes, interaction types and counts, participating atoms, minimum/mean distances and the complexes that make contact.

## 🚀 How to use

| Step | What to do |
|---|---|
| 1 | Install bindview, PLIP and the export libraries (run once). |
| 2 | Upload your structures, point to a Google Drive folder, or use the demo. Optionally give the ligand, SMILES or pLDDT source. |
| 3 | Generate the 2D and 3D figures (style, theme, language, figure width…). |
| 4 | Generate the comparison figures (needs ≥ 2 complexes with the same receptor). |
| 5 | Build the key amino acid tables and the summary chart. |
| 6 | Download everything as a `.zip`. |

## 👤 Credits

- **Notebook:** Santiago Bolívar Ávila, Ph.D. — [original LinkedIn post](https://lnkd.in/p/eAdCDu7X).
- **Figure engine:** [bindview](https://github.com/jakob-steuer/bindview) by **Jakob Steuer** (MIT license, DOI [10.5281/zenodo.24568132](https://doi.org/10.5281/zenodo.24568132)). This notebook is an independent project and is not affiliated with the bindview authors.
- **Interaction detection (optional):** [PLIP](https://github.com/pharmai/plip) (GPL-2.0).
- **Demo structures:** [RCSB Protein Data Bank](https://www.rcsb.org/).

If you use this notebook, please credit it and **cite bindview** (and PLIP, if you used it).
