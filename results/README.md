\# Results Documentation



\## 1. Differential Gene Expression Analysis



Differential gene expression analysis was performed using PyDESeq2 on gene expression count data obtained from the Genomic Data Commons (GDC) database.



\### Dataset Summary



\- Total samples: 122

\- Tumor samples: 120

\- Normal samples: 2

\- Initial unique gene IDs: 60,660

\- Genes retained after filtering: 31,447



\### Differential Expression Criteria



Genes were considered differentially expressed based on the following thresholds:



\- |log2FoldChange| ≥ 1

\- Adjusted p-value (padj) < 0.05



\### Differential Expression Results



A total of 239 differentially expressed genes were identified:



\- Upregulated genes: 54

\- Downregulated genes: 185



\## 2. Volcano Plot



The volcano plot illustrates the relationship between the magnitude of gene expression changes and their statistical significance.



\- X-axis: Log2 Fold Change

\- Y-axis: -log10 Adjusted P-value



This plot helps identify significantly upregulated and downregulated genes.



\## 3. MA Plot



The MA plot visualizes the relationship between average gene expression levels and log2 fold changes.



\- M-axis: Log2 Fold Change

\- A-axis: Mean of normalized expression levels (typically on a log scale)



This visualization helps evaluate expression changes across different levels of gene abundance.



\## 4. Heatmap



The heatmap represents gene expression patterns across the analyzed samples.



It helps visualize similarities and differences in gene expression profiles and identify clusters of genes or samples with similar expression patterns.



\## 5. Summary Plot



The summary plot provides an overview of the differential gene expression analysis, including the distribution and number of significantly upregulated and downregulated genes.



\## 6. Next Step: KEGG Pathway Analysis



The next stage of the project will focus on identifying overlapping genes between differentially expressed genes and KEGG signaling pathways.



The objective is to investigate the potential biological pathways associated with the observed gene expression changes.

