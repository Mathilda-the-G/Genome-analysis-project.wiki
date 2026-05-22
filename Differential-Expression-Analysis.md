## 2.9 Differential Expression Analysis
### 2.9.1 FeatureCounts
FeatureCounts is a program which counts exons or reads which maps to a specific part to different features. The result from FeatureCounts were that the majority of the reads from hisat2 were not assigned to a specific part of the genome. Because the RNA reads comes from the whole genome and only one chromosome were assembled, the unassigned reads are not something to worry about.

<div align="center">
<p><em>
Table 1. A table conatining the the results from FeatureCounts
</em></p>
| Status | Control 1 | Control 2 | Control 3 | Heat Treated 1 | Heat Treated 2 | Heat Treated 3 |
|---|---:|---:|---:|---:|---:|---:|
| Assigned | 1801033 | 1618405 | 1698764 | 2900502 | 1629677 | 1819003 |
| Unassigned_Unmapped | 19115874 | 19602447 | 20411205 | 35277376 | 19256842 | 19666258 |
| Unassigned_Read_Type | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Singleton | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_MappingQuality | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Chimera | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_FragmentLength | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Duplicate | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_MultiMapping | 446777 | 381540 | 387084 | 772197 | 394745 | 372505 |
| Unassigned_Secondary | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_NonSplit | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_NoFeatures | 155254 | 188287 | 159477 | 3916596 | 142045 | 185245 |
| Unassigned_Overlapping_Length | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Ambiguity | 27697 | 26458 | 26499 | 53318 | 24901 | 28059 |
</div>

### 2.9.2 DESeq2
#### 2.9.2.1 The Samples

In Figure 8 one can observe a PCA plot where the heat treated samples are clustered relativly tightly togheter in the right bottom corner, and that two of the control samples are clustered in the left bottom corner while one contol sample is an outlier being in the top center of the plot.

<p align="center">
  <img width="495" height="371" alt="8"
       src="https://github.com/user-attachments/assets/d1d1e05a-8afd-4c27-8153-989899d37f77" />
  <br>
  <em>
    Figure 8. A PCA plot showing the clustering of the samples of different condidtions.
  </em>
</p>

### 2.9.2.2 The Expressed Genes
The Vulcano plot below, in figure 9, shows the 15 most significant genes and the table below shows their lable, what EggNOGmapper idetified them as, and their regulation.
<p align="center">
  <img width="495" height="371" alt="9"
       src="https://github.com/user-attachments/assets/c6b45db8-1fd4-4804-9d57-288462cd90f9" />
  <br>
  <em>
    Figure 9. A volcano plot showing the differential gene expression between control and heat treated samples.
  </em>
</p>

<div align="center">
<p><em>
Table 2. A table conatining the the labels of the most significant proteins, their annotation from EggNOGmapper, and their regulation.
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