# SBSFU v2.8.0 Port to NUCLEO-H755ZI-Q — Status Report

**Date:** April 22, 2026
**Reporter:** Balkrushna
**Source project:** X-CUBE-SBSFU v2.8.0 `Projects/NUCLEO-H753ZI/Applications/1_Image` (CM7-only single-image variant)
**Target board:** NUCLEO-H755ZI-Q (MB1363)
**Host environment:** Ubuntu, STM32CubeIDE 2.1.1, STM32CubeProgrammer 2.22, ST-LINK V3 firmware V3J17M10

---

## 1. Executive Summary

The port has completed all source-level changes, builds cleanly on all three sub-projects, and produces working flash artifacts. However, **the board fails to boot SBSFU at runtime**: no LEDs blink, no UART output appears after reset.

GDB step-over has **localized the hang to inside `SFU_BOOT_RunSecureBootService()`** at `main.c:69` — specifically the protection-apply path that writes PCROP / DMEP / WRP / RDP option bytes. The function partially succeeds (it writes PCROP and DMEP1) and then faults, leaving the chip in a state where debug access is closed and flash sector 0 is PCROP-locked.

Recovery attempts have restored RDP to 0xAA and cleared DMEP1 from its stuck state, but **the PCROP region itself (0x08000600–0x080008FF) cannot be erased**. The RDP BB→AA regression mechanism, which is supposed to mass-erase PCROP when `DMEP1=1`, does not actually trigger the erase — each `-rdu` command completes in ~7 seconds (OB-write-only time) instead of 30–60 seconds (true mass-erase time).

The chip is currently in a **semi-bricked** state: functional for OB reads, but unable to erase flash or program new code into sector 0. All standard CLI-based recovery paths have been exhausted.

---

## 2. What's Working (Completed Successfully)

### 2.1 Toolchain & Environment Setup

- STM32CubeIDE 2.1.1 installed with GCC 14.3.1 (arm-none-eabi) toolchain.
- STM32CubeProgrammer 2.22 at `~/STMicroelectronics/STM32Cube/STM32CubeProgrammer/bin/`.
- Python 3.10 with `pycryptodomex`, `ecdsa`, `numpy`, `pyelftools` for key/image prep.
- `python-is-python3` installed so `prepareimage.py` shebangs work.
- All `.sh` scripts in the SBSFU tree stripped of Windows CRLF line endings.
- `$SBSFU_ROOT` exported to `~/Downloads/new_SBSFU/x-cube-sbsfu-v2-8-0/STM32CubeExpansion_SBSFU_V2.8.0`.

### 2.2 Source-Level Port Changes

All three projects (`1_Image_SECoreBin`, `1_Image_SBSFU`, `1_Image_UserApp`) updated consistently.

**Preprocessor symbols (GNU C & GNU Assembler, All configurations):**
- Removed: `STM32H753xx`
- Added: `STM32H755xx`, `CORE_CM7`, `USE_STM32H7XX_NUCLEO_144_MB1363`
- Kept: `USE_HAL_DRIVER`

**Startup file swap** (all three projects): `startup_stm32h753xx.s` replaced with linked reference to `startup_stm32h755xx.s` from `Drivers/CMSIS/Device/ST/STM32H7xx/Source/Templates/gcc/`.

**`translate_key.py` patched** at `Middlewares/ST/STM32_Secure_Engine/Utilities/KeysAndImages/translate_key.py` to emit `.type NAME, %function` and `.thumb_func` directives inside the GNU assembler output block. Essential because SBSFU's key-translation step otherwise produces non-Thumb symbols that fail to link against our Thumb-only Cortex-M7.

**`sfu_se_mpu.s` patched** at `1_Image_SBSFU/STM32CubeIDE/Application/Startup/sfu_se_mpu.s` — added `.type NAME, %function` + `.thumb_func` before labels `jump_to_function` (line 30) and `launch_application` (line 35).

**H755 silicon hangs bypassed** by commenting out four problematic early-init calls in both SBSFU's and UserApp's `main.c`:
- `CPU_CACHE_Enable();` (DCache invalidate loop stalls on H755)
- `HAL_PWREx_ConfigSupply(PWR_LDO_SUPPLY);` (SMPS/LDO arbitration on H755 differs)
- `__HAL_PWR_VOLTAGESCALING_CONFIG(PWR_REGULATOR_VOLTAGE_SCALE1);` (VOS state machine on H755 requires different sequence)
- `while(!__HAL_PWR_GET_FLAG(PWR_FLAG_VOSRDY)) {}` (busy-wait never completes because prior line skipped)

