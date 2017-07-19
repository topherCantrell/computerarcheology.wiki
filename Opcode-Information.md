| Field  | Meaning   |
| ------ | :--------- |
| bb     | One byte immediate constant |
| wmwl   | Two byte immediate constant |
| pp     | One byte direct-page or zero-page address |
| tmtl   | Two byte absolute memory address (m and l for the endianness) |
| rr     | One byte relative destination address (for flow) |
| smsl   | Two byte relative destination address (for flow) |
| zz     | One byte two-register specification |
| jj     | One byte signed offset (for data) |
| kmkl   | Two byte signed offset (for data) |
| ii     | One byte unsigned offset (for data) |

| yy     | Post form (6809) |
| xx     | System stack push register list (6809) |
| qq     | System stack pull register list (6809) |
| uu     | User stack push register list (6809) |
| vv     | User stack pull register list (6809) |


* a -- in 65C02
* d -- TSB in 65C02
