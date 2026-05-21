
## 4.2 Questions for grade 4
### 4.2.1 Reads quality control
1. How is the quality of your data?
The quality of my data is good even before trimming the reads were of relativly good quality. However, after trimming the reads the overall quality improved especialy at the ends of the reads.

2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?
After trimming my RNA-reads I got the fails "Per base sequence content" and "Sequence duplication levels". These problems can...

### 4.2.2 Reads preprocessing
3. How many reads have been discarded after trimming?
XXX

4. How can this affect your future analyses and results?
XXX

5. How is the quality of your data after trimming?
The quality of my data has generally gone up after trimming, especially at the ends which were trimmed.

6. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
The quality threshold I chose for the leading/trailing/slidingwindow were 3, 3, and 4:15. I chose to use the default parameters since they do not trim too agressivly nor too loosly. I want to remove the low-quality parts whilst keeping the high quality parts and okay quality parts.

### 4.2.3 Genome and Metagenome Assembly
7. What information can you get from the plots and reports given by the assembler (if
you get any)?
I used bandage to visualize the assembly made by flye and what I can gather from it is that my assembly is that it is realitvly continous with only two loops and some larger fragments which weren't used.

8. What intermediate steps generate informative output about the assembly?
XXX

9. How many contigs do you expect? How many do you obtain?
I expected XXX number of contigs and got 44 contigs.

10. Do you expect the same result between different assemblers, for the same data? If
you tried different assemblers, what differences do you see in the result and why do you
think that is?
I would expect the result to vary to some degree due to them using different methods for the assembly, I did however not use any other assembler.

11. What are the k-mers? What are the problems and benefits of choosing a small or a
large k-mer?
K-mers are sequences of length k and the choice of length of an k-mer affect how many sequences a software has to go through. Meaning that by choosing a small size k the number of computations will be very high, and the amount of gained data will be large. On the other side by choosing a large size k the number of computations will drastically decrease and so will the amount of data captured. However, this is preffered if there are lot of regions with repeats since the software will have an easier time reading and detecting things if the k is large rather than small.

12. Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
XXX

### 4.2.4 Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?
My assebly only has 10% of the conserved genes compared to the refference assembly, which is to be expected since I've only assembled a chromosome and not an entire genome. 

14. Do you think your assembly is better/worse than the public one?
My assebly is deffenetly worse than the public one since I am not a team of bioinformaticians and have no experiance in these matters.

### 4.2.5 Annotation
15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?
XXX

16. How can you evaluate the quality of the obtained functional annotation?
XXX

17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
XXX

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
My output from eggNOGmapper shows that 43 proteins are of unknown function, however as seen in the resulting vulcano plot for my most significant proteins many detected proteins are not annotated at all or lacking good annotation. This is probably due to XXX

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



