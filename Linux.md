# Linux setup

## Disclaimer
This have been tested on Ubuntu.  

## Step 1:
__Make sure you have all packages needed.__  
Open a terminal and enter:  
```
sudo apt update
sudo apt install build-essential texinfo flex bison libgmp-dev libmpfr-dev libmpc-dev gdb-multiarch socat hatari python3
```

## Step 2:
__Download the m68k-atari-dev repository.__  
In the terminal, go to a folder where you want to download the repository and enter:  
```
git clone https://github.com/hildenborg/m68k-atari-dev.git
```

## Step 3:
__Build and install the m68k-atari-elf toolchain and libraries.__  
In the terminal, enter:  
```
cd m68k-atari-dev
./build.sh
```
This will take time.  
When this is done, the entire toolchain is located at: ~/toolchain/m68k-atari-dev  

## Step 4:
__Install VsCode and extensions.__  
Browse to: https://code.visualstudio.com/ and install VsCode.  
In a terminal, enter:  
```
code --install-extension ms-vscode.cpptools-extension-pack
code --install-extension eclipse-cdt.cdt-gdb-vscode
code --install-extension eclipse-cdt.memory-inspector
```
There are many different 68000 assembly syntax highlighters to choose from. One of those that works well can be installed with:
```
code --install-extension clcxce.motorola-68k-assembly
```

## Step 5:
__Setup a gem drive for Hatari.__  
No need to install Hatari, it was already done in step 1.  
But you need to make sure that Hatari have a working TOS rom. If you need one, [EmuTos can be recomended.](https://emutos.sourceforge.io/)  
To prepare the gem drive, open a terminal and enter:  
```
cd
mkdir sthd
cd sthd
cp ~/toolchain/m68k-atari-elf/bin/gdbsrv.ttp gdbsrv.ttp
```
"gdbsrv.ttp" is the gdbserver that VsCode will use for remote debugging.

## Step 6:
__Try it out.__  
Open a terminal in the "m68k-atari-dev/extras/vscode_hatari" repository folder, and enter:
```
./vscode.sh
```
This will open VsCode and Hatari.  
In Hatari, open up the C drive one the Atari desktop, and start "gdbsrv.ttp" and enter: "--multi hello.prg"  
This will start the gdbserver in hatari and wait for VsCode to copy an executable called: "hello.prg" to the "sthd" folder and start debugging.  
In VsCode, press "Shift-Ctrl-B" to build the project, and then press "F5" to execute it. A "Hello world" text should be visible in Hatari.  
Try setting a breakpoint at the printf line in "hello.c" by clicking at the left side of the line number in the source code, and then press "F5" again. The execution should stop at the breakpoint.

