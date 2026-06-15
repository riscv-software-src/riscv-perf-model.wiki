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

# Building with EDM Support

EDM support can be build using the following CMake flag and is off by default : 

```bash
cmake -DEDM_ENABLED=ON -DDEFAULT_BACKEND=pegasus -DSPARTA_SEARCH_DIR=/usr/local ..
```

`DEFAULT_BACKEND` accepts `pegasus`, `whisper` or `all`. When `EDM_ENABLED=ON` the preprocessor symbol `EDM_ENABLED` is defined throughout the build, and the `edm` static library is build and linked into `instgen`. 

Pegasus is fetched automatically via `FetchContent` at the pinned tag specified in the _CMakeLists.txt_ at : `core/edm/CMakeLists.txt`

# Runtime Configuration

In your arch file (e.g. `arches/small_core.yaml`), set:

```yaml
top.cpu.core0:
    fetch.params.backend: "pegasus"
    fetch.params.backend_config_file: "config/pegasus.yaml"
```

The backend config file (e.g. `config/pegasus.yaml`) is backend specific: 

```yaml
ilimit: 10000
params : {top.core0.params.isa: "rv64imafdcbv_zicsr_zifencei_zbkx"}
pegasus_loggers: []
db_file: "pegasus-cosim-work.db"
snapshot_threshold: 1000
```

The workload, (elf file) is detected automatically via file extension (.elf) - no other flag is needed:

```bash
./olympia --workload coremark.elf
```
 

# Implementation Details:

In order to implement this backend agnostic architecture, the following files and classes have been defined:

- `EDMInterface.hpp` : This class will contain the contract. This is a pure virtual interface that defines the mandatory methods (_step_, _commit_, _flush_ ) that any functional backend must implement.
- `EDMTypes.hpp` : This contains the backend agnostic datastructures like _RegAccess_, _MemAccess_ and _InstructionInfo_ used to pass data from the backend to Olympia. This makes it such that when Olympia talks to the backend it would not know if the instruction is a `Event` ( for pegasus ) or an `InstrPac` (for whisper). We will translate these datatype into the `InstructionInfo` and then the `InstructionInfo` into `Inst` (olympia)

   > `Event` is the class that stores the instruction in pegasus across its pipeline, similarly, `InstrPac` is for Whisper and `Inst` is for Olympia

- `EDMInstGenerator` : This class extends Olympia's base `InstGenerator`. It would be defined inside the `core/InstGeneartor.hpp/.cpp` in Olympia, alongside the already existing `TraceInstGenerator` (for stf traces) and `JSONInstGenerator` ( for json ). 
  The `EDMInstGenerator` class would implement and override the three functions : `getNextInst`, `isDone` and `reset`.

- `EDMCheckpoint.hpp`: Defines the state-capture mechanism used to handle the functional model during branch mispredictions. Because Olympia operates with a speculative pipeline, it needs a way to "rewind" the functional model if a predicted path turns out to be incorrect.
- `PegasusEDMAdapter.cpp` / `WhisperEDMAdapter.cpp` : These classes implement the `EDMInterface` and translate backend-specific logic into the common format required by Olympia.

# Diagrams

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

## Execution Flow

### Normal Execution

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

### Speculative Execution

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

## High-Level Execution Flow

This flow chart shows the complete execution cycle from Olympia's perspective, illustrating when functional models and branch predictors are invoked:

```mermaid
flowchart LR
    Start([Start]) --> Fetch[Fetch:<br/>getNextInst]
    
    Fetch --> FuncExec[Functional Model<br/>Executes Instruction]
    FuncExec --> CheckBranch{Branch?}
    
    CheckBranch -->|Yes| SaveCP[Save Checkpoint<br/>ISS UID + PC]
    CheckBranch -->|No| BuildInst[Build Inst]
    
    SaveCP --> BranchPred[Branch<br/>Predictor]
    BranchPred -->|Sequential| BuildInst
    BranchPred -->|Taken| OverridePC[Override PC]
    OverridePC --> BuildInst
    
    BuildInst --> Pipeline[Pipeline:<br/>Decode→Rename<br/>→Dispatch→Execute]
    
    Pipeline --> ROB{ROB<br/>Commit?}
    
    ROB -->|Branch<br/>Mispredicted| Flush[Flush<br/>Pipeline]
    ROB -->|Correct| Commit[Commit to<br/>Func Model]
    
    Flush --> Rewind[Rewind Func Model<br/>to Checkpoint]
    Rewind --> Fetch
    
    Commit --> Prune[Prune Old<br/>Checkpoints]
    Prune --> Done{Done?}
    
    Done -->|No| Fetch
    Done -->|Yes| End([End])
    
    style SaveCP fill:#ffeb3b
    style BranchPred fill:#9c27b0,color:#fff
    style Flush fill:#f44336,color:#fff
    style Commit fill:#4caf50,color:#fff
    style FuncExec fill:#2196f3,color:#fff
```

