Welcome to the 9cc wiki!

# Goal
- compile 9cc itself and my OS
# Policy
- keep 9cc simple and friendly
- ignore any other OS but mine.
- 
# TODO
- output
  - AST(lisp-like)
  - LLVM IR
- comment
  - `// ... \n`
  - `/* ... */`
- macros
  - `__FILE__`
  - `__LINE__`
  - `__func__`
- type
  - Number
  - Character
  - Boolean
  - Byte
  - Address
  - ((0-sized, variable-length) Array)
  - (Struct)
  - Procedure
  - Function(A->R)
- statement
  - if, else
  - switch
  - for
  - while
  - try, catch, finally
- optimization
  - constant folding
  - push, pop
# Memo
```assembly
:prologue
  push rbp
  mov  rbp, rsp
  sub  rsp, 16
:epilogue
  mov  rsp, rbp
  pop  rbp
  ret
```
| address | stack frames       | details |
|:-------:|:------------------:|:-------:|
| high    | ...                |         |
|         | ("this")           |         |
|         | (arguments)        |         |
|         | return address     |         |
|         | ("throws")         |         |
|         | base address       | RBP     |
|         | local variables    |         |
| low     | temporal variables | RSP     |

| executable file | contents |  
|:---------------:|:--------:|  
| header          | offset, entry |  
| data segment    | constant, address (of global and procedure) |  
| text segment    ||  
```c
int a = 3;
char b[] = "foobar";
int *c = &a;
char *d = b + 3;
```
```assembly
a:
  .long 3
b:
  .ascii "foobar\0"
c:
  .quad a
d:
  .quad b + 3
```
