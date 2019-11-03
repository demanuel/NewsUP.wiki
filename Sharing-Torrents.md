The goal of this page is to show how to achieve the goal of [Lift Cup](https://github.com/midgetspy/Lift-Cup) without any extra software required (besides the torrent client and NewsUP)

**This page assumes that:**

_<PATH_TO_NEWSUP>_ is a valid path to newsup. Example: `/path/to/newsup.pl`

This assumes that the downloaded torrent contains the following structure:


Folder  
 \|- File 1  
 \|- File 2  
 \\- File 3  

**If newsup is correctly configured, then the instructions written here are sufficient.** 


# [rTorrent](https://github.com/rakshasa/rtorrent/)
NewsUP is extremely configurable and it's possible to configure [rTorrent](https://github.com/rakshasa/rtorrent/) to invoke NewsUP when a torrent finishes downloading.

## Settings
Just add to your settings file:

`method.set_key = event.download.finished,uploadit,"execute.capture={<PATH_TO_NEWSUP>,-file,$d.base_path=}"`


# [Deluge](http://deluge-torrent.org/)

Create the following bash script, and name it newsup.sh:


> #!/bin/bash  
> torrentid=$1  
> torrentname=$2  
> torrentpath=$3  
> <PATH_TO_NEWSUP> -file $torrentpath


Open Preferences and go to Plugins. Make sure that you have the _Execute_ plugin installed and enabled.

Go to Preferences -> execute.

Add a new command (`newsup.sh`) for the Event "Torrent Complete". 



# [qBittorrent](https://www.qbittorrent.org/)

Go to tools -> options to open the options window.

Select the Transfers option. Scroll down, and select "Execute an external application when a transfer finishes".
Set the value to:

<PATH_TO_NEWSUP> -file "%R"

# [Transmission](https://transmissionbt.com/)

1. Shutdown the client
2. Go to ~/.config/transmission
3. Edit the file settings.json and change the options:


> "script-torrent-done-enabled": true, 

> "script-torrent-done-filename": "~/.config/transmission/newsup.sh" 


4. Create the file "~/.config/transmission/newsup.sh" with the following content:


> #!/bin/bash 

> set -xv 

> xterm -e "newsup -f $TR_TORRENT_DIR/$TR_TORRENT_NAME ; echo \"Press Enter to close\"; read " 


Note: Change the newsup to point to the executable where you installed it.

5. Add executable permissions to the file: 

> chmod +x ~/.config/transmission/newsup.sh