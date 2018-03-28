# Arch linux

A pkgbuild is distributed. Just download it and do:

`$ makepkg`

You will have a new package that you can install with pacman.

# Ubuntu

A script that will create an ubuntu package is also distributed with newsup.

open a terminal and do:

> $ wget "https://raw.githubusercontent.com/demanuel/NewsUP/master/build_scripts/ubuntu/ubuntu.sh"
>
> $ chmod +x ./ubuntu.sh
>
> $ ./ubuntu.sh
>


If you have all the dependencies, then you shouldn't have no issues. You can now start using it by invoking `$ newsup`

If some dependency is missing then you'll need to look up to the output and install what's missing via apt-get, aptitude or synaptic (GUI).

Example of an installation done on a freshly installed ubuntu without dependencies installed:

![gif containing demonstration how to install newsup on a freshly ubuntu](https://thumbs.gfycat.com/EachLastingGuppy-size_restricted.gif)

After this you need to **execute again** the **ubuntu.sh** script
