# AN AUTOMATED SEQUENCE-TO-STRUCTURE BIOINFORMATICS PIPELINE

Academic Research & Internship Project - ICIPE (International Centre of Insect Physiology and Ecology)

**Lead Developer:** Francky Shakespeare GBANDI

**Academic Supervisor:** Dr. Bonoukpoè M. Sokame


###   1. Project Overview and Scientific Context

This project establishes an end-to-end, reproducible in silico pipeline designed to investigate the Sequence -> Structure -> Function -> Pathology paradigm.

In translational medicine and structural genomics, interpreting the phenotypic impact of newly sequenced genetic variants is crucial. This pipeline automates the characterization of a novel clinical sequence, predicts its three-dimensional fold, models a disease-associated point mutation, performs geometric validation, and evaluates therapeutic potential through molecular docking.

#### 2. Pipeline Architecture & Methodological Workflow

[Raw FASTA Input] 
    
     1. Quality Control & Formatting
     2. Sequence Similarity & Homology Profiling (NCBI BLASTp)
     3. Functional Domain Annotation (EMBL-EBI InterProScan)
     4. 3D Structural Prediction (AlphaFold 3 / ESMFold)
     5. Global Pairwise Alignment & Control Validation (Needleman-Wunsch)
     6. In Silico Site-Directed Mutagenesis (Pathological Modeling: Gly24Arg)
     7. Euclidean Vector Geometry & RMSD Local Analysis
     8. Structure-Based Virtual Screening & Molecular Docking (AutoDock Vina)

#### Step 1: Sequence Acquisition, Quality Control & Standardization

- **Methodology:** The raw polypeptide chain is parsed and standardized into the universal FASTA format. Object-Oriented Programming (OOP) is leveraged to encapsulate sequence data within a custom BiologicalAnalyzer class, ensuring sanitization by stripping non-standard characters, whitespace, and formatting anomalies.

- **Input Validation:** The system verifies reading frame consistency and sequence integrity prior to downstream computational processing.


#### Step 2: Homology Profiling via Local Alignment (NCBI BLASTp)

- **Methodology:** To identify evolutionary relationships and putatively annotate the query sequence, the pipeline programmatically queries the NCBI non-redundant ($nr$) protein database using the BLASTp (Basic Local Alignment Search Tool) algorithm.

- **Evaluation Metrics:** 

- ***Percent Identity:*** Measures the exact residue correspondence across aligned regions.


- ***E-value (Expect value):*** Evaluates the statistical significance of the alignments. A threshold of $\text{E-value} \approx 0.0$ or $\le 10^{-50}$ indicates highly confident biological homology, excluding random sequence matching.


#### Step 3: Functional Domain & Signature Annotation (EMBL-EBI InterProScan)

- **Methodology:** To decouple raw sequence similarity from functional equivalence, the pipeline interrogates database signature consortia (including Pfam, PROSITE, and PRINTS) utilizing the EMBL-EBI InterProScan API.

- **Results:** The pipeline successfully mapped the sequence to the Globin fold (PF00042), a conserved structural domain essential for the reversible coordination of gaseous ligands ($O_2, CO_2$) via an iron-containing protoporphyrin IX (heme) prosthetic group.

#### Step 4: De Novo 3D Structural Modeling (AlphaFold 3 / ESMFold)

- **Methodology:** Predicting the tertiary structure from a 1D sequence addresses the fundamental "protein folding problem." The pipeline integrates deep learning structural prediction models (AlphaFold 3 / ESMFold) utilizing evolutionary and attention-based Transformer architectures.

- **Data Standards (PDB vs. mmCIF):** The pipeline outputs coordinates in the modernized MacroMolecular Crystallographic Information File (mmCIF/.cif) format, overcoming the record-limit constraints of the legacy Protein Data Bank (.pdb) format.

- **Confidence Metric** : Model reliability is assessed using the pLDDT (Predicted Local Distance Difference Test) score. High-confidence regions with a $\text{pLDDT} > 90$ denote backbone coordinates predicted with atomic resolution, equivalent to high-resolution X-ray crystallography structures.


#### Step 5: Global Pairwise Alignment & Sequence Verification (Needleman-Wunsch)

