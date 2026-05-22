## 2.1 DNA pre-processing
### 2.1.1 FastQC for DNA Reads
FastQC is a software which determines the quality for a sequence and summarize it in a number of different ways. FastQC was used to determine the quality of the DNA reads and the results were overall okay before trimming, with somewhat worse quality at the ends of the reads:

<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/610ba09a-129a-48cc-8ec6-45711b3800e4" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/b7a99047-0243-4f88-a25d-c5c04591e8d9" />

### 2.1.2 Trimmomatic for DNA Reads
Trimmomatic was used tro trim the reads of the worse quality parts and trim away adapters. Trimmomatic was used with the pair-end mode with both unpaired and paired ends. The number of reads which were cut away were 242,919.

### 2.1.3 FastQC for DNA Reads Again
After trimming FastQC was used again to control the quality after trimming. The results were a little better, since the parts at the ends with were of lesser quality had been trimed:


<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/e7162715-ff97-4314-9e0b-1ada3df3b2b4" />
<img width="300" height="300" alt="bild" src="https://github.com/user-attachments/assets/50dee6cf-ee63-4e96-9f7f-46bcb6b47c54" />