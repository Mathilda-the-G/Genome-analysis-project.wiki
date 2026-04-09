# Project Plan
## Aim
The aim of the project is to perform a DNA assembly, annotation, alignment, expression analysis, protein clustering, and evaluations on chromosome 3 on the species N. japonicum.

## Preprocessing
The DNA and RNA will both be preprocessed before being used in furter steps by being run through FastQC, followed by Trimmomatic, and then being runt through FastQC again. This is done to asses the quality of the raw reads and then trimming them and assesing the quality after the trim.

## DNA Assembly
To assemble the genome Flye will be used on the preprocessed illumina DNA reads for about ~6 h. The assembled genome will then be polished and improved with Pilon which is expected to run for about ~24 h. After polishing and improving XXX

, a masker software will be used called RepeatMasker and is expected to run for ~8h. The whole DNA assembly-part is expected to be done by 2026-04-16. 

The next step is the do the RNA assembly which will use the software Trinity and is approximated to run for ~5.5h. The next step is the Assembly Evaluation step which will be done using BUSCO and QUAST. The step afterwards is Annotation which will utalize BRAKER3 and EggNOGmapper and is expected to be done by 28/4.

The next steps are Aligning and Mapping which will use BWA, STAR, and hisat2. Differential expressions are to be detrmined by using FeatureCounts and DESeq2. Gene Enrichment will be done with rrvgo, followed by Protein clustering with Orthofinder. The RNA mapping is expected to be done by 11/05. DE analysis is to be done and is expected to be done by 19/05.