# API and Data structure design:

These are some initial design of how the different files, data structures being used and the api design would look like. They can change during implementation depending upon the requirements.

### EDMTypes.hpp

```cpp
namespace olympia::edm
{
    using Addr   = uint64_t;
    using Opcode = uint32_t;

    // Register and memory access records.
    // this will be used by the  buildInst_()

    struct RegAccess
    {
        uint32_t             reg_id   = 0;
        std::string          reg_name;
        std::vector<uint8_t> value;
        std::vector<uint8_t> prev_value;
    };

    struct MemAccess
    {
        Addr                 paddr    = 0;
        Addr                 vaddr    = 0;
        size_t               size     = 0;
        std::vector<uint8_t> value;
        std::vector<uint8_t> prev_value; 
        bool                 is_write = false;
    };

    // InstructionInfo - mapping 
    // This is just there to show how this integrated with pegasus
    // Returned by EDMInterface::step() and ::stepWithOverridePc().
    // EventAccessor. Consumed by EDMInstGenerator::buildInst_() to create
    // the Instr that will be used via Olympia
    //
    // Mapping the different functions / variables to the pegasus code 
    //   pc            <- Event::getPc()
    //   next_pc       <- Event::getNextPc()
    //   alt_next_pc   <- Event::getAltNextPc()  (set only if branch)
    //   opcode        <- Event::getOpcode()
    //   opcode_size   <- Event::getOpcodeSize()
    //   disasm        <- Event::getDisassemblyStr()
    //   is_branch     <- Event::isChangeOfFlowEvent() || alt_next_pc valid
    //   is_taken      <- Event::isChangeOfFlowEvent()
    //   ends_sim      <- Event::isLastEvent()
    //   is_wrong_path <- set by EDMInstGenerator when steering overrides // this is done via olympia - that is the decision maker here so that is my thought 
    //   iss_uid       <- EventAccessor::getEuid() inside pegasus everytime an instruction is executed an  Event object is created and that event is assigned an id that increases => this number is a sequence number.

    // When in the future we will do emd_->flush() = we will need the uuid to clear either all before that event or including that event
    //   reg_reads     <- Event::getRegisterReads()
    //   reg_writes    <- Event::getRegisterWrites()
    //   mem_reads     <- Event::getMemoryReads()
    //   mem_writes    <- Event::getMemoryWrites()

    struct InstructionInfo
    {
        Addr        pc          = 0;
        Addr        next_pc      = 0;
        std::optional<Addr> alt_next_pc;

        Opcode      opcode       = 0;
        uint32_t    opcode_size  = 4; 
        std::string disasm;

        bool        is_branch       = false;
        bool        is_taken        = false;
        bool        is_store        = false;
        bool        is_load         = false;
        bool        ends_simulation = false;
        bool        is_wrong_path   = false;

        uint64_t    iss_uid = std::numeric_limits<uint64_t>::max();
        
		// For tracking the different register read and writes like CSR, Floating and integer  
        std::vector<RegAccess> reg_reads;
        std::vector<RegAccess> reg_writes;
        
        // For tracking the load/store read and write
        std::vector<MemAccess> mem_reads;
        std::vector<MemAccess> mem_writes;
    };
    
    // This is something used to direct the speculative flow in Olympia
    // check the yaml file at the end.
    struct SteeringDecision
    {
        enum class Action {
            STEP_NORMAL,         // call edm_->step()
            STEP_WITH_OVERRIDE,  // call edm_->stepWithOverridePc(override_pc)
        };

        Action              action       = Action::STEP_NORMAL;
        std::optional<Addr> override_pc; // set when STEP_WITH_OVERRIDE
        bool                is_wrong_path = false;
    };

} 
```

### EDMCheckpoint.hpp


