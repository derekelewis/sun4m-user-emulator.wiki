Performance optimizations performed to date include:

- Moving import out of `step()` [#1](https://github.com/derekelewis/sun4m-user-emulator/pull/1)
- Using `lru_cache` for decoding & `segment_for_addr()` [#1](https://github.com/derekelewis/sun4m-user-emulator/pull/1)
- Replacing `range()` with `<` to improve performance for reading/writing registers [#1](https://github.com/derekelewis/sun4m-user-emulator/pull/1)
- Inlining `_fetch_word()` [#1](https://github.com/derekelewis/sun4m-user-emulator/pull/1)

Optimizations that did not yield benefit:

- Profiled use of slots for `Window`, `ICC`, `CpuState`, `Instruction`, `CallInstruction`, `Format2Instruction`, `TrapInstruction`, `Format3Instruction`, and `Syscall` classes. Benefit was not significant -- only 2% speedup. 