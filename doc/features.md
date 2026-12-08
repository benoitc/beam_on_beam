# Features

This page records what beam_on_beam can do today, what erlang_wasm needed
before the guest would boot, and what is still open. Read it before you spend
time on a part that is known not to work.

## What works

| what | state |
| --- | --- |
| Boot OTP 29.1.2 from Kettlecorn's `beam.wasm` (runtime 0.1.0) | works |
| Evaluate Erlang with `eval/1,2` and read stdout, stderr and the exit code | works |
| Files under the guest's private root | works |
| Run an Elixir script or an Erlang module from a file (`scripts/run.sh`, `run_file/1` in the shell) | works |
| Load a module compiled on the host (`run_beam/2,3`), or let the guest compile it (`run_module/1,2`) | works |
| Floats and 24-bit colour output (`examples/enki.*`) | works |
| Processes and message passing in the guest (`examples/triangle.*`) | works |
| Elixir 1.20.5 in the guest, started from Erlang with `application:ensure_all_started(elixir)` and `'Elixir.Code':eval_string/1` | works |
| stdin, the framed host protocol of Kettlecorn | not wired |
| Network (`wasi:sockets`), `beam-http.wasm` (`wasi:http`) | not tried |
| A guest kept running between calls (`beam_on_beam_vm`): boot once, then run files, modules and expressions in it | works |

## Measured

### erlang_wasm 0.21.0 and the heap floor

erlang_wasm 0.21.0 gives the guest's threads the heap floor of the process
that runs the guest. `beam_on_beam` sets that floor to 4,000,000 words
(`min_heap_size`). Three runs of each, alternated, each in a fresh node, on
the same Apple M4 Pro at a load average between 21 and 33. Medians, with the
range in brackets; the 0.18.1 column is the median of the table below:

| what | 0.18.1 | 0.21.0, no floor | 0.21.0, floor |
| --- | --- | --- | --- |
| cold `eval("halt().")`: boot, then stop | 62 s | 60 s (58 to 61) | 30 s (26 to 31) |
| `beam_on_beam_vm:start/0` | 63 s | 65 s (58 to 66) | 27 s (26 to 29) |
| `triangle.erl` in a booted guest | 3.8 s | 2.2 s (1.5 to 7.2) | 0.7 s (0.6 to 2.4) |
| `enki.erl` in a booted guest | 28 s | 72 s (37 to 75) | 20 s (16 to 22) |
| `triangle.ex`, the first Elixir job | 31 s | 45 s (42 to 46) | 12 s (12 to 13) |
| `triangle.ex` again | 1.5 s | 3.1 s (3.0 to 3.4) | 1.3 s (1.0 to 2.6) |
| `enki.ex` in a booted guest | 60 s | 179 s (139 to 182) | 53 s (50 to 54) |
| peak memory of the node | 6.4 GB | 0.2 GB | 0.6 GB (0.5 to 0.6) |

The threads no longer start with a copy of the guest, which is where the
gigabytes went. Without a floor they now start small and collect over and
over, so the jobs are slower than on 0.18.1. With the floor the boot takes
half the time and every job is faster, in a tenth of the memory. Everything
still runs interpreted.

### erlang_wasm 0.18.1 against the first lock

Three runs of each, alternated, each in a fresh node, on an Apple M4 Pro at a
load average between 9 and 28. The first lock is erlang_wasm at the merge of
pull request 139. Medians, with the range in brackets:

| what | first lock | 0.18.1 |
| --- | --- | --- |
| cold `eval("halt().")`: boot, then stop | 94 s (93 to 96) | 62 s (60 to 70) |
| `beam_on_beam_vm:start/0` | 75 s (72 to 88) | 63 s (55 to 78) |
| `triangle.erl` in a booted guest | 3.8 s (0.6 to 7.9) | 3.8 s (0.5 to 4.4) |
| `enki.erl` in a booted guest | 26 s (21 to 29) | 28 s (24 to 43) |
| `triangle.ex`, the first Elixir job | 31 s (27 to 33) | 31 s (22 to 34) |
| `triangle.ex` again | 1.6 s (0.8 to 1.8) | 1.5 s (1.3 to 3.0) |
| `enki.ex` in a booted guest | 108 s (52 to 112) | 60 s (56 to 100) |
| peak memory of the node | 5.8 GB (5.2 to 6.8) | 6.4 GB (4.9 to 6.6) |

