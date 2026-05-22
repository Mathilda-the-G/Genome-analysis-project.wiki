## 2.6 Assembly Masking
### 2.6.1 Repeat Masker
RepeatMasker is a software for masking genomes, which maskes it easier for other softwares to read the relevent parts of the genome. RepeatMasker uses a database which it uses to create a database for the repeating sequences which aren't well annotated for this moss species. After the databse was created 
RepeatMasker was used to mask the genome of repeatative sequences which are difficult for some softwares to handle. When masking softmasking was used as a flag to make softwares be able to use the parts which are masked and not make them completely off limits.

<div align="center">
<p><em>
Table 5. A table from the RepeatMasker results.

| Metric | Value |
|---|---|
| File name | `pilon.fasta` |
| Number of sequences | 44 |
| Total length | 16,829,946 bp |
| GC content | 41.83% |
| Bases masked | 3,114,856 bp (18.51%) |
</div>



<div align="center">
<p><em>
Table 6. Another table from the RepeatMasker results.

| Repeat Class | Number of Elements | Occupied Length (bp) | Percentage of Genome |
|---|---:|---:|---:|
| Retroelements | 372 | 638,171 | 3.79% |
| ├── SINEs | 0 | 0 | 0.00% |
| ├── Penelope | 0 | 0 | 0.00% |
| ├── LINEs | 0 | 0 | 0.00% |
| └── LTR elements | 372 | 638,171 | 3.79% |
| &nbsp;&nbsp;&nbsp;&nbsp;├── BEL/Pao | 0 | 0 | 0.00% |
| &nbsp;&nbsp;&nbsp;&nbsp;├── Ty1/Copia | 0 | 0 | 0.00% |
| &nbsp;&nbsp;&nbsp;&nbsp;└── Gypsy/DIRS1 | 372 | 638,171 | 3.79% |
| DNA transposons | 194 | 156,779 | 0.93% |
| ├── Tc1-IS630-Pogo | 147 | 90,623 | 0.54% |
| ├── hobo-Activator | 0 | 0 | 0.00% |
| ├── En-Spm | 0 | 0 | 0.00% |
| ├── MULE-MuDR | 0 | 0 | 0.00% |
| ├── PiggyBac | 0 | 0 | 0.00% |
| ├── Tourist/Harbinger | 0 | 0 | 0.00% |
| └── Other (Mirage, P-element, Transib) | 0 | 0 | 0.00% |
| Rolling-circles | 0 | 0 | 0.00% |
| Unclassified | 5,689 | 2,319,906 | 13.78% |
| **Total interspersed repeats** | — | **3,114,856** | **18.51%** |
</div>
