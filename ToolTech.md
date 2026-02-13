# Toolchain technical

The m68k-atari-elf toolchain is basically built around a standard gcc toolchain, where the standard libraries come from [newlib](https://www.sourceware.org/newlib/) and the Atari specific libraries come from [atari-libs.](https://github.com/hildenborg/atari-libs)  
To make newlib possible to build for Atari, an addition to newlib's libgloss have been made with Atari specific code. That code can be found in newlib repository path: "/libgloss/m68k/atari"  

## Philosophy behind the technology
* Use standard toolchain code - no code change to binutils, gcc and gdb.
* Full symbolic remote debugging.
* Edit, build, deploy and debug code in one IDE.

## Using the standard toolchain code.
To build a program for the Atari, the compiler and linker needs to know how to build an Atari executable.  
To to that, they need to have a CRT and a understanding of what an Atari executable looks like.  
The m68k-atari-elf toolchain solves this by using built in gcc and ld features for defining Atari executables, and the CRT comes from newlib instead of gcc.  
However, even though we have told gcc how an Atari executable looks like, it will still produce an elf file, which we cannot run on an Atari computer. An extra step is needed where the elf file is converted to Atari prg using a program called: "elf2prg".  
The choice of using newlib instead of gcc clib, is that newlib have had a lot of work done to support lower end systems such as embedded system with little memory. It is also relatively easy to port newlib to support a new platform as all system specific code have been moved to a much smaller internally used library called "libgloss". That makes it a good choice for Atari computers, and much time have been spent tweaking newlib for producing small and fast code for the Atari.  

## How gcc and ld builds an Atari elf file.
When newlib is built, it will place a ["specs" file](https://gcc.gnu.org/onlinedocs/gcc/Spec-Files.html) in a path where it will be found by the toolchain: "toolchain/m68k-atari-elf/lib/gcc/m68k-atari-elf/specs". This file contains additions and modifications to how gcc and ld works. Ex.:  
```
*link:
+ --emit-relocs --no-warn-rwx-segments -static --no-warn-execstack --undefined=environ --undefined=__errno -T atari-tos.ld

*lib:
+ -latari-tos
```
This noteworthy things here is that it tells the linker to always use a link script called: "atari-tos.ld" and always include a library called: "atari-tos". The library is where the CRT is and the script describes how an Atari executable is built.  
The link script is too long to be included in its entirety here, so lets just look at the important parts.  
  
The following line tells the linker that we want a couple of object files to be always be linked to.  
These files are the Atari CRT from newlib.  
```
INPUT (crti.o crtn.o crt0.o)
```
  
Next comes the sections. The only sections that Atari support is ".text", ".data" and ".bss". We can have more sections in the link script, and they will be included in the elf file created, but they do not get included in the prg file after "elf2prg" is run.  
The very first line in the sections tell the linker that the starting address of the program is: 0.  
This is intentional and makes it easier for "elf2prg" to calculate the relocation information.  
```
SECTIONS
{
	. = 0x0;
```
  
Next comes the text section, and it carefully orders the different clib and newlib crt parts to make init and exit work properly. It also adds all ordinary text sections as well as soem code that can be generated to warn the user if any unsupported functions are linked in:  
```
	.text : {
		*crti.o(.init)
		*crtbegin.o(.init)
		*crtend.o(.init)
		*crtn.o(.init)
		*crt0.o(.init)
		*crti.o(.fini)
		*crtbegin.o(.fini)
		*crtend.o(.fini)
		*crtn.o(.fini)
		*(.text*)
		*(.gnu.warning)
		FILL(0x0000);
		. = ALIGN(0x4);
	}
```
  
The data section is a bit complex and adds all data, rodata, constructors, destructors etc.:  

```
	.data BLOCK(0x4) : {
		__DATA_SEGMENT__ = .;
		*(.data*);
		. = ALIGN(0x4);
		*(.rodata*);
		. = ALIGN(0x4);

		*(.eh_frame_hdr) *(.eh_frame_entry .eh_frame_entry.*)
		*(.eh_frame) *(.eh_frame.*)
		*(.sframe) *(.sframe.*)
		*(.gcc_except_table .gcc_except_table.*)
		*(.gnu_extab*)

		KEEP (*crtbegin.o(.ctors))
		KEEP (*crtbegin?.o(.ctors))
		KEEP (*(EXCLUDE_FILE (*crtend.o *crtend?.o ) .ctors))
		KEEP (*(SORT(.ctors.*)))
		KEEP (*(.ctors))

		KEEP (*crtbegin.o(.dtors))
		KEEP (*crtbegin?.o(.dtors))
		KEEP (*(EXCLUDE_FILE (*crtend.o *crtend?.o ) .dtors))
		KEEP (*(SORT(.dtors.*)))
		KEEP (*(.dtors))

		FILL(0x0000);
		. = ALIGN(0x4);
	}
```
  
And at last comes the bss section:  
```
	.bss BLOCK(0x4) : {
		__BSS_SEGMENT__ = .;
		*(.bss);
		. = ALIGN(0x4);
		*(COMMON);
		. = ALIGN(0x4);
	}
	__BSS_SEGMENT_END = .;
```
  
In the sections above, some memory positions have been stored in variables. These variables is used when we create a section called ".prgheader". This section is picked out by "elf2prg" and placed first in the Atari executable.
```
	.prgheader : {
		SHORT(0x601a); 								/* Branch to start of the program  (must be 0x601a, used as magic number!) */
		LONG(__DATA_SEGMENT__);						/* Length of the TEXT segment */
		LONG(__BSS_SEGMENT__ - __DATA_SEGMENT__);	/* Length of the DATA segment */
		LONG(__BSS_SEGMENT_END - __BSS_SEGMENT__);	/* Length of the BSS segment */
		LONG(0);									/* Length of the symbol table */
		LONG(0);									/* Reserved, should be 0 */
		LONG(0);									/* Program flags */
		SHORT(0);									/*  0 = Relocation info present */
	}
```
The rest of the link script is there to include all debug symbols and other information that is useful for debugging, but not for the Atari prg executable.  
As you can see in the link script, the elf file produced from that script have all sections in the same relative address space as they will be in when executed on an Atari. This is important for making symbol lookup working when debugging.  

## Remote debugging
To make full symbolic remote debugging work, a few requirements needs to be met:  
* A gdb that understands m68k and what symbols to show.
* A gdbserver that runs on Atari.  

The first point is actually the simplest. Any ordinary precompiled "gdb-multiarch" will do fine.  
The second part is harder, but an [Atari specific gdbserver](https://github.com/hildenborg/m68k-atari-dev/tree/main/gdbserver) have been constructed from ground up for this.  
  
There are several parts that together makes symbol lookup work:  
First we need to build a project that produces an Atari prg. We also need the elf file that prg file was created from. We can call these files for prg and elf file.  
Gdbserver runs on an Atari and loads the prg file.  
Gdb runs an a PC and have loaded the elf file.  
When gdb connects to gdbserver, it will ask for where the ".text" and ".data" sections have been relocated to.  
If gdb at any moment needs to know if there is a symbol for a particular address, if will use the relocation addresses above to find the symbol.  
This is also how gdb finds the source line etc.  
Gdbserver will not at any time deliver any symbol information to gdb. It cannot, the prg file do not conatin any symbols.  

## Connecting it all to an IDE
Visual Studio Code was selected for this task as it is widely available on many platforms and a multitude of useful extensions exist for free.  
__MORE INFO TO COME__
(VsCode, extensions, wsl, gdb, socat, Hatari, gdbserver)
