# CHIP-8 Emulator

A CHIP-8 emulator written in C (C23).

## Project Structure

> **To be reviewed:** remaining files and directories.

```text
.
├── .gitignore
├── README.md
└── ... (to be reviewed)
```

## Build and Run

### Without Docker

#### Requirements

> **To be reviewed**

#### Build

> **To be reviewed**

```bash
# To be reviewed
```

#### Run

> **To be reviewed**

```bash
# To be reviewed
```

### With Docker

#### Requirements

> **To be reviewed**

#### Build

> **To be reviewed**

```bash
# To be reviewed
```

#### Run

> **To be reviewed**

```bash
# To be reviewed
```

## Roadmap

Top-down approach: start from the high-level architecture and an executable shell (SDL3 window, main loop, stub API), then work down to the CPU internals and opcodes.

### Phase 1: Architecture, Build and Contracts

Separate the **Core** (pure VM, no SDL3/OS dependencies) from the **Frontend** (SDL3 window, input, audio, main loop).

- [ ] **C23 and SDL3 environment**
  - [ ] Configure the build system with `-std=c23 -Wall -Wextra -Wpedantic -Werror`
  - [ ] Integrate SDL3 into the build
  - [ ] Enable sanitizers in debug builds
  - [ ] Split directories into `core/` and `frontend/`
- [ ] **Public interface (`chip8.h`)**
  - [ ] Declare `struct Chip8` and the main API signatures
  - [ ] Use `[[nodiscard]]` on functions that return error status
  - [ ] Define `enum Chip8Status : uint8_t` for return codes
  - [ ] Use native C23 `bool`, `true`, `false` and `nullptr`
- [ ] **Stub implementation**
  - [ ] Add empty `chip8_init`, `chip8_load_rom`, `chip8_step` and `chip8_tick_timers` returning success
  - [ ] Validate compilation and linking of the minimal executable with SDL3

### Phase 2: SDL3 Frontend, Timing and I/O

Make the "external hardware" work end to end before emulating any instruction.

- [ ] **Initialization and rendering**
  - [ ] Initialize video and audio with `SDL_Init(SDL_INIT_VIDEO | SDL_INIT_AUDIO)`
  - [ ] Create window and renderer with `SDL_CreateWindowAndRenderer`
  - [ ] Set logical scale with `SDL_SetRenderLogicalPresentation(renderer, 64, 32, SDL_LOGICAL_PRESENTATION_LETTERBOX)`
  - [ ] Create a `64×32` streaming texture with `SDL_SCALEMODE_NEAREST` for sharp pixels
  - [ ] Draw a fixed pattern from the Core's stub framebuffer using `SDL_UpdateTexture`, `SDL_RenderTexture` and `SDL_RenderPresent`
- [ ] **Loop and timing**
  - [ ] Choose the SDL3 loop model: traditional or App Callbacks
  - [ ] Measure elapsed time in nanoseconds with `SDL_GetTicksNS()`
  - [ ] Decouple the CPU clock from video and timers using a fixed timestep accumulator
- [ ] **Input and audio**
  - [ ] Map the CHIP-8 hex keypad to `SDL_Scancode`, handling `SDL_EVENT_KEY_DOWN` and `SDL_EVENT_KEY_UP`
  - [ ] Open an audio stream with `SDL_OpenAudioDeviceStream(SDL_AUDIO_DEVICE_DEFAULT_PLAYBACK, &spec, nullptr, nullptr)` and `SDL_ResumeAudioStreamDevice`
  - [ ] Build a square-wave beep generator feeding `SDL_PutAudioStreamData` while `sound_active` is set
- [ ] **Clean shutdown**
  - [ ] Release all SDL3 resources properly

### Phase 3: Memory Model and Internal State

Replace the stubs with the real virtual machine structure.

- [ ] **VM state**
  - [ ] 4 KB of RAM
  - [ ] 16 general-purpose registers
  - [ ] Index register `I` and `PC`
  - [ ] 16-level stack and stack pointer
  - [ ] Delay and sound timers, `64×32` framebuffer and key state matrix
