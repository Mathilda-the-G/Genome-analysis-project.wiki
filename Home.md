# Introduction
write a nice introduction here

# Dataset 
Something about the dataset

# Results
## Bandage Results
<img width="396" height="174" alt="bandage_results" src="https://github.com/user-attachments/assets/db06e5fb-20d8-4acc-9428-7bb51c0aa54c" />

## PCA
<img width="478" height="359" alt="PCA" src="https://github.com/user-attachments/assets/09a391cc-6e38-4fce-9c6c-2763dd4f7f06" />

## Vulcano Plot
<img width="495" height="371" alt="vulcano plot" src="https://github.com/user-attachments/assets/c6b45db8-1fd4-4804-9d57-288462cd90f9" />

|Label|Information About Protein|Regulation|
|---|---|---|
|**A**|Nucleobase Transporter|Downregulation|
|**B**|Transitional Endoplasmic Reticulum ATPase|Upregulated|
|**C**|YGGT family according to EggNOGmapper|Upregulated|
|**D**|EggNOGmapper did not find anything|Up|
|**E**|Heat shock protein|Up|
|**F**|YGGT family according to EggNOGmapper|Up|
|**G**|Vasohibin according to EggNOGmapper|Up|
|**H**|Membrane protein|Up|
|**I**|No apical meristem (NAM) protein according to EggNOGmapper|Down|
|**J**|EggNOGmapper did not find anything|Up|
|**K**|EggNOGmapper did not find anything|Down|
|**L**|EggNOGmapper did not find anything|Up|
|**M**|Pyruvate metabolism|Up|
|**N**|Belongs to the BI1 family according to EggNOGmapper|Up|
|**O**|regulation of phenylpropanoid metabolic process|Downregulated|


# Other material
# The 15 most significant proteins

|GeneID|p-value|Regulation|Protein|Function|Source|
|---|---|---|---|---|--|
|g284|1.170560e-27|Downregulated|solute carrier family 23 (nucleobase transporter), member 1|Vitamin digestion and absorption|https://www.genome.jp/dbget-bin/www_bget?ko:K14611|
|g1162|1.683932e-25|Upregulated|transitional endoplasmic reticulum ATPase|transitional endoplasmic reticulum ATPase|https://www.genome.jp/entry/K13525|
|g1819|9.759600e-25|Upregulated|?|YGGT family|?|
|g998|2.511692e-24|Upregulated|?|?|?|
|g160|5.496825e-21|Upregulated|heat shock 70kDa protein 1/6/8|Belongs to the heat shock protein 70 family|https://www.genome.jp/dbget-bin/www_bget?ko:K03283|
|g1818|1.063828e-18|Upregulated|?|YGGT family|?|
|g2530|3.505848e-17|Upregulated|Vasohibin|?|?|
|g1434|4.257347e-17|Downregulated|membrane protein|A lipid bilayer along with all the proteins and protein complexes embedded in it and attached to it|https://www.ebi.ac.uk/QuickGO/term/GO:0016020|
|g1517|5.844599e-17|Downregulated||No apical meristem (NAM) protein|?|
|g1893|5.899909e-17|Upregulated|?|?||
|g1114|7.210957e-17|Downregulated|?||
|g1515|9.765293e-17|Upregulated|?|?||
|g1490|3.943186e-16|Upregulated|Pyruvate metabolism|Belongs to the pyruvate kinase family|https://www.genome.jp/dbget-bin/www_bget?osa00620|
|g480|6.845389e-16|Upregulated||Belongs to the BI1 family||
|g1712|1.884938e-15|Downregulated|regulation of phenylpropanoid metabolic process|Belongs to the ABC transporter superfamily. ABCG family. PDR (TC 3.A.1.205) subfamily|https://amigo.geneontology.org/amigo/term/GO:2000762|


# Merqury (Extra Analysis)


## Questions for grade 4
### Reads quality control
1. How is the quality of your data?

2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?

### Reads preprocessing
3. How many reads have been discarded after trimming?

4. How can this affect your future analyses and results?

5. How is the quality of your data after trimming?

6. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

### Genome and Metagenome Assembly
7. What information can you get from the plots and reports given by the assembler (if
you get any)?

8. What intermediate steps generate informative output about the assembly?

9. How many contigs do you expect? How many do you obtain?

10. Do you expect the same result between different assemblers, for the same data? If
you tried different assemblers, what differences do you see in the result and why do you
think that is?

11. What are the k-mers? What are the problems and benefits of choosing a small or a
large k-mer?

12. Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?

### Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?

14. Do you think your assembly is better/worse than the public one?

### Annotation
15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?

16. How can you evaluate the quality of the obtained functional annotation?

17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

### Mapping
19. What percentage of your reads map back to your contigs? Why do you think that is?

20. What do you interpret from your read coverage differences across the genome?

21. Do you see big differences between replicates?

### Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?

### Expression analyses
23. If your expression results differ from those in the published article, why could it be?
24. How do the different samples and replicates cluster together?

25. How did you sort your differential expression results? Why?

26. Do you need a normalization step? What would you normalize against? Does DESeq
do it?

27. What would you do to increase the statistical power of your expression analysis?



