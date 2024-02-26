1. Install basespace client, following instructions from [Illumina](https://developer.basespace.illumina.com/docs/content/documentation/cli/cli-overview).

_The following steps are all done in the terminal_

2. Run authentication to allow basespace cli to access your basespace account:
```
basespace_cli_v2 auth
```

3. Define your experiment name and create a directory for it
```
read -p "What is the sequencing project name? " experimentID
mkdir /STANDARDPATH/$experimentID;
unset experimentID;
```

4. List the projects stored in basespace:
```
bs list projects
```
