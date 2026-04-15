# Aim
The aim of the project is to perform a DNA assembly, annotation, alignment, expression analysis, protein clustering, and evaluations on chromosome 3 on the species N. japonicum. With this project the following questions are to be answered: XXX.

# Workflow
<p align="center">
<img width="600" height="600" alt="Genome Analysis(3)" src="https://github.com/user-attachments/assets/a32c0b26-e62a-4915-b663-9bcdf433c35a" />
</p>

# Pre-processing
The DNA and RNA will both be pre-processed before being used in further steps by being run through FastQC, followed by Trimmomatic, and then being runt through FastQC again. This is done to asses the quality of the raw reads and then trimming them and assessing the quality after the trim.

# DNA Assembly
To assemble the genome Flye will be used on the pre-processed illumina DNA reads for ~48 h. After the genome is assembled the short reads must be mapped with BWA in order to polish the genome with Pilon, the time expected for this is ~1h. The assembled genome will then be polished and improved with Pilon which is expected to run for ~24 h. After polishing the assembly will be evaluated using QUAST and BUSCO taking ~15 min for each software. After evaluation the assembly will be masked with ReapeatMasking taking ~8 h. After the masking the assembly will be structurally and functionally annotated using BRAKER3 for ~24 h and EggNOGmapper for ~18 h. The software BRAKER3 uses RNA-seq for the generation of gene structure annotation. RNA mapping will therefore be performed before the structural annotation.

# Differential Expression Analysis
After the RNA is pre-processed it will be mapped using BWA which will take ~30 min. The mapped RNA will be used for structural annotation and the output will later be used to perform read counting. The read counting will utilize the software Feature Counts and is expected to run for ~12 h. Afterwards the results will be used to perform differential expression analysis with DESeq2 for ~1 h.

# Bottlenecks

# Data Management Plan
The data which will be handeled are of various types like .fasta files, .fastq files and etc. A lot of these files will be large and be automatically compressed but still be relativly large and take up space.


## File structure
Data will be organized according to this file structure
Genome-analysis-project
- code
 -- All slurm scripts will be stored here
- analysis
 -- preprocessing
  --- fastqc_results_DNA_1
   ---- log_files
  --- trimmomatic_results_DNA_1
   ---- log_files
  --- fastqc_results_DNA_2
   ---- log_files
  --- fastqc_results_RNA_1
   ---- log_files
  --- trimmomatic_results_RNA_1
    ---- log_files
  --- fastqc_results_RNA_2
   ---- log_files
-- assembly
  --- flye_results
   ---- log_files
  --- bwa_results
    ---- log_files
  --- pilon_results
   ---- log_files
  --- busco_results
   ---- log_files
  --- quast_results
   ---- log_files
  --- repeatmasker_results
   ---- log_files
  --- braker3_results
   ---- log_files
  --- eggnogmapper_results
   ---- log_files
 -- de_analysis
  --- star_results
   ---- log_files
  --- readcounts_results
  --- deseq2
    ---- log_files

# Extra Analysis
The extra analysis which will be performed is HiC-scaffolding assembly using Yahs and is expected to take ~1 h. This step is performed after all of the basic analyses and will use the improved assembly as input.

# Time Plan
| Completion date | Task | Software | Deadline |
| --- | --- | --- | --- |
|10-04-2026 | Project Plan | GitHub | 10-04-2026 |
| 10-04-2026 | Pre-Processing DNA | FastQC |  |
| 10-04-13 | Pre-processing DNA | Trimmomatic | |
| 14-04-2026 | Pre-processing DNA | FastQC| |
| 13-04-2026 | Genome Assembly | Flye | 15-04-2026 |
|  | Genome Evaluation  | BUSCO | |
|  | Assembly Evaluation | Quast |  |
|  | Genome Polishing | Pilon | 21-04-2026 |
|  | Genome Evaluation  | BUSCO | |
|  | Assembly Evaluation | Quast |  |
|  | Genome Masking | RepeatMasker | 24-04-2026 |
|  | Pre-processing RNA | FastQC |  |
|  | Pre-processing RNA | Trimmomatic |  |
|  | Pre-processing RNA | FastQC |  |
|  | Genome Annotation | Braker3 | 28-04-2026 |
|  | RNA Mapping |  | 11-05-2026 |
|  | Read Counting |  | 13-05-2026 |
|  | DE analysis |  | 19-05-2026 |
|  | HiC-scaffolding |  | 10-05-2026 (Extra analysis) |
|  | Wiki |  | 22-05-2026 |
|  | Project Presentation |  | 26-05-2026 |




