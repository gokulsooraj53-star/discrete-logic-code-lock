# 🔐 Code Lock System using CD4017 Counters

A digital code lock built entirely from **CMOS logic ICs, with no microcontroller and no code**.
Five cascaded **CD4017** decade counters enforce a sequential key code, a **CD4081** AND-gate network
detects wrong or out-of-order presses, and an **NE555** timer resets the whole system when that happens.

<p align="center">
  <img src="docs/breadboard-build.jpg" alt="Breadboard build of the CD4017 code lock" width="720"/>
  <br/><sub>Working prototype on two 830-point breadboards, powered by a 9 V battery</sub>
</p>

## How it works

1. The user presses keys in the set sequence: **A → B → B → C → D → E**.
2. Each correct press advances the counter for the active stage.
3. After the full sequence, the final stage turns on the **green "unlocked" LED**.
4. A wrong key, an out-of-order key or one of the unused keys **triggers a reset**: every counter returns to
   standby and the **red alarm LED** flashes.
5. The system is then ready for the next attempt.

```mermaid
stateDiagram-v2
    [*] --> Standby
    Standby --> Stage1: A
    Stage1 --> Stage2: B
    Stage2 --> Stage2b: B
    Stage2b --> Stage3: C
    Stage3 --> Stage4: D
    Stage4 --> Unlocked: E
    Stage1 --> Reset: wrong key
    Stage2 --> Reset: wrong key
    Stage2b --> Reset: wrong key
    Stage3 --> Reset: wrong key
    Stage4 --> Reset: wrong key
    Reset --> Standby: NE555 pulse
```

## Circuit blocks

| Block | Parts | Role |
|---|---|---|
| **Keypad** | 8 pushbuttons with pull-down resistors and an LED each | Keys A–E belong to the five code stages; F, G and H are decoys wired to the reset |
| **Sequential counters** | 5 × CD4017 | One counter per stage. Each stage's output drives the **Clock Inhibit (CI)** pin of the next, so only the active stage accepts clock pulses and the order is enforced |
| **Wrong-code detection** | CD4081 quad AND gate | Watches for a key belonging to a stage that is not active; any high output triggers a reset |
| **Reset circuit** | NE555 in monostable mode | Produces a clean reset pulse of about 70 ms to the RES pins of all CD4017s, on power-up and on any wrong attempt |
| **Status display** | 14 LEDs | Stage progress, green LED for unlocked, red LED for the alarm |

```mermaid
flowchart LR
    K["Keypad<br/>A–H"] --> C["5 × CD4017<br/>cascaded via CI"]
    K --> W["CD4081<br/>wrong-code logic"]
    C --> W
    W -- "reset trigger" --> R["NE555<br/>~70 ms reset pulse"]
    K -- "decoy keys F, G, H" --> R
    R -- "RES" --> C
    C --> L["Stage LEDs<br/>+ green unlocked"]
    R --> A["Red alarm LED"]
```

## Components

| Qty | Part |
|:-:|---|
| 5 | CD4017 decade counter IC |
| 1 | CD4081 quad 2-input AND gate IC |
| 1 | NE555 timer IC |
| 8 | Pushbuttons |
| 14 | LEDs |
| 14 | 470 Ω resistors |
| 8 | 4.7 kΩ resistors |
| 14 | 1N4148 diodes |
| 5 | 1 µF electrolytic capacitors |
| 1 each | 22 µF and 100 µF electrolytic capacitors |
| 7 | 100 nF ceramic capacitors |
| 1 | 10 nF ceramic capacitor |
| 2 | 830-point breadboards |
| 1 | 9 V battery with clip |

## Why this design

- Pure combinational and sequential logic: no microcontroller, no firmware
- Wrong-code detection resets on **any** bad press, which blocks brute-force guessing
- Low power and low cost, and easy to test on a breadboard

## Scope for further work

- Replace the CD4017/CD4081 logic with a microcontroller so the code can be changed in software
- Add stages or a matrix keypad to increase the number of possible codes
- Drive a latching relay to physically control a door lock or safe
- Add a buzzer and a 7-segment display showing how many stages have passed

## Repository layout

```
discrete-logic-code-lock/
├── hardware/   Schematic and BOM
└── docs/       Photos and notes
```

## Team

Fathima Fida · Gautham Krishna · Gokul Shaji · Gokul Sooraj
TKM College of Engineering, Kollam

`Sequential logic` · `CMOS ICs` · `CD4017` · `CD4081` · `NE555` · `Breadboard prototyping`
