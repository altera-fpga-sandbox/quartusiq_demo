---
name: vds-generation
description: >-
  Generate Visual Designer Studio (VDS) systems for Quartus Prime Pro, with or
  without a Nios V Soft Processor. Every design always includes Clock Bridge,
  Reset Bridge, and top-level Reset Release IP. With Nios: On-Chip Memory II,
  peripherals, HAL BSP, and blink.c. Without Nios: memory-mapped pipeline bridge
  (altera_avalon_mm_bridge) for control interfaces with s0 exported for an
  external host, and export all interrupt/IRQ sender interfaces. When EMIF is
  added, include EMIF AXI-Lite Driver IP
  (emif_ph2_axil_driver) on s0_axi4lite; Mainband Access Mode Fabric Direct -
  User Clock Synchronous to PHY (SYNC); wire core_init_n from Reset Release;
  pair s0_axi4_clock_out with s0_axi4_ctrl_ready. Always generate with
  -altera_pragmas. Use when creating or regenerating a VDS system, VDS design,
  niosv_sys, control-only / no-CPU MM bridge systems, HAL BSP, blink/LED Nios
  software, onchip_mem hex init, or wiring MM control agents through a pipeline
  bridge.
---

# VDS generation (with or without Nios)

Build Quartus systems with Visual Designer Studio (VDS), not legacy Platform Designer `.qsys` as the primary source of truth. Prefer Quartus MCP (`vds_*`, `ip_search`, `search_altera_docs`) when available.

## Universal requirements (every design)

These apply to **all** VDS systems — Nios present or not, control-only or full Soft Processor.

| Requirement | Detail |
|-------------|--------|
| **Clock Bridge** | Always instantiate `altera_clock_bridge` (`clock_in`). Export `in_clk`; fan `out_clk` to every component. Do **not** export raw clocks from CPU/peripherals instead of the bridge. |
| **Reset Bridge** | Always instantiate `altera_reset_bridge` (`reset_in`). Export reset_n; fan reset to every component. Do **not** omit the bridge. |
| **Top-level Reset Release** | Always instantiate Altera Reset Release IP (`altera_s10_user_rst_clkgate`) in **top-level HDL** (not only inside VDS). Gate board `reset_n` with `ninit_done` before driving the VDS Reset Bridge. |
| **Altera pragmas** | Always generate with `-altera_pragmas` so Avalon/clock/reset ports get `altera_interface` / `altera_intf_port` attributes. |
| **No system QIP** | Keep `VDS_FILE` + `VDS_IP_FILE` only. Never add `QIP_FILE` for `gen/vds/<sys>/<sys>.qip` while the `.vds` is in the project (Error 19021). |

### Choose a path

| Path | When | Deliverable |
|------|------|-------------|
| **With Nios** | User asks for Nios V / Soft Processor / `niosv_sys` / HAL / blink | VDS + top Reset Release + **HAL BSP** + **`software/blink/blink.c`** only. No CMakeLists / ELF / hex unless asked. |
| **Without Nios** | User omits CPU, or asks for MM control only / external host / no CPU | VDS + top Reset Release + one **memory-mapped pipeline bridge** (export `s0`) + **export all interrupt/IRQ** senders. No CPU, no HAL BSP, no blink C. |

---

## Hard rules

### Always (both paths)

1. **always use Clock Bridge and Reset Bridge** — `altera_clock_bridge` (`clock_in`) and `altera_reset_bridge` (`reset_in`). Export conduits; drive all subsystem clocks/resets from these bridges.
2. **include reset release ip in the top level file** — gate `sys_reset_n = reset_n & ~ninit_done`; drive the VDS Reset Bridge from `sys_reset_n`.
3. **do not include the .qip file in project** — `VDS_FILE` + `VDS_IP_FILE` only for the VDS system.
4. **always enable Altera interface attributes on generate** — `vds::generate_system -synthesis VERILOG -altera_pragmas` (GUI: “Include Altera attribute is generated in HDL…”).

