# APB RAM – Waveform Description & Signal Analysis

## Overview
This repository documents the **functional waveform behavior** of an **AMBA APB-compliant RAM module**.  
The simulation waveform validates correct **read and write transactions**, proper **APB handshaking**, and **reset behavior** according to the APB protocol.

The waveform confirms that the design follows the standard APB transaction sequence:
**IDLE → SETUP → ACCESS → IDLE**.

---

## Signals Observed in the Waveform

| Signal | Direction | Description |
|------|----------|-------------|
| `pclk` | Input | APB clock driving all transfers |
| `presetn` | Input | Active-low synchronous reset |
| `psel` | Input | Selects the APB slave |
| `penable` | Input | Indicates access phase |
| `pwrite` | Input | Write control (`1` = write, `0` = read) |
| `paddr[31:0]` | Input | Address bus |
| `pwdata[31:0]` | Input | Write data bus |
| `prdata[31:0]` | Output | Read data bus |
| `pready` | Output | Indicates transfer completion |
| `pslverr` | Output | Error indicator (unused, tied low) |
| `state` | Internal | APB FSM state |

---

## APB Transaction Phases (Waveform Behavior)

### 1. Idle Phase
- `psel = 0`
- `penable = 0`
- No transfer in progress
- FSM remains in **IDLE**

---

### 2. Setup Phase
- `psel = 1`
- `penable = 0`
- Address (`paddr`) and control (`pwrite`) are driven
- No data transfer occurs in this phase

---

### 3. Access Phase
- `psel = 1`
- `penable = 1`
- Data transfer takes place
- `pready = 1` completes the transaction
- FSM transitions back to **IDLE** after completion

---

## Write Transaction (Observed)

- `pwrite = 1`
- `pwdata` is valid during the **access phase**
- Data is written into RAM at the address specified by `paddr`
- `pready` asserts for one cycle to acknowledge completion
- `pslverr` remains `0`

---

## Read Transaction (Observed)

- `pwrite = 0`
- Address is latched during setup phase
- During access phase:
  - `prdata` outputs stored RAM contents
  - `pready` asserts to indicate valid data
- Read data matches previously written values

---

## Reset Behavior

- When `presetn = 0`:
  - FSM resets to **IDLE**
  - `prdata` is cleared to `0`
  - No APB transaction is allowed
- Normal operation resumes once reset is deasserted

---

## FSM State Transitions

The internal APB controller FSM follows:

IDLE → SETUP → ACCESS → IDLE

This sequence is visible in the `state` signal aligning with `psel` and `penable`.

---

## Verification Summary

✔ Correct APB timing and sequencing  
✔ Clean setup and access phase separation  
✔ Valid read-after-write behavior  
✔ Proper `pready` handshake  
✔ No protocol violations (`pslverr = 0`)  

---

## Tools & Environment
- RTL Language: Verilog
- Simulation: Vivado / ModelSim / Questa
- Protocol: AMBA APB

---

## Notes
This waveform confirms a **protocol-compliant APB RAM implementation** suitable for:
- RTL learning
- APB protocol verification
- UVM APB agent development
- Academic and interview reference

---

