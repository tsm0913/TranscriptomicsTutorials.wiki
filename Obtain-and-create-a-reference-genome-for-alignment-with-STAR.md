
1. Identify a reference genome to which you want to align. You must download:
* gtf file
* fasta file 

>_As of 2024 February 26, I strongly recommend using the primary assembly from the most recent edition of the GENCODE mouse genome._
>[gtf_link](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M34/gencode.vM34.primary_assembly.annotation.gtf.gz)
>[fasta_link](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M34/GRCm39.primary_assembly.genome.fa.gz)

2. Create a directory for these files and save them there. 
* Paste the full directory path in response to the first prompt. 
* In response to the second prompt, type the length of the reads from your sequencing run. 

_STAR will then create a reference genome appropriate for your sequencing run._
```
read -p "What is the genome path? " genomePath
cd genomePath;
read "?How long were your sequencing read repeats? " readlength;
overhang_length="$(($readlength-1))";
STAR --runThreadN 16 --runMode genomeGenerate --genomeDir $(pwd)/index_overhang$overhang_length/ --genomeFastaFiles *.fa --sjdbGTFfile *.gtf --sjdbOverhang $overhang_length --limitGenomeGenerateRAM 46262474337;

```