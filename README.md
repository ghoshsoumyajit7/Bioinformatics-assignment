# Bioinformatics Assignments

Jupyter notebooks for a series of bioinformatics assignments, covering protein structure analysis, genome annotation, sequence comparison and molecular phylogenetics. Each notebook is written as a step-by-step workflow: every cell does one clearly described task, from downloading the data to producing the final figures and tables.

This repository contains **code only**. Input data, downloaded sequences and generated results are not included; the notebooks download or rebuild them (see [Data](#data)).

## Contents

| Folder | Topic | Notebooks |
|---|---|---|
| [`Assignment 1/`](Assignment%201/) | Protein structure analysis from PDB files | 5 |
| [`Assignment_2/notebooks/`](Assignment_2/notebooks/) | Open reading frames (ORFs) in the *E. coli* genome | 6 |
| [`Assignment_3/`](Assignment_3/) | Human and frog protein comparison | 2 |
| Repository root | Mitochondrial ND1 phylogenetics | 4 |

### Assignment 1: Protein structure analysis

| Notebook | What it does |
|---|---|
| `PDB_File_Analysis_Stepwise.ipynb` | Reads PDB files and extracts the molecule name, the amino-acid sequence of each chain, and the secondary-structure elements (type, position and sequence). |
| `Question_2_PDB_Backbone_Spline.ipynb` | Extracts the alpha-carbon (CA) coordinates of each chain, fits a 3-D B-spline through them and displays the smoothed protein backbone. |
| `Question_3_Phi_Psi_Distribution.ipynb` | Computes backbone dihedral angles (phi, psi) over representative protein families (globins, immunoglobulin, fibronectin type-III, TIM barrel) and estimates their joint distribution for alpha-helices and beta-strands, shown as 2-D scatter and 3-D surface plots. |
| `Question_4_FeedForward_NN_Phi_Psi_Classifier.ipynb` | Trains a feed-forward neural network that predicts local backbone conformation from windows of consecutive (phi, psi) angles, for window sizes n = 3 and n = 4, on a fixed train/test split of PDB entries. |
| `Question_4_FeedForward_NN_Phi_Psi_Classifier_copy.ipynb` | An alternative run of the same classifier, kept for comparison. |

### Assignment 2: ORF detection and classification in *E. coli*

Organism: *Escherichia coli* K-12 substr. DH10B (NCBI assembly `GCA_000019425.1`, `ASM1942v1`). Run the notebooks in numerical order.

| Notebook | What it does |
|---|---|
| `00_Data_Download.ipynb` | Downloads the genome sequence, the annotated coding sequences and the RNA sequences from NCBI and checks that all files are present. |
| `01_Genome_ORF_Detection.ipynb` | Parses the genome, reports nucleotide statistics and detects open reading frames. |
| `02_ORF_Coding_Noncoding_Statistics.ipynb` | Matches the detected ORFs against the annotated coding sequences and compares coding and non-coding ORFs. |
| `03_RNA_Protein_Gene_Length_Analysis.ipynb` | Compares the length distributions of RNA genes and protein-coding genes. |
| `04_Bayesian_ORF_Classifier.ipynb` | Classifies ORFs as coding or non-coding with a Bayesian classifier based on ORF length, using a stratified train/test split. |
| `04_Bayesian_ORF_Classifier_After class balancing.ipynb` | The same classifier with balanced class priors, to correct for class imbalance. |

### Assignment 3: Human and frog protein comparison

The default example compares human beta-globin (HBB) with a *Xenopus tropicalis* beta-like globin (`NP_988859.1`).

| Notebook | What it does |
|---|---|
| `01_Data_Download.ipynb` | Retrieves and validates the two protein records, keeps their accessions and orthology evidence, and saves them as FASTA files. |
| `02_Assignment_Analysis.ipynb` | Reports sequence details, runs BLASTP, builds a Clustal Omega alignment, identifies conserved regions and substitutions, and discusses the results. |

### Phylogenetics project: mitochondrial ND1 (repository root)

Run the notebooks in numerical order.

| Notebook | What it does |
|---|---|
| `01_Data_Preparation.ipynb` | Reads the species list, downloads GenBank records, extracts the ND1 gene, aligns the sequences with MAFFT and removes gapped columns. |
| `02_Phylogenetic_Trees.ipynb` | Builds two UPGMA trees from Euclidean distances, one using 6-D nucleotide features and one using 64-D codon features. Stop codons are reported separately. |
| `03_Parsimony_Analysis.ipynb` | Computes Fitch parsimony scores and reconstructs internal-node states for both trees on the gap-free ND1 alignment. |
| `04_Tree_Comparison.ipynb` | Compares the two trees against a conservative reference topology informed by the literature. |

## Requirements

- Python 3.9 or later with Jupyter
- Python packages: `biopython`, `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`, `requests`

```bash
pip install biopython numpy pandas matplotlib scipy scikit-learn requests jupyter
```

Some notebooks also call external command-line tools, which must be installed and on your `PATH`:

| Tool | Used in |
|---|---|
| [MAFFT](https://mafft.cbrc.jp/alignment/software/) | Phylogenetics `01_Data_Preparation.ipynb` |
| [NCBI BLAST+](https://blast.ncbi.nlm.nih.gov/doc/blast-help/downloadblastdata.html) (`blastp`) | Assignment 3 |
| [Clustal Omega](http://www.clustal.org/omega/) | Assignment 3 |

## Data

No data files are stored in this repository.

- **Assignment 1** reads structures from the [RCSB Protein Data Bank](https://www.rcsb.org/). The PDB identifiers are listed in each notebook.
- **Assignment 2** downloads the *E. coli* DH10B files from NCBI in `00_Data_Download.ipynb`.
- **Assignment 3** downloads the protein records from NCBI in `01_Data_Download.ipynb`.
- **Phylogenetics** expects a species spreadsheet (`MitochondrialGenomes.xlsx`) in the repository root and downloads the GenBank records listed in it.

### NCBI access

Notebooks that query NCBI read two optional environment variables. NCBI asks for a contact email with every request, and an API key raises the request limit.

```bash
export NCBI_EMAIL="your.email@example.com"
export NCBI_API_KEY="your_ncbi_api_key"   # optional
```

## Usage

```bash
git clone https://github.com/ghoshsoumyajit7/Bioinformatics-assignment.git
cd Bioinformatics-assignment
jupyter lab
```

Open a notebook and run the cells from top to bottom. Within each assignment, run the numbered notebooks in order, because later notebooks read the files written by earlier ones.

## Author

Soumyajit Ghosh
