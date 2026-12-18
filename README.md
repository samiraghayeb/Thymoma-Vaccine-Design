\## 1. Data Acquisition from GDC



The initial step of this project involved accessing the Genomic Data Commons (GDC) Data Portal to retrieve gene expression data.



Data were selected from the GDC Repository using the following filtering criteria:



\- \*\*Data Category:\*\* Transcriptome Profiling

\- \*\*Data Type:\*\* Gene Expression Quantification

\- \*\*Workflow Type:\*\* STAR - Counts

\- \*\*Sample Types:\*\*

&#x20; - Primary Tumor

&#x20; - Solid Tissue Normal



These filtering criteria were applied to obtain gene expression count data for subsequent differential gene expression analysis.











\## Differential Gene Expression Analysis



Gene expression data were obtained from the Genomic Data Commons (GDC) database. A total of 122 samples, including 120 tumor samples and 2 normal samples, were included in the analysis.



The initial dataset contained 60,660 unique gene IDs. Following gene filtering, 31,447 genes were retained for differential expression analysis.



Differential gene expression analysis was performed using \*\*PyDESeq2\*\*, with the following selection criteria:



\- Absolute log2 fold change (|log2FC|) ≥ 1

\- Adjusted p-value (padj) < 0.05



\### Results



A total of 239 differentially expressed genes (DEGs) were identified:



\- \*\*54 upregulated genes\*\*

\- \*\*185 downregulated genes\*\*



\### Data Visualization



The following plots were generated to visualize the differential gene expression results:



\- Volcano plot

\- MA plot

\- Heatmap

\- Summary plot



These results will be used for subsequent KEGG pathway analysis to identify overlapping genes between differentially expressed genes and signaling pathways.



