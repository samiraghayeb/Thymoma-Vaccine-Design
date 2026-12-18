# \# Thymoma-Vaccine-Design

# 

# \## Project Overview

# 

# This project aims to investigate the molecular characteristics of thymoma through gene expression analysis, identification of differentially expressed genes (DEGs), and exploration of relevant signaling pathways.

# 

# The primary objective is to identify genes that may contribute to the molecular mechanisms of thymoma and investigate their potential relevance to downstream vaccine-related research.

# 

# The analytical workflow includes data acquisition from the Genomic Data Commons (GDC), differential gene expression analysis, gene identifier conversion, and pathway-based gene overlap analysis using Venny and the Kyoto Encyclopedia of Genes and Genomes (KEGG) database.

# 

# \---

# 

# \# 1. Data Acquisition from GDC

# 

# \## 1.1. Data Source

# 

# The initial step of this project involved accessing the Genomic Data Commons (GDC) Data Portal to retrieve gene expression data for thymoma-related analyses.

# 

# The GDC repository was used to obtain RNA-sequencing gene expression data from primary tumor and normal tissue samples.

# 

# \*\*Data Source:\*\* \[Genomic Data Commons (GDC)](https://portal.gdc.cancer.gov/)

# 

# \## 1.2. Data Selection Criteria

# 

# Data were selected from the GDC Repository using the following filtering criteria:

# 

# | Parameter | Selected Criteria |

# |---|---|

# | Data Category | Transcriptome Profiling |

# | Data Type | Gene Expression Quantification |

# | Workflow Type | STAR - Counts |

# | Tumor Sample Type | Primary Tumor |

# | Normal Sample Type | Solid Tissue Normal |

# 

# These filtering criteria were applied to obtain gene expression count data for subsequent differential gene expression analysis.

# 

# \## 1.3. Purpose of Data Acquisition

# 

# The downloaded RNA-sequencing count files and their corresponding sample information were used as input for differential gene expression analysis.

# 

# The comparison between tumor and normal samples was intended to identify genes showing significant changes in expression that could be relevant to thymoma biology.

# 

# \---

# 

# \# 2. Differential Gene Expression Analysis

# 

# \## 2.1. Software and Analytical Framework

# 

# Following the acquisition of gene expression count data from the GDC database, differential gene expression analysis was performed using \*\*DEG Pipeline \& Visualizer (v3.4.0)\*\*.

# 

# The software was developed by Alireza Balaei and is based on the PyDESeq2 framework for RNA-seq differential expression analysis.

# 

# \*\*Software Repository:\*\*

# 

# https://github.com/alirezabk1382927-sys/DEG-Pipeline-Visualizer

# 

# \*\*Software Version:\*\* v3.4.0

# 

# \## 2.2. Analysis Workflow

# 

# The downloaded GDC gene expression count files and corresponding sample sheet were imported into the software.

# 

# The analysis included the following steps:

# 

# 1\. Reading and processing GDC gene expression count files.

# 2\. Extracting gene identifiers and constructing the gene expression count matrix.

# 3\. Identifying tumor and normal sample groups based on sample metadata.

# 4\. Filtering genes with low expression levels.

# 5\. Performing differential gene expression analysis using PyDESeq2.

# 6\. Identifying significantly upregulated and downregulated genes.

# 7\. Generating graphical representations of differential gene expression results.

# 

# \## 2.3. Sample Information

# 

# A total of 122 samples were included in the initial analysis.

# 

# | Sample Category | Number of Samples |

# |---|---:|

# | Primary Tumor | 120 |

# | Solid Tissue Normal | 2 |

# | \*\*Total\*\* | \*\*122\*\* |

# 

# After filtering, 31,447 genes were retained for differential gene expression analysis.

# 

# \## 2.4. Differential Expression Criteria

# 

# The following statistical thresholds were used to identify significantly differentially expressed genes:

# 

# \- Absolute log2 fold change: |log2FoldChange| ≥ 1

# \- Adjusted p-value: padj < 0.05

# 

# These thresholds were applied to distinguish genes with substantial expression changes and statistically significant differences between the analyzed sample groups.

# 

# \## 2.5. Differential Expression Results

# 

# A total of 239 differentially expressed genes (DEGs) were identified.

# 

