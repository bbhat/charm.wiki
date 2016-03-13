###Installing GCC

You can download the latest GCC ARM suite for Mac at the following site:

http://crossgcc.rts-software.org/doku.php?id=gcc-arm

###Install Xcode
Then go to Xcode->Preferences->downloads->Install command line tools

###Install MacPorts
http://www.macports.org/install.php

### OpenOCD for Mac

####Step 1: Download source code 
from: http://sourceforge.net/projects/openocd


####Step2: Get libusb package
The JLink build requires libusb package for Mac. Install both Binary and SDK for libusb for Mac from. Usually you will have to build it from the source but this link has provided pre-built package.
http://www.ellert.se/twain-sane/

####Step3: Building for JLink

./configure --enable-jlink --disable-werror

If you get errors, then first try getting the openocd from mac ports ("sudo port install openocd") and then retry building openocd using latest sources

make

sudo make install

####Configuration:

I have already created ‘openocd.cfg’ with all necessary configuration information for the TQ2440 board. This has all NOR/NAND flash info as well. 

http://openocd.sourceforge.net/doc/html/Config-File-Guidelines.html