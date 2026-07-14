# Non-Ionic Surfactant Agentic MD Preparation (`surfactant_modelling_agentic_md`)

This repository contains an end-to-end automated pipeline to prepare, validate, pack, and configure molecular dynamics (MD) simulations for pure non-ionic surfactant systems (specifically $C_{12}E_7$ - dodecyl heptaethylene glycol ether) in a soft water medium (no polymer self-assemblies or divalent ions).

The workflow uses physics-based modeling and is designed to be easily navigated and executed by both human researchers and LLM agents.

## Repository Purpose
The goal is to study non-ionic surfactants using atomistic molecular dynamics simulations. The pipeline prepares the chemical structure of the surfactant, checks for charge neutrality, parameterizes it using GAFF2 and AM1-BCC charges, packs it to a specific concentration ($0.12\text{ M}$), and prepares the necessary input files to run three stages of GROMACS MD (minimization, equilibration, and production run).

## Key Features
1. **Structure Generation**: RDKit is used to generate clean 3D conformers with explicit atom reordering (hydrogens follow their parent heavy atoms).
2. **Topology & Parameterization**: AmberTools (`antechamber` and `parmchk2`) along with `ACPYPE` generate the GAFF2 force field topology.
3. **Charge Redistribution**: A correction script redistributes any minor charge residual to guarantee strict integer charge neutrality.
4. **Concentration-driven Packing**: PACKMOL packs the surfactant and water molecules to achieve a target concentration of $0.12\text{ M}$ (derived from first principles as $N = 244$ surfactant molecules in a $15\text{ nm}$ box) and correct bulk density.
5. **Stage Setup**: Automatically generates GROMACS `.mdp` input files for energy minimization, NVT, NPT equilibration, and production runs.

## Software Prerequisites
To run the automated preparation script, you need:
- **Conda** or a Python 3.11+ environment containing:
  - `rdkit`
  - `openbabel`
  - `acpype`
  - `numpy`
- **AmberTools** (specifically `antechamber` and `parmchk2`)
- **PACKMOL**
- **GROMACS** (v2020 or newer recommended)

## Usage
Refer to [AGENT.md](AGENT.md) for step-by-step instructions on running the scripts, the repository folder map, and how to resume a failed run.
