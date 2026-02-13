# Mac support
The intention was originally to fully support Mac, and work was done to the "build.sh" script for that purpose.  
It was however abandoned when it was discovered that it never would be possible to build the toolchain with functioning debug support.  
The problem is that there is no "gdb-multiarch" available for Mac, so it needs to be built by the "build.sh" script.  
But Apple will not allow you to run the build of "gdb-multiarch" on Mac as gdb do low level system stuff.  
This is sad, as we don't even use those parts of gdb when doin remote debugging, but here we are.  
The only way to make gdb run on Mac is to sign it with a certificate, and this have to be done by hand by the user of the system. So no automation is possible to script, and that's why the Mac support was abandoned.  
If you want to explore this any further, then here is a [stackoverflow discussion](https://stackoverflow.com/questions/13913818/how-to-get-a-codesigned-gdb-on-osx) about it. 

