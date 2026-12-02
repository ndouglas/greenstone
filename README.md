# Greenstone

An NES emulator written in Rust, with a focus on cycle accuracy and understanding the hardware at a deep level.

Initial development (cycle-accurate CPU implementation, PPU implementation, and basic mapper support) was done without AI. [This commit](https://github.com/ndouglas/greenstone/tree/54d84a20ebfd4b7dde7794999801c0642b3efcf0) marks the end of that phase. In May and June of 2025, I finally managed to get it "feature complete."

At some point, I fleshed out this README with ChatGPT, and in 2026 I started incorporating AI assistance to expand mapper support and use this for self-study and experiments with machine learning and mechanistic interpretability. Watch this space 🙂

## Current State

**What works:**
- Complete 6502 CPU implementation with all official opcodes
- All "illegal" (undocumented) opcodes that games actually use
- Cycle-accurate instruction timing
- Cartridge loading with iNES format parsing
- Mapper 0 (NROM), Mapper 1 (MMC1), and Mapper 2 (UxROM) support
- PPU rendering with background tiles and sprites
- Horizontal and vertical nametable mirroring
- Cycle-accurate VBlank timing (passes blargg's ppu_vbl_nmi tests 01-04, 06)
- NMI generation with proper edge cases (suppression race condition, mid-vblank enable)
- Sprite-0 hit detection
- Controller input
- Optional WebSocket debug server for external tool integration

**What's in progress:**
- Fine-tuning NMI timing (test 05 is off by 1 instruction in some cases)
- Sprite overflow flag with hardware bug emulation

**What's planned:**
- Additional mappers (MMC3, etc.)
- APU (audio)
- More blargg test compatibility

## Screenshots

| Super Mario Bros | Tetris | Castlevania |
|:---:|:---:|:---:|
| ![Super Mario Bros](smb.png) | ![Tetris](tetris.png) | ![Castlevania](castlevania.png) |

## Architecture

The emulator is structured around trait-based abstractions that mirror the NES hardware:

```
┌─────────────────────────────────────────────────────────┐
│                         Bus                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────────┐   │
│  │   CPU   │  │   PPU   │  │   RAM   │  │ Cartridge │   │
│  │  6502   │  │  2C02   │  │   2KB   │  │  + Mapper │   │
│  └─────────┘  └─────────┘  └─────────┘  └───────────┘   │
└─────────────────────────────────────────────────────────┘
```

**Key traits:**
- `Addressable` — Read/write operations at 16-bit addresses
- `Busable` — Full bus interface combining Addressable + Interruptible
- `Interruptible` — NMI and IRQ signal handling
- `Mappable` — Cartridge mapper interface for bank switching

The CPU ticks the bus, which ticks the PPU at a 3:1 ratio (the PPU runs at 5.37 MHz vs the CPU's 1.79 MHz). This timing relationship is critical for accurate emulation.

## Running

```bash
# Build and run with a ROM
cargo run --release -- -f path/to/rom.nes

# Run with debug server (WebSocket on port 44553)
cargo run --release -- -f path/to/rom.nes --serve

# Run tests
cargo test

# Run with trace logging
RUST_LOG=trace cargo test test_name
```

## Controls

Controller 1 is mapped to the keyboard:

| NES Button | Key        |
| ---------- | ---------- |
| D-Pad      | Arrow keys |
| A          | J          |
| B          | K          |
| Select     | U          |
| Start      | I          |

## Debug Server

The `--serve` flag starts a WebSocket server on port 44553. This is intended for external debugging tools—you can connect to inspect emulator state, set breakpoints, or build visual debuggers without modifying the emulator itself. The server runs alongside the emulator and doesn't affect normal operation.

## Testing

Each CPU instruction has its own test file under `src/nes/cpu/instructions/`. The test macro validates:
- Register state changes
- Status flag behavior (respecting the instruction's flag mask)
- Memory modifications
- Cycle counts

```rust
test_instruction!("ADC", Immediate, [0x03]{a: 0x02} => []{a: 0x05});
//                 ^      ^          ^     ^           ^   ^
//                 |      |          |     |           |   expected state
//                 |      |          |     initial     expected memory
//                 |      |          operand bytes
//                 |      addressing mode
//                 mnemonic
```

## Acknowledgements

This project draws heavily from the NES development community:

- [NesDev Wiki](https://www.nesdev.org/) — The definitive NES hardware reference
- [Bugzmanov's NES Ebook](https://bugzmanov.github.io/nes_ebook/) — Clear, approachable introduction
- [Starr Horne's nes-rust](https://github.com/starrhorne/nes-rust) — Test cases, test macro design, cartridge structure
- [One Lone Coder's olcNES](https://github.com/OneLoneCoder/olcNES/) — Excellent video explanations
- [masswerk.at 6502 Reference](https://www.masswerk.at/6502/6502_instruction_set.html) — Per-opcode cycle and flag details
- [6502.org](http://www.6502.org/tutorials/6502opcodes.html) — Opcode behavior documentation