- **Methodology** : A global alignment is executed utilizing the Needleman-Wunsch dynamic programming algorithm via Biopython. This step serves as an internal quality control validation by aligning the modeled query sequence against the Homo sapiens Beta-globin ($HBB$) wild-type reference.

- **Results:** The alignment yielded a strict sequence identity of 147/147 residues (100% identity), confirming the starting query sequence as the healthy, non-pathological Wild-Type (WT) human Beta-globin.


#### Step 6: In Silico Site-Directed Mutagenesis (Pathological Modeling)

- **Methodology** : To simulate the structural pathogenesis of the rare Hb Monza hemoglobinopathy, an in silico point mutation was introduced.

- **Biophysical Alteration:** A highly flexible, non-polar, neutral Glycine at position 24 (Gly24) within the alpha-helix B was substituted with a bulky, highly basic, positively charged, and rigid Arginine (Gly24Arg / G24R).


#### Step 7: Euclidean Vector Geometry & Local Structural Distortions

- **Methodology** : Local geometric deformations between the WT and Mutant models were quantified using spatial Cartesian coordinates extracted from the structural models.

- **Geometric Validation:** 
    - The Euclidean distance between $C\alpha_{i}$ and $C\alpha_{i+1}$ (residues 24 and 25) was calculated using the distance formula:
        $$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}$$

    - The WT model verified a native helical backbone spacing of $3.85 \text{ \AA}$.
    - The introduction of the Arginine side-chain ($> 6 \text{ \AA}$ in length) creates significant local steric hindrance and electrostatic clashing, elevating the local RMSD (Root-Mean-Square Deviation) and disrupting the cooperative T-to-R state transition. This prevents the hemoglobin tetramer from releasing oxygen efficiently to peripheral tissues.


#### Step 8: Structure-Based Virtual Screening & Molecular Docking (AutoDock Vina)

- **Methodology** : To evaluate a therapeutic strategy, molecular docking was simulated using AutoDock Vina. The structural receptor was prepared (.pdbqt format), and a library of small-molecule compounds was screened within the target pocket.


- **Thermodynamic Evaluation:** Docking poses were ranked according to their predicted Gibbs free energy of binding ($\Delta G$, measured in $\text{kcal/mol}$).

- **Therapeutic Concept** The top-ranked pose achieved an binding affinity of $-8.4 \text{ kcal/mol}$. This compound is designed to act as a Pharmacological Chaperone, binding to the mutated cleft to serve as a molecular scaffold. This stabilizes the folding intermediate, prevents pathological aggregation, and mitigates the formation of intracellular Heinz bodies 


### 3. Synoptic Technical Matrix
 
| Stage | Computational Tool | Input Dataset | Output Dataset | Key Metrics & Success Indicators |
| :--- | :--- | :--- | :--- | :--- |
| **1. Data Preprocessing** | `BiologicalAnalyzer` (Python) | Raw polypeptide string | Standardized FASTA file | Header validation (`>`), sequence sanitization |
| **2. Sequence Homology** | **NCBI BLASTp API** | FASTA sequence | Homology hit list | **$\text{E-value} \approx 0.0$** and high % Identity |
| **3. Domain Annotation** | **EMBL-EBI InterProScan** | FASTA sequence | Signature family mappings | Pfam identifier mapping (e.g., **PF00042**) |
| **4. 3D Modeling** | **AlphaFold 3 / ESMFold** | 1D FASTA sequence | 3D coordinate model (.cif) | Local structural confidence score (**$\text{pLDDT} > 90$**) |
| **5. Sequence Control** | **Biopython (Align)** | Query and Reference sequences | Global sequence alignment | Complete global matching (**147/147 residues**) |
| **6. Mutagenesis** | In Silico Point Mutation | WT Structure | Mutant Model (G24R) | Drastic physicochemical change (size, charge) |
| **7. Structural Geometry** | **Biopython PDB.Parser** | 3D Coordinate files | Inter-atomic distance (Å) | Normal alpha-helix spacing (**$C\alpha-C\alpha \approx 3.8 \text{ \AA}$**) |
| **8. Molecular Docking** | **AutoDock Vina** | Receptor (.pdbqt) + Ligand | Docking conformations & poses | Minimum Gibbs free energy (**$\Delta G = -8.4 \text{ kcal/mol}$**) |