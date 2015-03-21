## About RetroBSD Project

Contents:
  * [MIPS Instruction Set](MIPS-Instruction-Set)

RetroBSD is a port of [2.11BSD](http://en.wikipedia.org/wiki/BSD) Unix intended for embedded systems with fixed memory mapping. The current target is [http://www.microchip.com/en_US/family/pic32/ Microchip PIC32] microcontroller with 128 kbytes of RAM and 512 kbytes of Flash. PIC32 processor has [http://www.mips.com/products/cores/32-64-bit-cores/mips32-m4k/ MIPS M4K] architecture, executable data memory and flexible RAM partitioning between user and kernel modes.

Main features:
* Small resource requirements.  RetroBSD requires only 128 kbytes of RAM to be up and running user applications.
* Memory protection.  Kernel memory is fully protected from user application using hardware mechanisms.
* Open functionality.  Usually, user application is fixed in Flash memory - but in case of RetroBSD, any number of applications could be placed into SD card, and run as required.
* Real multitasking.  Standard POSIX API is implemented (fork, exec, wait4 etc).
* Development system on-board.  It is possible to have C compiler in the system, and to recompile the user application (or the whole operating system) when needed.

Visit [RetroBSD.org](http://retrobsd.org) for documentation and forum discussions.
