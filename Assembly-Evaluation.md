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

<div align="center">
<p><em>
Table 2. A table from BUSCO summary.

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
Table 3. A table from BUSCO on assembly statistics.

| Metric | Value |
|---|---:|
| Number of scaffolds | 44 |
| Number of contigs | 44 |
| Total length | 16,829,946 bp |
| Percent gaps | 0.000% |
| Scaffold N50 | 2 MB |
| Contig N50 | 2 MB |
</div>

### 2.4.3 QUAST
QUAST is an assembly evaluation tool which calculated the N50 score of the assembly, which represents the shortest contig at 50% of the assembly length. QUAST calculated the N50 score to be 2874052 and the NGA50 score to be 2874052. The high N50 score is a sign of a great assembly and the NGA50 score is a sign of an assembly without missassemblies.

<p align="center">
  <img width="400" height="400" alt="Image 3"
       src="https://github.com/user-attachments/assets/851faa27-593d-42fe-9e87-441cadbd25df" />
  <br>
  <em>
    Figure 4. The graph showing qumilative length of the assembly from QUAST.
  </em>
</p>

<div align="center">

## Assembly Evaluation (Pilon / Alignment-based Statistics)

### Genome Alignment Statistics

<div align="center">
<p><em>
Table 4. A table from QUAST showing the Alignment-based statistics.

| Metric | Value |
|---|---:|
| Genome fraction | 99.834% |
| Duplication ratio | 1.002 |
| Largest alignment | 3,925,235 |
| Total aligned length | 16,805,280 |
| NGA50 | 2,874,052 |
| LGA50 | 3 |
</div>

<div align="center">
<p><em>
Table 5. A table showing the Misassemblies from QUAST.

| Metric | Value |
|---|---:|
| Number of misassemblies | 0 |
| Misassembled contigs length | 0 |

</div>

<div align="center">
<p><em>
Table 6. A showing the Per base quality from QUAST.

| Metric | Value |
|---|---:|
| Mismatches per 100 kbp | 587.21 |
| Indels per 100 kbp | 484.16 |
| N's per 100 kbp | 0 |

</div>

<div align="center">
<p><em>
Table 7. A table showing Statistics without reference from QUAST.

| Metric | Value |
|---|---:|
| Number of contigs | 44 |
| Largest contig | 3,925,235 |
| Total length | 16,829,946 |
| Total length (≥ 1,000 bp) | 16,829,946 |
| Total length (≥ 10,000 bp) | 16,789,049 |
| Total length (≥ 50,000 bp) | 16,433,168 |

</div>



