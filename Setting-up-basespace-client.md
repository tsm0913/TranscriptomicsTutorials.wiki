1. Install basespace client, following instructions from [Illumina](https://developer.basespace.illumina.com/docs/content/documentation/cli/cli-overview).

_The following steps are all done in the terminal_

2. Run authentication to allow basespace cli to access your basespace account:
```
basespace_cli_v2 auth
```

3. Define your experiment name:
```
read -p "What is the sequencing project name? " experimentID
```