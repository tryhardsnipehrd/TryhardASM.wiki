## These instructions are used to compare 2 registers together, except for IFT
### CP*
Usage: CP<Register> <Integer/Register>
ComPares an Integer or value from a Register to the Register specified, makes CHK flag 1 if it is equal, 0 otherwise

***
```
# Will loop A 0-100, although this is just one use
LBL Loop
INA
CPA 100
BNE Loop
```
### GT*
Usage: GT<register> <Integer/Register>
Checks if the given number or register is Greater Than the register in *
***
```
# Checks if the number given is under a certain amount, if not loops back
!input "Enter your number: "
LBL Guess
INP 0x01
LDA 0x01
GTA 100
BNE Guess
```