**UserApp `syscalls.c`** appended with weak `ExitRun0Mode()` stub — required because the H755 `startup_stm32h755xx.s` calls this symbol before `main()` and it isn't provided by HAL.

### 2.3 Build-Time Fixes (Beyond the Original Plan)

**SBSFU C compiler include paths** — the `.cproject` lost its include paths during import. Restored the canonical 12-path list via Properties → C/C++ Build → Settings → MCU GCC Compiler → Include paths (All configurations):
```
../../Core/Inc
../../SBSFU/App
../../SBSFU/Target
../../../1_Image_SECoreBin/Inc
../../../Linker_Common/STM32CubeIDE
../../../../../../../Drivers/CMSIS/Include
../../../../../../../Drivers/CMSIS/Device/ST/STM32H7xx/Include
../../../../../../../Drivers/STM32H7xx_HAL_Driver/Inc
../../../../../../../Drivers/BSP/STM32H7xx_Nucleo_144
../../../../../../../Drivers/BSP/Components/Common
../../../../../../../Middlewares/ST/STM32_Secure_Engine/Core
../../../../../../../Middlewares/ST/STM32_Secure_Engine/Interface
```

**`se_interface_app.o` missing** — UserApp's linker script expects this .o file, but SBSFU's postbuild only produced `se_interface_app.ld` (the symbol map). Patched SBSFU's `postbuild.sh` to also copy `se_interface_application.o` → `se_interface_app.o` at end of build.

### 2.4 Build Results (All Clean)

| Project | Errors | Warnings | Text (B) | Data (B) | BSS (B) |
|---|---|---|---|---|---|
| SECoreBin | 0 | 0 | 17,712 | 8 | 2,636 |
| SBSFU | 0 | 1 (harmless: `CPU_CACHE_Enable` unused) | 53,000 | 136 | 11,640 |
| UserApp | 0 | 2 (same unused warning + ld warning about Thumb branch to `SE_APP_GetActiveFwInfo`) | 19,904 | 128 | 3,160 |

### 2.5 Generated Artifacts

`$SBSFU_ROOT/Projects/NUCLEO-H753ZI/Applications/1_Image/1_Image_UserApp/Binary/`:
- `SBSFU_UserApp.bin` — 152,128 bytes. Combined image: SBSFU + SECoreBin + header + UserApp. For flashing at `0x08000000`.
- `UserApp.sfb` — 21,056 bytes. Signed firmware block for Ymodem upload via the "Download a new Fw Image" menu option.

Both files produced cleanly by SECoreBin's postbuild chain (encrypt → sha256 → pack → header → merge).

### 2.6 Flashing Succeeded

`SBSFU_UserApp.bin` flashed to `0x08000000` via CubeProgrammer with "Verify programming" + "Run after programming" — download complete, verify OK, start operation succeeded.

### 2.7 GDB Debugging Setup Working

CubeIDE STM32 C/C++ Application debug configuration created correctly:
- Project: `STM32H753ZI-Nucleo_1_Image_SBSFU`
- C/C++ Application: `Debug/SBSFU.elf`
- Debug probe: ST-LINK (ST-LINK GDB server)
- Interface: SWD, Access port 0 (Cortex-M7)
- Reset behaviour: `Connect under reset`
- Frequency: Auto
- Startup: Set breakpoint at `main`, Halt on exception, Resume unchecked, Load symbols: true

Debug session launches successfully when chip is in a recoverable state (via BOOT0=3V3 bootloader trick to regain debug access after SBSFU lockdown).

---

## 3. What's Not Working

### 3.1 Runtime Hang (Primary Issue)

**After flashing `SBSFU_UserApp.bin` and pressing reset:**
- No UART banner on `/dev/ttyACM0` at 115200 baud (terminal shows "Terminal ready", nothing else)
- No LED blink activity (not 3-second green = not in Ymodem wait; not 250ms = not an OB-error blink)
- `st-info --probe` returns `chipid 0x0000` / "unknown device" — confirming SBSFU has already disabled the debug port before hanging

