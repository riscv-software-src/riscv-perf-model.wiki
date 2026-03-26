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

# Why EDM Matters


Trace-driven simulation is fast and deterministic, but it cannot capture several important performance effects:

1. **Speculative Execution:** When a branch is mispredicted, the processor fetches and executes instructions from the wrong path. These instructions pollute the instruction cache and data cache before the misprediction is detected. Traces only contain the correct path, so this effect is invisible.

2. **Cache Pollution:** Wrong-path instructions bring data into the cache that wouldn't be there in a trace-driven simulation. This affects the hit/miss behavior of subsequent correct-path instructions.

3. **Dynamic Behavior:** Real programs have dynamic behavior based on runtime conditions, interrupts, and exceptions. Traces are static snapshots of one execution.

4. **Multi-core Effects:** In multi-core systems, threads interact through shared memory and caches. EDM can model these interactions more accurately.

EDM enables Olympia to model these real-world effects, providing more accurate performance predictions for out-of-order processors with speculative execution.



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

## Implementation Details:

In order to implement this backend agnostic architecture, the following files and classes have been defined:

- `EDMInterface.hpp` : This class will contain the contract. This is a pure virtual interface that defines the mandatory methods (_step_, _commit_, _flush_ ) that any functional backend must implement.
- `EDMTypes.hpp` : This contains the backend agnostic datastructures like _RegAccess_, _MemAccess_ and _InstructionInfo_ used to pass data from the backend to Olympia. This makes it such that when Olympia talks to the backend it would not know if the instruction is a `Event` ( for pegasus ) or an `InstrPac` (for whisper). We will translate these datatype into the `InstructionInfo` and then the `InstructionInfo` into `Inst` (olympia)

   > `Event` is the class that stores the instruction in pegasus across its pipeline, similarly, `InstrPac` is for Whisper and `Inst` is for Olympia

- `EDMInstGenerator` : This class extends Olympia's base `InstGenerator`. It would be defined inside the `core/InstGeneartor.hpp/.cpp` in Olympia, alongside the already existing `TraceInstGenerator` (for stf traces) and `JSONInstGenerator` ( for json ). 
  The `EDMInstGenerator` class would implement and override the three functions : `getNextInst`, `isDone` and `reset`.

- `EDMCheckpoint.hpp`: Defines the state-capture mechanism used to handle the functional model during branch mispredictions. Because Olympia operates with a speculative pipeline, it needs a way to "rewind" the functional model if a predicted path turns out to be incorrect.
- `PegasusEDMAdapter.cpp` / `WhisperEDMAdapter.cpp` : These classes implement the `EDMInterface` and translate backend-specific logic into the common format required by Olympia.

## Diagrams

Authored by [Komal Kumavat](https://github.com/kumavatkomal)

```mermaid
graph TB
    subgraph "Layer 1: Olympia Pipeline"
        F[Fetch]
        D[Decode]
        R[Rename]
        Dis[Dispatch]
        E[Execute]
        ROB[ROB]
    end
    
    subgraph "Layer 2: Instruction Generation"
        IG[InstGenerator]
        TIG[TraceInstGenerator]
        JIG[JSONInstGenerator]
        EIG[EDMInstGenerator]
    end
    
    subgraph "Layer 3: EDM Integration NEW"
        API[EDMInterface]
        PA[PegasusAdapter]
        WA[WhisperAdapter]
    end
    
    subgraph "Layer 4: Functional Models"
        PEG[Pegasus]
        WHI[Whisper]
    end
    
    F --> IG
    IG --> TIG
    IG --> JIG
    IG --> EIG
    EIG --> API
    API --> PA
    API --> WA
    PA --> PEG
    WA --> WHI
    
    style EIG fill:#2e7d32
    style API fill:#2e7d32
    style PA fill:#2e7d32
    style WA fill:#2e7d32
```

### Execution Flow

__Normal Execution__

```mermaid
sequenceDiagram
    participant F as Fetch
    participant E as EDMInstGenerator
    participant I as EDMInterface
    participant P as Pegasus
    
    F->>E: getNextInst()
    E->>I: step()
    I->>P: step(core, hart)
    P-->>I: EventAccessor
    I-->>E: EDMInstructionInfo
    
    alt Is Branch
        E->>E: saveCheckpoint_()
    end
    
    E->>E: buildInst_()
    E-->>F: InstPtr
```

__Speculative Execution__

```mermaid
sequenceDiagram
    participant F as Fetch
    participant E as EDMInstGenerator
    participant I as EDMInterface
    participant P as Pegasus
    participant BP as BranchPredictor
    
    F->>E: getNextInst()
    E->>I: step()
    I->>P: step()
    P-->>E: branch (next_pc=A, alt_pc=B)
    E->>E: saveCheckpoint_(correct=A)
    E-->>F: branch InstPtr
    
    F->>BP: predict()
    BP-->>F: taken → B
    
    F->>E: getNextInst()
    E->>I: stepWithOverridePc(B)
    I->>P: step(core, hart, B)
    P->>P: Execute at B (speculative)
    P-->>E: speculative inst
    E-->>F: InstPtr
    
    Note over F: Branch resolves - WRONG
    
    F->>E: reset(branch_inst)
    E->>I: flush(checkpoint)
    I->>P: flush(accessor)
    P->>P: Rewind to checkpoint
```
