1. Respond to the following prompts
```
read "?What is the data directory? This should be a directory which contains multiple subdirectories (one or two per sample) which in turn contain .fastq.gz files." dataDir;
read "?What is the desired output directory? " outputDir;
read "?How long were your sequencing read repeats? " readlength;
overhang_length="$(($readlength-1))";
datestr=$(date +"%Y_%m%d");
```