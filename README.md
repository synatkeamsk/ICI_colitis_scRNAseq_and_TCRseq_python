# Comparative Single-Cell Transcriptomic Analysis of ICI-Colitis and Inflammatory Bowel Disease

### Integrative scRNA-seq Analysis Using Scanpy and Python

## Project Overview

Immune checkpoint inhibitors (ICIs) have revolutionized cancer treatment but can induce immune-related adverse events (irAEs), including immune checkpoint inhibitor-associated colitis (ICI-colitis).

Although ICI-colitis shares clinical and histological characteristics with inflammatory bowel diseases (IBD), including ulcerative colitis (UC) and Crohn's disease (CD), the similarities and differences in their cellular and molecular mechanisms remain incompletely understood.

This project aims to systematically reanalyze publicly available single-cell RNA-sequencing (scRNA-seq) datasets to characterize shared and distinct cellular populations, inflammatory pathways, and transcriptional programs across:

- Immune checkpoint inhibitor-associated colitis
- Ulcerative colitis
- Crohn's disease
- Healthy and other study-specific control groups

The analysis uses Python, Scanpy, and scVI to establish a reproducible computational framework for comparative single-cell transcriptomics.

---

## Research Objectives

1. Construct an integrated single-cell atlas across ICI-colitis, UC, CD, and control samples.
2. Characterize immune-cell populations across intestinal tissues and peripheral blood.
3. Identify shared and disease-associated inflammatory transcriptional programs.
4. Investigate CD8 T-cell activation, cytotoxicity, and tissue-associated immune responses.
5. Characterize B-cell, plasma-cell, and myeloid-cell populations.
6. Compare cellular composition across disease groups and tissue compartments.
7. Investigate epithelial and stromal populations where suitable data are available.
8. Identify potential molecular pathways associated with intestinal inflammation.

---

## Public Datasets

The project uses publicly available datasets deposited in the NCBI Gene Expression Omnibus (GEO).

| GEO Accession | Study Focus | Tissue Types |
|---------------|-------------|--------------|
| GSE206301 / GSE206299 | ICI-colitis and controls | Colon tissue |
| GSE206298 | ICI-colitis and controls | Peripheral blood |
| GSE125527 | Ulcerative colitis and controls | Intestinal tissue and PBMC |
| GSE226039 | Crohn's disease and healthy controls | Ileum, rectum, and PBMC |

### Data Availability

Raw sequencing data are available through NCBI GEO.

Large sequencing files and processed AnnData objects are not stored in this GitHub repository.

---

## Computational Workflow

### Phase 1: Data Inspection and Preparation

- Retrieve publicly available GEO datasets.
- Inspect raw sequencing files.
- Extract clinical and sample metadata.
- Identify tissue types and disease groups.
- Prepare gene-expression matrices for Scanpy.

### Phase 2: Data Loading

- Import scRNA-seq expression matrices.
- Convert datasets into AnnData format.
- Preserve original gene-expression counts.
- Standardize sample identifiers.
- Retain clinical and tissue metadata.

### Phase 3: Quality Control

- Calculate mitochondrial RNA percentages.
- Evaluate detected genes and UMI counts.
- Identify low-quality cells.
- Assess potential doublets.
- Apply sample-appropriate filtering criteria.

### Phase 4: Data Integration

- Harmonize gene identifiers.
- Identify highly variable genes.
- Integrate datasets using scVI.
- Evaluate batch effects and biological variation.

### Phase 5: Clustering and Cell Annotation

- Construct neighborhood graphs.
- Perform UMAP visualization.
- Identify clusters using Leiden.
- Independently annotate major cell populations.
- Characterize immune-cell subpopulations.

### Phase 6: Comparative Analysis

- Compare cell-type composition across diseases.
- Perform cell-type-specific differential expression.
- Investigate inflammatory signaling pathways.
- Compare disease-associated transcriptional signatures.
- Evaluate tissue-specific immune responses.

---

## Software and Tools

- Python
- Scanpy
- AnnData
- scVI-tools
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Google Colab

---

## Repository Structure

```text
ICI-Colitis-Scanpy/
│
├── notebooks/
│   ├── 01_Data_Inspection.ipynb
│   ├── 02_Data_Loading.ipynb
│   └── 03_Quality_Control.ipynb (planned)
│
├── scripts/
│
├── metadata/
│
├── figures/
│
├── results/
│
├── README.md
└── .gitignore
```

---

## Current Progress

- [x] Download and inspect public GEO datasets
- [x] Extract preliminary clinical metadata
- [x] Identify disease groups and tissue types
- [x] Prepare ICI-colitis tissue AnnData objects
- [x] Prepare ICI-colitis blood AnnData objects
- [x] Convert UC and control expression matrices
- [x] Convert Crohn's disease and control expression matrices
- [ ] Complete cross-study metadata validation
- [ ] Perform quality control
- [ ] Integrate datasets using scVI
- [ ] Perform clustering and independent cell annotation
- [ ] Conduct comparative differential expression
- [ ] Perform pathway enrichment analysis
- [ ] Generate publication-quality figures

---

## Future Directions

Potential extensions include:

- T-cell receptor repertoire analysis
- B-cell receptor repertoire analysis
- Cell-cell communication analysis
- Cross-disease immune signature validation
- Integration of additional independent cohorts

TCR-seq, BCR-seq, and snRNA-seq are excluded from the current analysis phase.

---

## References

Thomas MF, Slowikowski K, Manakongtreecheep K, Sen P, et al.

Single-cell transcriptomic analyses reveal distinct immune cell contributions to epithelial barrier dysfunction in checkpoint inhibitor colitis.

Nature Medicine. 2024;30:1349–1362.

https://doi.org/10.1038/s41591-024-02971-2

GEO accession: GSE206301

Additional dataset publications and accession references will be documented as the comparative analysis progresses.

---

## Project Status

**Ongoing research project**

Data loading has been completed for the selected datasets. Quality control, integration, clustering, and comparative analyses are in progress or planned.

All findings will require appropriate validation before biological conclusions are drawn.
