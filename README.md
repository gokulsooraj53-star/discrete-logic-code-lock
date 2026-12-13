# 🔐 Digital Code Lock using Discrete Logic ICs

![Design](https://img.shields.io/badge/design-hardware%20FSM-c8a24a?style=flat-square)
![CPU](https://img.shields.io/badge/microcontroller-none-0b1f17?style=flat-square)
![PCB](https://img.shields.io/badge/built-breadboard%20→%20PCB-1f2328?style=flat-square)

A **4-bit passcode lock** built as a pure **hardware state machine**: logic gates, flip-flops and counters.
**No microcontroller, no code.** Every decision the lock makes is made by wired logic.

It's a small project, but it's the same thinking used in RTL design: define the states, define the transitions,
and turn them into gates and flip-flops.

## How it works

- The user enters a **4-bit code** one input at a time.
- A **counter** tracks which digit position is being entered.
- **Comparator logic** (gates) checks each entered bit against the stored code.
- **Flip-flops** hold the state: whether every bit so far has matched.
- After the last bit, the lock goes to **UNLOCKED** if all bits matched, otherwise it resets.

## State diagram

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S1: bit 1 correct
    S1 --> S2: bit 2 correct
    S2 --> S3: bit 3 correct
    S3 --> UNLOCKED: bit 4 correct
    S0 --> S0: wrong bit
    S1 --> S0: wrong bit
    S2 --> S0: wrong bit
    S3 --> S0: wrong bit
    UNLOCKED --> S0: reset
```

## Block diagram

```mermaid
flowchart LR
    IN["Input switches"] --> CMP["Bit comparator<br/>(logic gates)"]
    CODE["Stored code"] --> CMP
    IN --> CNT["Position counter"]
    CNT --> CMP
    CMP --> FF["State flip-flops"]
    FF --> OUT["Lock output<br/>LED / relay"]
    FF -- "mismatch → reset" --> CNT
```

## Build process

1. **Logic design**: state table → state diagram → logic equations
2. **Breadboard prototype**: wired and debugged with discrete ICs
3. **PCB**: moved from breadboard to a permanent printed circuit board

## Repository layout

```
discrete-logic-code-lock/
├── hardware/   Schematic, PCB layout, BOM
└── docs/       State table, logic derivation, photos
```

## What this demonstrates

`Sequential logic` · `Finite state machines` · `Combinational logic` · `Flip-flops & counters` · `Breadboard → PCB`

## Next step

Re-implement the same FSM in **Verilog**, simulate it, and compare the RTL with the discrete-logic version.

---

<sub>Part of <a href="https://github.com/gokulsooraj53-star">Gokul Sooraj's</a> hardware portfolio.</sub>