# | Gene Regulation Status | Number of Genes |

# |---|---:|

# | Upregulated Genes | 54 |

# | Downregulated Genes | 185 |

# | \*\*Total DEGs\*\* | \*\*239\*\* |

# 

# The 54 upregulated genes were subsequently selected for comparison with genes associated with relevant KEGG signaling pathways.

# 

# \## 2.6. Data Visualization

# 

# The following visualizations were generated during the differential gene expression analysis:

# 

# \- \*\*Volcano Plot:\*\* Displays the relationship between gene expression fold changes and statistical significance, allowing the identification of significantly upregulated and downregulated genes.

# \- \*\*MA Plot:\*\* Illustrates log2 fold changes in relation to average gene expression levels.

# \- \*\*Expression Heatmap:\*\* Provides a visual representation of gene expression patterns across the analyzed samples.

# \- \*\*Summary Bar Chart:\*\* Presents an overview of the differential gene expression results, including the number of upregulated and downregulated genes.

# 

# \## 2.7. Software Citation

# 

# Balaei A. (2026). DEG Pipeline \& Visualizer (v3.4.0) \[Computer software].

# 

# https://github.com/alirezabk1382927-sys/DEG-Pipeline-Visualizer

# 

# \## 2.8. Analytical Considerations

# 

# The initial dataset contained an unequal number of tumor and normal samples (120 versus 2).

# 

# This imbalance is an important limitation when interpreting differential expression results. In particular, the small number of normal samples may affect the reliability of variance estimation and statistical comparisons.

# 

# Therefore, the identified DEGs should be considered preliminary candidates requiring further validation.

# 

# \---

# 

# \# 3. Initial Identification of Overlapping Genes Using Venny

# 

# \## 3.1. Objective

# 

# Following differential gene expression analysis, an initial comparison was performed between the identified upregulated genes and genes associated with selected KEGG signaling pathways.

# 

# The main objective was to identify shared genes that could provide preliminary insights into the molecular pathways potentially associated with thymoma.

# 

# \## 3.2. Analysis Method

# 

# The online Venny tool was used to perform a Venn diagram-based comparison between two gene sets:

# 

# \- \*\*Set 1:\*\* Upregulated genes identified through differential gene expression analysis.

# \- \*\*Set 2:\*\* Genes associated with selected KEGG signaling pathways.

# 

# The initial comparison was performed to identify overlapping genes between the two datasets.

# 

# \## 3.3. Initial Results

# 

# The initial Venny analysis did not identify any overlapping genes between the upregulated gene set and the selected KEGG pathway genes.

# 

# \## 3.4. Interpretation

# 

# The absence of overlapping genes indicated that no shared gene identifiers were detected between the two input datasets.

# 

# However, this result did not necessarily indicate the absence of biological associations between the upregulated genes and the selected signaling pathways.

# 

# Several technical factors could explain the absence of detected overlaps:

# 

# 1\. Differences in gene identifier formats between the datasets.

# 2\. Inconsistencies in gene nomenclature and identifier representation.

# 3\. Differences between Ensembl Gene IDs, Entrez Gene IDs, and official gene symbols.

# 4\. Incomplete or inconsistent gene lists.

# 5\. Differences in the selection of KEGG pathway-associated genes.

# 

# These possibilities highlighted the importance of standardizing gene identifiers before performing downstream gene overlap analyses.

# 

# \## 3.5. Next Step

# 

# To address potential identifier inconsistencies, a Python-based workflow was developed to convert gene identifiers into standardized gene symbols.

# 

# The converted gene symbols were subsequently used in a second Venny analysis.

# 

# \---

# 

# \# 4. Conversion of Gene Identifiers to Gene Symbols Using Python

# 

# \## 4.1. Objective

# 

# Following the initial Venny analysis, which identified no overlapping genes, an additional step was performed to improve the compatibility of gene identifiers between the upregulated gene dataset and the selected KEGG pathway gene lists.

# 

# A Python-based workflow was developed using Jupyter Notebook to convert gene identifiers into their corresponding gene symbols.

# 

# \*\*Jupyter Notebook:\*\*

# 

# `Conversion of Identifiers to Gene Symbols.ipynb`

# 

# \## 4.2. Analysis Method

# 

# The Python-based analysis was designed to perform the following operations:

