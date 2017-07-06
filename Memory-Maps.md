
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

The "General Vars" markup header can appear inside or outside of the ```{{{memory``` block. The parser only looks at table rows within the block.

A single ```{{{memory``` block can contain multiple tables. A single file can contain multiple ```{{{memory``` blocks.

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