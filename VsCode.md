# VsCode usage
The example project "extras/vscode_hatari" is a good base for your own Atari projects.  
There are several files that defines the project like: "vscode.sh", "makefile", "launch.json" and "tasks.json".  
While this is one proven way to connect VsCode together with Hatari and gdbserver, it is not the only way.  

## vscode.sh
This script do the following:  
1. Set up environment variables for the build system.
2. Create two paired virtual com ports.
3. Start Hatari using one of the com ports as RS232 port.
4. Start VsCode.

The script is pretty self explanatory, and mostly you only change two environment variables:  
`TARGET_NAME` which is the name of the executable that is produced when project is built.  
`ST_HD_PATH` is the path to the gem drive that Hatari will use as a C drive, and where VsCode will deploy the executable.

## makefile
This is just a standard makefile.  
There is one thing to note here that is important if you create your own makefiles:  
The m68k-atari-elf toolchain will output a binary file that cannot be used as an Atari executable. It does however contain all the debug symbols and information needed to build an Atari executable.  
So the makefile also calls "elf2prg" to make an Atari executable from the mentioned file.

## launch.json
This file is found in the ".vscode" folder.  
This is the configuration for what happens when you launch (press F5) the project.  
Important lines:  
  
`"program": "${workspaceFolder}/build/${env:TARGET_NAME}"`  
Tells GDB what file to use for symbol lookup. In this case the name comes from "vscode.sh".  
  
`"preLaunchTask": "Copy to HD"`  
Tells VsCode to launch task "Copy to HD" before launching the program.
  
`"gdb": "gdb-multiarch"`
This is the GDB executable VsCode should use for debugging. If you use mintelf toolchain, then the name should be "gdb".  
  
`"target": {"parameters": ["${env:GDB_COM_PORT}"]}`  
Tells GDB how to do remote connection, which in this case is just one of the virtual com ports from "vscode.sh".

## tasks.json
This file is found in the ".vscode" folder.  
You will most likely never need to touch this script.  
It contains two tasks:  
`Atari ST cross compile` is the task run when you press "shift-ctrl-B", and it just runs "make". And "make" in turn uses the makefile in the project directory.  
`Copy to HD` is called from launch.json to copy the prg executable to the gem drive used by Hatari.  


