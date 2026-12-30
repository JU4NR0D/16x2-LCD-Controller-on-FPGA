# 16x2 LCD Controller on FPGA

A parallel-interface HD44780 LCD controller implemented on a Cyclone IV FPGA, using a 5-state Finite State Machine (FSM) to drive initialization sequences and write switch-selectable text messages, all described in Verilog.

![The LCD changes its message as the switches move](img/demo.gif)

## Overview

Standard 16x2 character LCDs (HD44780-compatible) require a specific parallel interface protocol with precise timing for initialization and data write operations. This project implements a complete LCD controller on an Altera Cyclone IV FPGA, handling:

- Power-up initialization sequence (4 commands)
- Character data write to both lines (32 characters total)
- Cursor positioning for line addressing
- Switch-selectable message bank (4 messages, 2-bit selector)

The controller operates over the parallel 8-bit interface using RS (command/data select), R/W (read/write), and E (enable strobe) control signals.

## HD44780 Protocol

The HD44780 controller requires a specific initialization sequence before accepting display data:

| Command | Code | Function |
|---------|------|----------|
| Function Set | 0x38 | 8-bit interface, 2-line display, 5x8 font |
| Entry Mode | 0x06 | Increment cursor, no display shift |
| Display On/Off | 0x0C | Display on, cursor off, blink off |
| Clear Display | 0x01 | Clear screen, return home |

Each command requires specific timing delays (typically 1.64–4.1 ms) that are managed by the FPGA's 50 MHz clock through a frequency divider.

## Finite State Machine Design

The controller implements a 5-state FSM:

```
IDLE → CONFIG_CMD1 → WR_STATIC_TEXT_1L → CONFIG_CMD2 → WR_STATIC_TEXT_2L
```

1. **IDLE**: Initial state, waits for start condition
2. **CONFIG_CMD1**: Sequentially sends the 4 initialization commands using a `command_counter` (function set, entry mode, display on/off, clear display)
3. **WR_STATIC_TEXT_1L**: Writes 16 characters to line 1 (RS = 1 for data mode)
4. **CONFIG_CMD2**: Sends command 0xC0 to position the cursor at the start of line 2
5. **WR_STATIC_TEXT_2L**: Writes the remaining 16 characters to line 2

A frequency divider reduces the 50 MHz clock to approximately 16 ms timing windows, meeting the LCD's timing requirements.

### Character Data Storage

Each line requires 16 characters × 8 bits = 128 bits per line. Character data is stored as `localparam [127:0]` constants directly in the Verilog code. Four distinct message sets are defined, selected by a 2-bit switch (`sw`):

- **Message 1**: Default welcome text (line 1 and 2)
- **Message 2**: Alternative display text
- **Message 3**: Custom message set
- **Message 4**: Additional message set

The switch input allows real-time message switching without reprogramming the FPGA.

## Hardware Interface

The LCD connects to the FPGA via the 8-bit parallel interface:

| LCD Pin | Function | Connection |
|---------|----------|------------|
| RS | Register Select (0=cmd, 1=data) | FPGA GPIO |
| R/W | Read/Write (0=write, 1=read) | FPGA GPIO (tied to GND for write-only) |
| E | Enable strobe | FPGA GPIO |
| D0–D7 | Data bus (8-bit) | FPGA GPIO |

Additional components: 10 kΩ potentiometer for contrast adjustment, jumpers for signal routing.

## Results

The system successfully:

- Initializes the LCD following HD44780 timing specifications
- Displays 16 characters on each of the 2 lines
- Switches between 4 different message sets using a 2-bit hardware switch
- Maintains stable display output without flicker or timing violations

Full video: [working display](img/video.mp4).

## Files

| Folder | What it holds |
|---|---|
| `code` | The version on the board, with four messages chosen by switches |
| `src` | An earlier version that loads its text from `data.txt` |
| `test` | Testbench for the `src` version |

To simulate, run this from the root of the repository:

```bash
iverilog -g2012 -o lcd.vvp test/lcd1602_TB.v
vvp lcd.vvp
```

## Key Learnings

- **FSM design for peripheral control**: the 5-state architecture cleanly separates initialization, data write, and cursor positioning into discrete, testable stages
- **Timing is everything with LCDs**: the HD44780 has specific timing requirements that must be met; the FPGA's deterministic clock makes it ideal for this compared to software-based approaches
- **Bit-width tradeoffs**: each character requires 8 bits of ASCII data, so 16 characters × 2 lines = 256 bits of storage. `localparam` constants keep this data embedded in the design without external memory
- **Hardware datasheets are the source of truth**: the initialization commands and cursor positioning (0x80 for line 1, 0xC0 for line 2) came directly from the datasheet, preventing guesswork

## Technologies Used

- **Verilog** (HDL)
- **Altera Cyclone IV EP4CE10** (FPGA)
- **Quartus Prime Lite** (synthesis and programming)
- **HD44780-compatible 16x2 LCD** (peripheral)
- **Icarus Verilog** (simulation)
- **Oscilloscope** (timing verification)
