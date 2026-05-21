# 1. Introduction
write a nice introduction here

# 2. Methods and Results
## 2.1 DNA pre-processing
### 2.1.1 FastQC for DNA Reads
FastQC was used to determine the quality of the DNA reads and the results were overall okay before trimming, with somewhat worse quality at the ends of the reads:

<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/610ba09a-129a-48cc-8ec6-45711b3800e4" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/b7a99047-0243-4f88-a25d-c5c04591e8d9" />

### 2.1.2 Trimmomatic for DNA Reads
Trimmomatic was used tro trim the reads of the worse quality parts and trim away adapters. Trimmomatic was used with the pair-end mode with both unpaired and paired ends. The number of reads which were cut away were 242,919.

### 2.1.3 FastQC for DNA Reads Again
After trimming FastQC was used again to control the quality after trimming. The results were a little better, since the parts at the ends with were of lesser quality had been trimed:


<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/e7162715-ff97-4314-9e0b-1ada3df3b2b4" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/50dee6cf-ee63-4e96-9f7f-46bcb6b47c54" />
***
## 2.3 Genome Assembly
### 2.3.1 Flye
Flye was used to assemble the Nanopore long reads and the special parameter which had to be used for the slurm was´--nano-raw´.

### 2.3.2 BWA-mem2
After the Nanopore long reads were assembled the trimmed Illumina short reads were mapped to the assembly using BWA. Because of problems with CPU hours this was done by downloading BWA to my local computer and running it locally. To make this more effiecient pipeline were used to convert this to a sorted bam-file with an index.

### 2.3.3 Pilon
Pilon was used to polish the mapped assembly. Pilon was also run on my local computer due to the problems with CPU hours on Uppmax.
***
## 2.4 Assembly Evaluation
### 2.4.1 Bandage
Bandage is a software which is used to visualize de novo assembly graphs. The image below was the resulting graph from the flye output:

<img width="500" height="300" alt="bandage_results" src="https://github.com/user-attachments/assets/db06e5fb-20d8-4acc-9428-7bb51c0aa54c" />

### 2.4.2 BUSCO
BUSCO was used to determine the quality of the assembly. When running BUSCO ´viridiplantae_odb10´ was used as the lineage, since it was used in the article. The overall busco score of the assembly was that 43 of 425 conserved genes were found on the assembled chromosome and that the assembly was made of 44 contigs.

### 2.4.3 QUAST
QUAST is an assembly evaluation tool which calculated the N50 score of the assembly, which represents the shortest contig at 50% of the assembly length. QUAST calculated the N50 score to be 2874052 and the NGA50 score to be 2874052. The high N50 score is a sign of a great assembly and the NGA50 score is a sign of an assembly without missassemblies.
***
## 2.5 RNA pre-processing
### 2.5.1 FastQC for RNA Reads
#### 2.5.1.1 Control
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/8a5fd933-0a04-4b4f-b6a6-b891693708a4" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/3b32746e-cb39-4eb4-a485-4937a08cdd87" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/d1d76987-425d-481b-a628-3256293cb2a9" />

#### 2.5.1.2 Heat Treated
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/3ed955ae-ecab-4d53-992b-1b6f9562fdb0" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/9475f5f5-7c5c-461b-9ff2-27e28504b908" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/6592b04b-02a0-4e3d-817a-74e0e5e84c02" />

### 2.5.2 Trimmomatic for RNA Reads
#### 2.5.2.1 Control
The number of sequences or reqads that were trimmed after trimmomatic:

Control 1: $21,684,383 - 21,258,413 = 425,970$

Control 2: $21,983,448 - 21,569,820 = 413,628$

Control 3: $22,921,737 - 22,440,698 = 481,039$


#### 2.5.2.2 Heat Treated
The number of sequences or reqads that were trimmed after trimmomatic:

Heat Treated 1: $22,254,075 - 21,245,911 = 1,008,164$

Heat Treated 2: $21,629,229 - 21,198,577 = 430,652$

Heat Treated 3: $22,229,513 - 21,840,506 = 389,007$

### 2.5.3 FastQC for RNA Reads
#### 2.5.3.1 Control
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/7884ce1b-7c20-41f8-ae89-cb3cca2ba695" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/2c91db3b-2dd9-4b2b-b78a-4f2212f35469" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/a32b8ce4-ba69-44ca-8c56-1614a8a36178" />

#### 2.5.3.2 Heat treated
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/b836d691-3ee6-4eb3-b6b4-e983dbd2f4c6" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/7566b3d4-9814-43a1-b9a8-204209810237" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/325418e0-5147-4e11-bdad-c4f3335f6e76" />
***
## 2.6 Assembly Masking
### 2.6.1 RepeatModeler
RepeatModeler was used to create a database for RepeatMasker using the polished genome from pilon.
### 2.6.2 Repeat Masker
Repeat masker was used to mask the genome of repeatative sequences which are difficult for some softwares to handle.

## 2.7 RNA reads mapping
### 2.7.1 HISAT2
HISAT2 was used to align the RNA reads to the assembled genome. The mapping was done in order to map the RNA reads to exon sequences in the genome assembly to ease the identification of genes in the chromosome.
***
## 2.8 Assembly Annotation
### 2.8.1 BRAKER3
BRAKER3 is a software which was used for structural annotation of the genome, meaning the identification of introns, exons and such in the assembled genome.