The boot is about a third faster. The jobs in a booted guest are the same
within the noise of a loaded machine, except `enki.ex`, which varies too much
on both to tell. Both versions print the same bytes. Everything still runs
interpreted.

A boot and the five jobs run 1,563 of the main module's 11,146 functions.

### First runs

One run each, on erlang_wasm at the merge of pull request 139, on a laptop
at a load average between 20 and 50, so read them as orders of magnitude:

| what | time |
| --- | --- |
| decode and instantiate `beam.wasm` on erlang_wasm | about 6 s |
| boot and evaluate one expression on erlang_wasm | 89 s and 108 s |
| boot, start Elixir and evaluate one Elixir expression on erlang_wasm | 155 s |
| `examples/triangle.exs` | 172 s |
| `examples/triangle.erl`, compiled in the guest | 163 s |
| `triangle.beam`, compiled on the host with `erlc` | 80 s |
| `examples/enki.erl`, compiled in the guest | 535 s |
| `examples/enki.erl`, compiled on the host | 192 s |
| `examples/enki.exs`, compiled in the guest, while another guest ran beside it | 726 s |
| `examples/enki.ex`, compiled on the host | 359 s |
| `beam_on_beam_vm:start/0` | 64 to 75 s |
| `triangle.erl` in a booted guest | 0.6 to 4 s |
| `triangle.ex` in a booted guest: the first Elixir job, then the next | 19 s, 0.6 s |
| `enki.erl` in a booted guest | 40 s |
| `enki.ex` in a booted guest, before the example's colour codes were made cheaper | 90 and 105 s |
| the same boot on Wasmtime 50.0.1, compiled code cached | 0.11 s |

Wasmtime needs about 690 million units of fuel for that boot, which is close
to the number of WebAssembly instructions it runs.

## What erlang_wasm needed