### With Nios only

5. **make sure dm_agent is connected to both data_manager and instruction_manager.**
6. **connect timer_sw_agent to data_manager** — `cpu.data_manager` → `cpu.timer_sw_agent`.
7. **lock on chip ram address to 0x0** — `onchip_mem.s1` base `0x0` on both managers, then **lock**.
8. **always generate HAL BSP + write `software/blink/blink.c`** after VDS generate. Do **not** create the app (no CMakeLists / cmake / ELF / elf2hex) unless asked. The C file **must** `printf` exactly:

   `Hello World!`
9. **when building software, initialize the on-chip ram with generated onchip_mem.hex.** (Only when the user asks to build the app / ELF / hex.)

Connect **On-Chip Memory II** (`intel_onchip_memory`, `onchip_mem.s1`) to **both** `cpu.instruction_manager` and `cpu.data_manager`. Do **not** use classic On-Chip Memory (`altera_avalon_onchip_memory2`).

### Without Nios only

10. **use a memory-mapped pipeline bridge to connect control interfaces** — one `altera_avalon_mm_bridge` (e.g. `pipeline_mm_bridge` / `mm_ctrl`); all Avalon-MM / AXI-Lite control agents → bridge **master** (`m0`); **export** bridge **slave** (`s0`) for the external host. Do **not** leave control agents unconnected or each exported separately. Clock/reset the bridge from the control-domain Clock / Reset Bridges.
11. **export all interrupts/IRQ** — every interrupt sender / IRQ interface from peripherals and other IP (e.g. `irq`, `interrupt_sender`, PIO IRQ, JTAG UART IRQ, timer IRQ, VVP/status IRQs) must be **exported** for the external host. Do **not** leave IRQ senders unconnected, and do **not** invent an internal IRQ sink when there is no Nios. Prefer clear export names (e.g. `led_pio_irq`, `jtag_uart_irq`).

### When EMIF is in the system

12. **also add EMIF AXI-Lite Driver IP** — `emif_ph2_axil_driver`; connect AXI4-Lite manager → EMIF **`s0_axi4lite`**. Do **not** leave `s0_axi4lite` unconnected or exported when the driver is available.
13. **EMIF Mainband Access Mode = Fabric Direct - User Clock Synchronous to PHY** — `PHY_MAINBAND_ACCESS_MODE_AUTOSET_EN` = `false` / `0`, then `PHY_MAINBAND_ACCESS_MODE` = **`SYNC`**. Mainband pair: **`s0_axi4_clock_out`** + associated reset **`s0_axi4_ctrl_ready`**. Connect EMIF **`core_init_n`** to Reset Release `ninit_done`.

---

## Path A — With Nios (minimal system)

| Instance | IP | Notes |
|----------|----|--------|
| `clock_in` | `altera_clock_bridge` | **Required.** Match board clock (often 100 MHz); export `in_clk`; fan out `out_clk` |
| `reset_in` | `altera_reset_bridge` | **Required.** Active-low board reset exported; fan out reset |
| `cpu` | `intel_niosv_m` (or requested variant) | |
| `onchip_mem` | `intel_onchip_memory` (On-Chip Memory II) | Size per app; writable; init enabled. Not `altera_avalon_onchip_memory2` |
| `jtag_uart` | JTAG UART | stdout for HAL |
| `sysid` | System ID | |
| `led_pio` | PIO (output) | Required for default blink C; width per board LEDs |

Optional: `pipeline_mm_bridge` between `cpu.data_manager` and many agents if the design needs a pipelined MM hub (agents on `m0`, CPU on `s0`).

Export: `clock_in` clock and `reset_in` reset_n (plus PIO/conduit ports). Top maps board `clk` / gated `sys_reset_n` onto these bridge exports.

### Required connections (Nios)

