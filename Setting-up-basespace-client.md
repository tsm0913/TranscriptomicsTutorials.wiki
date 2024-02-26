1. Install basespace client, following instructions from [Illumina](https://developer.basespace.illumina.com/docs/content/documentation/cli/cli-overview).

_The following steps are all done in the terminal_

2. Run authentication to allow basespace cli to access your basespace account:
```
bs auth
```

3. Define your experiment name and create a directory for it
```
read -p "What is the sequencing project name? " experimentID
mkdir /STANDARDPATH/$experimentID;
```


4. List the projects stored in basespace:
```
bs list projects;
```
_The command will output a table like the one shown._
![Uploading Screenshot 2024-02-26 at 10.26.31.png…]()

5. Copy the ID from the project for which you want to pull data and paste it as the response to the following code. After you respond, the download of BCL-DRAGEN-demultiplexed FASTQ files will begin.
```
read -p "What is the Illumina project ID? " projectID
basespace_cli_v2 download project --id $projectID -o /media/storageC/tibby_aphrodite/seqData/$experimentID;
unset experimentID;
unset projectID;
```