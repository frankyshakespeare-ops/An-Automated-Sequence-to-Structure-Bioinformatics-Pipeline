# An Automated Sequence-to-Structure Bioinformatics Pipeline

*Investigating the Sequence -> Structure -> Function -> Pathology paradigm on human Beta-globin (HBB) and the Hb Monza (Gly24Arg) variant*

**Lead developer:** Francky Shakespeare GBANDI

**Academic supervisor:** Dr. Bonoukpoè M. Sokame

**Host institution:** International Centre of Insect Physiology and Ecology (*icipe*)

---

## 1. Project overview and scientific context

Interpreting the phenotypic impact of a genetic variant on protein structure and function is a core problem in translational and structural genomics. This project builds a reproducible, end-to-end *in silico* pipeline that takes a raw protein-coding sequence and:

1. characterises it at the sequence level,
2. identifies its evolutionary homologs and functional domains,
3. predicts its 3D fold,
4. models a disease-associated point mutation (Gly24Arg, as seen in the Hb Monza hemoglobinopathy),
5. quantifies the resulting local geometric distortion, and
6. outlines a structure-based virtual screening strategy for a candidate therapeutic.

The notebook (`AnalyseurBio.ipynb`) is written to be transparent about what each stage actually computes: every section is labelled as **executed live**, **methodology template** (real, runnable code that needs an input this repo doesn't ship, e.g. a second structure file), or **illustrative** (a worked numerical example demonstrating how a result would be interpreted, not a real experimental output). This distinction matters most in Section 9 (molecular docking), where no local AutoDock Vina run underlies the reported values - they exist to show the analysis method, not to claim a docking result.

## 2. Pipeline architecture

```
[Raw FASTA input]

1. Quality control & standardisation (BiologicalAnalyzer class)

2. Sequence homology profiling — NCBI BLASTp
     
3. Functional domain annotation — EMBL-EBI InterProScan
     
4. De novo 3D structural prediction — ESMFold / AlphaFold 3
     
5. Global pairwise alignment control — Needleman-Wunsch (Biopython)
     
6. In silico site-directed mutagenesis — Gly24Arg (Hb Monza model)
      
7. Local structural geometry — Cα–Cα distance & RMSD template
    
8. Structure-based virtual screening — AutoDock Vina protocol
```

## 3. Methodology by stage

### Step 1 - Sequence acquisition, quality control & standardisation
A raw polypeptide-coding sequence is parsed and standardised into FASTA format. Object-oriented design encapsulates sequence handling in a `BiologicalAnalyzer` class, which sanitises the input and simulates the central dogma (transcription -> translation) before exposing physicochemical descriptors of the resulting protein.

### Step 2 - Homology profiling via local alignment (NCBI BLASTp)
The query is searched against NCBI's non-redundant (`nr`) protein database and, in parallel, against the curated Swiss-Prot subset for faster, annotation-ready hits.

- **Percent identity** - exact residue correspondence over the aligned region.
- **E-value** - statistical significance of the match; a value near 0 (or ≤ 10⁻⁵⁰) indicates the alignment is essentially certain to reflect true homology rather than chance.

### Step 3 - Functional domain & signature annotation (EMBL-EBI InterProScan)
To decouple raw sequence similarity from functional equivalence, the sequence is scanned against curated signature databases (Pfam, PROSITE, PRINTS) via the InterProScan REST API. For the sequence studied here, this independently maps the query to the **Globin fold (PF00042)** — the conserved domain responsible for reversible O₂/CO₂ coordination via a heme (iron-protoporphyrin IX) cofactor.

### Step 4 - De novo 3D structural modelling (ESMFold / AlphaFold 3)
Tertiary structure is predicted directly from the 1D sequence using ESMFold (called live via its REST API in the notebook) and AlphaFold 3 (run externally; its `.cif` output is loaded and visualised here). Output is kept in mmCIF (`.cif`) format rather than the legacy PDB format to avoid PDB's atom/chain record limits. Model confidence is read from the **pLDDT** score; pLDDT > 90 indicates backbone placement of near-crystallographic reliability.

### Step 5 - Global pairwise alignment & sequence verification (Needleman-Wunsch)
A global alignment (Biopython) checks the translated query against the canonical *Homo sapiens* Beta-globin (HBB) wild-type reference **before** any mutation is introduced, as an internal quality-control step. For the sequence studied here, this returned strict 147/147 (100%) identity, confirming the starting sequence as wild-type.

### Step 6 - In silico site-directed mutagenesis (pathological modelling)
Having confirmed the wild-type starting point, a Gly24Arg substitution is introduced computationally at the sequence level, modelling the structural basis of the Hb Monza hemoglobinopathy: a small, flexible, neutral Glycine at position 24 (helix B) is replaced by a bulky, rigid, positively charged Arginine.

### Step 7 - Local structural geometry
The Cα(24)-Cα(25) distance is measured directly on the real wild-type AlphaFold 3 model (native helical spacing ≈ 3.8 Å). A reusable `compute_rmsd()` function (Biopython `Superimposer`) is provided as a correct methodology template for comparing wild-type and mutant coordinate sets once a folded mutant model is available - this comparison is listed as future work, since no independent 3D re-folding of the mutant was performed in this iteration.

### Step 8 - Structure-based virtual screening & molecular docking (AutoDock Vina)
The notebook documents the full receptor/ligand preparation and grid-box protocol used for AutoDock Vina docking, and shows, with an illustrative worked example, how a resulting pose table (ranked by predicted binding free energy ΔG, kcal/mol) would be parsed and interpreted — for instance, identifying a candidate acting as a pharmacological chaperone that stabilises the mutant fold and limits pathological aggregation (Heinz body formation). **No ligand library or Vina binary was actually run for this repository's current results.**

## 4. Synoptic technical matrix

| Stage | Tool | Input | Output | Key metric | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1. Preprocessing | `BiologicalAnalyzer` (Python/Biopython) | Raw coding sequence | Standardised FASTA + protein descriptors | Sequence integrity, GC%, pI | Executed |
| 2. Homology | NCBI BLASTp API | FASTA sequence | Hit list (XML) | E-value, % identity | Executed |
| 3. Domain annotation | EBI InterProScan | FASTA sequence | Signature/family mapping | Pfam ID (e.g. PF00042) | Executed |
| 4. 3D modelling | ESMFold API / AlphaFold 3 | 1D sequence | `.cif`/`.pdb` model | pLDDT | Executed (ESMFold); external (AF3) |
| 5. Sequence control | Biopython `Align` | Query + reference | Global alignment | % identity vs. HBB WT | Executed |
| 6. Mutagenesis | In silico substitution | WT sequence | Mutant sequence (G24R) | Volume/charge change | Executed |
| 7. Geometry | Biopython `PDB` | 3D coordinates | Cα–Cα distance; RMSD template | Å spacing | Executed (distance); template (RMSD) |
| 8. Docking | AutoDock Vina | Receptor + ligand | Pose ranking | ΔG (kcal/mol) | Illustrative / not executed |

## 5. Repository structure

```
.
├── AnalyseurBio.ipynb     # Main pipeline notebook (all 8 stages, English)
├── README.md              # This file
├── requirements.txt        # Python dependencies
└── LICENSE
```

## 6. Getting started

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
jupyter notebook AnalyseurBio.ipynb
```

Notes:
- Sections 2–4 make live calls to NCBI, EBI and Meta's ESMFold APIs and therefore require an internet connection; NCBI BLASTp queries in particular can take from under a minute to several minutes depending on server load.
- Update the placeholder contact email (`your.email@example.com`) with your own - NCBI Entrez and EBI InterProScan require a valid contact address for API usage.
- AlphaFold 3 structure files are generated externally (no public REST API at time of writing) and must be supplied locally to run Section 5's visualisation and Section 7's geometry calculation.

## 7. Limitations & future work

This is presented as a methodology and reasoning exercise rather than a completed experimental study. Honestly stated limitations:

- No independent 3D structure was folded for the Gly24Arg mutant, so no genuine wild-type-vs-mutant RMSD or steric-clash measurement currently exists - only a reusable code template for computing one.
- The AutoDock Vina docking results shown are illustrative, not the output of an executed docking run.
- Third-party bioinformatics APIs are not guaranteed to return identical results on re-run as underlying databases are updated.

Planned next steps: fold the mutant sequence and compute a real RMSD; curate a ligand library and run an actual Vina docking campaign; extend the pipeline to additional characterised hemoglobin variants (Hb S, Hb C) for comparative validation.

## 8. References

- Cock, P.J.A. et al. (2009). Biopython. *Bioinformatics*, 25(11), 1422–1423.
- Lin, Z. et al. (2023). ESMFold. *Science*, 379(6637), 1123–1130.
- Abramson, J. et al. (2024). AlphaFold 3. *Nature*, 630, 493–500.
- Blum, M. et al. (2021). InterProScan / InterPro. *Nucleic Acids Research*, 49(D1), D344–D354.
- Eberhardt, J. et al. (2021). AutoDock Vina 1.2. *J. Chem. Inf. Model.*, 61(8), 3891–3898.
- Moo-Penn, W.F. et al. (1978). Hemoglobin Monza. *FEBS Letters*, 92(1), 53–56.