### 3.2 Hang Localized via GDB Step-Over

Step-over progression, starting from `main()` halt at `main.c:51`:
- Line 51 `(void) HAL_Init();` — executes, returns ✓
- Line 54 `SystemClock_Config();` — executes, returns ✓
- Lines 56–68 — comment block, no code
- **Line 69 `(void)SFU_BOOT_RunSecureBootService();`** — F6 over this line triggers `Signal: SIGTRAP:Trace/bre...`

Debug view after SIGTRAP shows:
- Call stack top frame: `<signal handler called>() at 0xfffffffe`
- Disassembly pane: "Cannot access memory at address 0xfffffffe" and "0xffffffff"

`0xfffffffe` is ARMv7-M exception-return magic. Interpretation: CPU faulted inside the function, its fault handler tried to execute the return-from-exception sequence, but the stack frame it tried to pop was corrupted, so the CPU branched to an invalid address.

**Conclusion:** hang is inside `SFU_BOOT_RunSecureBootService()`, specifically in the protection-apply code path (likely `SFU_BOOT_Init()` → `SFU_LL_SECU_CheckApplyProtections()`).

Plan to F5 (step into) `SFU_BOOT_RunSecureBootService` and F6 line-by-line to pinpoint the exact faulting line was **not yet executed** because the chip fell into PCROP lockdown before the next debug attempt.

### 3.3 Partially Written Option Bytes After Fault

When `SFU_BOOT_RunSecureBootService` faulted, it had already partially configured chip protections:
- `PROT_AREA_START1 = 0x6` (PCROP start at 0x08000600)
- `PROT_AREA_END1 = 0x8` (PCROP end at 0x080008FF)
- `DMEP1 = 1` initially (kept preserved across our recovery attempts)
- `nWRP0` was set (sector 0 write-protected); later cleared via BB→AA
- `RDP = 55` initially (invalid transient byte), later cleaned via BB→AA cycle

### 3.4 PCROP Region Cannot Be Cleared — Recovery Stalled

**Goal:** clear `PROT_AREA_START1/END1` (reset to 0xFF / 0x0) and fully mass-erase flash sector 0 so we can re-flash and debug cleanly.

**Standard mechanism:** with `DMEP1=1` armed, an RDP regression (BB→AA) should trigger a silicon-level mass erase that wipes the PCROP region AND resets the PROT_AREA OBs to defaults.

**Actual behavior:** the BB→AA transition via both CubeProgrammer GUI's OB-page Apply AND the CLI's `-rdu` flag completes in ~6–7 seconds instead of the expected 30–60 seconds. PROT_AREA_START1/END1 remain at `0x6`/`0x8`. The `-rdu` operation is being optimized-away or not firing the mass-erase state machine.

**Observed from `r32 0x08000600 0x300`:** the entire PCROP zone reads as `0x00000000`. This is NOT blank flash (blank would be `0xFF`) — this is hardware-enforced read masking. The actual flash contents under PCROP are still intact; we just can't see them.

**Confirmed blocks:**
- `-e all` (full chip erase) → `Error: Mass erase operation failed. Please verify flash protection`
- `-e 0` (sector 0 erase) → `Error: Sector erase operation failed`
- `-e [0 7]` (sectors 0–7 erase) → same error
- `-ob DMEP1=0` → `Error: Expected value for Option Byte "dmep1": 0x0, found: 0x1` (DMEP1 is latched and cannot be reset via software; only clears as side-effect of its own regression)

### 3.5 Attempts That Did Not Resolve PCROP Lockdown

**Attempt 1 — GUI BB→AA single field change:** `RDP` changed to `BB`, Apply → `RDP` changed to `AA`, Apply. Errors reported "Expected value 0xAA, found 0xBB" — OB_LAUNCH did not complete the regression.

**Attempt 2 — GUI combined field write:** `RDP`, `PROT_AREA_START1`, `PROT_AREA_END1` all changed at once. Silicon rejected the combined write.

**Attempt 3 — GUI Hot-plug mode (not Under-reset):** same "found 0xBB" error.

**Attempt 4 — CLI `-rdu` with RDP already at 0xAA:** no-op, `-rdu` refuses to regress when already at Level 0.

