## Terminal 1:

./openocd -f openocd.cfg

In the above statement, of the configuration file name is 'openocd.cfg' then there is no need to explicitly specify '-f' option.
This will start GDB server & Openocd server. It waits for opened command line to be open.
-------------------------------------------
--- login with - telnet localhost 4444  ---
--- GDB Port Number 3333 ------------------
-------------------------------------------

## Terminal 2:
telnet localhost 4444
load_image /Users/b_bhat/TQ2440/git/charm/build/debug-tq2440/tq2440.elf 0x00000000 elf;resume
             or if you want to debug from the beginning:
load_image /Users/b_bhat/TQ2440/git/charm/build/debug-tq2440/tq2440.elf 0x00000000 elf;step

## Terminal 3:
You may want to GDB to the target. You may optionally specify '-tui' option to start 'textual user interface':
arm-elf-gdb /Users/b_bhat/TQ2440/git/charm/build/debug-tq2440/tq2440.elf -tui
(gdb) target remote :3333
