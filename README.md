# Aureole-DaeB-pocket
Computational analysis scripts, configuration files, and structural workflows supporting the dissertation:"Structural study of *Bacillus* sp. D-allulose 3-epimerase for understanding the molecular functioning of its catalytic pocket."

# Structural Study of *Bacillus* sp. D-allulose 3-epimerase (DaeB)
**Purpose:** Central repository containing computational analysis scripts, batch automation pipelines, and visualization workflows for the dissertation *"Structural study of Bacillus sp. D-allulose 3-epimerase for understanding the molecular functioning of its catalytic pocket."*

## 1. Repository Structure
Outline the folder organisation.

## 2. Molecular Dynamics Analysis (`MDAnalysis`)
- [ ] RMSD
- [ ] RMSF
- [ ] H-bonding

## 3. Data Visualization (`Matplotlib`)
- [ ] RMSD
- [ ] RMSF
- [ ] RMSD Comparison between protein backbone and ligand
- [ ] RMSF Comparison between protein backbones
- [ ] H-bonding
- [ ] Binding_affinity_plot

## 4. Molecule-specific Binders Design
## Batch Processing Pipeline (RFDifussion3 -> LigandMPNN -> Boltz2 -> gNINA)
- [ ] cif_pdb
- [ ] rfd3_ligandmpnn
- [ ] separate_protein_ligand_pdb
- [ ] autobox_extraction_gnina
- [ ] boltz_inp_yaml
- [ ] multi_yaml_boltz
- [ ] multi_pdb_gnina

***Note*** *: There were several scripts where allulose was also consider to run and compare depending on file location, script changes a bit*

## 6. Dependencies & Environment
### Third-Party Python Packages
* **`MDAnalysis`** — Trajectory loading, atom selections, structural alignment (`MDAnalysis.analysis.align`), RMSD/RMSF calculations (`MDAnalysis.analysis.rms`), and distance/angle geometry (`MDAnalysis.lib.distances`)
* **`matplotlib`** (`matplotlib.pyplot`) — Line plots, hexagonal binning heatmaps (`hexbin`), and error-bar dot plots
* **`numpy`** — Numerical array operations, `.dat` file loading (`np.loadtxt`), and output saving (`np.savetxt`)
* **`pandas`** — Tabular data handling, `.dat` export, and Excel spreadsheet parsing (`pd.read_excel`, requires `openpyxl`)
* **`scipy`** (`scipy.stats.ttest_ind`) — Independent two-sample Welch's t-test (`equal_var=False`) for binding affinity comparisons
* **`biopython`** (`Bio.PDB.MMCIFParser`, `Bio.PDB.PDBIO`, `Bio.PDB.Select`) — Parsing `.cif` structures and extracting isolated ligand `.pdb` files for GNINA autobox generation

### Python Standard Library Modules Used
* `os`, `glob`, `re`
  
## 7. Tools used in study
### External Structural Modeling, Docking & Simulation Software
* **RFdiffusion3** — *De novo* protein backbone generation
* **LigandMPNN** — Atomic context-conditioned sequence design and side-chain packing
* **Boltz-2** — Biomolecular complex co-folding and affinity prediction
* **GNINA 1.3** — Convolutional neural network (CNN) molecular docking and scoring
* **OpenMM / drMD** — Production molecular dynamics trajectory generation (`.pdb` / `.dcd`)
* **ORCA 6.1.1** — Quantum mechanics conformer sampling (`GOAT`/`XTB2`) and DFT electrostatic potential (`r2SCAN-3c`/`RESP`) calculations
* **Prometheozyme & Catalysis_cookbook** — Theozyme restraint design and ORCA DOCKER screening