```cpp
namespace olympia::edm
{
    // EDMCheckpoint
    //
    //
    // Stored in EDMInstGenerator::checkpoint_queue_ (std::deque,
    // front = oldest).
    //
    // Used by EDMInstGenerator::reset() to:
    //   1. Find the right checkpoint by olympia_inst_uid
    //   2. Call EDMInterface::flush(*this) → PegasusEDMAdapter looks
    //      up the stored EventAccessor by iss_uid and calls
    //      cosim_->flush(accessor, flush_younger_only=true)
    //
    // Puned from the front of the queue by pruneCheckpoints_() after
    // commitInstruction() confirms the branch has retired.
    //
    //    small notes:
    //   olympia_inst_uid  — matches Inst::getUniqueID() at branch fetch
    //   iss_uid           — matches Event::getEuid() at branch fetch.
    //                       PegasusEDMAdapter::pending_branch_events_
    //                       maps this to the live EventAccessor, we need to assign this via Olympia to whisper ( being from 1, 0 is reserved )
    //   branch_pc         — PC of the branch instruction itself
    //   correct_path_pc   — what next_pc the ISS reported (correct path)
    //   current_path_pc   — what we actually fetched next.
    //                       == correct_path_pc in normal mode.
    //                       == alt_next_pc in wrong-path injection mode.
    //   is_wrong_path_injection — true if steering forced this branch
    //                             down the wrong path deliberately.

    struct EDMCheckpoint
    {
	CoreId core_id                   = 0;
	HartId hart_id                   = 0;
        uint64_t olympia_inst_uid        = 0;
        uint64_t iss_uid       = std::numeric_limits<uint64_t>::max();
        Addr     branch_pc               = 0;
        Addr     correct_path_pc         = 0;
        Addr     current_path_pc        = 0;
        bool     is_wrong_path_injection = false;
    };

} 
```

### EDMInterface : 

```cpp
namespace olympia::edm
{
    // EDMInterface
    //
    // Pure virtual interface between EDMInstGenerator and any ISS
    // backend (PegasusEDMAdapter, WhisperEDMAdapter, MockEDMBackend).
    //
    // Pegasus implementation is in PegasusEDMAdapter.
    //
    // Method → Pegasus mapping:
    //
    //  isFinished()
    //      → cosim_->isSimulationFinished(CORE_ID, HART_ID)
    //        reads PegasusState::SimState::sim_stopped
    //
    //  peekNextPc()
    //      → cosim_->getPc(CORE_ID, HART_ID)
    //        reads PegasusState::getPc() — zero side effects
    //        called by EDMInstGenerator::preStepCheck_() BEFORE step()
    //
    //  step()
    //      → cosim_->step(CORE_ID, HART_ID)
    //        runs ActionGroup execution loop in PegasusCoSim::step()
    //        returns EventAccessor → translated to InstructionInfo
    //        by eventToInfo_() inside the adapter
    //
    //  stepWithOverridePc(CORE_ID, HART_ID, override_pc)
    //      → cosim_->step(CORE_ID, HART_ID, override_pc)
    //        which calls setPc() then step()
    //
    //  commitInstruction(iss_uid)
    //      → adapter looks up EventAccessor in pending_branch_events_
    //        calls cosim_->commit(accessor)
    //        → evt_pipeline->commitUpTo(euid) in PegasusCoSim
    //
    //  flush(checkpoint)
    //      → adapter looks up EventAccessor by checkpoint.iss_uid
    //        calls cosim_->flush(accessor, flush_younger_only=true)
    //        → evt_pipeline->flush(euid, true, observer, state)

    class EDMInterface
    {
      public:
        virtual ~EDMInterface() = default;

        // Returns true when ISS signals simulation complete.
        // Called by EDMInstGenerator::isDone().
        virtual bool isFinished(CoreId core_id, HartId hart_id) const = 0;

        // Read current ISS PC with zero side effects.
        // Called by EDMInstGenerator::preStepCheck_() every fetch cycle
        // before any step() call.
        // This is for determining whether we need to do speculative 
        // execution or some other check to be run
        virtual Addr peekNextPc(CoreId core_id, HartId hart_id) const = 0;

        // Functionally execute the instruction at current ISS PC.
        // Called by EDMInstGenerator::getNextInst() when
        // SteeringDecision::STEP_NORMAL.
        virtual InstructionInfo step(CoreId core_id, HartId hart_id) = 0;

        // Functionally execute at an explicit override PC.
        // Called by EDMInstGenerator::getNextInst() when
        // SteeringDecision::STEP_WITH_OVERRIDE.
        // override_pc comes from EDMCheckpoint::current_path_pc
        // (i.e. alt_next_pc from a prior branch InstructionInfo).
        virtual InstructionInfo stepWithOverridePc(CoreId core_id, HartId hart_id ,Addr override_pc) = 0;

        // Notify ISS that instruction has retired from Olympia ROB.
        // Called by EDMInstGenerator::onRetire().
        // Must be called in program order (oldest first).
        virtual void commitInstruction(CoreId core_id , HartId hart_id , uint64_t iss_uid) = 0;

        // Commit memory write(s) of a retired store.
        virtual void commitStoreWrite(CoreId core_id , HartId hart_id, uint64_t iss_uid) = 0;

        // Drop memory write(s) of a squashed store.
        virtual void dropStoreWrite(CoreId core_id , HartId hart_id , uint64_t iss_uid) = 0;

        // Revert ISS state to the branch checkpoint, flushing all
        // younger uncommitted events.
        // Called by EDMInstGenerator::reset().
        // After this call, next peekNextPc() returns
        // checkpoint.correct_path_pc.
        virtual void flush(CoreId core_id, HartId hart_id, const EDMCheckpoint & checkpoint) = 0; 
    };
}
```

