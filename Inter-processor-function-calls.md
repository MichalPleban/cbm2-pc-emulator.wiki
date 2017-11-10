# Calling 6509 functions from 8088 code

This document describes how to make inter-processor calls from the 8088 to 6509. 

## Data exchange area

The vector of interrupt 7 (located at 0000:001C) contains a pointer to inter-processor data structure. Only the segment value is used, therefore offset must be 0000. In the MS-DOS 1.25, the IO.SYS file is loaded at segment 0040 and INT 7 points to segment 0044.

The contents of the area as as follows:

 * 00h - Code to service the actual interrupt, which pops data from the stack and executes a far jump. During cold start, it is used to jump to the OS startup routine. The code looks like this:
```
POP AX
POPF
JMPF F000:0000
```
 * 08h - Warm start flag, used to determine how to handle an interrupt from 6509.  If this is a cold start (first time an interrupt is received from the 6509), a value 0A55Ah is placed here and INT 7 is executed to boot the OS. Otherwise an IPC call is serviced and parameters are read from the 6509.
 * 0Ah - Data exchange area, 16 bytes long. This area holds input parameters that are passed to the 6509 via the on-board CIA, and stores return parameters passed back from the 6509 upon function return.
 * 1Ah - Table of function descriptions.

Each function in the table is described by six bytes:

 * 00h - Number of input bytes.
 * 01h - Number of output bytes.
 * 02h - Far address to be placed at the INT 7 handler. All functions in the MS-DOS IO.SYS file contain F000:0000 here, which points back to the routine in the ROM BIOS. This routine is used to finish the IPC call and return to the 8088 code. From the disassembly of the BIOS ROM it looks like it is used in situations when the 6509 processor is given access to the main memory; the purpose of this mechanism is unclear.

Not that the return address should really point to F000:F000, not F000:0000. It only works because the original ROM is 4 kB in size and thus its content wraps every 4 kilobytes. When extending the ROM size, it is necessary to put an appropriate JMP instruction at this address.

## Calling functions

To call a function, place the function number in register CL and execute the instruction:

```
CALL F000:F003
```

Before calling, the input parameters must be placed in the IPC data exchange area, and return bytes are found there when the call returns.

The function sends the command number and parameters to the 6509 and sits in a loop waiting for INT 8 which is generated when the 6509 completesits job. The INT 8 handler reads the parameters back and returns from the function.

The function number can be OR'ed with 80h, which indicates that the 8088 should allow the 6509 access to the system memory. This is used by the disk read and disk write functions which place the sector contents directly in the memory.

## Function list

The following list covers functions found in the 6509 portion of MS-DOS. It is possible that the CP/M functions are different, but the code looks generic enough, and several functions are not used by MS-DOS at all, so it's possible that the same code is used there.

Only functions with numbers 10h and above are used; for unknown reason functions 00h-0Fh are unused.

Functions which take input or output parameters use two aditional bytes, presumably for function status. These bytes are not used when entering the function; upon return, the second byte contains the value 0FEh which presumably indicates success, or 0FFh which indicates some kind of failure (this is yet to be investigated thoroughly).

### Function 10h - Keyboard buffer peek

Input bytes: 0. Output bytes: 4. Handler address: $0963.

If there is no key in the input buffer, value 0FFh is returned in the byte 1. Otherwise 0FEh is returned there, and the following data is placed in the data area:

 * Byte 2 - Key scan code (see scancodes).
 * Byte 3 - Shift flags.
 
The byte in shift flags has bit 4 cleared if Shift is pressed, but 5 cleared if Ctrl is pressed. There is no flag for the C= key (it is treated as a normal key).

### Function 11h - Keyboard buffer read

Input bytes: 0. Output bytes: 4. Handler address: $0943.

This function reads the byte from the keyboard buffer. IMPORTANT: If there is no byte there, the function hangs! Therefore Function 10h must always be called first to determine if there is a key to be read.

### Function 12h - Screen output

Input bytes: 3. Output bytes: 0. Handler address: $094B.

The character at byte 2 in the data transfer area is output to the screen.

### Function 13h - Printer output

Input bytes: 3. Output bytes: 0. Handler address: $0D5D.

