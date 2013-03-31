# Processes

The chARM RTOS allows creation of processes. Using processes is optional. It is possible to create tasks under the default kernel process and do everything in those tasks if desired.
The concept of processes in this RTOS is much simplified to be suitable for embedded systems. In a traditional OS, each process is compiled and loaded separately and independently. However in a real-time system, we will know all the processes that will be run on the system before hand. Also the capability to dynamically load processes at run-time is generally not needed and desirable in a real-time system. Generally embedded systems run same set of processes as long as they are powered on. These requirements allow us to keep the process implementation simple and light weight.

Here is how chARM implements processes:
* The entire RTOS along with all processes is compiled and linked as a single executable. This means that even though you can create multiple processes, they all share the same naming space.
* All global and static variables will be created in the system address space by default and they are NOT accessible at run-time by user processes. 
* If a process wants to create its own global variable, then it should do so by creating a separate data section and mapping this space to the process at the time of process creation. Even though this sounds like a big restriction, it is not actually so.
* A process should simply declare all its global & static variables wrapped by a simple macro that automatically creates a new data section and maps it to the corresponding process.
* There are APIs to map required data sections into a given process's address space.
* There is a single 'main' function which create all processes in the system using process creation APIs.
* The 'main' function runs in the privileged mode with full access permissions. The purpose of 'main' is just to create processes and start the OS.
* Each process has a 'process_entry' function which will be called when that process is created. This function is again called in privileged mode with full access permissions. 
* The 'process_entry' function is responsible for initializing and creating tasks specific to that process. Once this is done, this function simply returns. 
* Once all processes are created, and their 'process_entry' is called, the 'main' function calls OS_Start() to start running the scheduler.
* You can see that the system trusts everything till 'OS_Start' is called as everything runs in the privileged mode. But once OS starts running, the MMU is activated and each process gets its own address space for the data and stack.
* You can also see that all processes share the instruction address space. This means there are no restrictions in calling any other non-OS function. This is not really a problem as every process's data is protected. Eventually I plan to remove this restriction too.


