# Blocks of Code Lines

Blocks of disassembled code appear in regular markup files. The markup processor automatically identifies blocks of code.
```
# Routines to manipulate the screen

PrintChar:                        
; This routine prints a character 

0014: 3E 80           LD      A,$80               ; Flag that tells objects ...
0016: 32 72 20        LD      ($2072),A           ; ... on the lower half 
0019: 21 C0 20        LD      HL,$20C0            ; Decrement ...
```
A line of markup is code if:
  * It begins with 4 hex digits and a colon like ```0014:```
  * The first non-space character is a semicolon like ```     ; This is a comment```
  * A line is blank and the next non-blank, non-label line is code
  * A line begins with a word and a colon like ```ClearScreen:``` and the next non-label, non-blank line is code

In the above example, the first line is regular markup (a heading). The lines that start with "00xx:" are code lines. The blank line above "0014" is grouped with the code because the line below it is a code line. The line comment and the label are code lines. The blank space above the label is grouped with the code as a code line.

# Comment Markup

You may use the standard link markup in your comments like:<br>
```; See [Info on galaga](http://galaga.com) for more```

You must not use ```{``` or ```}``` or ```@@``` anywhere in a code comment. These are reserved for the web generator and ```NamesInCode``` tool described below.

# Symbolic Addresses

Disassembly is littered with numeric constants. Many times these are counter values or offsets, but often they refer to memory locations:
  * Jump-destinations in the code: ```JP $1292```
  * Memory locations (RAM and ROM): ```LD ($2082),A```
  * Hardware port locations: ```OUT ($12),A```

Disassembly is about figuring out what these locations are. We place comments and labels in the code to identify routines. For instance, the address "1292" is given the symbolic name "PrintChar":
```
PrintChar:
1292: 35        INC   (HL)      ; Bump the cursor
1293: ...
```

We create separate markup pages with tables of "address=name" entries to describe memory locations. See the wiki page on [Memory Maps](https://github.com/topherCantrell/computerarcheology/wiki/Memory-Maps) for the syntax of memory maps.

As an example, a typical memory map table looks something like this:
```
{{{memory
||= Address  || Name      || Description                      ||
|| 2082      || cursor    || The next screen location to fill ||
|| 2083:20FF || inpBuffer || User input buffer                ||
}}}
```

This markup is regular table-markup but wrapped in a ```{{{memory``` block. Only tables wrapped in a memory block are parsed as memory maps. 

This tables says memory address 2082 is given the symbolic name "cursor". The sequence of bytes from 2083 through 20FF is a chunk of memory functioning as "inpBuffer".

# Substitution

The web generator can replace address constants with the symbolic name. And those names are HTML links to other parts of the code or other pages that contain the memory tables. Thus:
  * ```JP $1292``` becomes ```JP PrintChar``` (click on "PrintChar" to jump to that section of code)
  * ```LD ($2082),A``` becomes ```LD (cursor),A``` (click on "cursor" to open the memory table in a separate tab)
  * ```OUT ($12),A``` becomes ```OUT (watchdog),A``` (click on "watchdog" to open the port table in a separate tab)

# Defining the CPU

Whether a number is a constant or a memory address depends mostly on the opcodes for the target CPU. The web generator must know what processor the disassembly is for in order to separate constants from addresses and memory-addresses from port-addresses. You must define the CPU variable before the first line of disassembly code:

```
%%cpu = 6502
```

# Linking Code and Memory Tables

The web generator will look all through the current markup file for code labels and code addresses. It does not look in other markup files for code labels. It only links the current file to one or more memory map tables.

Memory maps are usually defined in separate files so the reader can open code and memory side by side. You specify the various map files with variable definitions:
```
%%-ram  = Arcade/SpaceInvaders/RAMUse.mark   /Arcade/SpaceInvaders/RAMUse.html
%%-hard = Arcade/SpaceInvaders/Hardware.mark /Arcade/SpaceInvaders/Hardware.html
```

A variable-set that begins with "-" will load a standard markup file and parse any address tables within. These address definitions are then available to the later disassembly code.

There can be multiple memory map files. For instance, there might be one that describes memory usage and one that describes hardware registers.

The token following the "-" gives a hint to the web generator as to how the links should be styled.
  * ```ram``` Color the links a green color
  * ```hard``` Color the links a teal color
  * any other name uses the ```ram``` styling

Specifically, the links are given the ```addr_``` class preamble like ```addr_ram``` or ```addr_other```. This allows you to define your own types of memory maps in the CSS.

The first word after the equals is the name of the markup file to parse for information. The second word is the URL of the HTML file that results from the markup! That URL is the target for the links placed in the code. Yes, the tools COULD figure out the URL automatically from the site info JSON object. Maybe one day ...

# The NamesInCode Tool

The web links between files are great for web viewing. But the archeologist works with the raw markup files. The ```NamesInCode``` tool tracks down the symbolic names and adds them to the comments in the raw code markup. This way the archeologist can see the symbols without modifying the numbers in the opcodes. 

As you flesh out the disassembly you will add/change code labels and memory definitions. Run the ```NamesInCode``` periodically as a disassembly progresses to update the symbols in the comments.

The ```NamesInCode``` tool places the numeric symbols within {...} in the comments. These comment symbols are for the human disassembler. The HTML generator ignores them.

Here is an example of the raw markup modified by ```NamesInCode```:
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

Identifiers with a leading "-" represent external memory tables. Identifiers with no preamble represent local code labels.

# Direct Page

Many processors allow a short-form memory access to the lowest page in memory (00xx). Some processors, like the 6809, allow you to specify the upper byte of the direct page address in a special direct page register. This value can change over the course of a program, but it is usually fixed.

You can tell the web generator tool what the current value is with a variable set before the disassembly code that uses it. That way the web generator can find the correct memory address symbols.

```%%directPage = 0C00``` Accesses to the direct page go to 0Cxx.

# Symbol Substitution Override

The web generator does its best to decide if each numeric constant is a memory reference or not. This is not always easy to do. Take ```$100,X``` for instance. We might be using X to walk an array of data in memory at $100. In this case, $100 should be replaced by a symbol. Or we might be using X to point to a screen location and we are writing data seven rows later. In this case, $100 is just an offset and has no memory symbol.

The web generator picks one way or another for a particular opcode. If it picks wrong then you can override (reverse) the choice by placing ```@@``` anywhere in the line's comment. 

For instance, the generator picks c

```
09D8: 8E 02 40        LDX    #$0240      ; This is a constant

09DA: 8E 02 40        LDX    #$0240      ; @@{inputBuffer} Pointer to the input buffer
```

Or with indexed opcodes:

```
082F: E7 C9 05 11     STB    $0511,U     ; Set the number of lives

0833: E7 C9 01 00     STB    $0100,U     ; @@{blockTable} Clear the blocked passage
```

Here the value ```$0100``` is replaced with a link to ```blockTable``` in the memory table. But ```$0511``` is treated as a constant. This is the default treatment of all indexed forms.

Again, the names in ```{...}``` are for the human reader. They are ignored by the web generator. They are updated by the ```NamesInCode``` tool.