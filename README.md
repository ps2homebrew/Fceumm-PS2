# Fceumm-PS2

A PlayStation 2 port/fork of **FCEUmm**, a Nintendo Entertainment System (NES) / Famicom emulator based on FCEU.

## Features

- NES / Famicom ROM emulation on PlayStation 2
- Support for common mappers and game formats
- Standard PS2 controller (DualShock 2) input support
- Save state and SRAM support *(adjust as needed)*
- Configurable video/audio settings *(adjust as needed)*

## Requirements

To run this emulator on a PS2:
- A PlayStation 2 console with homebrew access (e.g., FreeMcBoot, wLaunchELF) or a PS2 emulator (e.g., PCSX2)
- Legal backups of your own NES/Famicom ROMs

To build from source:
- [PS2SDK](https://github.com/ps2dev/ps2sdk) / ps2dev toolchain
- `make` and standard build tools

## Installation & Usage

1. Download or compile the `.elf` file.
2. Copy the `.elf` file and your NES ROMs to a USB drive, HDD, or memory card.
3. Launch the `.elf` file using **wLaunchELF** or your preferred PS2 homebrew loader.
4. Browse to your ROM file and select it to start playing.

## Controls

| PS2 Button | NES Button |
| :--- | :--- |
| D-Pad | D-Pad |
| Cross (X) | A |
| Square (□) | B |
| Start | Start |
| Select | Select |

*(Update this table if your build uses custom menu shortcuts or mappings.)*

## Building from Source

```bash
git clone [https://github.com/jigargajjar1812-code/Fceumm-PS2.git](https://github.com/jigargajjar1812-code/Fceumm-PS2.git)
cd Fceumm-PS2
make
