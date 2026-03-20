# What EDM is

Execution-Driven Mode (EDM) for a performance model allows a performance model to execute a workload/application/binary directly on the performance simulator without the need for an intermediary format like a trace.  

The advantages include

1. Compile a workload, run directly on the performance model
1. No need to generate an intermediate format like [STF](https://github.com/sparcians/stf_spec) or JSON
1. Observe impacts of speculative execution (for out-of-order designs) like wrong-path instruction cache loads, data cache loads, etc
1. Observe impacts of interrupt/exception handling
1. Observe impacts of shared memory contentions in multithreaded/multicore simulations

The disadvantages include

1. Slower simulation time
1. The simulator must be _functionally_ correct 

# Adding EDM Support to Olympia

Initial discussion and issues related to this project:

- [Discussion 68](https://github.com/riscv-software-src/riscv-perf-model/discussions/68)
- [Issue 14](https://github.com/riscv-software-src/riscv-perf-model/issues/14)

Requirements are documented in [Issue 14](https://github.com/riscv-software-src/riscv-perf-model/issues/14#issuecomment-3494218433)

There are two parts to EDM support for EDM:

- The functional "driver" or functional model that executes instructions and provides an instruction stream
   - [Pegasus](https://github.com/sparcians/pegasus)
   - [Whisper](https://github.com/tenstorrent/whisper)
- The performance simulator that receives the dynamic stream of instructions and make decisions based on that stream
   - Olympia

The main requirement is to ensure Olympia is _extensible_ or _agnostic_ to the functional driver.
