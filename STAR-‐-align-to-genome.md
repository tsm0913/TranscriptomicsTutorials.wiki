Copy-paste the code, respond to the prompts, and STAR will run.

```
read "?What is the data directory? This should be a directory which contains multiple subdirectories (one or two per sample) which in turn contain .fastq.gz files." dataDir;
read "?What is the desired output directory? " outputDir;
read "?How long were your sequencing read repeats? " readlength;
overhang_length="$(($readlength-1))";
datestr=$(date +"%Y_%m%d");
for subdir in $dataDir/*; do
echo '\n'
cd $subdir;
fastqfiles=$(find . -maxdepth 1 -name '*.fastq.gz');
if [ -z "$fastqfiles" ]; 
then
	echo $subdir:t has no fastq files in the first level down
else
	echo processing fastqfiles from $subdir:t
	/Users/TSM_MS/STAR-2.7.11a/source/STAR --genomeDir /Users/TSM_MS/Documents/Date_MS/Genomes/M33/index_overhang$overhang_length --runThreadN 16 -- readFilesIn *.fastq.gz \
	--readFilesCommand gunzip -c --outFileNamePrefix $outputDir/STAR_"$(cut -d'.' -f1 <<<"$subdir:t")"_$datestr/ \
	--outSAMtype BAM Unsorted;
fi
done;
unset datestr;
unset overhang_length;
```