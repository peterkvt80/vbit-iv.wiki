# Getting started with VBIT-IV
## Installation
These instructions are for Linux machines. Tested with Ubuntu and should also work on a Raspberry Pi.

Download the files and unzip them into a directory.
cd to that directory.
Make the program executable

chmod +x vbit-iv.py

Double click on the .ttf font files to install the required fonts.

Install vbit2 from my repository. Configure it with a teletext service.
## Run
cd to the directory containing the files and run the system with a command like this.
The two numbers at the end are the magazine and the page numbers.

$HOME/vbit2/vbit2 --dir $HOME/.teletext-services/Teefax/ | ./vbit-iv.py 7 92
## Future development
* Add missing features: box, conceal, flash. hold
* Enter page numbers on the keyboard
* Infrared receiver to use with ordinary TV remotes. 
* West Europe language support
* Other languages support.