The guest did not start on erlang_wasm 0.10.2. These changes are in
[pull request 139](https://github.com/benoitc/erlang_wasm/pull/139) of
erlang_wasm, released in 0.11.0, in the order the boot ran into them:

1. **`run` lifted without the async option.** wasi-libc lifts the async
   function `wasi:cli/run` as a plain function that blocks. The runner only
   called a 0.3 `run` in its async-lifted form.
2. **Context slots during `realloc`.** `context.get` and `context.set`
   trapped while a `realloc` ran. The specification lets them through, and
   wasi-libc reads the stack pointer there.
3. **Async imports lowered without the async option.** `open-at`, `stat` and
   others are called as blocking functions. The host bound every async import
   in its async form and read the arguments from the wrong place.
4. **A lift that lives in a core without memory.** wit-component wraps `run`
   in a small module of its own. The built-ins of the call read and wrote that
   module instead of the one that owns the memory.
5. **A thread calls through another core's table.** An explicit thread is a
   process, and it knew only its own core instance.
6. **Context slots are per thread.** They were per task, so every thread
   shared one stack pointer.
7. **A main thread that waits lets the others run.** `waitable-set.wait` on
   the implicit thread blocked the whole instance. A thread that only yields
   also kept a thread whose event had come from running.
8. **The cost of a host call from a thread.** Each call sent the whole
   instance to the owner process: 250 MB and 0.38 s a call. The owner now
   keeps the host functions and a thread sends a key.
9. **`realloc` runs with context slots of its own.** The specification runs
   it in a new thread whose slots are zero, then puts the caller's back.
   wasi-libc's `cabi_realloc` leaves the stack pointer at zero.

## Open

- **Speed.** The guest runs in erlang_wasm's interpreter. The compiled tier
  never starts on its own: it asks for a compile when an outer call returns,
  and this guest is one call that never returns. A unit file built ahead of
  time and preloaded would run it compiled from the first instruction, as
  unkernel_beam does for its kernel. Since erlang_wasm 0.21.0 the runner
  passes the tier's options (`profile`, `compile_quality`, `compile_after`)
  to the guest's modules, and `wasm_jit:executed_functions/1` gives the
  functions the guest ran, threads included. One thing still stands in the
  way:
  - The emulator's main loop, `process_main`, nests 514 blocks deep and
    erlang_wasm compiles at most 512, so it is left out of any unit. It is
    where the guest spends its time: a ladder of about 511 blocks ending in
    a `br_table` of 977 labels, entered for every BEAM instruction, which
    the interpreter walks block by block.

  Measured on erlang_wasm 0.22.0 with that limit raised to 1024 in a local
  copy, for one `run_beam` of `triangle.erl` in a fresh node (the 1,501
  functions it ran, medians of three runs alternated, load average 5 to 10):

  | what | `run_beam` | preload | unit build | unit |
  | --- | --- | --- | --- | --- |
  | interpreted | 34.6 s | | | |
  | unit, default memory | 8.6 s | 2.8 s | 9.9 min, 7.4 GB | 33 MB |
  | unit, `memory => native` | 7.7 s | 0.6 s | 1.9 min, 6.6 GB | 11 MB |

  The output is the same in every run. Without `process_main`, on 0.21.0,
  the unit gave about 0.6 of the interpreted time. Its memory can grow, so
  compiled code reaches it through a cache of pages, not directly; only a
  rebuilt `beam.wasm` can change that.
- **Memory.** A node running one guest peaks at about 0.6 GB with the heap
  floor, against about 6 GB on erlang_wasm 0.18.1. See
  [Measured](#measured).
- **Where the time goes.** A sample of the guest's scheduler thread during
  boot: about 90% in erlang_wasm's interpreter, about 10% waiting for the
  owner process to answer a host call. A quarter of the samples are in
  `lists:nth` and `lists:nthtail` under the interpreter's branch handling:
  the BEAM's main loop is one very large `switch`.
- **A compiled guest.** Compiling the program on the host removes the guest's
  compile time, not the boot: most of every call is OTP starting. The real
  gain is a unit file for `beam.wasm`, above.
- **Snapshots.** A booted guest cannot be saved and restored, so every
  `beam_on_beam` call boots again and `beam_on_beam_vm` is the only way to
  pay the boot once. See [Snapshots](#snapshots).
- **The long-lived guest talks through files.** The host and the guest poll
  one shared directory, because the guest's stdin is not a stream yet. A
  host that is killed leaves its scratch directories behind.
- **The network.** See the table above.

## Snapshots

A snapshot would boot OTP once, save the guest, and start every later call
from the saved guest in place of a boot. It cannot be done today, with
erlang_wasm's snapshots or the way unkernel_beam takes its own.

- **erlang_wasm's snapshots** capture an instance that is idle between two
  calls: a reactor. `beam.wasm` is a command. Its one `run` call lasts as
  long as the guest, so the instance is always busy, and its threads are
  always live. erlang_wasm refuses both (`busy`, `threads_live`).
- **unkernel_beam's snapshots** do not use that API. The kernel cooperates: it
  parks every task where all its state is in linear memory, the host copies
  the memory, and a restore enters the kernel again through an export made
  for it (`kw_resume`). `beam.wasm` has neither the park nor the export.
  Each of its threads has a WebAssembly call stack that lives in an Erlang
  process, and a process cannot be saved.

What it would take, each a large piece of work:

- A guest that can be resumed: OTP patches in Kettlecorn that bring every
  scheduler and helper thread to a point where its state is in memory, and
  an export that starts them again from there.
- A guest whose stacks are in memory, for example a `beam.wasm` transformed
  with Binaryen's Asyncify, which costs speed on every call.
- An erlang_wasm that can save a thread stopped in a host call. Compiled code
  runs on the Erlang process's own stack, so this would hold only for
  interpreted code.
