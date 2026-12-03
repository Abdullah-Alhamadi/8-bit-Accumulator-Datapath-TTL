# Design and Implementation of a Clocked 8-bit Accumulator-Based Datapath Using Discrete TTL Logic

**Course:** Digital Systems (EEEN 3331), Prince Mohammad Bin Fahd University (PMU)
**Semester:** Fall 2025/26
**Instructor:** Mr. Ahmed Abul Hussain
**Student:** Abdullah Al-Hamadi
**Project Type:** Individual Design Project (Solo Effort)

## 1. Executive Summary
This project presents the design and physical implementation of an 8-bit accumulator-based datapath utilizing 23 discrete TTL integrated circuits. The system features a closed feedback loop, multiplexed operand selection, and an automated clocking mechanism based on the NE555 timer to enable reliable sequential operation. Key design challenges including switch bounce, input metastability, and signal integrity were systematically addressed through Schmitt-triggered conditioning, full input termination, and passive filtering. The resulting architecture demonstrates emergent iterative behaviors such as geometric progression and exponential decay through pure sequential logic, without dedicated arithmetic units for multiplication or division. The work provides valuable insights into the practical considerations of designing synchronous digital systems under discrete hardware constraints.

## 2. Project Definition & Scope
**Functional Specifications:** The objective was to construct a scalable processing unit mimicking the execution core of an 8-bit microprocessor using discrete components.

- **Datapath Core:** A matrix of TTL ICs executing Arithmetic, Logic, and Shift operations within a closed loop.
- **Control Architecture:** A **Feedback-Loop Topology** managed by Multiplexers to select between external operands and the accumulator feedback.
- **Timing & Control:** Integration of a **Schmitt-Triggered Clock** to ensure strictly defined state transitions.
- **Status Interface:** 11-LED array indicating Data Bus state, Carry/Borrow flags, and Shift Boundary conditions.

**2.1 Architectural Classification.** From a computer architecture perspective, the system represents a **single-register accumulator architecture**. It decouples the arithmetic logic unit (ALU) from the immediate output using a latching register, allowing for stable sequential feedback operations.

## 3. System Architecture & Design
The architecture utilizes a **functionally partitioned 6-Stage Topology**. Each stage was verified independently to ensure signal integrity before integration.

**The Functional Stages:**
1. **Input Conditioning:** DIP switches with pull-down networks.
2. **Operand Routing (MUX Layer):** Selects between Input B and Feedback (Q).
3. **Arithmetic / Logic Unit:** The combinational calculation engine.
4. **Shift Logic:** Hardware routing for Left/Right shifts.
5. **Accumulator Register:** 74LS374 D-Type Flip-Flop for state storage.
6. **Feedback Path:** Re-injects the registered output to the MUX layer.

![Multisim schematic](images/multisim_schematic.png)
*Figure 1: Full logic verification schematic in Multisim, illustrating the wiring topology and signal flow prior to physical assembly.*

**3.1 Timing & Synchronization.** Although internally asynchronous, the system mimics synchronous behavior via a centralized clock. The design explicitly accounts for propagation delays through the adder chain, ensuring that the setup time of the Output Register is met before the next clock edge, thereby preventing race conditions in the feedback loop.

**3.2 Clock Generation.** To eliminate the contact bounce inherent in manual switching, an **Astable Multivibrator** using the NE555 timer was implemented. The signal is conditioned via a **74LS14 Schmitt Trigger** to provide sharp rising/falling edges, essential for reliable register clocking.

![Clock module](images/clock_module_ne555.jpg)
*Figure 2: The automated clock module. Note: The pulse frequency is adjustable by swapping the timing capacitor.*

## 4. Hardware Implementation & BOM
**4.1 Bill of Materials.** The component selection prioritizes observability and modularity. The total cost reflects the complexity of the 23-IC architecture.

| Component | Quantity | Unit Cost (SAR) | Total Cost (SAR) | Function |
|---|---|---|---|---|
| TTL ICs (74LS Series) | 23 | ~1.5 | 34.5 | Logic & Arithmetic Core |
| Breadboards (Large) | 6 | 10.0 | 60.0 | Physical Mounting |
| Jumper Wires (Box) | 2 | 15.0 | 30.0 | Interconnections |
| DIP Switches | 3 | 5.0 | 15.0 | Input Interface |
| Passive Comp. (LEDs, R, C) | Set | - | 20.5 | Indicators & Filtering |
| Power Supply (DIY USB) | 1 | - | 0.0 | 5V Regulation |
| **Grand Total** | | | **~160.00 SAR** | |

**Breakdown of ICs:**
- 2x 74LS283 (Adders)
- 10x 74LS157 (MUXs)
- 2x 74LS86 (XOR)
- 4x 74LS08/32 (AND/OR)
- 1x 74LS00 (NAND)
- 1x 74LS374 (Register)
- 1x 74LS14 (Schmitt Trigger)
- 1x NE555 (Timer)
- 1x L7805 (Regulator)

![Breadboard build](images/breadboard_build.jpg)
*Figure 3: The completed 23-IC circuit implemented on breadboards, showing the dense wiring required for the parallel datapath.*

