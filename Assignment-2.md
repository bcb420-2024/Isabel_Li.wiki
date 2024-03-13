# Objective
The objective of assignment 2 is to learn how to calculate differentially expressed genes and to conduct over-representation analysis. This assignment is an extension of assignment 1 where we use the cleaned the data and normalized it from assignment 1. The dataset used here is GSE247993 which was downloaded from GEO. The r notebook can be found [here](https://github.com/bcb420-2024/Isabel_Li/blob/main/A2/a2_isabel_li.Rmd).

# Progress
## Loading the data
- The first step was to load the data from assignment 1. 
- Once I loaded the data in which the low reads were filtered out, I normalized it using the edgeR package.
- 
## Differential expression
- The first step was to create a model design for my analysis. I created to model matrices: one for healthy control vs. AOSD-MAS and another for healthy control vs AOSD.
- The next step is to estimate dispersion and fit the models using the dispersion
- Then, the differentially expressed genes were calculated using a quasi likelihood model, specifically, the function `glmQLFTest` was used. In this model, the p-values were corrected using the Benjamini and Hochberg method.

For the AOSD-MAS comparison to healthy control, there were 3426 which passed the p-value threshold and 988 which passed after FDR correction. Then, for the AOSD comparison to healthy control, there were 4888 which passed the p-value threshold and 3116 which passed after FDR correction.

- I visualized my results using both a volcano plot and a heatmap.

## Thresholded over-representation analysis
- First, I stored all the upregulated, downregulated and the whole gene list separately. Only genes with FDR<0.05 were included.
- Then, I parsed my lists of genes one at a time into the g:profiler function called `gost` using the annotation databases: ‘GO:BP’, ‘REAC’, ‘WP’ as recommended and also ‘KEGG’ as it was used in the author’s paper.
- Afterwards, I filtered for term sizes that are between 5 and 200

For the comparison between healthy controls and AOSD-MAS, most of the terms from the upregulated genes were related to protein polymerization and heat acclimated, and the terms returned from the downregulated genes were related to immune responses. Looking at Table 5., we can see that most of the results corresponds to the terms returns by the downregulated genes.

For the comparison between healthy controls and AOSD, most of the terms from the upregulated genes were related to axonogenesis and dendritic spine development, and the terms returned from the downregulated genes were related to negative regulation of immune responses. Once again, most of the results from Table 10. corresponds to the terms returns by the downregulated genes which are immune response related.

# Interpretation questions
Q1. Do the over-representation results support conclusions or mechanism discussed in the original paper?
In the paper, the authors compared AOSD-MAS patients to control and they found that there was pathway enrichment in genes involved in defense response to viruses and cytokine-mediated signaling pathways. Therefore, the over-representation results do agree because there were many term related to the immune response that was enriched in the above analysis for the upregulated genes. Similar results were found for the AOSD samples by the authors which agree with our results. However, the authors did not report genes that were downregulated, therefore a comparison cannot be made. All together, both the results in this assignment and the paper support the conclusion that monocytes in AOSD are activated to differentiate pro-inflammatory macrophage and produce high levels of pro-inflammatory cytokines.

Q2. Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your results
Yes, there has been many sources of evidence showing the role of the innate system activation during the pathogenesis of AOSD. One publication has shown that macrophages and neutrophils initate and facilitate inflammation in patients with AOSD.(Wang et al. 2019) Another group has also shown that the activated monocytes migrate and accumulate in tissues and differentiate into pro-inflammatory macrophages.(Billiau et al. 2005) These publications further support the findings in this assignment that the there is an increased immune response associated with activated monocytes in AOSD patients with and without MAS.

# Conclusion
In conclusion, I have become more familiar with calculating differential expression and over-representation analysis as well as different ways to visualize the differentially expressed genes. The next step, is to start assignment 3

# References
Billiau, An D., Tania Roskams, Rita Van Damme-Lombaerts, Patrick Matthys, and Carine Wouters. 2005. “Macrophage Activation Syndrome: Characteristic Findings on Liver Biopsy Illustrating the Key Role of Activated, IFN-Gamma-Producing Lymphocytes and IL-6- and TNF-Alpha-Producing Macrophages.” Blood 105 (February): 1648–51. https://doi.org/10.1182/blood-2004-08-2997.

Wang, Meng-Yan, Jin-Chao Jia, Cheng-De Yang, and Qiong-Yi Hu. 2019. “Pathogenesis, Disease Course, and Prognosis of Adult-Onset Still’s Disease: An Update and Review.” Chinese Medical Journal 132 (November): 2856–64. https://doi.org/10.1097/cm9.0000000000000538.