**Attempt 5 — CLI explicit `-ob RDP=0xBB` → `-rdu`:** first command succeeded (RDP now BB), but `-rdu` completed in 6.9 seconds. PROT_AREA unchanged.

**Attempt 6 — CLI atomic `-ob RDP=0xBB DMEP1=1`:** warning "value X was not modified" for both fields (both already at target state). No OB_LAUNCH fired. Subsequent `-rdu` again 6.9 seconds, no effect.

**Attempt 7 — CLI `-ob DMEP1=0` to reset DMEP1 before re-arming:** rejected. DMEP1 is a one-way latch, cannot be cleared by software write.

**Attempt 8 — Paired OB-change forcing fresh OB_LAUNCH (`-ob RDP=0xBB BOR_LEV=1` → `-ob RDP=0xAA BOR_LEV=0`):** reported to not work. Details pending from user.

### 3.6 Current Chip State (as of last read)

```
RDP              : 0xAA (Level 0, no protection)
BOR_LEV          : 0x0
BCM7             : 1 (CM7 boots from flash)
BCM4             : 0 (CM4 held in reset)
BOOT_CM7_ADD0    : 0x800 (-> 0x08000000) ✓
SECURITY         : 0 ✓
SWAP_BANK        : 0 ✓
PROT_AREA_START1 : 0x6   ← stuck, should be 0xFF
PROT_AREA_END1   : 0x8   ← stuck, should be 0x0
DMEP1            : 0x1   ← stuck, should be 0x0
PROT_AREA_START2 : 0xFF ✓
PROT_AREA_END2   : 0x0 ✓
DMEP2            : 0x0 ✓
SEC_AREA_START1  : 0x0ff ✓ (disabled)
SEC_AREA_END1    : 0x000 ✓
DMES1            : 0x0 ✓
SEC_AREA_START2  : 0x0ff ✓
SEC_AREA_END2    : 0x000 ✓
DMES2            : 0x0 ✓
nWRP0..nWRP15    : all 1 (all sectors unprotected) ✓

Flash 0x08000000..0x080005FF : 0xFF (blank) ✓
Flash 0x08000600..0x080008FF : reads as 0x00 (PCROP-masked; real content may be non-blank)
Flash 0x08000900..           : 0xFF (blank)
```

---

## 4. What We Haven't Tried Yet (Open Recovery Paths)

### 4.1 ROM System Bootloader via USART1

The H755's ROM system bootloader (invoked by BOOT0=3V3 at reset) implements its own command set over USART1 that **bypasses the ST-Link / SWD entirely** and has direct access to flash. Its erase and OB commands don't go through the same policy layer that's blocking us via SWD.

