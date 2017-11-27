# Bootstrapping the 8088 processor

In order to start the 8088 processor, a series of steps needs to be done. This documents outlines how to bootstrap a 8088 code.

## 1. Prepare 8088 code

Load the 8088 code into memory. By convention, the code should start at offset 0000h. It is possible to start the code at another location, but location 0008h has a special meaning anyway and it cannot be moved, as the location is hardcoded in the BIOS.

Remember that 6509 memory starts at bank 1, whereas 8088 starts at segment 0000. Therefore, the 8088 card subtracts 1 from the bank number before accessing memory. Therefore, if you want to load the 8088 at code at, say, 0050:0000, you must place it at bank 1, location $0500.

As said above, location 0008h in the 8088 code segment has a special meaning. It must be set to 0000h for the cold start to be performed. The convention is to place a jump instruction at location 0000h to the actual code, so that the location at 0008h can be zero.

## 2. Interrupt vectors

Place the following bytes at location 001C:

```
00 00 ss ss E2 F1 00 F0
```

Where "ssss" is the segment where 8088 code is located, and F000:F1E2 is the hardcoded location in the 8088 card BIOS where the start routine is located.

Writing these values sets the following 8088 interrupt vectors:

 * INT 07 points to the actual code.
 * INT 08 points to te BIOS routine.

## 3. Send the interrupt to 8088 processor

After laying down the values in memory, jump to $FF72 (the RUNCOPRO routine in the KERNAL). The routine sends IRQ0 interrupt to the 8088 processor, which is redirected to INT 08.

The 6509 processor enters an infinite loop. From now on, the 6509 can only be woken up by interrupts; specifically, an interrupt from 8088 to service an IPC function.

The 8088 processor starts the INT 08 routine, which checks the INT 07 segment, location 0008h. If the location is 0000h, it it assumed to be cold start and INT 07 instruction is performed. From now on, the code from INT 07 vector takes control of the processor.

If the 8088 code intends to use the provided I/O 6509 library, it should at this point call the IPC function 18h which initializes the 6509 library.