- Export `clock_in.in_clk` and `reset_in.in_reset` for top-level wiring
- `clock_in.out_clk` → clock sink of every IP
- `reset_in.out_reset` → reset sink of every IP
- `cpu.instruction_manager` → `onchip_mem.s1`
- `cpu.data_manager` → `onchip_mem.s1` (+ peripherals, or → `pipeline_mm_bridge|s0` if using a hub)
- `cpu.data_manager` → `cpu.dm_agent`
- `cpu.instruction_manager` → `cpu.dm_agent`
- `cpu.data_manager` → `cpu.timer_sw_agent`
- Peripheral / IP IRQ senders → `cpu` interrupt receiver (assign IRQ numbers as needed). Do **not** export IRQs when Nios is the sink unless the user also needs them at top.

Assign and **lock** On-Chip Memory II at `0x0` on both managers, then assign remaining peripheral bases.

---

## Path B — Without Nios (memory-mapped pipeline bridge)

Use when the user omits Nios V / Soft Processor, or asks for MM control only / external host / no CPU.

| Instance | IP | Notes |
|----------|----|--------|
| `clock_in` | `altera_clock_bridge` | **Required.** Control (and video if shared) clock domain |
| `reset_in` | `altera_reset_bridge` | **Required.** Matching reset domain |
| `pipeline_mm_bridge` | `altera_avalon_mm_bridge` | **Required.** Prefer `parameters:USE_AUTO_ADDRESS_WIDTH=1` |

### Rules

1. Create **one** pipeline bridge (`pipeline_mm_bridge` or `mm_ctrl` / `*_mm_bridge` — one hub only).
2. Connect **all** control interfaces to `pipeline_mm_bridge|m0` (`connect_interface_net`), then `assign_base_address` (lock if needed).
3. **Export** `pipeline_mm_bridge|s0` (e.g. `mm_ctrl_in` / `control_mm`) for the external host.
4. **Export every interrupt/IRQ sender** (`export_interface` / MCP export) so the external host (parent subsystem Nios, HPS, or top HDL) can receive them. Do **not** leave IRQ interfaces dangling.
5. Fan `clock_in|out_clk` / `reset_in|out_reset` to the bridge and every control agent (including `agent_clock` / `agent_reset` when `SEPARATE_SLAVE_CLOCK` is used).
6. Do **not** instantiate `intel_niosv_*`, CPU OCRAM, JTAG UART for HAL, or generate HAL BSP / `blink.c` unless the user later adds Nios.
7. If Nios **is** present in the same system, the CPU `data_manager` attaches to `pipeline_mm_bridge|s0` and IRQs connect to the CPU interrupt receiver (do not also export those IRQs unless requested); agents still attach only to `m0` — never mix host and agents on the same side.

### Connections (no Nios)

```text
external host (exported) ──► pipeline_mm_bridge|s0
pipeline_mm_bridge|m0    ──► each control agent / CSR / PIO s1 / …
each IRQ sender          ──► exported (external host interrupt sink)
clock_in / reset_in      ──► pipeline_mm_bridge + all control endpoints
```

---

## EMIF + AXI-Lite Driver (when EMIF is in the system)

Applies to either path whenever the design includes External Memory Interfaces IP (`emif_io96b_*` / `emif_ph2` / board EMIF variation).

| Instance | IP | Notes |
|----------|----|--------|
| `emif_*` | `emif_io96b_*` (e.g. `emif_io96b_lpddr4`) or kit EMIF variation | Per board/memory type |
| `axil_driver_0` | `emif_ph2_axil_driver` (EMIF AXI-Lite Driver IP) | **Required with EMIF.** Drives IOSSM via AXI4-Lite |

### EMIF parameters (required)

| Parameter | Value | Notes |
|-----------|-------|--------|
| `PHY_MAINBAND_ACCESS_MODE_AUTOSET_EN` | `false` / `0` | Disable autoset so SYNC sticks |
| `PHY_MAINBAND_ACCESS_MODE` | **`SYNC`** | GUI: **Fabric Direct - User Clock Synchronous to PHY** |

