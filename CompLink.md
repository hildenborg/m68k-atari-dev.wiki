# Compile and link settings

## Stack and heap
Stack and heap settings should be compatible with mintlib.  
A portion of memory is reserved and shared between the heap and the stack.  
The heap starts at the bottom of the shared memory and the stack starts at the top, and they grow towards eachother.  
A safety check for memory allocations is done to make sure that memory is not allocated and overwriting the stack.  
There is however no way to stop the stack from growing over the heap if it runs out of space.  
  
The symbol: "_stksize" defines how much memory that is reserved for stack **and** heap using the following scheme:
1. If "_stksize" is undefined, then all available memory is reserved.
2. If `int _stksize = SIZE;` is defined anywhere in the code, then "SIZE" is used in this way:
   * SIZE == 0: then MINKEEP (64KB) memory is reserved.
   * SIZE == 1: then 1/4 of all memory is reserved.
   * SIZE == 2: then 2/4 of all memory is reserved.
   * SIZE == 3: then 3/4 of all memory is reserved.
   * SIZE >= 4: then SIZE memory is reserved.
   * SIZE == -1, then all available memory is reserved (for mintlib compatibillity).
   * SIZE < -1, then -SIZE memory is reserved (for mintlib compatibillity).

## Default compile and link settings
To build code for Atari computers, the toolchain needs to have some compiler and linker flags set.  
To avoid having the user needing to set them every time for every project, a "specs" file is used to set the default settings.  
The "specs" file also forces the linker to use a specific link script. This can in some cases become problematic if you have your own specs file or linker script. In that case, look at how the gdbserver uses it's own specs file and linker script to work around this.  
There is some more information about this in the [toolchain technology page.](ToolTech)