### Adapter

```cpp
namespace olympia::edm
{
    // PegasusEDMAdapter
    //
    //   implements the  EDMInterface using PegasusCoSim as the ISS.
    // Constructed by createEDMBackend("pegasus", workload, params).
    //
    // Owns cosim_ (PegasusCoSim).
    // The ELF binary is loaded inside the PegasusCoSim constructor:
    //   PegasusCoSim(ilimit, workload, params, db_file, snapshot)
    //   → processParameter("top.extension.sim.workloads", workload)
    //   By the time the constructor returns, the binary is loaded and
    //   the ISS PC is at the ELF entry point.
    //
    // Key design point — EventAccessor storage:
    //   cosim_->flush() requires an EventAccessor object, not just a
    //   UID. So this adapter maintains:
    //     pending_branch_events_: iss_uid → EventAccessor
    //   populated in step() / stepWithOverridePc() for every branch
    //   instruction. Entries removed in commitInstruction() and flush().
    //
    // Method → PegasusCoSim mapping:
    //
    //  isFinished()
    //      cosim_->isSimulationFinished(CORE_ID, HART_ID)
    //      reads PegasusState::SimState::sim_stopped
    //
    //  peekNextPc()
    //      cosim_->getPc(CORE_ID, HART_ID)
    //      reads PegasusState::getPc() directly — no execution
    //
    //  step()
    //      cosim_->step(CORE_ID, HART_ID)
    //      runs ActionGroup loop: fetch→translate→decode→execute
    //      returns EventAccessor wrapping completed Event
    //      → eventToInfo_(accessor) translates to InstructionInfo
    //      if branch: stores accessor in pending_branch_events_[iss_uid]
    //
    //  stepWithOverridePc(override_pc)
    //      cosim_->step(CORE_ID, HART_ID, override_pc)
    //      internally: setPc(override_pc) then step()
    //      → same eventToInfo_ path as step()
    //
    //  commitInstruction(iss_uid)
    //      look up accessor = pending_branch_events_[iss_uid]
    //      cosim_->commit(accessor)
    //      → evt_pipeline->commitUpTo(euid)
    //      erase from pending_branch_events_
    //
    //  flush(checkpoint)
    //      look up accessor = pending_branch_events_[checkpoint.iss_uid]
    //      cosim_->flush(accessor, flush_younger_only=true)
    //      → evt_pipeline->flush(euid, true, observer, state)
    //      erase all pending_branch_events_ entries with uid >= checkpoint
    //
    //  commitStoreWrite / dropStoreWrite

    class PegasusEDMAdapter : public EDMInterface
    {
      public:
        // workload   — path to ELF binary (passed to PegasusCoSim)
        // ilimit     — instruction count limit (UINT64_MAX = unlimited)
        // params     — extra Pegasus sim params (processParameter calls)
        // db_file    — SimDB output path ("" = no db)
        // snapshot   — CherryPick checkpointer snapshot threshold
        PegasusEDMAdapter(
            const std::string & workload,
            uint64_t ilimit = std::numeric_limits<uint64_t>::max(),
            const std::map<std::string, std::string> & params = {},
            const std::string & db_file = "",
            size_t snapshot_threshold = 1000);


        bool isFinished() const override;
        Addr peekNextPc() const override;

        // Calls cosim_->step(CORE_ID, HART_ID).
        // Translates EventAccessor → InstructionInfo via eventToInfo_.
        // If result is branch, stores EventAccessor in
        // pending_branch_events_[info.iss_uid].
        InstructionInfo step(CoreId core_id, HartId hart_id) override;

        // Calls cosim_->step(CORE_ID, HART_ID, override_pc).
        // Same post-processing as step().
        InstructionInfo stepWithOverridePc(CoreId core_id, HartId hart_id, Addr override_pc) override;

        // Calls cosim_->commit(accessor).
        // Looks up accessor from pending_branch_events_[iss_uid].
        // Removes entry after commit.
        void commitInstruction(CoreId core_id, HartId hart_id uint64_t iss_uid) override;

        void commitStoreWrite(CoreId core_id, HartId hart_id , uint64_t iss_uid) override;
        void dropStoreWrite(CoreId core_id, HartId hartId, uint64_t iss_uid) override;

        // Calls cosim_->flush(accessor, flush_younger_only=true).
        // Looks up accessor from pending_branch_events_[checkpoint.iss_uid].
        // Clears all pending_branch_events_ entries younger than
        // checkpoint.iss_uid.
        void flush(CoreId, core_id, HartId hart_id, const EDMCheckpoint & checkpoint) override;

        // Calls cosim_->getPc(CORE_ID, HART_ID) then setPc.
        void setPc(CoreId core_id, HartId hart_id, Addr pc) override;

      private:
        InstructionInfo eventToInfo_(
            const pegasus::cosim::EventAccessor & accessor);
            
        // These functions translates the registers from Pegasus to something
        // compatible with Olympia
         static std::vector<RegAccess> convertRegAccesses_(
            const std::vector<pegasus::cosim::Event::RegReadAccess> & src);
        static std::vector<RegAccess> convertRegAccesses_(
            const std::vector<pegasus::cosim::Event::RegWriteAccess> & src);
        static std::vector<MemAccess> convertMemAccesses_(
            const std::vector<pegasus::cosim::Event::MemReadAccess> & src);
        static std::vector<MemAccess> convertMemAccesses_(
            const std::vector<pegasus::cosim::Event::MemWriteAccess> & src);
        

        std::unique_ptr<pegasus::cosim::PegasusCoSim> cosim_;

        // Maps iss_uid (Event::getEuid()) → EventAccessor for every
        // branch instruction currently in flight (fetched but not yet
        // committed or flushed).
        // Entries added in step() when info.is_branch == true.
        // Entries removed in commitInstruction() and flush().
        // flush() requires the EventAccessor object directly —
        // this map is the bridge between our iss_uid-based API
        // and Pegasus's EventAccessor-based flush() call.
        std::unordered_map<uint64_t,
                           pegasus::cosim::EventAccessor> pending_branch_events_;
    };

}
```

