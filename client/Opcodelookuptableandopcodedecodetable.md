# Opcodelookuptable And opcodedecodetable

Shift+f12 'bytecode corrupted' go to the first xref and decompile it

```c
              do
              {
                v149 = *v148 & 0xFFFFFF00 | byte_77EAA60[(unsigned __int8)*v148]; // <- lookuptable
                *v148 = v149;
                v148 += (int)sub_265AB70(a1: byte_77EDFE0[(unsigned __int8)v149]); // <- decodetable
              }
              while ( (unsigned __int64)v148 < *(_QWORD *)(v126 + 136) + 4LL * *(int *)(v126 + 184) );
              v148 = *(unsigned int **)(v126 + 136);
            }
```
thats it




byte_77EAA60 is lookup so its 0x77EAA60
byte_77EDFE0 is decode so its 0X77EDFE0