Use `vds::set_property` (singular) for each. Do **not** leave Mainband Access Mode at `ASYNC`.

### Required connections

**AXI-Lite sideband (IOSSM):**

- `axil_driver_0.axil_driver_axi4_lite` → `emif_*.s0_axi4lite`
- Same clock to both: → `axil_driver_0.axil_driver_clk` **and** → `emif_*.s0_axi4lite_clock`
- Same reset to both: → `axil_driver_0.axil_driver_rst_n` **and** → `emif_*.s0_axi4lite_reset_n`

**Init / SYNC mainband clock+reset:**

- Reset Release IP `ninit_done` → `emif_*.core_init_n`  
  - If Reset Release is only in **top HDL**: **export** `emif_*.core_init_n` from VDS and wire to `ninit_done` at top.  
  - If Reset Release is inside VDS: connect `reset_release.ninit_done` → `emif_*.core_init_n`.
- SYNC mainband: **`s0_axi4_clock_out`** with associated reset **`s0_axi4_ctrl_ready`**. Keep them paired. Do **not** leave `s0_axi4_ctrl_ready` unconnected in SYNC mode.

If a secondary bank exposes `s1_axi4lite`, add another driver only when that interface is enabled. Default path is **`s0_axi4lite`**.

---

## VDS build steps

1. Create/open Quartus project and VDS system under `src/vds/<sys_name>/`.
2. **First** add `clock_in` (`altera_clock_bridge`) and `reset_in` (`altera_reset_bridge`). Connect clocks/resets (`connect_net`) from those bridges to every component; MM/IRQ via `connect_interface_net`.
3. **Branch: Nios present vs not**
   - **With Nios** — Path A (CPU / OCRAM / IRQ); optional `pipeline_mm_bridge` hub.
   - **Without Nios** — Path B (`pipeline_mm_bridge`; agents → `m0`; export `s0`; **export all IRQ/interrupt senders**); skip CPU/OCRAM/BSP/blink. Jump to generate (step 6).
4. **If EMIF present:** set Mainband Access Mode to `SYNC`; add `emif_ph2_axil_driver`; connect AXI-Lite + clock/reset; wire Reset Release `ninit_done` → `emif_*.core_init_n`; use `s0_axi4_clock_out` + `s0_axi4_ctrl_ready`.
5. Assign bases (lock `onchip_mem` at `0x0` when Nios present); assign remaining agents.
6. Generate with Altera interface attributes:
   - Tcl: `vds::generate_system -synthesis VERILOG -altera_pragmas`
   - MCP `vds_build` `generate`: if the tool cannot pass `-altera_pragmas`, use `vds_run_tcl` with the command above
7. Update project settings: `vds::update_project_setting -no_entity`
8. Confirm QSF has `VDS_FILE` / `VDS_IP_FILE` and **no** `QIP_FILE` for that system.
9. Spot-check a generated IP wrapper for `(* altera_interface=... *)` on clock/reset/Avalon ports.
10. **Ensure top-level HDL has Reset Release** (see below) and gates reset into the VDS Reset Bridge.

Use `vds::set_property` (singular) for IP params. Batch `set_properties` may not stick.

---

## Top-level Reset Release (required for every design)

Instantiate Altera **Reset Release IP** (`altera_s10_user_rst_clkgate`) in the **top-level HDL**. Gate the system reset with `ninit_done` (high during init, low when done):

```verilog
wire ninit_done;
wire sys_reset_n;

reset_release u_reset_release (
	.ninit_done (ninit_done)
);

assign sys_reset_n = reset_n & ~ninit_done;

<sys_name> u0 (
	.clk_clk         (clk),
	.reset_n_reset_n (sys_reset_n),
	/* other exports */
	/* if EMIF: .emif_core_init_n (ninit_done) — or connect inside VDS */
);
```

