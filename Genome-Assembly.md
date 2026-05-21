## 2.3 Genome Assembly
### 2.3.1 Flye
Flye was used to assemble the Nanopore long reads and the special parameter which had to be used for the slurm was´--nano-raw´.

### 2.3.2 BWA-mem2
After the Nanopore long reads were assembled the trimmed Illumina short reads were mapped to the assembly using BWA. Because of problems with CPU hours this was done by downloading BWA to my local computer and running it locally. To make this more effiecient pipeline were used to convert this to a sorted bam-file with an index.

### 2.3.3 Pilon
Pilon was used to polish the mapped assembly. Pilon was also run on my local computer due to the problems with CPU hours on Uppmax.