# 

# 1\. Read the input gene identifier list.

# 2\. Process the available gene identifiers.

# 3\. Convert gene identifiers into their corresponding gene symbols.

# 4\. Organize the converted gene symbols into a standardized format.

# 5\. Generate an output containing the converted gene symbols for downstream analyses.

# 

# \## 4.3. Importance of Gene Identifier Standardization

# 

# Gene expression datasets and pathway databases may represent genes using different identifier systems.

# 

# For example, a gene may be represented using an Ensembl Gene ID, an Entrez Gene ID, or an official gene symbol.

# 

# These different representations can refer to the same biological gene but may not be recognized as identical strings during a direct comparison.

# 

# Therefore, converting gene identifiers into standardized gene symbols is an important preprocessing step for improving compatibility between gene expression datasets and pathway-associated gene lists.

# 

# \## 4.4. Purpose

# 

# The main purpose of this step was to reduce identifier-related inconsistencies and improve the accuracy of downstream gene overlap analysis.

# 

# Standardized gene symbols were subsequently used to reassess the relationship between the 54 upregulated genes and the genes associated with selected KEGG signaling pathways.

# 

# \## 4.5. Next Step

# 

# Following gene identifier conversion, a second Venny analysis was performed to identify potential overlapping genes between the upregulated gene set and selected KEGG signaling pathways.

# 

# \---

# 

# \# 5. Identification of Overlapping Upregulated Genes with KEGG Signaling Pathways Using Venny

# 

# \## 5.1. Objective

# 

# Following the conversion of gene identifiers into standardized gene symbols, a second Venny analysis was performed.

# 

# The objective was to identify genes shared between the 54 upregulated genes obtained from differential gene expression analysis and genes associated with selected KEGG signaling pathways.

# 

# This analysis was intended to identify preliminary candidate genes potentially associated with important signaling networks involved in tumor biology, immune regulation, and thymic development.

# 

# \## 5.2. Selection and Prioritization of Signaling Pathways

# 

# The signaling pathways selected for this investigation were organized into four groups according to their biological relevance to thymoma development, tumor-associated signaling, immune regulation, and thymic differentiation.

# 

# \### Group A: Major Signaling Pathways in Thymoma

# 

# \*\*Priority: High\*\*

# 

# These pathways were selected to investigate major cellular processes associated with cell proliferation, survival, differentiation, and tumor-related signaling.

# 

# | Signaling Pathway | KEGG ID | Representative Genes |

# |---|---|---|

# | PI3K-Akt signaling pathway | hsa04151 | PIK3CA, AKT1, AKT2, PTEN, MTOR |

# | mTOR signaling pathway | hsa04150 | MTOR, RPTOR, RICTOR, TSC1, TSC2 |

# | MAPK signaling pathway | hsa04010 | KRAS, HRAS, BRAF, MAPK1, MAPK3 |

# | Ras signaling pathway | hsa04014 | KRAS, HRAS, NRAS, RAF1 |

# | Cell cycle | hsa04110 | CDK1, CDK2, CDK4, CCND1, RB1 |

# | p53 signaling pathway | hsa04115 | TP53, MDM2, CDKN1A, BAX |

# | Wnt signaling pathway | hsa04310 | CTNNB1, APC, AXIN1, WNT1 |

# | ErbB signaling pathway | hsa04012 | EGFR, ERBB2, ERBB3, GRB2 |

# 

# These pathways were prioritized for investigating the molecular mechanisms potentially associated with thymoma, including cell growth, survival, proliferation, and cell cycle regulation.

# 

# \### Group B: Immune-Related Signaling Pathways

# 

# \*\*Priority: High\*\*

# 

# Considering the important relationship between thymic biology and immune regulation, immune-related pathways were also included in the analysis.

# 

# | Signaling Pathway | KEGG ID | Representative Genes |

# |---|---|---|

# | T cell receptor signaling pathway | hsa04660 | CD3D, CD3E, CD247, LCK, ZAP70 |

# | Antigen processing and presentation | hsa04612 | B2M, TAP1, TAP2, HLA-A, HLA-B |

# | PD-L1 expression and PD-1 checkpoint pathway in cancer | hsa05235 | CD274, PDCD1, PDCD1LG2, JAK1 |

