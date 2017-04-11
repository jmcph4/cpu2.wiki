# ISA #
---

## Instruction Format ##
    +--------+--------+--------+--------+
    |OOOOOOOO|DDDDDDDD|SSSSSSSS|VVVVVVVV|
    +--------+--------+--------+--------+
    |-8 bits-|-8 bits-|-8 bits-|-8 bits-|
    |--------------32 bits--------------|

O - opcode

D - destination

S - source

V - value

## Instruction Listing ##
If in doubt, check documentation or (even better) [the code](https://github.com/jmcph4/cpu2/blob/master/src/isa.h).

0. `NOP`
1. `MOV`
2. `LDL`
3. `ADD`
4. `SUB`
5. `MUL`
6. `DIV`
7. `MOD`
8. `JMP`
9. `JPZ`
10. `JPC`
11. `JPV`
12. `JPE`
13. `SND`
14. `RCV`
15. `RED`
16. `WRT`
17. `PSH`
18. `POP`
19. `LOR`
20. `AND`
21. `XOR`
22. `NOT`
23. `SWP`

## Instruction Descriptions ##
### `NOP` - No-Op ###
Performs a no-op. Guaranteed to consume one clock cycle.

### `MOV` - Move ###
Moves value of one register to another.

E.g. `mov r0, r1` moves contents of `r1` to `r0`

### `LDL` - Load Literal ###
Loads a literal value into the specified register.

e.g. after `ldl r0, 12` `r0` will contain the value 12.
