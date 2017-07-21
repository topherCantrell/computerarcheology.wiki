# The Mnemonic Field

TODO lots of examples

# The Code Field

| Field  | Meaning   |
| ------ | :--------- |
| bb     | One byte immediate constant |
| wmwl   | Two byte immediate constant (m and l for the endianness) |
| pp     | One byte direct-page or zero-page address |
| tmtl   | Two byte absolute memory address |
| rr     | One byte relative destination address (for flow) |
| smsl   | Two byte relative destination address (for flow) |
| ii     | One byte signed offset (for data) |
| kmkl   | Two byte signed offset (for data) |
| oo     | One byte port address |
| zz     | One byte two-register specification (6809 large number of opcodes if enumerated) |
| yy     | Post form (6809) |
| xx     | System stack push register list (6809) |
| qq     | System stack pull register list (6809) |
| uu     | User stack push register list (6809) |
| vv     | User stack pull register list (6809) |

# The Bus Field

Combinations of 'p', 'r', and 'w':  
  * ```r``` The access is a read operation from main memory
  * ```w``` The access is a write operation to main memory
  * ```rw``` The access reads and writes main memory (like an increment)
  * ```pr``` The access is an I/O port read (Z80)
  * ```pw``` The access is a port write (Z80)
  * ```prw``` The access reads and writes a port (Z80)
  * The empty string means the operand does not access non-program memory
