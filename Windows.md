# Windows setup

## Notes:
The main difference between Linux and Windows setup is that to make VsCode in Windows able to communicate with gdbserver running in Hatari, we need to run Hatari in WSL (Windows Subsystem for Linux). And VsCode needs to remote connect to WSL using an extension.  

## Step 1:
__Install WSL (Windows Subsystem for Linux).__  
Open PowerShell in administrator mode and enter:  
```
wsl --install
```
From now on, a linux terminal is available by pressing the windows key and enter "wsl".  
You can also open a linux terminal in the currently selected folder in file explorer, by holding shift and right click mouse and selecting linux terminal.  

## Step 2:
__Make sure you have all packages needed.__  
Open a linux terminal and enter:  
```
sudo apt update
sudo apt install build-essential texinfo flex bison libgmp-dev libmpfr-dev libmpc-dev gdb-multiarch socat hatari python3
```

## Step 3:
__Download the m68k-atari-dev repository.__  
In the linux terminal, go to a folder where you want to download the repository and enter:  
```
git clone https://github.com/hildenborg/m68k-atari-dev.git
```

## Step 4:
__Build and install the m68k-atari-elf toolchain and libraries.__  
In the linux terminal, enter:  
```
cd m68k-atari-dev
./build.sh
```
This will take time.  
When this is done, the entire toolchain is located at: ~/toolchain/m68k-atari-dev  

## Step 5:
__Install VsCode and extensions.__  
Browse to: https://code.visualstudio.com/ and install VsCode (for windows).  
Open PowerShell and enter:  
```
code --install-extension ms-vscode.cpptools-extension-pack
code --install-extension eclipse-cdt.cdt-gdb-vscode
code --install-extension eclipse-cdt.memory-inspector
code --install-extension ms-vscode-remote.remote-wsl
```
There are many different 68000 assembly syntax highlighters to choose from. One of those that works well can be installed with:
```
code --install-extension clcxce.motorola-68k-assembly
```

## Step 6:
__Setup a gem drive for Hatari.__  
No need to install Hatari, it was already done in step 2.  
Note: we will be using Hatari running in WSL, which have nothing to do with any other Hatari installation you might have in Windows.  
To prepare the gem drive, open a linux terminal and enter:  
```
cd
mkdir sthd
cd sthd
cp ~/toolchain/m68k-atari-elf/bin/gdbsrv.ttp gdbsrv.ttp
```
"gdbsrv.ttp" is the gdbserver that VsCode will use for remote debugging.  
You also need to make sure that Hatari in WSL have a valid TOS rom. In a linux terminal, enter:
```
hatari
```
And it will tell you where it expects to find the TOS rom.  
If you a TOS rom, [EmuTos can be recomended.](https://emutos.sourceforge.io/)  

## Step 7:
__Try it out.__  
Open a linux terminal in the "m68k-atari-dev/extras/vscode_hatari" repository folder, and enter:
```
./vscode.sh
```
This will open VsCode and Hatari.  
In Hatari, open up the C drive one the Atari desktop, and start "gdbsrv.ttp" and enter: "--multi hello.prg"  
This will start the gdbserver in hatari and wait for VsCode to copy an executable called: "hello.prg" to the "sthd" folder and start debugging.  
In VsCode, press "Shift-Ctrl-B" to build the project, and then press "F5" to execute it. A "Hello world" text should be visible in Hatari.  
Try setting a breakpoint at the printf line in "hello.c" by clicking at the left side of the line number in the source code, and then press "F5" again. The execution should stop at the breakpoint.

