# Toolchain "build.sh" script settings

Building a toolchain involves quite a lot of settings.  
Some settings can easily break the build.  
To make it easier to modify the toolchain for Atari specific purposes, a few useful variables have been created to make it possible to tweak the toolchain for your personal use.  

## Known problem
Enabling "lto" and "multilib" at the same time do not work due to a bug in gcc.  
The bug shows itself when you compile for another cpu than the default cpu, and cause link errors.  
If you want to use "lto", then disable "multilib" and select the default cpu you are planning to build for.

## Default cpu
The default cpu compiled and linked to by the toolchain is set with the variable: "CONF_DEFAULT_CPU".  
This is the cpu that will be selected if no other is given in the command line to gcc.  
Select 68000 as default cpu: `CONF_DEFAULT_CPU=68000`  

## Link-time-optimize
Link-time-optimize or "lto" as it usually is called, can be enabled for the entire toolchain and all projects built by the toolchain through the variable: "CONF_LTO".  
Enable lto: `CONF_LTO=--enable-lto`  
Disable lto: `CONF_LTO=--disable-lto`  

## Multilib
Building the toolchain with multilib support means that for every cpu supported by the toolchain, a complete set of cpu specific libraries is built. If multilib support is disabled, then libraries are only built for the default cpu.  
Enable multilib: `CONF_MULTILIB=--enable-multilib`  
Disable multilib: `CONF_MULTILIB=--disable-multilib`  

## Coldfire support
The variable: "CONF_COLDFIRE" is used if you want coldfire support to be included when multilib is enabled.  
Enable coldfire for multilib: `CONF_COLDFIRE=enable`  
Disable coldfire for multilib: `CONF_COLDFIRE=disable`  

## Toolchain install directory
The variable: "CONF_INSTALL" is where the toolchain will be installed.  
Default setting: `$HOME/toolchain`  

## Advanced
There are a lot of settings for building binutils, gcc and newlib. A lot of tweaks can be made to add or remove functionality or change the size or speed of the code that is built by the toolchain.  
It is not possible to describe all the settings and what they do here, you will have to google it for yourself.