## Yaml Configuration

Below is a proposed configuration that would direct and help in testing the speculative execution of Olympia:

```yaml
rules:
  ## Lets consider that we know that we want to divert to model going to a different pc instead of a particular one 
  ## then we have this - type = at_pc :  0x10048 -> divert it to the pc 0x10200.
  - trigger:
      type: at_pc
      pc: 0x10048        # hex PC 
    action:
      type: redirect_to_pc
      target_pc: 0x10200 # where our pc will be diverted to 
    fire_limit: 1        # only fire once


  # After this n number of brnaches, when you encounter the next beq or any branch condition 
  # take the wrong path - and run for 20 wrong path or how many are present in the binary
  # and then flush everything
  - trigger:
      type: after_n_insts
      n: 500
    action:
      type: take_wrong_path
      wrong_path_limit: 20
    fire_limit: 3        # a limit of 3

  # every time we hit this PC, flip to wrong path indefinitely
  # until the pipeline flushes naturally
  - trigger:
      type: at_pc
      pc: 0x10084
    action:
      type: take_wrong_path
      wrong_path_limit: 0  # no auto-flush
    fire_limit: 0           # fire every time we hit this PC
```
## Walk through the 6 interface methods and map them to the backend:

#### `step()`

- **Pegasus:** `cosim_->step()` runs the ActionGroup loop, fires the CoSimObserver, creates an Event, assigns EUID, returns EventAccessor. We then translate the `Event` to `Inst` via the `eventToInst_()`
- **Whisper:** `fetch()` + `execute()` are two seperate calls inside whisper. We call both - which are boolean signifying success or failure and then we call `getInstructionPacket(hartIx, tag)`, which returns the `InstrPac` and then we call `packetToInst_()`

