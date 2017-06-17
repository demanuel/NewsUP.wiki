The goal of this page is to show how to achieve the goal of [Lift Cup](https://github.com/midgetspy/Lift-Cup) without any extra software required (besides the torrent client and NewsUP)


# [rTorrent](https://github.com/rakshasa/rtorrent/)
NewsUP is extremely configurable and it's possible to configure [rTorrent](https://github.com/rakshasa/rtorrent/) to invoke NewsUP when a torrent finishes uploading.

## Settings
Just add to your settings file:

`method.set_key = event.download.finished,uploadit,"execute.capture={<PATH_TO_UPLOADIT>,-dir,$d.base_path=}"`

Just change _<PATH_TO_UPLOADIT>_ to a valid path.

This assumes that the downloaded torrent contains the following structure:


Folder  
 \|- File 1  
 \|- File 2  
 \\- File 3  



**If newsup is correctly configured, then this is sufficient.** 
