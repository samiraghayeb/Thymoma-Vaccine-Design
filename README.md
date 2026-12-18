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







\## 2. Differential Gene Expression Analysis



Following the acquisition of gene expression count data from the GDC database, differential gene expression analysis was performed using \*\*DEG Pipeline \& Visualizer (v3.4.0)\*\*.



The software was developed by Alireza Balaei and is based on the PyDESeq2 framework for RNA-seq differential expression analysis.



\*\*Software Repository:\*\*  

https://github.com/alirezabk1382927-sys/DEG-Pipeline-Visualizer



\*\*Software Version:\*\* v3.4.0



\### Analysis Workflow



The downloaded GDC gene expression count files and corresponding sample sheet were imported into the software.



The analysis included the following steps:



1\. Reading and processing GDC gene expression count files.

2\. Extracting gene identifiers and constructing the gene expression count matrix.

3\. Identifying tumor and normal sample groups.

4\. Filtering low-expression genes.

5\. Performing differential gene expression analysis using PyDESeq2.

6\. Identifying significantly upregulated and downregulated genes.

7\. Generating graphical representations of differential gene expression results.



\### Differential Expression Results



A total of 122 samples were analyzed:



\- Tumor samples: 120

\- Normal samples: 2



After filtering, 31,447 genes were retained for differential expression analysis.



Using the following thresholds:



\- |log2FoldChange| ≥ 1

\- Adjusted p-value (padj) < 0.05



A total of 239 differentially expressed genes (DEGs) were identified:



\- Upregulated genes: 54

\- Downregulated genes: 185



\### Data Visualization



The following plots were generated:



\- \*\*Volcano Plot:\*\* Visualization of gene expression fold changes and statistical significance.

\- \*\*MA Plot:\*\* Visualization of log2 fold changes against average gene expression levels.

\- \*\*Expression Heatmap:\*\* Visualization of gene expression patterns across samples.

\- \*\*Summary Bar Chart:\*\* Overview of differential gene expression results.



\### Software Citation



Balaei A. (2026). DEG Pipeline \& Visualizer (v3.4.0) \[Computer software].



https://github.com/alirezabk1382927-sys/DEG-Pipeline-Visualizerس

