# 16-Bit-CPU
This will be a 16 bit Pipelined CPU with a custom ISA based closely on RISC-V, to be brought all the way to the tapeout stage (just not fabricated).  This will be an opportunity explore several open source options to industry standard tools.

## Targets
The CPU will target 2 GHz with an average IPC of 0.8 across a multitude of realistic workloads.  To make this more realistic, this will have to be achieved with dynamic latencies simulated to closely mirror DDR1 or DDR2 (although actual CAS latencies are yet to be considered).
Area and power targets are yet to be made but the target node will be FreePDK45.

## Phases

### Phase 1 : Define the ISA
Given that modern 16 bit ISA's are fairly uncommon, the first step will be to design an ISA which matches the purposes of the project.
As the ISA is meant to closely mirror RISC-V design rationales, it will use a double source, single destination destination design with 8 general purpose registers.
Certain instructions will have to be omitted but jumps, branches, arithmetic instructions, and many immediate alternatives will be included.

### Phase 2: Additional ISA considerations
To account for the substantial latencies which DDR will create when accessing memories, a cache and basic branch predictor will be required to achieve the target IPC of 0.8.  During this phase, it will need to be determined what affects the ISA has on the ratio of memory accesses will have to branches and other instructions.  This is important as other instructions will strictly have an IPC of 1 but branch instructions will (at least without a cache) have a guaranteed stall for some number of cycles, meaning that the IPC for these instructions will be <1.  In the case of a branch, if the wrong path is taken, everything behind it in the pipeline will also have to be flushed.  Therefore branches will have an average IPC of anywhere between 1 and 0.25 on their own (assuming they are resolved in Memory Access), depending on how accurate the branch predictor is.  To determine if there are any additional instructions that the ISA needs, this will be analyzed before going any further.  This also means that the standard realistic workloads which I will base the rest of the design on will be determined in this phase.

### Phase 3: Create the Development Environment for SV Work
To begin actual design work, a development environment will need to be set up which serves several purposes.  First there needs to be some simulation workflow for verifying individual submodules for the CPU.  Second, a singular testbench for the top level will be developed which ties the full CPU to a RAM model to allow for simulations with real programs.  Third, an assembler needs to be written to take assembly for the ISA and convert it into a memory file to be loaded into the RAM model in the top level testbench.

### Phase 4: Design of a Single Cycle CPU
To start, an initial single cycle CPU will be created using the ISA.  There will be no initial design targets other than just to ensure that the ISA is finalized and that there are no other structural changes needed.  In this phase, layout tools will be integrated into the development environment and designs for the submodules will be made to get a rough estimate of expected frequencies.

### Phase 4: Five Stage Pipeline
To take the CPU one step further, the different steps will be split into a 5 stage pipeline (Fetch, Decode/Register Access, Execute, Memory Access, and Writeback).  At this point, performance targets will be enforced for all steps other than Memory Access and Fetch.  The other 3 stages will be optimized for space while adhering to the 2 GHz target as much as possible at this point.
Initially, branches will always be taken until resolved in Memory Access.  Hazard handling will also be done in this phase.

### Phase 6: Basic Branch Predictor
At this point, layout work will stop and additional work will go into achieving the 0.8 IPC target.  As mentioned in Phase 2, there will need to be some supplemental design work to account for the affect that branches will have on the average IPC over a range of realistic workloads.  The branch predictor will use a standard 2-bit saturating counter branch prediction state machine with the capacity for 16 concurrent branches.  They will use a LRU system to determine which branches should be included within that set.  The goal is for a branch prediction accuracy of around 85% in realistic workloads, so the number of concurrent branchs being tracked may be increased or decreased.  The expected IPC for branch instructions should then become (1/(0.85+4*0.15)) ~= 0.69.

### Phase 7: Caches
To continue working towards the 0.8 IPC target, a cache will be designed to connect the CPU with memory.  The purpose of this cache is to reduce memory access stalls by allowing the CPU to access recently used resources on the same cycle, taking advantage of spatial and temporal locality within a program.  This will include two caches, a read only I-cache and a read/write d-cache.  During this phase, many decisions will need to be made such as associativity for the two caches, the total capacity, the capacity per block, if the dcache should have write and/or read through.  These choices will be extremely important towards finally achieving the target.

### Phase 8: Final CPU Design Optimizations
At this phase, the CPU is fully functional, but there will likely be several possible optimizations before moving to layout.  Although it will be hard to know exactly how quick the CPU is before doing layout, design choices made pertaining to fetch and memory access will be significant to reducing the amount of work during layout.  Fortunately, those stages will be most of the focus for the rest of the layout so hazards, register access, decode, and execute can probably be ignored.

### Phase 9: Layout
During this phase, the 2 GHz target will be achieved with a strong emphasis on area and power optimizations for the full design.  This stage will likely include going back and forth between layout and the HDL code to achieve this goal unless the HDL is surprisingly close after Phase 8.

### Phase 10: Post Layout Verification
As this is a largely unexplored topic to me, the work included in this section will be omitted for now.