- Create variation via `ip-deploy` (output name e.g. `reset_release`, conduit `ninit_done`).
- Add `IP_FILE` for `src/ip/reset_release/reset_release.ip` to the QSF.
- Generate synthesis HDL with `qsys-generate` / compile-time IP regen.
- **If EMIF present:** also connect Reset Release **`ninit_done` → EMIF `core_init_n`** (export `core_init_n` from VDS when Reset Release lives only in top).

---

## Software (Nios present only: BSP + C source)

After VDS generate **with a Nios V CPU**, **always** create/generate the HAL BSP and write `software/blink/blink.c`. Stop there unless the user asks to build the application. **Skip this entire section for Path B (no Nios).**

### 1. HAL BSP

Prefer MCP `vds_bsp` (poll `get_job_status` if `pending`):

1. `create` — `bspType=hal`, `cpuInstance=cpu` (or actual CPU name), `bspFile=<project>/software/hal_bsp/settings.bsp`
2. `edit` / `set_properties` — set `hal.stdin`, `hal.stdout`, `hal.stderr` to `jtag_uart` when present
3. `generate` — produce BSP sources under `software/hal_bsp/`

CLI fallback:

```text
niosv-bsp -c --quartus-project=<proj>.qpf --qsys=<sys>.vds --type=hal --cmd="set_setting hal.stdin jtag_uart; set_setting hal.stdout jtag_uart; set_setting hal.stderr jtag_uart" software/hal_bsp/settings.bsp
niosv-bsp -g software/hal_bsp/settings.bsp
```

### 2. Blink C source only (`software/blink/blink.c`)

Write **only** this C file. Do **not** add `CMakeLists.txt`, do **not** run cmake/`niosv-app`, do **not** produce ELF or `onchip_mem.hex` unless the user asks.

```c
/*
 * LED blink + Hello World for Nios V HAL.
 * Toggles led_pio and prints the startup banner on JTAG UART.
 */

#include <stdio.h>
#include "system.h"
#include "altera_avalon_pio_regs.h"
#include "unistd.h"

int main(void)
{
	alt_u32 pattern = 0x1u;

	printf("Hello World!\n");

	while (1) {
		IOWR_ALTERA_AVALON_PIO_DATA(LED_PIO_BASE, pattern);
		pattern ^= 0x3; /* toggle LED bits; mask to PIO width if needed */
		usleep(250000); /* 250 ms */
	}

	return 0;
}
```

### 3. Build app + wire hex (only if user asks)

1. Create app CMake (or `niosv-app`), build ELF, run `elf2hex` so **`onchip_mem.hex`** covers the On-Chip Memory II span.
2. Point On-Chip Memory II at that hex:
   - `parameters:initMemContent` = 1
   - `parameters:useNonDefaultInitFile` = 1
   - `parameters:copyInitFile` = 1
   - `parameters:initializationFileName` = **absolute** path to `…/software/<app>/build/onchip_mem.hex`
3. Re-run `vds::generate_system -synthesis VERILOG -altera_pragmas`.
4. After software rebuilds, refresh hex + regenerate before bitstream compile.

Do **not** leave the default zeroed `*_onchip_mem.hex` as the boot image once an app build is requested.

---

## Project file checklist

