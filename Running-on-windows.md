# Windows 

To run on windows, i recommend to use [ActivePerl from ActiveState](http://www.activestate.com/activeperl) (just because it's more windows friendly, i guess, since you can install packages with the PPM).

If you know your way around perl and windows, you can use strawberry perl

##Active Perl
1. Download the [activeperl's community edition](http://downloads.activestate.com/ActivePerl/releases/5.20.1.2000/ActivePerl-5.20.1.2000-MSWin32-x86-64int-298557.msi)
2. Install it (it should be next, next, next... :-) )
3. Launch PPM (package management utility) by running "ppm" without any command line arguments or by the start menu. [More info](http://docs.activestate.com/activeperl/5.12/faq/ActivePerl-faq2.html)
4. Optional step: upgrade all the upgradable packages
5. Almost all required packages are installed by default, however some are missing. So select the following:
* Config-Tiny
* Data-Dumper
* IO-Socket-SSL
* Inline::C
6. Optional step: create a .config folder in the user's home, with a newsup.conf file. Please check the README for the options available 
7. Just run it:
* running: ![Running on windows](http://i.imgur.com/nnztRZY.png)
* upload finished: ![upload finished](http://i.imgur.com/JtTcORH.png)


## Strawberry perl
This is more unix like, so you won't have graphical interface for dependency installation. (it's still easy :-) )

1. Download the latest version of [strawberry perl](http://strawberryperl.com/) (This was tested with perl version 5.020)
2. Install it (it should be next,next,next... :-) )
3. open the CMD.exe (just write "cmd" and press enter on the startup menu )
4. execute in order "cpan install Config::Tiny", "cpan install Inline::C" - I think the other ones are distributed, if you keep getting errors about unknown modules keep doing "cpan install <module>"
5. Optional step: create a .config folder in the user's home, with a newsup.conf file. Please check the README for the options available
6. Just run it!

## Cygwin
Cygwin isn't recommended, because you'll have a lot of trouble to put it running as Inline::C requires GCC and GCC requires a lot of stuff(!) and there's no dependency manager in cygwin. 


