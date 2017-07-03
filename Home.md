# Markup Syntax

Each page can have a unique logo that appears in the banner next to the site logo. Each page has a title that appears at the top of the page.

```
%%image = Arch.jpg
%%title = Computer Archeology
```

# Include

One markup file can include another.

```
%%include ../Hardware.mark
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

# Blocks of Disassembly Code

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
%%-1 = Arcade/SpaceInvaders/RAMUse.mark   /Arcade/SpaceInvaders/RAMUse.html
%%-2 = Arcade/SpaceInvaders/Hardware.mark /Arcade/SpaceInvaders/Hardware.html
```

There can be multiple memory map files. For instance, there might be one that describes memory usage and one that describes hardware registers.

The comments added by ```NamesInCode``` identify the memory map file that the names come from. Code labels have no pre-amble in the comments.

```
0014: 3E 80           LD      A,$80               ; Flag that tells objects ...
0016: 32 72 20        LD      ($2072),A           ; {-1_vblankStatus} ... on the lower half of the screen to draw/move
0019: 21 C0 20        LD      HL,$20C0            ; Decrement ...
001C: 35              DEC     (HL)                ; ... the general countdown (used for pauses)
001D: CD CD 17        CALL    $17CD               ; {CheckHandleTilt} Check and handle TILT
0020: DB 01           IN      A,($01)             ; {-2_INP1} Read coin switch
0022: 0F              RRCA                        ; Has a coin been deposited (bit 0)?
0023: DA 67 00        JP      C,$0067             ; Yes ... note that switch is closed and continue at 3F with A=1
0026: 3A EA 20        LD      A,($20EA)           ; {-1_coinSwitch} Switch is now open. Was it ...
0029: A7              AND     A                   ; ... closed last time?
002A: CA 42 00        JP      Z,$0042             ; No ... skip registering the credit
```

# Site Info JSON

In the root of the object:
  * ```content_root``` defines where the content files begin
  * ```deploy``` where to write the output
  * ```entries``` the root-level entries

Types of entries:
  * ```separator``` Create a dividing line in the tree
  * ```copy```    Copy the file from the content directory to the deploy directory
    * copy: name of file to copy
  * ```copyDir``` Copy the directory and files from the content to the deploy
    * copyDir: name of directory to copy
  * ```mark```    Process the markup and make an HTML file in the deploy
    * mark: name of the markup input file
    * out: name of the output HTML file
  * ```dir```     Create a directory in the deploy and process its entries (recursively)
    * dir: name of directory in the deployment
    * nav: name of the directory in the HTML (spaces are allowed)
    * entries: array of entries to process in the directory

```js
{
	
    "content_root" : "content/",
    "deploy_root"  : "deploy/",
	
    "entries": [
        {"mark": "index.mark",   "out": "index.html"},	     
        {"copy": "Arch.jpg"},	     		     
        {"copyDir": "js"},
        {"copyDir": "css"},
        {"copyDir": "img"},	
	     
        {"dir": "Arcade", "nav": "Arcade", "entries": [
            {"mark": "Arcade.mark", "out": "index.html"},
            {"copy": "Arcade.jpg"},	         	         
            {"dir": "SpaceInvaders", "nav": "Space Invaders", "entries": [
                {"mark": "SpaceInvaders.mark", "out": "index.html"},
                {"copy": "SpaceInvaders.jpg"}]
            }]
        }
    ]
}

```

