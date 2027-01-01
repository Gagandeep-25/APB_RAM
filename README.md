# APB RAM Design and UVM Verification

`AMBA` · `APB` · `UVM` · `SYSTEMVERILOG`

32-word APB RAM with a UVM memory model and address error handling.

## How it works

The FSM moves from idle to setup, then access and transfer. The address is a direct word index below 32. Reset clears the array. The scoreboard maintains a 32-entry reference array.

**APB controls → Access FSM → RAM and response**

[Start with the source](APB_RAM_DUT.sv) · [Related implementation](verification_environment/monitor.sv)

## Reproduction notes

Compile APB_RAM_DUT.sv first. In verification_environment order config_and_transaction, sequences, driver, monitor, scoreboard and agent_and_env. Compile test_and_tb_top last in the same UVM compilation unit. Select tb. The test starts wrrdb.

## Verification matrix

| Requirement | Method | Status |
|---|---|---|
| RAM readback | 32-word shadow array | Implemented |
| Boundary behavior | Write and read word 31, then access 32 and require PSLVERR at completion. Keep PSEL high across transfers and verify one transaction per completion. | Proposed regression |
| Coverage closure | Collect per-seed results and cross coverage | Unconfirmed |

## Review note

The monitor waits on falling PREADY and selects by direction. Sample on rising PCLK with PSEL, PENABLE and PREADY high. In verification_environment/scoreboard.sv promote mismatch messages from info to error.

[View the existing project image](verification_environment/waveforms/Screenshot%202026-02-04%20201302.png)

---

[Gagandeep L S](https://github.com/Gagandeep-25) · [Project files](https://github.com/Gagandeep-25/APB_RAM)

---

<details>
<summary>Original project notes and supporting material</summary>

## 📌 Design Overview

- **Protocol**: AMBA APB
- **Memory**: 32 locations × 32-bit wide
- **Address Range**: 0–31 (out-of-range accesses generate slave error)
- **Reset**: Active-low (`presetn`)
- **Clock**: `pclk`

### APB Slave Features
- Supports **read and write transactions**
- Implements APB protocol phases:
  - IDLE
  - SETUP
  - ACCESS
  - TRANSFER
- Generates `PSLVERR` for invalid addresses
- Uses `PREADY` for transaction completion
- Synchronous design with clean state transitions

---

## 🧠 RTL Architecture

- `apb_ram`  
  - Finite State Machine (FSM) controlling APB phases  
  - Internal memory array (`mem[32]`)  
  - Address checking and error handling  

- `apb_if`  
  - APB interface abstraction for UVM connectivity  

---

## 🧪 Verification Environment (UVM)

The verification environment is fully UVM-compliant and includes:

### Components
- **Transaction**: APB transaction with constrained fields
- **Sequences**:
  - Write transactions
  - Read transactions
  - Write followed by read
  - Bulk write and bulk read
  - Error injection (invalid address access)
  - Reset testing
- **Driver**: Drives APB protocol signals
- **Monitor**: Observes bus activity
- **Scoreboard**: Verifies read/write correctness
- **Agent**: Active APB agent
- **Environment**: Connects agent and scoreboard
- **Test**: Controls sequence execution

---

## 🔄 Verification Scenarios Covered

- Valid write and read operations
- Read-after-write data integrity checks
- Bulk memory access
- Invalid address access (slave error detection)
- Reset behavior validation
- Protocol-compliant handshaking

---

## ▶️ Running the Simulation

### Using EDA Playground
1. Open EDA Playground
2. Select **SystemVerilog + UVM**
3. Paste the RTL and UVM code
4. Run the simulation
5. Observe UVM logs and waveform (`dump.vcd`)

### Local Simulation (Example)
Compatible with:
- Questa / ModelSim
- VCS
- Xcelium

```bash
vsim -c tb -do "run -all"

</details>
