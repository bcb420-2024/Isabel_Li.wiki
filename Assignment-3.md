# Objective
The objective of this assignment is to conduct non-thresholded analysis of the genes and visualize the results through an enrichment map on Cytoscape. Afterwards, a post analysis was conducted on the enrichment map.

# Progress
## GSEA
- fgsea package is required
1. First, we have to import the qlf test output that tested for differential expression
2. Assign ranks to each gene according to their level of expression and sort the genes by their ranking
3. Load in Bader gene set, specifically `Human_GOBP_AllPathways_withPFOCR_no_GO_iea_April_01_2024_symbol.gmt` which can be downloaded [here](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/) programmatically.
4. Run GSEA using code adapted from this [tutorial](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html).
5. Results from fGSEA has to be converted to GSEA report file format using a function, in order for it to be parsed through Cytoscape properly later on.
6. Store the positively and negatively ranked genes to use for Cytoscape later

## Visualize GSEA in Cytoscape
1. I tried automating Cytoscape, however, I ran into an error in the process of uploading data onto Cytoscape. Thus, I did visualization manually through the Cytoscape GUI.
2. Launched Cytoscape.
3. Downloaded the apps from [here](https://apps.cytoscape.org/apps/enrichmentmappipelinecollection). Then, go to cytoscape. Click on Apps -> Install apps from file -> Click on Jar file.  
4. Click on Apps -> 'EnrichmentMap'
5. In the ‘Create EnrichmentMap’ window, add a dataset of the GSEA type by clicking on the ‘+’ plus sign.
6. Use the parameters shown in the image below
![image](https://github.com/bcb420-2024/Isabel_Li/assets/152331527/8290e3cc-26f8-4b63-b0d9-37cc32357837)
7. Click build (bottom right)
Below is the resulting network prior to manual layout
![image](https://github.com/bcb420-2024/Isabel_Li/assets/152331527/d2848aa7-191d-4f2e-aad6-dbc193168c95)
8. Go to Apps -> AutoAnnotate -> New Annotation Set
9. Click on 'Create Annotation' -> Go to Advanced tab -> Select Layer network to prevent cluster overlap.
Below is the annotated network:
![image](https://github.com/bcb420-2024/Isabel_Li/assets/152331527/bf3273b4-d9fe-42cb-baf6-6fb6ee741759)
10. Then we collapsed the network to better see the biological themes

## Post Analysis
- I followed the procedure from this [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea_mod3.html#exercise-2---post-analysis-add-drug-target-gene-sets-to-the-network)
1. I downloaded a gene set from [here](https://www.gsea-msigdb.org/gsea/msigdb/cards/REACTOME_THE_NLRP3_INFLAMMASOME) in the gmt file format
2. In the control panel, click 'options'
3. Select 'Add signature Gene Sets' 
4. Click on 'Load on File' and locate the gene set downloaded.
5. Click on 'Finish'.

# Interpretation
1. Do the enrichment results support conclusions or mechanism discussed in the original paper? How do these results differ from the results you got from Assignment #2 thresholded methods

    In the paper, they studied the most serious complication of AOSD which is macrophage activation syndrome that is initated by the activation of immune system and a cytokine storm. As mentioned previously, we have seen in both the ORA and GSEA that pathways related to immune system activation is enriched and upregulated in patients with AOSDMAS which supports the mechanism discussed in the paper. I also saw that in our enrichment analyses that surface markers of monocytes were enriched which is also found in the paper. These surface markers have costimulatory behaviour that enhances each other’s activities and are mostly found on intermediate monocytes.

    In the paper’s GO enrichment analysis, they revealed genes that were enriched in the AOSDMAS group which are involved in defense response to virus and cytokine-mediated signalling pathways which agrees with the results in this analysis and analysis from assignment 2. One difference is in the paper, there were pathways related to nuclear division that were enriched in AOSDMAS patients whereas my results did not show that.

    Unfortunately, the paper did not report genes that were downregulated so I am not able to compare this portion of the results.

2. Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your result?

    Yes, there has been many sources of evidence showing the role of the innate system activation during the pathogenesis of AOSD. One publication has shown that macrophages and neutrophils initiate and facilitate inflammation in patients with AOSD.  Another group has also shown that the activated monocytes migrate and accumulate in tissues and differentiate into pro-inflammatory macrophages. These publications further support the findings in this assignment that the there is an increased immune response associated with activated monocytes in AOSD patients with and without MAS.

# Conclusion
In conclusion I have learnt so many skills through out this course. Unfortunately, I was not able to automate Cytoscape, but I hope to try again in the future. In the assignments, I was able to learn how to prepare data and conduct enrichment analysis on the genes. Here, I was able to find many of the same results as the original paper did.

# References
1.Subramanian, A. et al. Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences 102, 15545–15550 (2005).

2.Hu, Q. et al. Increased neutrophil extracellular traps activate NLRP3 and inflammatory macrophages in adult-onset Still’s disease. Arthritis Research & Therapy 21, (2019).

3.Jia, J. et al. Neutrophil extracellular trap-induced intermediate monocytes trigger macrophage activation syndrome in adult-onset Still’s disease. BMC Medicine 21, (2023).