# | JAK-STAT signaling pathway | hsa04630 | JAK1, JAK2, STAT1, STAT3 |

# | Chemokine signaling pathway | hsa04062 | CXCL12, CXCR4, CCL25, CCR9 |

# | Th1 and Th2 cell differentiation | hsa04658 | TBX21, GATA3, STAT4, STAT6 |

# | Th17 cell differentiation | hsa04659 | RORC, STAT3, IL17A, IL6 |

# 

# These pathways were selected to investigate immune signaling, T-cell regulation, antigen presentation, cytokine signaling, and interactions between tumor cells and the immune microenvironment.

# 

# An important consideration is that some immune-related genes, such as CD3D and ZAP70, may primarily reflect the presence or activity of infiltrating T lymphocytes rather than tumor-cell-specific expression.

# 

# Similarly, genes involved in antigen presentation, including HLA genes and B2M, may provide information about the antigen presentation capacity of the analyzed tissue.

# 

# Therefore, immune-related genes should not automatically be considered tumor-specific antigens.

# 

# \### Group C: Thymic Development and Differentiation Pathways

# 

# \*\*Priority: Medium\*\*

# 

# This group includes pathways involved in developmental signaling, cellular differentiation, and tissue organization.

# 

# | Signaling Pathway | KEGG ID | Representative Genes |

# |---|---|---|

# | Notch signaling pathway | hsa04330 | NOTCH1, NOTCH2, HES1, JAG1 |

# | TGF-beta signaling pathway | hsa04350 | TGFB1, TGFBR1, SMAD2, SMAD3 |

# | Hedgehog signaling pathway | hsa04340 | SHH, SMO, GLI1, PTCH1 |

# | Hippo signaling pathway | hsa04390 | YAP1, WWTR1, LATS1, LATS2 |

# 

# In addition to these pathways, \*\*FOXN1\*\* was considered an important gene regulator associated with thymic development and epithelial differentiation.

# 

# Although FOXN1 is not an independent KEGG signaling pathway, its biological relevance makes it an important candidate for further investigation.

# 

# \### Group D: Additional Signaling Pathways

# 

# \*\*Priority: Exploratory\*\*

# 

# Additional pathways were included to investigate complementary biological processes potentially associated with tumor progression, inflammation, cell death, and angiogenesis.

# 

# | Signaling Pathway | KEGG ID | Representative Genes |

# |---|---|---|

# | NF-kappa B signaling pathway | hsa04064 | NFKB1, RELA, IKBKB |

# | TNF signaling pathway | hsa04668 | TNF, TNFRSF1A, CASP8 |

# | Apoptosis | hsa04210 | BAX, BCL2, CASP3 |

# | VEGF signaling pathway | hsa04370 | VEGFA, KDR, FLT1 |

# | Cytokine-cytokine receptor interaction | hsa04060 | IL7, IL6, IL2, IL10 |

# 

# These pathways were included as complementary targets for exploring additional molecular mechanisms that may contribute to thymoma-associated biological processes.

# 

# \## 5.3. Analysis Method

# 

# The Venny online tool was used to compare standardized gene symbols from the upregulated gene dataset with gene symbols associated with the selected KEGG signaling pathways.

# 

# The analysis involved the following steps:

# 

# 1\. Selection of the 54 upregulated genes identified during differential gene expression analysis.

# 2\. Conversion and standardization of gene identifiers into gene symbols.

# 3\. Preparation of gene lists corresponding to selected KEGG signaling pathways.

# 4\. Importing the gene lists into the Venny online tool.

# 5\. Performing Venn diagram-based comparisons.

# 6\. Identifying genes shared between the upregulated gene dataset and individual KEGG signaling pathways.

# 

# The main objective was to identify overlapping genes that could be prioritized for subsequent functional and biological investigations.

# 

# \## 5.4. Results of Venny Analysis

# 

# Following gene identifier standardization, the second Venny analysis identified overlapping genes in three of the investigated signaling pathways.

# 

# The identified results are summarized below:

# 

# | Signaling Pathway | KEGG ID | Overlapping Genes |

# |---|---|---|

# | PI3K-Akt signaling pathway | hsa04151 | GNGT1, COL2A1 |

# | Ras signaling pathway | hsa04014 | GNGT1 |

