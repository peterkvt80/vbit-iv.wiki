# VBIT-IV on Windows
vbit-iv can run on Windows. The installation is a bit clunky. Suggestions for improvements and corrections gratefully received!

## Installation

* Install Python 3. Use the latest version for your operating system. Windows 7 will require an older version. Make sure that tcl is enabled. I used the installer python-3.10.0-amd64.exe.
* Check that it is correctly installed

`python -V`

should show Python 3.10.0
* Check that pip3 is installed

`pip3 -V`
* install python packages

`pip3 install screeninfo`

`pip3 install readchar`

`pip3 install zmq`

* Clone the vbit-iv code from `https://github.com/peterkvt80/vbit-iv`. My destination was `e:\dev\vbit-iv`.
* Use TortoiseSVN to checkout Teefax from [http://teastop.plus.com/svn/teletext/](http://teastop.plus.com/svn/teletext/) into your folder. I put mine in `e:\dev\teefax`.
* cd to your vbit-iv folder and copy `vbit2.exe` into there. You can get this from https://github.com/peterkvt80/vbit2/releases
* Install the teletext2.ttf and teletext4.ttf fonts that come with vbit-iv.
* Run the system with a command in CMD like this:

`.\vbit2.exe –– dir ..\teefax | .\vbit-iv.py 1 0 `
or like this
`vbit2.exe --dir ..\xenofax | C:\Users\tamar\AppData\Local\Programs\Python\Python314\python.exe vbit-iv.py 1 0`

Your command will be a bit different but this is a breakdown of what is going on:

* `.\vbit2.exe` runs the teletext stream generator 
* `-- dir` says that we are going to use teletext pages from a directory
* `..\teefax` is the relative path to my pages directory.
* `|` pipe means that we are forwarding the teletext stream to another process 
* `.\vbit-iv.py` is the python process that accepts the teletext stream.
* `1 0` is the default magazine and page that the system starts on. (page 100)