- [ ] **C23 features applied to state**
  - [ ] Use `constexpr` for memory constants
  - [ ] Load the default fontset at `0x050–0x09F`
- [ ] **Loader**
  - [ ] Implement `chip8_load_rom`, reading the binary file into memory from `0x200`
  - [ ] Validate file size so it fits between `0x200` and `0xFFF` without buffer overflow

### Phase 4: Fetch-Decode-Execute Cycle and Visual Milestone (IBM Logo)

Implement only the minimum needed to validate the full flow on screen.

- [ ] **Fetch**
  - [ ] Read 2 bytes in big-endian: `uint16_t op = (uint16_t)(ram[pc] << 8) | ram[pc + 1];`
  - [ ] Advance the program counter
- [ ] **Minimal decode/execute (IBM Logo ROM)**
  - [ ] `00E0` (clear screen)
  - [ ] `1NNN` (jump to `NNN`)
  - [ ] `6XNN` (`VX = NN`)
  - [ ] `7XNN` (add `NN` to `VX` without affecting carry)
  - [ ] `ANNN` (`I = NNN`)
  - [ ] `DXYN` (draw sprite with XOR and collision detection in `VF`)
- [ ] **Milestone validation**
  - [ ] Run the **IBM Logo ROM** and confirm sharp rendering in the SDL3 window

### Phase 5: Full Opcode Set and Timers

Expand the decoder in functional blocks, testing each group with simple ROMs (such as *Pong* or *Tetris*).

- [ ] **Flow and subroutines**
  - [ ] `2NNN` (call subroutine) and `00EE` (return)
  - [ ] Conditional skips: `3XNN`, `4XNN`, `5XY0`, `9XY0`
  - [ ] `BNNN` (jump with offset)
- [ ] **ALU and bitwise operations (`8XY_`)**
  - [ ] `8XY0` (set), `8XY1` (OR), `8XY2` (AND), `8XY3` (XOR)
  - [ ] `8XY4` (ADD with carry in `VF`), `8XY5` (SUB), `8XY7` (SUBN)
  - [ ] `8XY6` (SHR) and `8XYE` (SHL)
  - [ ] Verify `VF` update order when `X` or `Y` is `0xF`
- [ ] **Input and randomness**
  - [ ] `EX9E` (skip if key pressed) and `EXA1` (skip if key not pressed)
  - [ ] `FX0A` (blocking key wait)
  - [ ] `CXNN` (random number masked with `NN`)
- [ ] **Timers and memory**
  - [ ] `FX07` (read `delay_timer`), `FX15` (set `delay_timer`), `FX18` (set `sound_timer`)
  - [ ] `FX1E` (add `VX` to `I`) and `FX29` (point `I` to the font character in `VX`)
  - [ ] `FX33` (store BCD of `VX`)
  - [ ] `FX55` (store `V0..VX` to memory) and `FX65` (load `V0..VX` from memory)
- [ ] **Real audio with SDL3**
  - [ ] Connect `sound_timer > 0` to the Phase 2 audio stream, calling `SDL_ClearAudioStream` on silence to avoid delayed cut-off

### Phase 6: Validation, Quirks and Support Tools

Refine accuracy once all opcodes are in place.

- [ ] **Test suite**
  - [ ] Run the logo/opcodes test from the **Timendus CHIP-8 Test Suite**
  - [ ] Run the flags test
  - [ ] Run the keypad and quirks tests
- [ ] **Quirks configuration**
  - [ ] Create a `struct Chip8Quirks` with `bool` fields to switch between **COSMAC VIP** and **SUPER-CHIP** behaviors
  - [ ] Toggle shift source in `8XY6`/`8XYE`
  - [ ] Toggle `I` increment in `FX55`/`FX65`
  - [ ] Toggle clipping vs. wrapping in `DXYN`
- [ ] **SDL3 polish (optional)**
  - [ ] Pause, resume and step-by-step execution via keyboard shortcuts
  - [ ] ROM drag-and-drop or native file picker
  - [ ] Register and memory inspection in the terminal or via `SDL_RenderDebugText` overlay