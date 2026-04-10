# Project Plan
## Aim
The aim of the project is to perform a DNA assembly, annotation, alignment, expression analysis, protein clustering, and evaluations on chromosome 3 on the species N. japonicum.

## Workflow
<p align="center">
<img width="600" height="600" alt="Genome Analysis(2)" src="https://github.com/user-attachments/assets/70ffcbfe-cac2-4270-ba74-8001e4e4ac48" />
</p>

## Preprocessing
The DNA and RNA will both be preprocessed before being used in furter steps by being run through FastQC, followed by Trimmomatic, and then being runt through FastQC again. This is done to asses the quality of the raw reads and then trimming them and assesing the quality after the trim.

## DNA Assembly
To assemble the genome Flye will be used on the preprocessed illumina DNA reads for ~48 h. The assembled genome will then be polished and improved with Pilon which is expected to run for ~24 h. After polishing the assembly will be evaluated using QUAST and BUSCO taking ~15 min for each software. After evaluation the assembly will be masked with ReapeatMasking taking ~8 h. After the masking the assembly will be structurally and functionally annotated using BRAKER3 for ~24 h and EggNOGmapper for ~18 h. The EggNOGmapper will use the mapped RNA and RNA mapping will therefore be performed before the functional annotation.

## Differential Expression Analysis
After the RNA is preprocessed it will be mapped using STAR which will take ~30 min. The mapped RNA will be used for functional annotation and the output will later be used to perform read counting. The read counting will utalize the software Feature Counts and is expexted to run for ~12 h. Afterwards the resluts will be used to perform differential expression analysis with DESeq2 for ~1 h.

## Extra Analysis
The extra analysis which will be performed is HiC-scaffolding assembly using Yahs and is expected to take ~1 h. This step is performed after all of the basic analysises and will use the improved assembly as input.

