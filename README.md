# odyssey-engine-for-psp
Crazy project: building a new game engine for PSP (64MB models) to try porting Gothic 1. Currently have kernel mode, low-level base, basic 3D setup (GU+Gum), input, audio and KIRK support. Still lots of bugs (test cube not visible in PPSSPP), not tested on real hardware. PSP can do much more. Looking for people crazy enough to join.
╔══════════════════════════════════════════════════════════════════════════╗
║                    ODYSSEY ENGINE 3.0 — COMPLETE GUIDE                   ║
║                 Homebrew Development & Porting to PSP                    ║
╚══════════════════════════════════════════════════════════════════════════╝

DOCUMENT VERSION: 1.0
DATE: 2026-05-01
TARGET PLATFORM: Sony PSP (2000/3000/Go/E1000, CFW 5.00+)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 1: REQUIREMENTS & ENVIRONMENT SETUP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1.1 REQUIRED SOFTWARE
────────────────────
  • PSP SDK (PSPSDK) — Compiler and libraries for PSP
      Installation (Linux/macOS):
        git clone https://github.com/pspdev/psptoolchain
        cd psptoolchain && ./toolchain.sh

      Or via packages (Ubuntu/Debian):
        sudo apt install pspdev

  • psp-gcc, psp-as — Cross-compiler and assembler for Allegrex
  • make — GNU Make
  • PPSSPP — PSP Emulator for testing
      https://www.ppsspp.org/

  • PSP with Custom Firmware (CFW):
      LME / ME 6.61      — Recommended for PSP-2000/3000/E1000
      PRO-C2             — Good alternative
      Infinity 2.0       — Permanent CFW (no reboot required)

1.2 VERIFYING INSTALLATION
──────────────────────────
  Run in terminal:
    psp-gcc --version
    psp-config --pspsdk-path

  If commands are not found, add to PATH:
    export PATH=$PATH:/usr/local/pspdev/bin
    (add to ~/.bashrc or ~/.zshrc)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 2: PROJECT STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  odyssey-engine-3.0/
  ├── Makefile                    — Build rules
  ├── include/                    — Public headers
  │   ├── memory_map.h            — PSP memory layout
  │   ├── odyssey_core.h          — Main engine API
  │   ├── odyssey_lowlevel.h      — Low-level functions
  │   ├── kirk_engine.h           — KIRK decompression/crypto API
  │   └── me_engine.h             — Media Engine API
  ├── src/
  │   ├── main.c                  — Entry point and main loop
  │   ├── core/
  │   │   ├── odyssey_mmu.S       — MMU, Scratchpad, VFPU (ASM)
  │   │   ├── odyssey_ge.S        — Graphics Engine enqueue (ASM)
  │   │   ├── odyssey_kirk.S      — KIRK hardware stub (ASM)
  │   │   ├── odyssey_lowlevel.S  — Full low-level library (ASM)
  │   │   └── cache.c             — Cache management wrappers (C)
  │   ├── engine/
  │   │   ├── kirk_engine.c       — Triple Buffer + KIRK manager (C)
  │   │   └── me_engine.c         — Media Engine mailbox (C)
  │   ├── me/
  │   │   └── me_start.S          — Code executed on Media Engine
  │   └── vme/
  │       ├── vme_probe.S         — VME MMIO probing (ASM)
  │       └── vme_probe_harness.c — Probe result display


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 3: BUILDING THE PROJECT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3.1 BASIC BUILD
──────────────
  cd "odyssey-engine-3.0"
  make

  Output: EBOOT.PBP in the current directory.

3.2 CLEAN & REBUILD
──────────────────
  make clean    — Remove all .o files and EBOOT.PBP
  make          — Full rebuild

3.3 IMPORTANT: VME PROBE NOT ENABLED BY DEFAULT
──────────────────────────────────────────────
  The current Makefile does **not** include:
    src/vme/vme_probe.o
    src/vme/vme_probe_harness.o

  To enable VME probe, add them manually to OBJS and create a build rule.

