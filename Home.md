# Welcome to the charm wiki!

## Goal
 
chARM is a Real-Time Operating System developed from scratch that runs on ARM platform. chARM implements Earliest Deadline First (EDF) scheduling algorithm. Its periodic threading model allows creating tasks with arbitrary period, budget, deadline and phase having granularity of few microseconds. It attempts to reduce the context switch time to absolute minimum when periodic tasks finish before their deadline by not storing all registers. chARM currently runs on TQ2440 development board that has Samsung's S3C2440 SOC.

## Main Features of the RTOS
* From the beginning, one of the main goal was to keep the RTOS highly configurable. Most of features of the RTOS can be enabled or disabled using compile time macros. This allows the developer to optimize the OS for smaller code size / faster execution time / higher debug-ability or more features.



## Setting up development environment


## Loading and Executing Programs


## GDB Setup

