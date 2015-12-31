## About RetroBSD Project

RetroBSD is a port of [2.11BSD](http://en.wikipedia.org/wiki/BSD) Unix intended for embedded systems with fixed memory mapping. The current target is [Microchip PIC32](http://www.microchip.com/pagehandler/en-us/family/32bit/) microcontroller with 128 kbytes of RAM and 512 kbytes of Flash. PIC32 processor has [MIPS M4K](http://www.imgtec.com/mips/classic/) architecture, executable data memory and flexible RAM partitioning between user and kernel modes.

[![Download](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/download-retrobsd-button.png)](http://retrobsd.org/wiki/autobuild.php)

Main features:
* Small resource requirements.  RetroBSD requires only 128 kbytes of RAM to be up and running user applications.
* Memory protection.  Kernel memory is fully protected from user application using hardware mechanisms.
* Open functionality.  Usually, user application is fixed in Flash memory - but in case of RetroBSD, any number of applications could be placed into SD card, and run as required.
* Real multitasking.  Standard POSIX API is implemented (fork, exec, wait4 etc).
* Development system on-board.  It is possible to have C compiler in the system, and to recompile the user application (or the whole operating system) when needed.

Visit [RetroBSD.org](http://retrobsd.org) for documentation and forum discussions.

Boards:
 * [Fubarino SD board](Board-Fubarino-SD)
 * [Olimex Duinomite board](Board-Olimex-Duinomite)
 * [Olimex PIC32-RetroBSD board](Board-Olimex-PIC32-RetroBSD)
 * [chipKIT Max32 board](Board-chipKIT-Max32)
 * [chipKIT WF32 board](Board-chipKIT-WF32) (draft)
 * [Geoff's Maximite computer and CGCOLORMAX2 board](Board-Geoffs-Maximite)
 * [Microchip Explorer-16 board](Board-Microchip-Explorer16)
 * [SparkFun UBW32 board](Board-Sparkfun-UBW32)

Technical docs:
  * [MIPS Instruction Set](MIPS-Instruction-Set)
