
Background
Aquafort is an offshore aquaculture platform developed by the University of New Hampshire (UNH) to research more sustainable aquaculture practices. Between April 2023 to January 2025, eDNA samples were collected from the Aquafort to determine what species of fish were present in the surrounding area. eDNA samples were amplified using MiFish PCR Primers which target the 12s rRNA gene. This gene contains enough variability to identify fish to species.
I analyzed the Aquafort eDNA data to determine which species of fish were present in the environment. This information is helpful for understanding the community of fish inside and around the aquafort. It can also demonstrate whether MiFish PCR primers are useful in aquaculture research.
Methods
Data: I analyzed raw Illumina reads from eDNA samples amplified with MiFish 12S rRNA primers. The samples were collected from Aquafort periodically between April 2023 and January 2025. Some samples were collected while Aquafort was stocked, while others were collected while it was empty. The samples also included negative controls.
Software: Data were analyzed on the Ron computing cluster. Fastq files were passed through the following pipeline in QIIME2:
•	Step 1: Raw read cleaning and quality filtering. fastq was used to trim poly-G sequencing artifacts. CutAdapt was used to remove MiFish primers and discard reads that did not contain primers. DADA2 was used for quality filtering, error correction, and merging read pairs into ASVs. Data from both datasets was then merged.
•	Step 2: Metabarcoding. ASVs were matched to a reference database of fish 12S rRNA sequences using vsearch. Any ASV with less than a 90% matches an rRNA sequence in the database was discarded. Metabarcoding results were summarized and visualized, and results were prepared for export into R.
•	Step 3: Using the R code, tidyverse for fish eDNA data was analyzed using codes. The workflow included Taxonomy Processing, Metadata Integration, Sequencing Depth Filtering, checking for Negative Controls if Fish data was there or not, Relative Abundance, most abundant Taxa, Temporal Community Patterns, Stocked vs. Not Stocked, effect of Water Temperature, Community Visualization (NMDS). 





Pipeline/workflow
 

Questions during data analysis
	Fish taxa detected in the eDNA samples
	Link of fish detections to environmental conditions
	Samples in sufficient quality
	Any fish DNA detected in the negative control
	Abundance of each taxon within a sample
	Most dominant taxa 
	Effect of change over time in fish community composition 
	Effect of stocking fish community composition
	Effect of water temperature in fish communities
	Samples cluster due to environmental conditions


 

Results/Conclusion
The overall analysis of fish eDNA dataset showed a diverse community dominated by Oncorhynchus, Pholis, and Clupea. The negative control contained a salmon signal which indicates possible contamination. For further analysis, using PERMANOVA and NMDS tools  to test the effects of stocking and water temperature followed by quality filtering and metadata integration.
 