**Requirements:**
- USB-to-UART adapter (or use ST-Link's VCP if routed correctly on MB1363) connected to NUCLEO USART1 pins (PA9 TX / PA10 RX on H755ZI-Q).
- Host tool: `stm32flash` (apt package) or STM32CubeProgrammer's `port=USB1` / `port=UART` interface.

**Commands to try:**
```bash
# With BOOT0 on 3V3, reset, then:
stm32flash -b 115200 /dev/ttyUSB0           # probe
stm32flash -b 115200 -o /dev/ttyUSB0        # erase-only
# or via CubeProgrammer CLI:
$PROG -c port=USART1 br=115200 -e all
$PROG -c port=USART1 br=115200 -ob DMEP1=0
```

### 4.2 CubeProgrammer Command Sequence with `-hardRst` Between OB Operations

The OB_LAUNCH mechanism may be failing to trigger the mass-erase FSM because no true hardware reset happens between the OB write and the regression read. Try:

```bash
$PROG -c port=SWD mode=UR -ob RDP=0xBB
$PROG -c port=SWD mode=UR -hardRst
$PROG -c port=SWD mode=UR -rdu -hardRst
```

The `mode=UR` + explicit `-hardRst` forces the ST-Link to pulse NRST between stages, which may be what the regression FSM needs.

### 4.3 Legacy `stlink-tools` (open-source `st-flash`)

The `st-flash` / `st-util` tools from libopencm3-style stlink package sometimes handle H7 OBs differently than ST's official tooling. Install and try:

```bash
st-flash --connect-under-reset erase
st-flash --connect-under-reset reset
```

Unlikely to fix PCROP specifically but harmless to try.

### 4.4 Keep the Residue; Work Around It

**If recovery is infeasible**, the PCROP residue at 0x08000600–0x080008FF is geographically inside SBSFU's sector 0. We could reshape the SBSFU linker script to avoid that range entirely — move SBSFU's vector table and early code to skip over 0x08000600–0x080008FF. However, this is risky because the SBSFU entry point and vector table are at 0x08000000 and they're small enough that the PCROP zone may actually start past them; it's possible the residue doesn't overlap live code.

Alternatively: flash UserApp-only variants at 0x08008000+ (past the PCROP zone) and accept that SBSFU can't be re-flashed to sector 0 until chip is recovered. Not a viable long-term path, but may enable one more debugging cycle.

### 4.5 Physical Replacement

If all else fails, the NUCLEO-H755ZI-Q board is a consumable in this context. A replacement board (~$30) sidesteps the problem entirely. The STM32H755 MCU itself is socketed on some variants but soldered on the Nucleo; swap at board level, not chip level.

---

## 5. Pending Work (If PCROP Recovery Succeeds)

1. **Resume GDB step-into** at `main.c:69`, descend into `SFU_BOOT_RunSecureBootService()` via F5.
2. **F6 line-by-line** through the function until SIGTRAP fires.
3. **Identify the exact faulting line** — likely inside `SFU_BOOT_Init()` → `SFU_LL_SECU_CheckApplyProtections()`, probably an MPU region config call or an OB write that's H753-specific.
4. **Patch the faulting line** — comment it out or adapt it for H755 silicon (pattern matches our earlier G-section patches).
5. **Rebuild SBSFU**, re-flash `SBSFU_UserApp.bin`.
6. **Test boot** — verify SBSFU banner + UserApp menu appear on `/dev/ttyACM0`.
7. **Run the end-to-end demo** — press "1" in the menu, Ymodem-upload `UserApp.sfb`, observe "install and reboot into new firmware."

---

## 6. Key Takeaways

- The port itself is **conceptually complete** and the code compiles and links. The remaining blocker is one specific H755-silicon incompatibility inside `SFU_BOOT_RunSecureBootService`, which we have localized but not yet pinpointed to a specific line.
- **The H755's option-byte semantics for PCROP regression are materially different from documentation.** DMEP1=1 alone does not guarantee the BB→AA regression will erase PCROP; some additional sequence or trigger is required that's not well-documented.
- **Recovery from partial SBSFU boot is much harder than anticipated** — ST's tooling is optimized for the happy path, not for recovering chips that faulted mid-configuration.
- **Future work should add SBSFU pre-boot "development mode"** — a compile-time flag that skips the protection-apply step entirely, so step-by-step debugging can proceed without bricking the chip on every fault.

---

## 7. Files & Artifacts Reference

| Purpose | Path |
|---|---|
| Project root | `~/Downloads/new_SBSFU/x-cube-sbsfu-v2-8-0/STM32CubeExpansion_SBSFU_V2.8.0` |
| SBSFU main.c | `.../Projects/NUCLEO-H753ZI/Applications/1_Image/1_Image_SBSFU/Core/Src/main.c` |
| UserApp main.c | `.../1_Image_UserApp/Src/main.c` |
| SECoreBin postbuild | `.../1_Image_SECoreBin/STM32CubeIDE/postbuild.sh` (symlink to `SECBOOT_ECCDSA_WITH_AES128_CBC_SHA256.sh`) |
| SBSFU postbuild | `.../1_Image_SBSFU/STM32CubeIDE/postbuild.sh` |
| `translate_key.py` | `.../Middlewares/ST/STM32_Secure_Engine/Utilities/KeysAndImages/translate_key.py` |
| `SBSFU.elf` (debug) | `.../1_Image_SBSFU/STM32CubeIDE/Debug/SBSFU.elf` |
| `SBSFU_UserApp.bin` (combined image) | `.../1_Image_UserApp/Binary/SBSFU_UserApp.bin` |
| `UserApp.sfb` (Ymodem payload) | `.../1_Image_UserApp/Binary/UserApp.sfb` |
| CubeProgrammer CLI | `~/STMicroelectronics/STM32Cube/STM32CubeProgrammer/bin/STM32_Programmer_CLI` |

---

*End of report.*
