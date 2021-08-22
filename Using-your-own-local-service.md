vbit-iv has a convenience wrapper that uses vbit-config to select a service. If you have your own teletext service then you can add it to the vbit-config list. If you don't have a server then you can point vbit-iv to your local files.

Here is a command line that runs a BBC recovery:

    /home/peterk/vbit2/vbit2 --dir /home/peterk/Documents/1980-12-23_BBC1_restored_t42s/ | /home/peterk/Documents/vbit-iv/vbit-iv.py 1 0

This is a bit fearsome to look at so let me break it down.

This is the vbit2 process that generates a T42 teletext stream. Your username is more likely to be pi.

    /home/peterk/vbit2/vbit2

The next section is a parameter for vibt2 which is the directory that contains the pages that I want to display

    --dir /home/peterk/Documents/1980-12-23_BBC1_restored_t42s/

Finally we pipe this into vbit-iv which renders the T42 stream. The 1 is the magazine and 0 is the number of the initial page to display.

    | /home/peterk/Documents/vbit-iv/vbit-iv.py 1 0