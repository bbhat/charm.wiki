# Processes

The chARM RTOS allows creation of processes. Using processes is optional. It is possible to create tasks under the default kernel process and do everything in those tasks if desired.
The concept of processes in this RTOS is much simplified to be suitable for embedded systems. In a traditional OS, each process is compiled and loaded separately and independently. However in a real-time system, we will know all the processes that will be run on the system before hand. Also the capability to dynamically load processes at run-time is generally not needed and desirable in a real-time system. Generally embedded systems run same set of processes as long as they are powered on. These requirements allow us to keep the process implementation simple and light weight.

* Each process has a main() function which will be called when that process is created. This function is again called in privileged mode with full access permissions. 
* The main() function is responsible for initializing and creating tasks specific to that process. Once this is done, this function simply returns. 
* You can see that the system trusts everything till 'OS_Start' is called as everything runs in the privileged mode. But once OS starts running, the MMU is activated and each process gets its own address space for the data and stack.