3.4 COMPILER FLAGS
──────────────────
  -O2              → Optimization for speed
  -G0              → Disable small data section (mandatory for PSP)
  -Wall            → All warnings
  -Iinclude        → Header search path
  -march=allegrex  → Optimize for Allegrex CPU
  -mhard-float     → Enable hardware FPU / VFPU

  For Media Engine code (me_start.S, vme_probe.S):
  -march=mips2     → Base MIPS ISA (ME does not support Allegrex extensions)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 4: RUNNING IN EMULATOR (PPSSPP)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. Launch PPSSPP
  2. File → Load → Select EBOOT.PBP
  3. For debugging: Tools → Developer Tools → Debugger (CTRL+D)

  Limitations in PPSSPP:
  • VME / ME MMIO behavior may differ
  • Some KIRK commands are not fully emulated
  • Kernel-mode MMIO access can be inaccurate


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 5: RUNNING ON REAL PSP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. Insert Memory Stick (or microSD adapter)
  2. Copy EBOOT.PBP to:
       PSP/GAME/OdysseyEngine/EBOOT.PBP
  3. On PSP: XMB → Game → Memory Stick → Odyssey Engine → Launch

  KERNEL MODE REQUIREMENTS:
  The project uses `PSP_MODULE_KERNEL`. You need a CFW that allows kernel-mode homebrew (LME 6.61 / PRO-C2 / Infinity).

  If the PSP restarts on launch — this is typical for kernel-mode crashes (null pointer, invalid MMIO, etc.). Test in PPSSPP first.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 6: PSP MEMORY MAP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  REGION                    ADDRESS        SIZE       USAGE
  ───────────────────────────────────────────────────────────────
  Scratchpad RAM            0x00010000     16 KB      Fast CPU buffer
  VRAM (Frame Buffers)      0x04000000     2 MB       Draw/Display/Depth
  Main CPU RAM              0x08800000     ~30 MB     Game, data, buffers
  ├─ Display Lists (×2)     0x08800000     512 KB     GE command buffers
  ├─ KIRK Triple Buffer     0x08900000     4.5 MB     Asset decompression
  ├─ Shared CPU↔ME Area     0x08D80000     256 KB     Mailbox + commands
  └─ Game Logic / Data      0x08DC0000     ~10 MB     Entities, vertices
  Media Engine RAM          0x0A800000     16 MB      ME code + data

  Uncached window: Add 0x40000000 to any address
  Example: 0x08800000 → 0x48800000 (uncached for DMA)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 7: CACHE COHERENCY RULES (VERY IMPORTANT)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Golden Rule: DMA devices (GE, KIRK, ME) bypass CPU cache.

  BEFORE DMA reads your data:
    odyssey_dcache_writeback_range(ptr, size);

  AFTER DMA writes data:
    odyssey_dcache_invalidate_range(ptr, size);

  Always use `asm volatile("sync" ::: "memory");` between operations.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 8: KIRK TRIPLE BUFFER — HOW TO USE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```c
// Initialize once at startup
odyssey_kirk_init();

// Get free buffer
unsigned int dst = odyssey_kirk_get_next_buffer();
if (dst == 0) {
    odyssey_kirk_wait_done();
    dst = odyssey_kirk_get_next_buffer();
}

// Submit decompression/crypto job
int result = odyssey_kirk_submit(src_addr, dst, data_size);

// Process result
process_data((void*)dst, data_size);

// Release buffer
odyssey_kirk_release_buffer(dst);

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 9: MEDIA ENGINE — HOW TO USE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

odyssey_me_init();

// Send task to ME (e.g. AI tick)
odyssey_me_send_task(CMD_AI_TICK, (unsigned int)npc_array);

MEMailbox* box = GET_ME_MAILBOX();
while (box->status == ME_STATUS_BUSY) { /* wait */ }


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 10: WHAT IS NEEDED TO PORT GOTHIC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CRITICAL] 3D RENDERING

Mesh loading (.3DS or custom format)
Indexed rendering
Texture system (GU_PSM_4444/5650/8888)
Texture Atlas + Mipmaps
Frustum Culling + LOD
Fog support

[CRITICAL] ASSET LOADING

.VDF / .MOD archive parser
.ZEN world format parser
.MRM / .MDL / .MDH mesh & animation parsers
.TEX texture converter
Streaming system (UMD / Memory Stick)

[IMPORTANT] ANIMATION

Skeletal animation with VFPU matrices
Animation blending
Skinning offload to Media Engine

[IMPORTANT] PHYSICS & COLLISION

AABB / Heightmap collision
Player controller + gravity

[IMPORTANT] AI

State machines on Media Engine
Waypoint pathfinding (Gothic native)

[IMPORTANT] AUDIO

WAV / MP3 playback
3D positional audio

Lower Priority:

Daedalus script interpreter
UI / HUD
Save system

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 11: RECOMMENDED DEVELOPMENT ORDER FOR GOTHIC PORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Render a test .ZEN level (geometry, no textures)
Textures + VRAM management
Player controller + terrain collision
NPC mesh loading + basic animation
Media Engine AI bootstrap
Audio system
Daedalus parser (quests & dialogues)
Level streaming
Optimization (LOD, culling, async KIRK)
Full content + polish

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PART 12: USEFUL LINKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• PSP SDK Docs:        https://pspdev.github.io/
• PSP Homebrew Wiki:   https://psp.brewology.com/
• Gothic Modding:      https://gothic-modding-community.github.io/
• Daedalus:            https://github.com/zenGin/daedalus
• PPSSPP Source:       https://github.com/hrydgard/ppsspp
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ODYSSEY ENGINE 3.0 — END OF GUIDE