The character at byte 2 in the data transfer area is output to the IEEE device #4, except for character $0A which is ignored.

### Function 14h - Modem output

Input bytes: 3. Output bytes: 0. Handler address: $08F8.

The character at byte 2 in the data transfer area is output to the IEEE device #5, which appears to be the CBM 8010 modem.

### Function 15h - Modem input

Input bytes: 0. Output bytes: 3. Handler address: $08E6.

A character is read from device #5 and placed  at byte 2 in the data transfer area.

### Function 96h - Disk sector read

Input bytes: 11. Output bytes: 4. Handler address: $0A7B.

Input parameters are as follows:

 * Byte 2 - Disk/unit number (0 = D0,U8; 1 = D1,U8; 2=D0,U9; 3=D1,U9)
 * Byte 3 - Sector number.
 * Byte 5 - Track number.
 * Byte 7 - Offset of sector buffer.
 * Byte 7 - Segment of sector buffer.

All parameters except the first byte are words, but with high-endian order (which is curious, because both 8088 and 6509 are little-endian). 

This function reads sector data from main memory, therefore must be called with bit 7 set (96h instead of 16h).

### Function 97h - Disk sector read

Input bytes: 11. Output bytes: 4. Handler address: $0ADE.

All the parameters are the same as with function 96h.

### Function 18h - Initialize

Input bytes: 0. Output bytes: 4. Handler address: $0C36.

This function initializes the I/O library. Channels to the disk drives, printer, modem and serial device are opened. Own IRQ routine is installed which is responsible for reading the keys. Own GETIN routine is installed too.

Output parameters:

 * Byte 2 - 1 if drive #9 is installed, otherwise 0.

### Function 19h - Serial input

Input bytes: 0. Output bytes: 3. Handler address: $097C.

A character is read from device #3 and placed at byte 2 in the data transfer area.

The serial port is configured as 9600 8N1 and there is no possibility to change that.

### Function 1Ah - Serial output

Input bytes: 3. Output bytes: 2. Handler address: $099D.

The character at byte 2 in the data transfer area is output to the device #3.

### Function 1Bh - Serial configure

Input bytes: 4. Output bytes: 2. Handler address: $0E29.

Input parameters:

 * Bytes 2 and 3 - two characters used as a filename to open channel to the serial port.
 * Byte 4 - secondary address used to open channel to the serial port.

The function configures a serial port with desired speed, parity and other parameters. The parameters are the same as used in BASIC to open a channel to serial port.

### Function 1Ch - Exit

Input bytes: 0. Output bytes: 0. Handler address: $0933.

This function executes a BRK instruction. It is possible that it was meant to be used to return back to the CBM BASIC, but the keyboard is unresponsive after this because the custom IRQ and GETIN routines are still installed.

### Function 1Dh - Console functions

Input bytes: 5. Output bytes: 5. Handler address: $0E41.

The sub-function number is placed in the byte 2. Sub functions are:

 * 00h - Unknown (sends Esc+Q, and Esc+I in a loop).
 * 01h - Set screen cursor position (X and Y are read from bytes 3 and 4).
 * 02h - Read screen cursor position (X and Y are placed in bytes 3 and 4).
 * 04h - Unknown (sends Esc+D and places a cursor somewhere in the screen).
 
There is no sub-function 03h; the handler contains this erroneous code:
 
```
CMP #$03
CMP #$04
BNE ...
```

### Function 1Eh - Set time

Input bytes: 4. Output bytes: 0. Handler address: $09AB.

Call SETTIM routine in the Kernal to set the TI variable.

### Function 1Fh - Get time

Input bytes: 0. Output bytes: 4. Handler address: $0A07.

Call RDTIM routine in the Kernal to read the TI variable.

### Function 20h - Clear buffers?

Input bytes: 0. Output bytes: 0. Handler address: $0975.

The purpose of the function is not clear; all it does is to place value $00 at some locations in the zeropage. It is called from the IO.SYS "Flush" function.

### Function 21h - Format disk

Input bytes: 11. Output bytes: 4. Handler address: $0DBD.

Sends "N" command to the disk drive to format a new disk. It has the same number of parameters as disk access functions, but apparently only byte 2 (unit number) is used.