### 2.8.2 EggNOGmapper
EhhNOGmapper is a functional annotation softwares and annotates the identified genes in the genome based on the .aa and .gtf files from BRAKER3.
***
## 2.9 Differential Expression Analysis
### 2.9.1 FeatureCounts
FeatureCounts is a program which counts exons or reads which maps to a specific part to different features. The result from FeatureCounts were that the majority of the reads from hisat2 were not assigned to a specific part of the genome. Because the RNA reads comes from the whole genome and only one chromosome were assembled, the unassigned reads are not something to worry about.

### 2.9.2 DESeq2
#### 2.9.2.1 The Samples
<img width="594" height="365" alt="PCA" src="https://github.com/user-attachments/assets/d1d1e05a-8afd-4c27-8153-989899d37f77" />
In the PCA plot one can observe that the heat treated samples are clustered relativly tightly togheter in the right bottom corner, and that two of the control samples are clustered in the left bottom corner while one contol sample is an outlier being in the top center of the plot.

### 2.9.2.2 The Expressed Genes
<img width="495" height="371" alt="vulcano plot" src="https://github.com/user-attachments/assets/c6b45db8-1fd4-4804-9d57-288462cd90f9" />

The Vulcano plot above shows the 15 most significant genes and the table below shows their lable, what EggNOGmapper idetified them as, and their regulation.

|Label|Information About Protein|Regulation|
|---|---|---|
|**A**|Nucleobase Transporter|Downregulation|
|**B**|Transitional Endoplasmic Reticulum ATPase|Upregulated|
|**C**|YGGT family according to EggNOGmapper|Upregulated|
|**D**|EggNOGmapper did not find anything|Upregulated|
|**E**|Heat shock protein|Upregulated|
|**F**|YGGT family according to EggNOGmapper|Upregulated|
|**G**|Vasohibin according to EggNOGmapper|Upregulated|
|**H**|Membrane protein|Upregulated|
|**I**|No apical meristem (NAM) protein according to EggNOGmapper|Downregulated|
|**J**|EggNOGmapper did not find anything|Upregulated|
|**K**|EggNOGmapper did not find anything|Downregulated|
|**L**|EggNOGmapper did not find anything|Upregulated|
|**M**|Pyruvate metabolism|Upregulated|
|**N**|Belongs to the BI1 family according to EggNOGmapper|Upregulated|
|**O**|regulation of phenylpropanoid metabolic process|Downregulated|

# 3. Discussion and Conclussion


***

# 4. Extra Analysis

## 4.1 Merqury

<img width="300" height="200" alt="merqury_result spectra-asm fl" src="https://github.com/user-attachments/assets/3b937339-43e7-4ab0-9cf8-3fe6e7869769" />
<img width="300" height="200" alt="merqury_result pilon spectra-cn st" src="https://github.com/user-attachments/assets/bf434d24-0919-4d5a-8b4c-4f55263ae1f4" />
<img width="300" height="200" alt="merqury_result pilon spectra-cn ln" src="https://github.com/user-attachments/assets/7337af82-d89c-4e78-acda-3968359ff707" />
<img width="300" height="200" alt="merqury_result spectra-asm st" src="https://github.com/user-attachments/assets/4eec6468-f980-4ccc-a586-ff7fbf523f67" />
<img width="300" height="200" alt="merqury_result pilon spectra-cn fl" src="https://github.com/user-attachments/assets/e8d00157-03ef-4da8-b7d8-b79b7778f2e6" />
<img width="300" height="200" alt="merqury_result spectra-asm ln" src="https://github.com/user-attachments/assets/1ac0eb51-a68e-4c8c-bb17-eba6506cea44" />

## 4.2 Questions for grade 4
### 4.2.1 Reads quality control
1. How is the quality of your data?
The quality of my data is good even before trimming the reads were of relativly good quality. However, after trimming the reads the overall quality improved especialy at the ends of the reads.

2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?
After trimming my RNA-reads I got the fails "Per base sequence content" and "Sequence duplication levels". These problems can...

### 4.2.2 Reads preprocessing
3. How many reads have been discarded after trimming?
The number of reads that were discarded after the illumina reads were 242,919 and after trimming the RNA reads were...

C1:21,684,383
c2:
c3:
h1:22,254,075
h2:
h3:


4. How can this affect your future analyses and results?

5. How is the quality of your data after trimming?

6. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

### 4.2.3 Genome and Metagenome Assembly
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

### 4.2.4 Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?

14. Do you think your assembly is better/worse than the public one?

### 4.2.5 Annotation
15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?

16. How can you evaluate the quality of the obtained functional annotation?

17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

### 4.2.6 Mapping
19. What percentage of your reads map back to your contigs? Why do you think that is?

20. What do you interpret from your read coverage differences across the genome?

21. Do you see big differences between replicates?

### 4.2.7 Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?

### 4.2.8 Expression analyses
23. If your expression results differ from those in the published article, why could it be?
24. How do the different samples and replicates cluster together?

25. How did you sort your differential expression results? Why?

26. Do you need a normalization step? What would you normalize against? Does DESeq
do it?

27. What would you do to increase the statistical power of your expression analysis?



