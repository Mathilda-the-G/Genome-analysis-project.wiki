## 2.5 RNA pre-processing
### 2.5.1 FastQC for RNA Reads
FastQC is a software which determines the quality for a sequence and summarize it in a number of different ways. FastQC was used to determine the quality of the RNA reads and the results were overall okay before trimming, with somewhat worse quality at the ends of the reads:


#### 2.5.1.1 Control

<p align="center">
  <img width="220" height="220" alt="Image 5"
       src="https://github.com/user-attachments/assets/8a5fd933-0a04-4b4f-b6a6-b891693708a4" />
  <img width="220" height="220" alt="Image 6"
       src="https://github.com/user-attachments/assets/3b32746e-cb39-4eb4-a485-4937a08cdd87" />
  <img width="220" height="220" alt="Image 7"
       src="https://github.com/user-attachments/assets/d1d76987-425d-481b-a628-3256293cb2a9" />
  <br>
  <em>
    Figure 4. The results from the per base sequencequality from FastQC the leftmost image is Contol_1_reverse, followed by Control_2_reverse, and the righmost image is the Control_3_reverse.
  </em>
</p>

#### 2.5.1.2 Heat Treated

<p align="center">
  <img width="220" height="220" alt="Image 8"
       src="https://github.com/user-attachments/assets/3ed955ae-ecab-4d53-992b-1b6f9562fdb0" />
  <img width="220" height="220" alt="Image 9"
       src="https://github.com/user-attachments/assets/9475f5f5-7c5c-461b-9ff2-27e28504b908" />
  <img width="220" height="220" alt="Image 10"
       src="https://github.com/user-attachments/assets/6592b04b-02a0-4e3d-817a-74e0e5e84c02" />
  <br>
  <em>
    Figure 5. The results from the per base sequencequality from FastQC the leftmost image is Heat_treated_1_reverse, followed by Heat_treated_2_reverse, and the righmost image is the Heat_treated_3_reverse.
  </em>
</p>

### 2.5.2 Trimmomatic for RNA Reads
#### 2.5.2.1 Control
The number of sequences or reqads that were trimmed after trimmomatic:

Control 1: $21,684,383 - 21,258,413 = 425,970$

Control 2: $21,983,448 - 21,569,820 = 413,628$

Control 3: $22,921,737 - 22,440,698 = 481,039$


#### 2.5.2.2 Heat Treated
The number of sequences or reqads that were trimmed after trimmomatic:

Heat Treated 1: $22,254,075 - 21,245,911 = 1,008,164$

Heat Treated 2: $21,629,229 - 21,198,577 = 430,652$

Heat Treated 3: $22,229,513 - 21,840,506 = 389,007$

### 2.5.3 FastQC for RNA Reads
#### 2.5.3.1 Control


<p align="center">
  <img width="220" height="220" alt="Image 11"
       src="https://github.com/user-attachments/assets/7884ce1b-7c20-41f8-ae89-cb3cca2ba695" />
  <img width="220" height="220" alt="Image 12"
       src="https://github.com/user-attachments/assets/2c91db3b-2dd9-4b2b-b78a-4f2212f35469" />
  <img width="220" height="220" alt="Image 13"
       src="https://github.com/user-attachments/assets/a32b8ce4-ba69-44ca-8c56-1614a8a36178" />
  <br>
  <em>
    Figure 6. The results from the per base sequencequality from FastQC after trimmomatic. The leftmost image is Contol_1_reverse, followed by Control_2_reverse, and the righmost image is the Control_3_reverse.
  </em>
</p>

#### 2.5.3.2 Heat treated

<p align="center">
  <img width="220" height="220" alt="Image 14"
       src="https://github.com/user-attachments/assets/b836d691-3ee6-4eb3-b6b4-e983dbd2f4c6" />
  <img width="220" height="220" alt="Image 15"
       src="https://github.com/user-attachments/assets/7566b3d4-9814-43a1-b9a8-204209810237" />
  <img width="220" height="220" alt="Image 16"
       src="https://github.com/user-attachments/assets/325418e0-5147-4e11-bdad-c4f3335f6e76" />
  <br>
  <em>
    Figure 7. The results from the per base sequencequality from FastQC after trimmomatic. The leftmost image is Heat_treated_1_reverse, followed by Heat_treated_2_reverse, and the righmost image is the Heat_treated_3_reverse.
  </em>
</p>