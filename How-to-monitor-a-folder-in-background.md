# How to monitor a folder in background

This can be easily done with scripts, there's no point in making it part of NewsUP. But since this is a feature that is always being requested, i'm posting an example of how to achieve this. This script is working with NewsUP, but is very easily changed to support other command line clients.

Assuming that you have a newsup installation working (that you can invoke `newsup` on the command line), you can use the following script:

https://gist.github.com/demanuel/ebcc0bd34c13b05fe1b422169a4a593c

To use it:

1. download it

2. chmod +x newsup_monitor.sh

3. `./newsup_monitor.sh -d <folder_that_you_want_to_monitor>`

if you want to stop monitoring the folder: `./newsup_monitor.sh -s`



Please also take a look into the page how to [share torrents](https://github.com/demanuel/NewsUP/wiki/Sharing-Torrents)