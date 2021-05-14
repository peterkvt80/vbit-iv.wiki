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
You can run it with the script
./innervision.py

If you want to specify the page number then the full script is:
cd to the directory containing the files and run the system with a command like this.
The two numbers at the end are the magazine and the page numbers.

$HOME/vbit2/vbit2 --dir $HOME/.teletext-services/Teefax/ | ./vbit-iv.py 7 92

## Problems
Your Python3 installation may need some libraries. Use pip3 to add them.

pip3 install readchar

On Debian install the froms from your vbit-iv folder:

sudo cp *.ttf /usr/local/share/fonts

## Future development
* Add missing features: box, conceal, flash. hold
* Enter page numbers on the keyboard
* Infrared receiver to use with ordinary TV remotes. 
* West Europe language support
* Other languages support.

