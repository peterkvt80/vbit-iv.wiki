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

If you want to specify the page number then you can run it like this:

cd to the directory containing the files and run the system with a command like this.
The two numbers at the end are the magazine and the page number.

$HOME/vbit2/vbit2 --dir $HOME/.teletext-services/Teefax/ | ./vbit-iv.py 7 92

## Remote control

You can control vbit-iv from another shell using your network. Open a shell on the same machine. It is best run on a different monitor. It accepts keyboard commands and forwards them to vbit-iv. You can remote control from a different machine. Edit the source of vbit-remote and find the host= line and set the IP address to your target vbit-iv.

host = "tcp://127.0.0.1:7777"

Run the remote like this:

./vbit-remote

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

## Note about setting up the repo
Your account will need an ssh public key installed. Then you will be able to do git pull and git push after you have set up your repository like this.

git remote set-url origin git@github.com:peterkvt80/vbit-iv.git