- [ ] `VDS_FILE` + tagged `VDS_IP_FILE`s for the system
- [ ] **No** `QIP_FILE` for `gen/vds/<sys>/<sys>.qip`
- [ ] Clock Bridge (`altera_clock_bridge` / `clock_in`) present; exported; fans out to all IP clocks
- [ ] Reset Bridge (`altera_reset_bridge` / `reset_in`) present; exported; fans out to all IP resets
- [ ] Top HDL instantiates Reset Release and gates `reset_n` → VDS Reset Bridge
- [ ] `IP_FILE` for Reset Release variation
- [ ] System generated with `-altera_pragmas`; IP synth wrappers include `altera_interface` / `altera_intf_port`
- [ ] **(With Nios)** `dm_agent` on both managers; `timer_sw_agent` → `data_manager`
- [ ] **(With Nios)** On-Chip Memory II on both managers; `onchip_mem.s1` locked at `0x0`
- [ ] **(With Nios)** HAL BSP under `software/hal_bsp/`; stdin/stdout/stderr → `jtag_uart`
- [ ] **(With Nios)** `software/blink/blink.c` prints Hello World and blinks `led_pio`
- [ ] **(Without Nios)** `altera_avalon_mm_bridge` present; all control interfaces on `m0`; `s0` exported
- [ ] **(Without Nios)** all interrupt/IRQ sender interfaces exported (none left unconnected)
- [ ] No app CMake/ELF/hex unless the user asked
- [ ] **(If app built)** On-Chip Memory II init = software `onchip_mem.hex` (absolute path + copy)
- [ ] **(If EMIF)** `PHY_MAINBAND_ACCESS_MODE` = `SYNC`; autoset disabled
- [ ] **(If EMIF)** `emif_ph2_axil_driver` → `emif_*.s0_axi4lite`; AXI-Lite clock/reset wired
- [ ] **(If EMIF)** Reset Release `ninit_done` → `emif_*.core_init_n`
- [ ] **(If EMIF)** `s0_axi4_clock_out` + `s0_axi4_ctrl_ready` paired

---

## Pitfalls

| Symptom | Fix |
|---------|-----|
| Error 19021 same name for `.qip` and `.vds` | Remove system `QIP_FILE`; keep `VDS_FILE` only |
| Missing / wrong clock or reset export | Always use `altera_clock_bridge` + `altera_reset_bridge`; export their conduits to top |
| System resets before device init done | Add top-level Reset Release; gate `sys_reset_n = reset_n & ~ninit_done` |
| Init hex not found under IP install path | Use absolute `initializationFileName` |
| Softcore boots to NOP / no blink | Hex still zeros; enable non-default init + regenerate |
| `set_properties` appears saved but params unchanged | Use `vds::set_property` per parameter |
| No JTAG UART output | BSP stdin/stdout/stderr not set to `jtag_uart`; or printf missing `\n` |
| LED_PIO_BASE undefined | Add/export `led_pio` in VDS and regenerate BSP |
| Wrong on-chip RAM IP | Use `intel_onchip_memory` (On-Chip Memory II), not `altera_avalon_onchip_memory2` |
| `timer_sw_agent` unconnected | Connect `cpu.data_manager` → `cpu.timer_sw_agent` |
| No Avalon interface nodes in Node Finder / RTL Analyzer | Regenerate with `-altera_pragmas` |
| EMIF `s0_axi4lite` unconnected | Add `emif_ph2_axil_driver` → `s0_axi4lite` (+ matching clock/reset) |
| EMIF still ASYNC / wrong mainband clocks | Autoset=0, mode=`SYNC`; use `s0_axi4_clock_out` + `s0_axi4_ctrl_ready` |
| EMIF `core_init_n` floating | Connect Reset Release `ninit_done` → `core_init_n` |
| Mainband logic reset/clock mismatch | Keep `s0_axi4_ctrl_ready` paired with `s0_axi4_clock_out` |
| Control agents dangling / many exported MM slaves (no Nios) | One `altera_avalon_mm_bridge`; agents → `m0`; export only `s0` |
| External host cannot reach peripherals | Confirm `pipeline_mm_bridge|s0` exported and clocked/reset with control domain |
| IRQ senders unconnected / generate warnings (no Nios) | Export every interrupt/IRQ interface for the external host; do not leave them dangling |
| External host never sees peripheral IRQs | Confirm each IRQ sender is exported (and wired at top / parent subsystem) |
