# Welcome to the charm wiki!

## Goal
 
chARM is a Real-Time Operating System developed from scratch that runs on ARM platform. chARM implements Earliest Deadline First (EDF) scheduling algorithm. Its periodic threading model allows creating tasks with arbitrary period, budget, deadline and phase having granularity of few microseconds. It attempts to reduce the context switch time to absolute minimum when periodic tasks finish before their deadline by not storing all registers. chARM currently runs on TQ2440 development board that has Samsung's S3C2440 SOC.

## Main Features of the RTOS
* From the beginning, one of the main goal was to keep the RTOS highly configurable. Most features of the OS can be enabled or disabled using compile time macros. This allows the developer to optimize the OS for smaller code size / lesser data / faster execution time / higher debug-ability or more features.
* The RTOS supports both periodic & aperiodic threads.
* Periodic threads are scheduled using Earliest Deadline First (EDF) algorithm. The EDF algorithm is superior to Rate Monotonic Algorithm as it guarantees the schedulability under higher CPU utilization
* Has built in support to accumulate run-time statistics about various Operating System parameters, CPU utilization. 
* Keeps track of per task statistics such as accumulated run time, deadline miss count, Budget exceeded count etc.
* The RTOS makes use of a single hardware timer to control all EDF parameters (Period / Deadline / Budget / Phase). There is no single fixed timer interrupts in this RTOS. At each timer event, the RTOS computes when the next interrupt needs to be generated based on the current set of ready and waiting tasks.
* It configures the timer tick at a very high resolution (1.8963 uSec) to get good granularity. It smartly works around the resulting issue of smaller maximum interval while using 16 bit timers.
* Because the RTOS programs the main OS timer each time, the is a possibility of very slow drift. In order to eliminate this drift completely, it optionally makes use of a second fixed interval timer which triggers every 1 second. At each 1 second interval, the main OS clock re-synchronizes itself to make the drift zero.
* The OS context switch event interrupts are measured to take < 20 micro seconds. The actual time taken by the OS timer interrupt depends on the number of ready tasks at a given time.

## Processes
Please read the following page to know how chARM implements processes:

https://github.com/bbhat/charm/wiki/Processes

## Setting up debug environment

I have tried to setup a full fledged debug environment using only open source tools. 
I am using a J-Link debugger HW to connect to the board. Then 'OpenOCD' debugger software is used to control the target and run a GDB server. The Open On-Chip Debugger (OpenOCD) is a open source project which aims to provide debugging, in-system programming and boundary-scan testing for embedded target devices. Further details about this project can be found at [http://openocd.sourceforge.net/doc/html/About.html](http://openocd.sourceforge.net/doc/html/About.html).

OpenOCD needs a configuration file that has details about the target (processor, board etc) and instructions  to reset the target, configure memory controllers etc. I have created this configuration file for TQ2440 development board. This can be found at scripts/tq2440/openocd.cfg.

Nice thing about this debug environment is that it gives full read/write access to the target processor, its registers, target memory etc. It can download programs to SRAM / SDRAM. It can program NAND and NOR flash on the board.

Further, the OpenOCD provides a GDB server. We can do live debugging using breakpoints, step into source / assembly, watch variables / registers etc.
These kind of flexibility and no-limitations can not be achieved by many 3rd party / commercial tools !

Further details about building this debug environment is given in other wiki pages here.

## Loading and Executing Programs

Please see instructions in the following page:
https://github.com/bbhat/charm/wiki/Instructions-to-Run

## GDB Setup


## Configuration Tips for better performance

* In os_config.h make sure you select the right options to include absolutely required functionality and debugging options.

* Giving the period and deadline same for periodic tasks, it reduces the number of interrupts generated while scheduling. Because the OS need not setup a separate interrupt for the deadline expiry as the deadline and the next period begins at the same time.

* While specifying phase for periodic tasks, giving a value of 0 reduces the number of interrupts. Another equally good option is to specify a value such that the phase matches the period begin time of some other periodic task in the system. This way the OS generates a single interrupt for both events.

* While specifying periodic tasks, if the relative periods of the task are multiples of each other, it reduces the number of interrupts too. This allows multiple tasks to be serviced within one timer interrupt.