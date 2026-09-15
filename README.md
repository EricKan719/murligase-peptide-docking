# Murligase-peptide-docking

A workflow for designing peptides against bacterial Mur ligase (*Haemophilus influenzae* MurC (PDB 1P3D) and *Pseudomonas aeruginosa* MurF (4CVM)) binding sites with BoltzGen, and scoring them with AutoDock Vina.


## What this does

Given a crystal structure with a bound ligand, the pipeline defines the binding pocket from that ligand, generates peptides against it, filters them on where they actually sit, and docks them.

## How it works

Start with a structure. Download whatever you're targeting from the PDB:

    ./scripts/01_fetch_structure.sh 1P3D data

Work out where the pocket is. You can't design against a site until you've defined it, and nobody annotates that in a PDB file — you derive it by measuring which residues sit near a bound ligand. Give it the structure, the ligand's name, and a distance cutoff:

    python python/map_pocket.py data/1P3D.cif UMA 5.0

That prints the pocket residues and a docking box centred on the ligand. It also tells you which chain it used, and flags modified residues that will cause trouble later.

Then, design some peptides against it. `make_spec.py` turns the residue list into a BoltzGen spec, and the wrapper runs the job:

    python python/make_spec.py data/1P3D.cif A 25,27,28,29,... 8..16 murc.yaml
    ./scripts/03_boltzgen_design.sh murc.yaml out_murc 100

Roughly an hour for 100 designs on an A6000. Run it under tmux.

Now, find out where the designs actually sit. BoltzGen ranks its own output on a refolded complex that doesn't preserve the designed placement, so rank on measured pocket contact instead:

    python python/occupancy.py out_murc/intermediate_designs 25,27,28,29,...

Prepare the receptor. Crystal structures need cleaning before docking — waters and ligands stripped, modified residues repaired, one chain kept:

    python python/prepare_receptor.py data/1P3D.cif murc A 25,27,28,29,...

Pass the pocket residues and it will warn you if any of them get dropped.

Build the ligands and their controls. Peptides come from sequence via PyMOL, and scrambles give you a composition-matched baseline:

    ./scripts/06_prepare_ligands.sh pep TTDPGFGT $(python python/scramble.py TTDPGFGT 5)

Finally, dock across several seeds. One seed isn't a measurement: the search is stochastic enough that the same peptide can move by nearly a kcal/mol between runs:

    python python/dock.py murc.pdbqt pep 25.69,-5.73,48.55 24

It reports the seed spread next to every mean, and warns when the variation between runs is comparable to the difference between ligands.

## Quickstart

    ./scripts/01_fetch_structure.sh 1P3D data
    python python/map_pocket.py data/1P3D.cif UMA 5.0

That prints the pocket residues and a box. Feed the residues to `make_spec.py` to design against them, or go straight to receptor preparation and docking:

    python python/prepare_receptor.py data/1P3D.cif murc A "25,27,28,29,30,31,32,48,49,50,51,70,84,85,86,87,88,91,107,152,173,174,175,177,178,198,346,348,376,377,380,459"
    ./scripts/06_prepare_ligands.sh pep TTDPGFGT $(python python/scramble.py TTDPGFGT 5)
    python python/dock.py murc.pdbqt pep 25.69,-5.73,48.55 24

See `docs/environment.md` for the conda environments and system tools required.


## Sources

Peptide inhibitors with measured IC50 values against *P. aeruginosa* Mur ligases:

- Paradis-Bleau et al., *Peptides* **27** (2006) 1693–1700 — MurD
- Paradis-Bleau et al., *BMC Biochemistry* **9**:33 (2008) — MurF
- Paradis-Bleau et al., *Biochem. J.* **421** (2009) 263–272 — MurE
