# Welcome to the directRegister Wiki
## Why to use directRegister?
DirectRegister is a lightweight libary. It's only purpose is, to make writing efficent code easier.

`EIFR & 1;` becomes `directRegister::INT0::readFlag();`

```mermaid
mindmap
  root(directRegister)
    External Interrupts
      INT0
        ["enableInterrupt()"]
        ["disableInterrupt()"]
        ["setupInterrupt()"]
        ["readFlag()"]
        ["writeFlag()"]
      INT1
        ["enableInterrupt()"]
        ["disableInterrupt()"]
        ["setupInterrupt()"]
        ["readFlag()"]
        ["writeFlag()"]

```
