# m68k-atari-dev Wiki

## About

m68k-atari-dev offers a complete development system targeting Atari 16/32bit computers running TOS operating system.  
The basis for this system is the m68k-atari-elf toolchain, an Atari specific gdbserver, and a way to use VsCode as an IDE for writing, launching and debugging C/C++ and assembler code running on Hatari or a real Atari computer.  
It is currently supported on Linux and Windows (using WSL).  

## Setup

[Windows](Windows.md)  
[Linux](Linux.md)  

## Usage

Toolchain settings (build.sh - multilib, lto, default cpu, coldfire)  
VsCode scripts (vscode.sh, launch, build)  
Gdbserver (command line, gdb supported functions)  
Build settings (memory, stack, specs, ld)  

## Technical information

Full setup structure (VsCode, extensions, wsl, gdb, socat, Hatari, gdbserver)  
Toolchain (specs, ld, elf2prg)  
gdbserver (symbol lookup)  
