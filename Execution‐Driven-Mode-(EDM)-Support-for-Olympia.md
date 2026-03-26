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


# Nature of the Implementation : Execute At Fetch

The edm support follows an __Execute at Fetch__ paradigm. In this model, the functional backend (pegasus or whisper) acts as an oracle. When Olympia fetches an instruction, the functional model executes it immediately through its internal pipeline and determine the outcome, such as the register values, memory updates and the next program counter.

However, this execution is non-binding:

- __Deferred Update of State:__ The functional model processes the instructions but it does not commit it and make it permanent to its state at the time of fetch (from Olympia). Meaning when Olympia fetches, the functional model executes it determines everything related to it but does not commit the instruction.
- __Pending Events:__ Instructions are held in a pending state until the Olympia's Reorder Buffer does not explicitly commits them. 
- __Explicit Commitment:__ The events are committed inside both olympia and the functional model only when olympia commits it inside its own pipeline and instructs the backend to also commit it. 
- __Speculative Nature:__ This separation between the executor and the one directing the execution allows us to steer the functional model down towards speculative "wrong paths". If a mispredictions occurs; Olympia can trigger a  `flush` to revert the functional model to a specific checkpoint and resume from the correct path. This allows for a more real world cycle prediction for Olympia.