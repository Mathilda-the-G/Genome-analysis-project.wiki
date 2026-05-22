## 2.4 Assembly Evaluation
### 2.4.1 Bandage
Bandage is a software which is used to visualize de novo assembly graphs. The image below shows the visualized assembly from flye, which was not polished. The image is rather contingous with some loops and a pair of longer contigs were not assembled togheter with the rest, the other contigs are really small.
See Figure 3 for the resulting image from bandage.
<p align="center">
  <img width="500" height="330" alt="Image 3"
       src="https://github.com/user-attachments/assets/db06e5fb-20d8-4acc-9428-7bb51c0aa54c" />
  <br>
  <em>
    Figure 3. The output from flye visualized with bandage.
  </em>
</p>


### 2.4.2 BUSCO
BUSCO was used to determine the quality of the assembly. When running BUSCO ´viridiplantae_odb10´ was used as the lineage, since it was used in the article. The overall busco score of the assembly was that 43 of 425 conserved genes were found on the assembled chromosome and that the assembly was made of 44 contigs.
<p align="center">
  <img width="400" height="400" alt="Image 3"
       src="https://github.com/user-attachments/assets/851faa27-593d-42fe-9e87-441cadbd25df" />
  <br>
  <em>
    Figure 4. The graph from BUSCO.
  </em>
</p>

### 2.4.3 QUAST
QUAST is an assembly evaluation tool which calculated the N50 score of the assembly, which represents the shortest contig at 50% of the assembly length. QUAST calculated the N50 score to be 2874052 and the NGA50 score to be 2874052. The high N50 score is a sign of a great assembly and the NGA50 score is a sign of an assembly without missassemblies.

<div align="center">
<p><em>
Table XXX. A table from BUSCO summary.

| Metric | Value |
|---|---:|
| Complete BUSCOs (C) | 10.1% |
| Complete and single-copy BUSCOs (S) | 8.5% |
| Complete and duplicated BUSCOs (D) | 1.6% |
| Fragmented BUSCOs (F) | 0.2% |
| Missing BUSCOs (M) | 89.6% |
| Total BUSCO groups searched | 425 |
| Complete BUSCOs | 43 |
| Complete and single-copy BUSCOs | 36 |
| Complete and duplicated BUSCOs | 7 |
| Fragmented BUSCOs | 1 |
| Missing BUSCOs | 381 |
</div>

<div align="center">
<p><em>
Table XXX. A table from BUSCO on assembly statistics.

| Metric | Value |
|---|---:|
| Number of scaffolds | 44 |
| Number of contigs | 44 |
| Total length | 16,829,946 bp |
| Percent gaps | 0.000% |
| Scaffold N50 | 2 MB |
| Contig N50 | 2 MB |

</div>