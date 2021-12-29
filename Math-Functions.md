## These instruction are primarily used to manipulate registers
### AD*
Usage: AD\<Register> <Integer/Register> <br>
ADds the Integer or value of the Register given to the current Register, negative numbers are allowed

***
Used to add to registers, essentially does `* = * + Argument`
```
LDA 5
LDB 7
ADA B
# Current value of A is 12
ADA -2
# A is now 8
```

### SB*
Usage: SB\<Register> <Integer/Register><br>
SuBtracts the Integer or value of the Register given from the current Register, negative numbers can be the result

***
Used to subtract from registers, essentially does `* = * - Argument`
```
LDA 10
LDB 5
SBA B
# Current value of A is 5
SBA -3
# Current value of A is 8
```

### IN*
Usage: IN\<Register><br>
INcrements the Register given by 1

***
Literally just used to add 1 to a register, `AD* 1` does the exact same thing
```
LDA 1
INA
# Current value of A is 2
LDA -1
INA
# Current value of A is 0
```