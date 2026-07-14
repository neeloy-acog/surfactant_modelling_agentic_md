# Agent Instruction and Navigation Guide (`AGENT.md`)

This guide provides instructions, tool manifests, folder maps, and restoration procedures for human researchers and LLM agents to run, debug, and resume this pipeline.

---

## 1. Repository Purpose
This repository compiles a pipeline for high-throughput structure preparation, parameterization, packing, and simulation setup of non-ionic surfactants (specifically $C_{12}E_7$) in soft water at a concentration of $0.12\text{ M}$.

---

## 2. Folder Map

* `00_input/` — Raw structures, SMILES strings, and canonical inputs.
* `01_structure/` — 3D molecular structures (.sdf, .pdb, .xyz) optimized with RDKit (MMFF94).
* `02_parameterization/` — GAFF2 topology files, Antechamber run logs, ACPYPE outputs (.itp, .top).
* `03_packing/` — PACKMOL input scripts, packed coordinates (.pdb).
* `04_md_inputs/` — GROMACS stage parameter files (.mdp), system-level topology files (.top).
* `05_md_runs/` — Directories for running GROMACS simulations (minimization, equilibration, production).
* `06_analysis/` — Post-simulation trajectory analysis scripts and plots.
* `logs/` — Chronological logs with timestamps for each pipeline step.
* `scripts/` — Python and bash helper scripts for automating each stage.

---

## 3. Tool Manifest

The pipeline uses the following core tools:
1. **RDKit**: Used for 3D conformer embedding (ETKDGv3) and force-field minimization (MMFF94).
2. **Antechamber & Parmchk2**: Part of AmberTools, used to assign GAFF2 atom types and AM1-BCC charges.
3. **ACPYPE**: Converts Amber topologies (.mol2, .frcmod) to GROMACS-compatible format (.itp, .top).
4. **PACKMOL**: Coordinates spatial packing of surfactants and water molecules inside the simulation box.
5. **GROMACS**: MD simulation engine used to run energy minimization, equilibration, and production MD.

---

## 4. How to Resume a Failed Run

Each stage of the pipeline produces canonical outputs. If the run fails, check the logs in `logs/` to identify the failure point and resume as follows:

1. **Failure in Structure Generation (Phase 3)**:
   - Check `00_input/smiles.txt` is correct.
   - Run `python3 scripts/generate_structure.py` and inspect console outputs.
2. **Failure in Parameterization (Phase 4)**:
   - Check `01_structure/C12E7.pdb` exists and has explicit hydrogens.
   - Verify AmberTools environment: `antechamber -h`.
   - Run `bash scripts/run_parameterization.sh`.
3. **Failure in Packing (Phase 5)**:
   - Verify if Packmol is installed and executable: `packmol`.
   - Check that `02_parameterization/C12E7_clean.itp` and `01_structure/C12E7-with_no_Hs.sdf` exist.
   - Run `python3 scripts/run_packing.py` which will attempt pack tolerances [2.0, 2.5, 3.0] Å.
4. **Failure in MD Inputs / Prep (Phase 6)**:
   - Check if GROMACS is in the path: `gmx -version`.
   - Run the simulation setup: `bash scripts/prepare_gromacs_system.sh`.

---

## 5. Phase 0 Audit Results (Permanent Record)

### Force Field: GAFF2 via Antechamber + BCC charges
* **Validation**: GAFF2 is appropriate for polyethylene glycol (PEG) chains and alkyl tails. Standard AM1-BCC charges are standard for organic molecules and represent ether dipoles accurately.
* **Neutrality Gate**: Custom script cleans float charge residue to guarantee a net charge of exactly 0.0000.

### Water Model
* **TIP3P**: Recommeded for default compatibility with AMBER/GAFF topologies in GROMACS. SPC/E is a better thermodynamic alternative but TIP3P is standard for de novo simulations.

### Concentration Verification
* **Box volume**: $15 \times 15 \times 15\text{ nm}^3 = 3.375 \times 10^{-24}\text{ m}^3 = 3.375 \times 10^{-21}\text{ L}$.
* **Required molecules for 0.12 M**:
  \[N = 0.12\text{ mol/L} \times 6.022 \times 10^{23}\text{ molecules/mol} \times 3.375 \times 10^{-21}\text{ L} = 243.89 \approx 244\text{ molecules}\]
* **Resolution**: The original count $N=246$ yields $0.1210\text{ M}$. We correct $N$ to **244 molecules** to yield exactly $0.12\text{ M}$.

### Box Size Verification
* **Micelle size**: C12E7 has aggregation number $N_{agg} \approx 40\text{--}60$ (diameter $\sim 5\text{--}6\text{ nm}$).
* **Periodic artifacts**: Box size of $15\text{ nm}$ ensures $\sim 9\text{ nm}$ distance between micelles and periodic boundaries, avoiding periodic image artifacts.

### Simulation Stages
* **Minimization**: Steepest descent, max 50k steps.
* **Equilibration**: NVT (100 ps, V-rescale thermostat, 298.15 K, position restraints on heavy atoms) followed by NPT (100 ps, Parrinello-Rahman barostat, 1 bar, isotropic).
* **Production**: NPT run for **100 ns** at 298.15 K and 1 bar to observe micellar assembly.