#### `stepWithOverridePc()`

- **Pegasus:** : `setPc()` first needs to be called, then we will `step()`.
- **Whisper:** : The same `fetch()` call is to be used, it has some sanity checks for tags but it allows us to `fetch()` at any opcode.

#### `commitInstruction()`

- **Pegasus:** `cosim_->commit(EventAccessor&)` - commits everything upto the EUID, moves event from `uncommitted_evts_buffer_` to `committed_evts_buffer_`
- **Whisper:** `retire()` + `drainStore()`. We need two steps because non store packets are removed from `hartPacketMaps` at retire. Store packets stay until `drainStore()` writes to memory via `pokeMemory()`. 

#### `flush()`

- **Pegasus:** This call needs `EventAccessor` object, not just the EUID - hence we are keeping a mapping of `pending_branch_events_` map. It calls `CoSimEventPipeline::flush()` which reverts the state from to the `EventAccessor`, then calls `reload_event()` which restores registers using the CherryPickPointer checkpoints.
- **Whisper:** Takes just the tag, iterates `hartPacketMaps` in reverse undoes register renaming via `hartRegProducers`, erases from both `hartPacketMaps` and `hartStoreMaps`. 

#### `peekNextPc()`

This method is just for the speculative execution - to see which pc are we going to encounter next, without using the step and creating any changes to the state.

- **Pegasus:** `cosim_->getPc()` reads `PegasusState::getPc()` directly. This creates zero side effects to the state.
- **Whisper:** `nextPc` can be obtained from the previous IntrPac.


#### `isFinished()`

- **Pegasus:** `isSimulatorFinished()` is the call to be used here.
- **Whisper:** We could keep the track of the `nextPc()` inside the different `InstrPac`


### How everything maps to the current state:

The _EDMInstrGenerator_ inherit from _InstGenerator_ which has the following methods to override: `getNextInst()`,  `isDone` and `reset`

Here is the three could be implemented : 

**getNextInst()**

```cpp
InstrPtr EDMInstGenerator::getNextInt(...)
{
    Addr next_pc = edm_->peekNextPc(core_id, hart_id);

    SteeringDecision decision = evaluateRules_(next_pc);

    InstructionInfo info;
    switch(decision.action) {
        case STEP_NORMAL:
            info = edm_->step(core_id, hart_id);
            break;
        
        case STEP_WITH_OVERRIDE:
            info = edm_->stepWithOverridePc(
                core_id, hart_id, decision.override_pc
            );
            break; 
    }

    if (info.is_branch) 
    {
        saveCheckpoint_(info)
    }

    return buildInst_(info);
}
```

`getNextInst()` uses: `peekNextPc()`, `step`, `stepWithOverride` 


**isDone()**

```cpp
bool EDMInstGenerator::isDone() const 
{
    return edm_->isFinished(core_id, hart_id);
}
```

This only uses the `isFinished`

**reset()**

```cpp
void EDMIntGenerator::reset(const InstrPtr& flush_inst)
{
    auto check_point = get_insruction(checkpoint_queue_);
    // We get the instruction

    edm_->flush(core_id, hart_id, check_point);
    checkpoint_queue_.erase(it, checkpoint_queue_end());
}
```
This only uses the `flush` 

**commitInstructions**

The idea currently is that the `ROB` in Olympia - when retireing sends the instructions to be retired to the `rename` using `sparta::DataOutPort` and `rename` consumes it using the `sparta::DataInPort` - we could have a similar data port connecting the edm's commit instruction to the `ROB`.

```cpp
sparta::DataOutPort<InstPtr> out_rob_retire_ack_         {&unit_port_set_, "out_rob_retire_ack"};
sparta::DataOutPort<InstGroupPtr> out_rob_retire_ack_rename_  {&unit_port_set_, "out_rob_retire_ack_rename"};
```

# Testing

For the purpose of testing we aim to have coverage of the [Drystone](https://github.com/riscv-software-src/riscv-tests) and the [Coremark](riscv-boom/riscv-coremark) Tests. If time permits we also aim to have the two backends run simultaneously at the same time, and compare the results and the memory behaviors between them. 
In addition to Dhrystone and CoreMark, we will use targeted microbenchmarks (e.g., branches over loads) to cause mispredictions and verify the correctness of the instruction stream recovery using a simulator-to-simulator 'bridge' API