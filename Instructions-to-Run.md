## Terminal 1:

_./openocd -f openocd.cfg_

In the above statement, of the configuration file name is 'openocd.cfg' then there is no need to explicitly specify '-f' option.
This will start GDB server (port 3333) & Openocd server (port 4444). 
It waits for opened command line to be open.

## Terminal 2:

_telnet localhost 4444_

_load_image /Users/b_bhat/TQ2440/git/charm/build/debug-tq2440/tq2440.elf 0x00000000 elf;resume_

             or if you want to debug from the beginning:

_load_image /Users/b_bhat/TQ2440/git/charm/build/debug-tq2440/tq2440.elf 0x00000000 elf;step_

## Terminal 3:
You may want to GDB to the target. You may optionally specify '-tui' option to start 'textual user interface':

_arm-elf-gdb /Users/b_bhat/TQ2440/git/charm/build/debug-tq2440/tq2440.elf -tui__

_(gdb) target remote :3333_