## 5. Sequential & Algorithmic Capabilities
The system's feedback topology allows for **iterative algorithmic execution**. These behaviors are not hardwired but emerge from the sequential interaction of the datapath components.

| Initial state | After one clock cycle |
|---|---|
| ![before](images/step_counter_before.jpg) | ![after](images/step_counter_after.jpg) |

*Figure 4: Demonstration of the Sequential Step Counter mode. The left image shows the initial state, and the right image shows the accumulated result after one clock cycle. This validates the feedback loop functionality.*

- **Geometric Progression:** By configuring the ALU for Left Shift (SHL) and enabling feedback, the system performs iterative doubling.
- **Decay Sequence:** By configuring Right Shift (SHR), the system performs iterative division.
- **Step Counting:** By locking one operand to a fixed value (e.g., 5) and setting the operation to ADD, the system functions as a programmable counter.

**Video Demo:** comparison of clock speeds in the sequential increment mode: <https://scan.page/3hRQ3d>

## 6. Operational Logic
The system supports **15 distinct operations**, categorized into Arithmetic, Logic, Transfer, and Shift modes. These operations are executed through a combination of the Adder, Logic Gates, and Multiplexer routing paths.

**Table 1: Master Operational Truth Table**

| Category | Mnemonic | Description & Hardware Mechanism |
|---|---|---|
| Arithmetic | **ADD** | Standard binary addition. |
| Arithmetic | **ADC** | Addition with Carry-in active. |
| Arithmetic | **SUB** | 2's Complement Subtraction. |
| Arithmetic | **DEC A** | Decrement Accumulator (Adds 0xFF internally). |
| Arithmetic | **INC A** | Increment Accumulator. |
| Arithmetic | **INC B** | Increment Input B. |
| Transfer | **MOV A** | Pass Accumulator unchanged. |
| Transfer | **MOV B** | Load Input B into Accumulator. |
| Transfer | **CLR** | Clear Accumulator. |
| Logic | **AND** | Bitwise AND operation (74LS08). |
| Logic | **OR** | Bitwise OR operation (74LS32). |
| Logic | **NOT B** | Invert Input B (1's Complement via XOR). |
| Logic | **NEG B** | Negate Input B (2's Complement). |
| Shift | **SHL** | Shift Left (Multiply by 2). MSB Overflow. |
| Shift | **SHR** | Shift Right (Divide by 2). LSB Underflow. |

## 7. Implementation Challenges & Solutions
The transition from theoretical design to physical implementation highlighted several critical non-ideal behaviors of discrete logic.

**7.1 Signal Integrity & Switch Bounce.** Initial attempts to use a manual clock switch resulted in indeterminate counting due to mechanical contact bounce (micro-millisecond disconnects). Passive filtering (RC) and twisted-pair shielding proved insufficient. The solution was the integration of the **NE555/Schmitt-Trigger** module, which completely decoupled the mechanical actuation from the digital clock edge.

**7.2 Input Metastability & Termination.** Early tests showed erratic behavior due to floating TTL inputs picking up electromagnetic interference. This was resolved by strictly adhering to design best practices: tying all unused inputs across the 23 ICs to Ground or VCC, ensuring valid logic levels and deterministic propagation delays.

**7.3 Power Distribution & Glitching.** High-frequency transients on the Carry Flag during switching were observed. A localized passive low-pass filter (0.1µF capacitor) was added to the flag output to reject noise while maintaining visual accuracy.

## 8. Future Improvements
To evolve this design toward a fully integrated microprocessor, the following improvements are proposed:
1. **Centralized Star Topology Wiring:** Transitioning from daisy-chaining to a star topology for power distribution to minimize ground loops and signal interference.
2. **Automated Control Unit:** Integrating an Instruction Register (IR) with a program counter to execute sequences automatically, replacing the manual DIP switches.
3. **Zero Flag Implementation:** Adding an 8-input NOR logic stage to detect the zero state (0x00), enabling conditional logic (e.g., "Jump if Zero").

## 9. Conclusion
This project successfully implemented a functional 8-bit sequential datapath using discrete logic. By moving beyond simple combinational circuits to a clocked, feedback-based architecture, the design demonstrated fundamental computer architecture concepts including state preservation, arithmetic iteration, and signal conditioning. The work highlights that reliable digital systems require rigorous attention to physical layer constraints, such as timing margins and noise immunity, beyond the abstract logic design.

## 10. References
1. PMU EE Dept. (2024). *Course Project Report Format V2*.
2. Floyd, T. L. (2015). *Digital Fundamentals* (11th ed.). Pearson.
3. Garaipoom, A. (2025, September 29). *Simple 555 Pulse Generator Circuits*. ElecCircuit.com.
4. Hussain, A. A. (2025). *Course Design Project Requirements*.
5. Hussain, A. A. (2025). *Binary Arithmetic Circuit: Design of a 4-bit ALU*. EE Dept., PMU.
6. Texas Instruments. (n.d.). *SN74LS Series Datasheets*.

## Files
- `multisim/8bit_accumulator_datapath.ms14`: Multisim design file.
- `images/`: figures from the report.
