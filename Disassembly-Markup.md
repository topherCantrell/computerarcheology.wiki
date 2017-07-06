# Symbolic Addresses

Disassembly is littered with numeric constants. Many times these constants are counter values or offsets, but often they refer to memory locations:
  * Jump-destinations in the code: ```JP $1292```
  * Memory locations (RAM and ROM): ```LD ($2082),A```
  * Hardware port locations: ```OUT ($12),A```

Disassembly is about figuring out what these locations are. We place comments and labels in the code to identify routines. We build memory tables that describe memory addresses and how they are used.

In the code:
```
PrintChar:
1292: 35              INC     (HL)                ; Bump the cursor
1293: ...
```

In memory tables:
```
||= Address || Name   || Description                      ||
|| 2082     || cursor || The next screen location to fill ||
```

The web generator can replace these numeric constants with the symbolic name. And those names are links to other parts of the code or other pages that contain the memory tables. Thus:
  * ```JP $1292``` becomes ```JP PrintChar``` (click on "PrintChar" to jump to that section of code)
  * ```LD ($2082),A``` becomes ```LD (cursor),A``` (click on "cursor" to open the memory table in a separate tab)
  * ```OUT ($12),A``` becomes ```OUT (watchdog),A``` (click on "watchdog" to open the port table in a separate tab)

# Separate Buses and Bus Direction

Some processors, like the Z80, have a separate address/data buses for memory access and hardware access. The web generator must differentiate port address $12 (used with IN/OUT) from memory address $12 (used for everything else).

Further more, hardware registers often serve different purposes for reading and writing. Memory location "0008" on the Atari2600: you read it to get the value of the paddles but you write it to set the playfield color. We needto use a different symbol depending on whether the operation is a read or write.

The memory tables allow for ports and bus direction with "p" and "r" and "w":
```
|| 0008r  || paddles  || Read the value of the paddles  ||
|| 0008w  || pfColor  || Set the color of the playfield ||
|| 0012p  || watchdog || Watchdog register              ||
|| 0012   || numShips || Number of ships remaining      ||
|| 0015pw || sndCntr  || Sound control                  ||
```

# Defining the CPU

Opcodes are very CPU-dependent. The web generator must know what processor the disassembly is for in order to separate memory from ports and constants from addresses. You must define the CPU variable before the first line of code:

```
%%cpu = 6502
```

# Linking Code and Memory Tables

***


The markup processor will find sections of disassembly code. It looks for four hex digits and a colon like this:

```
# Startup and Interrupts

Reset: 
; Execution begins here on power-up and reset.
0000: 00              NOP                         ; This provides a slot ...
0001: 00              NOP                         ; ... to put in a JP for ...
0002: 00              NOP                         ; ... development
0003: C3 D4 18        JP      $18D4               ; Continue startup at 18D4
0006: 00 00      ; Padding before fixed ISR address
```

Lines that begin with a ";" are considered code. Lines that begin with "Label:" immediately before and after other lines of code are considered to be code (labels like "Reset:" above).

# Labels and Memory References

Disassembly lines are filled with "magic" number addresses. CALL and JUMP statements, for instance, may point to routines that have been given descriptive labels. Memory reads and writes contain the numeric address of a variable that may be defined in a memory block table.

The markup processor finds these code labels and memory defines. The processor changes the numbers to symbolic names in the resulting HTML. The symbolic names become links to the target symbol. This is great for the web reader! But the archeologist works with the text files filling out the markup bit by bit.

The ```NamesInCode``` tool reads the dissassembly and associated memory block tables. It places the numeric symbols within {...} in the comments. These comment symbols are for the human disassembler. The HTML generator ignores them.

As you flesh out the disassembly you will add/change code labels and memory definitions. Run the ```NamesInCode``` periodically as a disassembly progresses to update the symbols in the comments.

The parser needs to know what kind of CPU the disassembly is for. And it needs to know the various markup files that contain the memory block tables.

```
%%cpu = 6502
%%-ram  = Arcade/SpaceInvaders/RAMUse.mark   /Arcade/SpaceInvaders/RAMUse.html
%%-hard = Arcade/SpaceInvaders/Hardware.mark /Arcade/SpaceInvaders/Hardware.html
```

There can be multiple memory map files. For instance, there might be one that describes memory usage and one that describes hardware registers.

A variable-set that begins with "-" will load a standard markup file and parse any address tables within. These address definitions are then available to the disassembly that follows.

The token following the "-" gives a hint to the web generator as to how the links should be styled.
  * ```ram``` Color the links a green color
  * ```hard``` Color the links a teal color
  * any other name uses the ```ram``` styling

Specifically, the links are given the ```address_``` class preamble like ```address_ram``` or ```address_other```. This allows you to define your own types of memory maps in the CSS.

The first word after the equals is the name of the markup file to parse for information. The second word is the URL of the HTML file that results from the markup! That URL is the target for the links placed in the code. Yes, the tools COULD figure out the URL automatically from the site info JSON object. Maybe one day ...

The comments added by ```NamesInCode``` identify the memory map file that the names come from. Code labels have no pre-amble in the comments.

```
0014: 3E 80           LD      A,$80               ; Flag that tells objects ...
0016: 32 72 20        LD      ($2072),A           ; {-ram_vblankStatus} ... on the lower half of the screen to draw/move
0019: 21 C0 20        LD      HL,$20C0            ; Decrement ...
001C: 35              DEC     (HL)                ; ... the general countdown (used for pauses)
001D: CD CD 17        CALL    $17CD               ; {CheckHandleTilt} Check and handle TILT
0020: DB 01           IN      A,($01)             ; {-hard_INP1} Read coin switch
0022: 0F              RRCA                        ; Has a coin been deposited (bit 0)?
0023: DA 67 00        JP      C,$0067             ; Yes ... note that switch is closed and continue at 3F with A=1
0026: 3A EA 20        LD      A,($20EA)           ; {-ram_coinSwitch} Switch is now open. Was it ...
0029: A7              AND     A                   ; ... closed last time?
002A: CA 42 00        JP      Z,$0042             ; No ... skip registering the credit
```
# Direct Page

Many processors allow a short-form memory access to the lowest page in memory (00xx). Some processors, like the 6809, allow you to specify the upper byte of the direct page address in a special direct page register. This value can change over the course of a program, but it is usually fixed.

You can tell the web generator tool what the current value is with a variable set before the disassembly code that uses it. That way the web generator can find the correct memory address symbols.

```%%directPage = 0C00``` Accesses to the direct page go to 0Cxx.