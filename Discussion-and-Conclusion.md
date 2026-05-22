# Discussion
Using the data from (Zhou et al. 2023) chromosome 3 of the moss Niphotrichum japonicum got assembled, evaluated, and annotated. From these steps a differential analysis could be done using RNA-seq and gaining knowledge on which genes were upregulated and downregulated during heat stress compared to when not exposed to stress.

Notable things to discuss was the pre-processing of the RNA reads. When running fastQC again a notable thing was that the quality of the reads looked very similar except that the ends had more of a sharper dip down than before, but which lead to a greater increase in quality at the ends. Another notable thing is at first glance the number of conserved sequences found in the assembly by BUSCO is quite low, being at around 10%. But in the context of this only being one of the 14 chromosomes then the value starts to make sense. BUSCO also detected 44 contigs in the assembly, which indicates that the contigs are relativly small. Other notable things was the scores from QUAST. QUAST determined the assembly to have a N50 score of 2,874,052, which means that the assembly is of high quality. The NGA50 score was 2,874,052 which also indicates that the genome is of high quality. Despite the good assembly evaluation, something must have gone wrong on the way because after performing eggNOGmapper and looking through the hits, many of the genes no annotation at all. This makes me believe that something must have gone wrong with BRAKER3 since that was the main input to eggNOGmapper

From the differential expression analysis-section one can read that the top 5 most significant proteins are: nucleobase transporter, Transitional Endoplasmic Reticulum ATPase, YGGT family according to EggNOGmapper, EggNOGmapper did not find anything, and Heat shock protein. Out of the most significant proteins only 6 had matched on Gene Ontology (GO) or KEGG, and the rest has some annotation but no matches for GO or KEGG. 
The most significant differentially expressed proteins are linked to either the membrane or stress responses (de Koning & Diallinas 2000, Kadowaki et al. 2015, Hu et al. 2022). It is expected that stress response is upregulated and highly significant when the moss is exposed to heat since heat tends to denature proteins and regulating and maintaining the inner temprature of the cells are therefore vital (Blanco & Blanco 2017).

### Future Work
Future work would include taking a look at the structural annotation from BRAKER3 since the output from BRAKER3 is the input to EggNOGmapper. This is because the functional annotation left many genes blank or unidentifiable. Another option would be to use BLAST to identified all these sequences and determine if there is any information for the sequence using homologs or relativly close model organism.

# Conclusion
The aim of the project were to assemble chromosome 3 from the moss Niphotrichum japonicum, as well as evaluate the assembly, annotate the genome, and indentify differentially expressed proteins. All of this was completed within the time frame set up for the project. From the differential expression analysis mostly stress related proteins and membrane proteins were found to be the most significant.

## Sources
Blanco A, Blanco G. 2017. Medical biochemistry. Elsevier, Academic Press, London San Diego, CA.
de Koning H, Diallinas G. 2000. Nucleobase transporters (review). Molecular Membrane Biology 17: 75–94.


Hu C, Yang J, Qi Z, Wu H, Wang B, Zou F, Mei H, Liu J, Wang W, Liu Q. 2022. Heat shock proteins: Biological functions, pathological roles, and therapeutic opportunities. MedComm 3: e161.


Kadowaki H, Nagai A, Maruyama T, Takami Y, Satrimafitrah P, Kato H, Honda A, Hatta T, Natsume T, Sato T, Kai H, Ichijo H, Nishitoh H. 2015. Pre-emptive Quality Control Protects the ER from Protein Overload via the Proximity of ERAD Components and SRP. Cell Reports 13: 944–956.


Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q, Zhang L, Dong S, Liu Y. 2023. Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, doi 10.3389/fpls.2023.1271357.

