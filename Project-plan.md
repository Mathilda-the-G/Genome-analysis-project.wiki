● What is the aim of your project? What question(s) do you want to answer with your
research?
● What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyse the data?
● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)
● How will you organise your data? (see “Project Organization”

The aim of the project is to perform a DNA assembly, annotation, alignment, expression analysis, protein clustering, and evaluations on chromosome 3 on the species N. japonicum. The project will start with DNA assembly since the data from the paper that will be used is already cleaned. The DNA assembly softare that will be used is Flye and is approximated to run for ~6h, Pilon is used after for assembly improvement and is expected to run for ~24h, a masker software will be used called RepeatMasker and is expected to run for ~8h, followed by GetOrganelle which will be used to assemble the illumina short reads and is expected to run for ~2h. The whole DNA assembly-part is expected to be done by 2026-04-16. 

The next step is the 





Yahs ~2h, Trinity ~6.5h. 

 consisting of assembeling sequencing data and annotating it. To perform the assembling the softwares that are available and will be used are XXX. The estimated time for assembling XXX for the software XXX, and the time for XXX is estimated to be XXX. I have chosen to add a bit more time to these earlier steps since its in the beginning of the project.


The next steps 

DNA assembly:
- flye
- canu
- pilon
- deepvariant
- Repeat Masker
- GetOrganelle
- Yahs
- Trinity

Assembly evaluation:
- Quast
- BUSCO

Annotation:
- BRAKER2
- eggNOGmapper

Aligner:
- BWA
- hisat2
- STAR

Differential expression:
- featureCounts

Protein Clustering:
- Orthofinder


