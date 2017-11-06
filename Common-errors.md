**the program not opens**

Open in command line and see what errors appears here.

**libraries error**

You don't have the correct version of libraries installed in your system. One solution is upgrade from official repositories or download latest from [qt.io](www.qt.io) and point to the directory installation this way:

`LD_LIBRARY_PATH=/home/$USER/.Qt5.8.0/5.8/gcc_64/lib /usr/bin/ubunsys`

This is only an example.

**no messages on log update scripts**

Uninstall and reinstall app.