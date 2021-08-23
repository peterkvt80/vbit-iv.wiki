# VBIT-IV on Windows
This hasn't been done although it seems quite feasible. If you can do it then send me the instructions.

## Installation
It would go something like this:

1. A teletext service is a directory with teletext pages in it. Typically it is linked to a repository that keeps it up to date and synchronised with other clients.
2. An installation of VBIT2 that reads the teletext pages and generates a T42 teletext stream. The vbit2 Wiki describes the binary for windows. You may have to hunt through the releases as most recent fixes are changes to scripts and these don't require the Windows binary to be updated.
3. An installation of VBIT-IV that accepts the T42 teletext stream and generates an in-vision teletext display.
4. Python3 installation that is used to run VBIT-IV. This will require the readchar and screeninfo packages.
5. A command line constructed to run vbit2 with the pages as a parameter and to pipe the data into vbit-iv.