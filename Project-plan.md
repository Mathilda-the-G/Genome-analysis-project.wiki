The aim of the project is to perform a DNA assembly, annotation, alignment, expression analysis, protein clustering, and evaluations on chromosome 3 on the species N. japonicum. The project will start with DNA assembly since the data from the paper that will be used is already cleaned. The DNA assembly softare that will be used is Flye and is approximated to run for ~6h, Pilon is used after for assembly improvement and is expected to run for ~24h, a masker software will be used called RepeatMasker and is expected to run for ~8h, followed by GetOrganelle which will be used to assemble the illumina short reads and is expected to run for ~2h. The whole DNA assembly-part is expected to be done by 2026-04-16. 

The next step is the do the RNA assembly which will use the software Trinity and is approximated to run for ~5.5h. The next step is the Assembly Evaluation step which will be done using BUSCO and QUAST. The step afterwards is Annotation which will utalize BRAKER3 and EggNOGmapper and is expected to be done by 28/4.

The next steps are Aligning and Mapping which will use BWA, STAR, and hisat2. Differential expressions are to be detrmined by using FeatureCounts and DESeq2. Gene Enrichment will be done with rrvgo, followed by Protein clustering with Orthofinder. The RNA mapping is expected to be done by 11/05. DE analysis is to be done and is expected to be done by 19/05.


