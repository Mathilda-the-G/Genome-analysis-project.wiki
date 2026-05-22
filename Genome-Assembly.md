## 2.3 Genome Assembly
### 2.3.1 Flye
Flye is an essembling software which assemblies de novo assemblies from long reads. Flye was used to assemble the Nanopore long reads and the special parameter which had to be used for the slurm was --nano-raw.

<div align="center">
<p><em>
Table 1. A table from flye output.

| Metric | Value |
|---|---|
| Total length | 16,800,886 |
| Fragments | 44 |
| Fragment N50 | 2,868,804 |
| Largest fragment | 3,917,884 |
| Scaffolds | 0 |
| Mean coverage | 577× |

</div>

### 2.3.2 BWA-mem2
BWA is a software for mapping reads to an refference assembly. BWA-mem was used to map DNA short reads to the assembly from flye, this was done in order to gain a better assembly. To make this more effiecient pipeline were used to convert this to a sorted bam-file with an index. BWA-mem was also run locally since Uppmax was done then.

### 2.3.3 Pilon
Pilon is a software which polishes genome assemblies which is done to improve the generall assembly by filling large gaps is the assembly, removing indels, and identifying misassemblies.Pilon was used to polish the mapped assembly. Pilon was also run on my local computer due to the problems with CPU hours on Uppmax.