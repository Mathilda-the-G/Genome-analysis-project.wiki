## 2.4 Assembly Evaluation
### 2.4.1 Bandage
Bandage is a software which is used to visualize de novo assembly graphs. The image below shows the visualized assembly from flye, which was not polished. The image is rather contingous with some loops and a pair of longer contigs were not assembled togheter with the rest, the other contigs are really small.
See Figure 3 for the resulting image from bandage.
<p align="center">
  <img width="330" height="330" alt="Image 3"
       src="https://github.com/user-attachments/assets/db06e5fb-20d8-4acc-9428-7bb51c0aa54c" />
  <br>
  <em>
    Figure 3. The output from flye visualized with bandage.
  </em>
</p>


### 2.4.2 BUSCO
BUSCO was used to determine the quality of the assembly. When running BUSCO ´viridiplantae_odb10´ was used as the lineage, since it was used in the article. The overall busco score of the assembly was that 43 of 425 conserved genes were found on the assembled chromosome and that the assembly was made of 44 contigs.

### 2.4.3 QUAST
QUAST is an assembly evaluation tool which calculated the N50 score of the assembly, which represents the shortest contig at 50% of the assembly length. QUAST calculated the N50 score to be 2874052 and the NGA50 score to be 2874052. The high N50 score is a sign of a great assembly and the NGA50 score is a sign of an assembly without missassemblies.