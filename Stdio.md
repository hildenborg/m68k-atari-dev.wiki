# Stdio on Atari.

Atari computers use CRLF (`\r\n`) as line endings, the same as DOS and Windows do.  
This means that stdio works the same way on Atari as on DOS and Windows.  

## Disclaimer
All functions mentioned in this page is standard functions that may have better documentation elsewhere.  

## Mode flags
The mode flags used for functions: fopen, freopen, fdopen etc. can be appended with "b" or "t".  
Example:  
```
FILE* f = fopen("testfile", "wb");
```
Will open a file for writing in binary mode.  
This means that any byte written to that file is stored as is. The file will contain exactly the data written to it.  
If the mode flags had been "wt", then all LF (`\n`) bytes will be converted to CRLF (`\r\n`) when written to the file.  
The opposite happens when reading a text file. Any CRLF (`\r\n`) will be converted to LF (`\n`).

## Default mode flags
If a file is opened without specifying text or binary mode:  
```
FILE* f = fopen("testfile", "w");
```
Then the default mode will be used, which is text mode.  
The default mode can be changed using:  
```
set_fmode(int mode);
```
Where "mode" can be one of "O_TEXT" (the default) or "O_BINARY".  
Changing the default mode will affect all files opened after that call.  
STDIN, STDOUT and STDERR is always defaulted to open in text mode.  

## Changing mode flags
It is possible to change the mode on an opened file, even STDIN, STDOUT and STDERR:  
```
int oldmode = setmode(short fd, int mode);
```
Where "fd" is the file descriptor (not FILE*, use "fileno" to get file descriptor), and "mode" can be one of "O_TEXT" or "O_BINARY".  