# | Chemokine signaling pathway | hsa04062 | GNGT1 |

# 

# \### Summary of Identified Genes

# 

# A total of \*\*two unique overlapping genes\*\* were identified across the three reported signaling pathways.

# 

# \*\*1. GNGT1\*\*

# 

# GNGT1 was identified as a shared gene in three signaling pathways:

# 

# \- PI3K-Akt signaling pathway (hsa04151)

# \- Ras signaling pathway (hsa04014)

# \- Chemokine signaling pathway (hsa04062)

# 

# Its presence across multiple pathway-associated gene lists makes it an interesting candidate for further investigation.

# 

# \*\*2. COL2A1\*\*

# 

# COL2A1 was identified as an overlapping gene in the PI3K-Akt signaling pathway (hsa04151).

# 

# Its association with the selected pathway provides another candidate for further investigation of the biological mechanisms potentially relevant to thymoma.

# 

# \## 5.5. Biological Interpretation

# 

# The identification of GNGT1 and COL2A1 following gene identifier standardization suggests that the initial absence of overlapping genes may have been related, at least in part, to differences in gene identifier representation.

# 

# Among the identified genes, GNGT1 is particularly interesting because it was detected in three different pathway-associated gene lists.

# 

# COL2A1 was also identified in the PI3K-Akt pathway comparison.

# 

# These findings provide preliminary candidates for investigating the molecular characteristics of thymoma and exploring potential relationships between differential gene expression and selected signaling pathways.

# 

# However, the presence of a gene in a KEGG pathway does not necessarily demonstrate that the corresponding pathway is activated or that the gene directly contributes to tumor development.

# 

# Further functional, statistical, and experimental investigations are required to establish the biological significance of these findings.

# 

# \## 5.6. Next Steps

# 

# Based on the results of the second Venny analysis, the following investigations are proposed:

# 

# 1\. \*\*Functional Characterization:\*\* Investigate the known biological functions of GNGT1 and COL2A1.

# 2\. \*\*Expression Analysis:\*\* Examine the expression levels of these genes in tumor and normal samples.

# 3\. \*\*Pathway Investigation:\*\* Explore their potential relationships with PI3K-Akt, Ras, and Chemokine signaling pathways.

# 4\. \*\*Biological Validation:\*\* Evaluate whether the identified genes have a relevant role in thymoma-associated biological processes.

# 5\. \*\*Candidate Prioritization:\*\* Assess their suitability for further investigation in the context of thymoma vaccine design.

# 6\. \*\*Additional Pathway Analysis:\*\* Perform complementary pathway enrichment and functional analyses to identify other potentially relevant molecular candidates.

# 

# \---

# 

# \# 6. Overall Research Workflow

# 

# The current analytical workflow can be summarized as follows:

# 

# 1\. Acquisition of RNA-sequencing gene expression data from GDC.

# 2\. Differential gene expression analysis using DEG Pipeline \& Visualizer (v3.4.0).

# 3\. Identification of 239 differentially expressed genes, including 54 upregulated and 185 downregulated genes.

# 4\. Initial comparison of upregulated genes with selected KEGG pathway genes using Venny.

# 5\. Conversion of gene identifiers into standardized gene symbols using Python.

# 6\. Reassessment of gene overlap using Venny.

# 7\. Identification of GNGT1 and COL2A1 as preliminary overlapping gene candidates.

# 8\. Further functional and biological investigation of the identified genes.

# 

# \---

# 

# \# 7. Current Findings and Future Directions

# 

# The current analysis identified two unique overlapping genes, GNGT1 and COL2A1, through comparison of upregulated genes with selected KEGG signaling pathway gene lists.

# 

# GNGT1 was detected in the PI3K-Akt, Ras, and Chemokine signaling pathway comparisons, whereas COL2A1 was detected in the PI3K-Akt signaling pathway comparison.

# 

# These findings represent an initial step toward identifying molecular candidates that may be relevant to thymoma-associated biological mechanisms.

# 

# Future work will focus on validating the expression patterns of these genes, investigating their biological functions, and evaluating their potential relevance to downstream vaccine-related research.

# 

# \*\*Important:\*\* The identified overlapping genes are preliminary research candidates and should not be considered validated tumor antigens or vaccine targets without additional evidence.

