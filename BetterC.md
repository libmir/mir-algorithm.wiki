BetterC rules for Mir
=====================

1. No DRuntime linking dependencies
 a) No GC
 b) No classes
 c. No core.thread, low level mir-thread should be created instead
 d. No core.math / std.math, mir-math can be used instead.
 c. No core.cpuid, `mir-cpuid` can be used instead.
 d. No module constructors, destructors. `extern(C)` functions can be used instead.
 e. No `shared`, `__gshared` can be used instead.
 f. No std.algorithm, std.range and many other Phobos modules. `mir-*` libraries can be used instead.
 g. No std.experimental.allocator, we need to fork it!
 h. No one line array operations, `mir.ndslice.algorithm` can be used instead.
2. There are two kinds of betterC libraries
 a. Precompiled betterC library with `extern(C)` ABI and optionally D ABI. Good practice is to add C headers. Example: https://github.com/tamediadigital/hll-d.
 b. Generic betterC library that can be used to write precompiled betterC libraries. Example `mir-algorithm`.