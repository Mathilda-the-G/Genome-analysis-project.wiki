## 4.1 Merqury

<img width="300" height="200" alt="merqury_result spectra-asm fl" src="https://github.com/user-attachments/assets/3b937339-43e7-4ab0-9cf8-3fe6e7869769" />
<img width="300" height="200" alt="merqury_result pilon spectra-cn st" src="https://github.com/user-attachments/assets/bf434d24-0919-4d5a-8b4c-4f55263ae1f4" />
<img width="300" height="200" alt="merqury_result pilon spectra-cn ln" src="https://github.com/user-attachments/assets/7337af82-d89c-4e78-acda-3968359ff707" />
<img width="300" height="200" alt="merqury_result spectra-asm st" src="https://github.com/user-attachments/assets/4eec6468-f980-4ccc-a586-ff7fbf523f67" />
<img width="300" height="200" alt="merqury_result pilon spectra-cn fl" src="https://github.com/user-attachments/assets/e8d00157-03ef-4da8-b7d8-b79b7778f2e6" />
<img width="300" height="200" alt="merqury_result spectra-asm ln" src="https://github.com/user-attachments/assets/1ac0eb51-a68e-4c8c-bb17-eba6506cea44" />

Merqury is a software which uses k-mer based assembly evaluation. The reason merqury uses k-mer based assembly is because otherwise most assembly evaluation uses refferences to compare the assembly against and if no refference genome exist then that becomes rather difficult. In order to use merqury on must first know the right size of the k-mers for one's genome. I ran this command ´sh $MERQURY/best_k.sh 16829946´ and got that the best k-mer length was 16.9844 which I rounded up to 17. Afterwards I updated the k-mer length in my slurm script for merqury and started running it. 

The resulting graphs from merqury all show variants of the same result, a grey and red graph where the grey is rater large exactly at the intersection with the y-axis and then panning out and the red graph creating a large peak. There are no other peaks in the graphs. My graphs indicate that my assemby is very good and has no missasseblies or duplicates since only the red peak is prominent. This is also confirmed by the results from QUAST which said that there were no missassemblies and few mismatches and indels per 100,000 bp.