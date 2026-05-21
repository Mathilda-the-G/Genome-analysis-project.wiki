## 2.9 Differential Expression Analysis
### 2.9.1 FeatureCounts
FeatureCounts is a program which counts exons or reads which maps to a specific part to different features. The result from FeatureCounts were that the majority of the reads from hisat2 were not assigned to a specific part of the genome. Because the RNA reads comes from the whole genome and only one chromosome were assembled, the unassigned reads are not something to worry about.

### 2.9.2 DESeq2
#### 2.9.2.1 The Samples
<img width="594" height="365" alt="PCA" src="https://github.com/user-attachments/assets/d1d1e05a-8afd-4c27-8153-989899d37f77" />
In the PCA plot one can observe that the heat treated samples are clustered relativly tightly togheter in the right bottom corner, and that two of the control samples are clustered in the left bottom corner while one contol sample is an outlier being in the top center of the plot.

### 2.9.2.2 The Expressed Genes
<img width="495" height="371" alt="vulcano plot" src="https://github.com/user-attachments/assets/c6b45db8-1fd4-4804-9d57-288462cd90f9" />

The Vulcano plot above shows the 15 most significant genes and the table below shows their lable, what EggNOGmapper idetified them as, and their regulation.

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
|**O**|regulation of phenylpropanoid metabolic process|Downregulated|