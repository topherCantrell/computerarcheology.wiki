# Markup Syntax

Each page can have a unique logo that appears in the banner next to the site logo. Each page has a title that appears at the top of the page.

```
%%image = Arch.jpg
%%title = Computer Archeology
```

# Headings

Headings are specified in familiar github markdown format. Headings are automatically added to the page's navigation tree.

```
# Level one
## Level two
## More
# Back to level one
```
# Bullets

```
* Item
* Item
* Item
```

# Links

```
[some text](url)
[url]
```

# Tables

```
|= Header A | Header B |
| Item      | Item     |
| Item      | Item     |
```

# Blocks

A line that begins with ```{{{``` marks the beginning of a block of lines. The block ends with a line that contains only ```}}}```.

Types of blocks:
*  ```{{{``` A &lt;pre> formatted area (no &lt;p> elements are added)
*  ```{{{HTML``` A block of pure HTML that is not processed at all
*  ```{{{PlayMe``` A block of lines given the "playMe" styling class
*  ```{{{Memory``` A block of lines that contain tables of memory mappings (more on this below)

# Memory Blocks

Memory blocks give human readable names to addresses in memory. These are defined in the form of tables with three columns:
*  Address - the memory address (or range of addresses)
*  Name - the simple one-word name given to the address
*  Description - a full description of the address

Memory blocks are used by code disassembly. The processed disassembly will use the names from the memory block files. The disassembly will contain HTML links to the memory block files.

The values in the address column:
*  ```2000``` A single byte
*  ```2000:21FF``` A range of bytes from start to finish (inclusive)
*  ```2000r``` The name/description to use when the address is read
*  ```2000w``` The name/description to use when the address is written

Some hardware registers have different functions for read and write. Thus the "r" and "w" qualifiers to the address.

```
{{{memory

# General Vars

||= Address  || Name                  || Description    ||
||2000||waitOnDraw||Cleared by alien-draw and set by next-alien. ||
||2001|| || ||
||2002||alienIsExploding||Not-0 if an alien is exploding, 0 if not exploding||
||2003||expAlienTimer||Time (ISR ticks) left in alien-explosion||
||2004||alienRow||Row number of current alien (cursor)||
}}}
```

A single memory block can contain multiple tables. A single file can contain multiple memory blocks.

# Disassembly Code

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

Lines that begin with a ";" are considered code. Lines that begin with "Label:" immediately before and after other lines of code are considered to be labels in the disassembly (like "Reset:" above).