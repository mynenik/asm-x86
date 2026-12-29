# asm-x86
**asm-x86** is a 32-bit postfix assembler for x86 written
in ANS Forth (Forth-94).

Original version by Thomas Novelli, 1999--2000: `asm.f`
Based on the assembler from Pygmy Forth, by Frank Sergeant.
The **Initial Commit** in this repository provides the original
`asm.f`.

In 2004, `asm.f` was adopted, renamed as `asm-x86.4th`, and
extended by Krishna Myneni for use in kForth-32/Win32. 

**asm-x86** was maintained within the kForth repositories until 
2026, when it became a separate project with its own `git` 
repository. The **asm-x86** repo serves as upstream for kForth, 
and for any other 32-bit ANS Forths which choose to provide the
assembler. A porting guide for other Forths will be given in 
the **asm-x86 User's Guide**. 


## LICENSE

The **asm-x86** assembler is provided under the MIT License. 
Please see the `LICENSE` file.


## Use

The Forth source file for the assembler is `asm-x86.4th`. 

**asm-x86** may be used directly in kForth-32/Win32 by including the 
following files into the kForth environment:

    `ans-words.4th` Additional definitions of ANS Forth words (for kForth)
    `modules.4th`   Modules framework (needed for `syscalls.4th` module)
    `syscalls.4th`  Provides OS system calls/constants for Linux or Win32
    `mc.4th`        Machine code buffer paged-allocation for x86 protected mode
    `asm-x86.4th`   **asm-x86** assembler


## Documentation

The **asm-x86 User's Guide**, a comprehensive document describing the
**asm-x86** assembler's postfix syntax and use, is currently being written.
Additionally, the User's Guide will provide details on porting **asm-x86**
for use in other 32-bit ANS-compatible Forth systems. 

## Assembler Examples

    `asm-x86-examples.4th`  Simple examples for testing `asm-x86`
    `crc-32-x86.4th`        32-bit CRC checksum example
    `fcalls-x86.4th`        Calling external shared-object library functions 
    `fpu-x86.4th`           Control and status for the x87 fpu
    `runge4-x86.4th`        Optimized replacement for FSL `runge.4th` 
    `spinlock-ex.4th`       Demonstrate defining and using a spin lock

