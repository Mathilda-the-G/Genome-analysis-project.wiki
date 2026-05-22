## 2.9 Differential Expression Analysis
### 2.9.1 FeatureCounts
FeatureCounts is a program which counts exons or reads which maps to a specific part to different features. The result from FeatureCounts were that the majority of the reads from hisat2 were not assigned to a specific part of the genome. Because the RNA reads comes from the whole genome and only one chromosome were assembled, the unassigned reads are not something to worry about.

### 2.9.2 DESeq2
#### 2.9.2.1 The Samples

In Figure 7 one can observe a PCA plot where the heat treated samples are clustered relativly tightly togheter in the right bottom corner, and that two of the control samples are clustered in the left bottom corner while one contol sample is an outlier being in the top center of the plot.

<p align="center">
  <img width="495" height="371" alt="7"
       src="https://github.com/user-attachments/assets/d1d1e05a-8afd-4c27-8153-989899d37f77" />
  <br>
  <em>
    Figure 7. A PCA plot showing the clustering of the samples of different condidtions.
  </em>
</p>

### 2.9.2.2 The Expressed Genes
The Vulcano plot below, in figure XXX, shows the 15 most significant genes and the table below shows their lable, what EggNOGmapper idetified them as, and their regulation.
<p align="center">
  <img width="495" height="371" alt="8"
       src="https://github.com/user-attachments/assets/c6b45db8-1fd4-4804-9d57-288462cd90f9" />
  <br>
  <em>
    Figure 8. A volcano plot showing the differential gene expression between control and heat treated samples.
  </em>
</p>

<div align="center">
<p><em>
Table 1. A table conatining the the labels of the most significant proteins, their annotation from EggNOGmapper, and their regulation.
</em></p>

|Label|Information About Protein|Regulation|
|---|---|---|
|**A**|Nucleobase Transporter|Downregulation|
|**B**|Transitional Endoplasmic Reticulum ATPase|Upregulated|
|**C**|YGGT family according to EggNOGmapper|Upregulated|
|**D**|EggNOGmapper did not find anything|Upregulated|
|**E**|Heat shock protein|Upregulated|
|**F**|YGGT family according to EggNOGmapper|Upregulated|
|**G**|Vasohibin according to EggNOGmapper|Upregulated|
|**H**|Membrane protein|Upregulated|
|**I**|No apical meristem (NAM) protein according to EggNOGmapper|Downregulated|
|**J**|EggNOGmapper did not find anything|Upregulated|
|**K**|EggNOGmapper did not find anything|Downregulated|
|**L**|EggNOGmapper did not find anything|Upregulated|
|**M**|Pyruvate metabolism|Upregulated|
|**N**|Belongs to the BI1 family according to EggNOGmapper|Upregulated|
|**O**|Regulation of phenylpropanoid metabolic process|Downregulated|

</div>