## 2.8 Assembly Annotation
### 2.8.1 BRAKER3
BRAKER3 is a automated structural annotation software which can be used with RNA-seq. BRAKER3 identifies introns and exons in the assembly by using the mapped RNA-reads. BRAKER3 identified 19,019 introns in the assembly and over 20,000 exons. From the braker.aa file it was determined that 3220 was identified and from this the gene density coul be calculated to be $\frac{3220}{16.8Mbp}=192 genes/MB$.

### 2.8.2 EggNOGmapper
EggNOGmapper is a functional annotation softwares and annotates the identified genes in the given genome. EggNOGmapper found 1908 proteins based on the .aa and .gtf files from BRAKER3. From the 1908 annotated proteins 43 were classified as unknown, and 112 were not annotated at all even though they were detected as a hypothetical protein.

<div align="center">
<p><em>
Table XXX. A table conatining results from eggNOGmapper

||Total Number of Hits|Percentage of all hits|
|---|---|---|
|genes with GO-terms|755|39.6%|
|genes with ko-terms|967|50.7%|
</div>