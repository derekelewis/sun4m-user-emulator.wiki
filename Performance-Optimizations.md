Performance optimizations performed to date include:

- Moving import out of `step()`
- Using `lru_cache` for decoding & `segment_for_addr()`
- Replacing `range()` with `<` to improve performance for reading/writing registers
- Inlining `_fetch_word()`

Optimizations that did not yield benefit:

- Profiled use of slots for `Window`, `ICC`, `CpuState`, `Instruction`, `CallInstruction`, `Format2Instruction`, `TrapInstruction`, `Format3Instruction`, and `Syscall` classes. Benefit was not significant -- only 2% speedup. 