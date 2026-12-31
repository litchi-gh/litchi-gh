# Hi, I'm litchi 🔧

[日本語](https://github.com/litchi-gh)

I build and tinker with all kinds of things as a hobby: electronics, retro computers, and above all **pocket computers**. My all-time favorite is the SHARP **PC-E500**. The avatar is my dog 🐶

- 🧮 **Pocket computers**: an emulator, an assembler, a VS Code extension, games and a ROM dumper — a full toolkit for the PC-E500. Lately I've been branching out to the PC-G850 series too
- 🔌 **Electronics**: designing boards around the ESP32 and Raspberry Pi Pico, and making old hardware usable on today's PCs
- 🤖 **Building with AI**: with AI as my partner, I'm finally turning the ideas I've been sitting on for years into real things
- 🎬 **Videos**: I post walkthroughs of what I build and gameplay videos on YouTube
- 🛠️ **Not done until it's used**: I fix my tools by writing real games with them, and check the emulator against real hardware

📮 X: [@litchi_dev](https://x.com/litchi_dev)　🎬 YouTube: [ライチ開発部](https://www.youtube.com/@%E3%83%A9%E3%82%A4%E3%83%81%E9%96%8B%E7%99%BA%E9%83%A8) (both mostly in Japanese)

---

## 🌐 Try it in your browser

Nothing to install. **PokeComE500Web** runs without a ROM, on PCs and phones.

### ▶ [Open the PC-E500](https://e500web.github.io/)　🏁 [Play PokeRacer](https://e500web.github.io/?bin=https://raw.githubusercontent.com/litchi-gh/pc-e500_games/main/Assembler/PokeRacer/POKERACE.BIN&view=game)

<a href="https://e500web.github.io/"><img src="https://raw.githubusercontent.com/e500web/e500web.github.io/main/images/main.png" width="480" alt="PokeComE500Web running a racing game"></a>

| Web app | Description | Browser |
|---|---|---|
| **[PokeComE500Web](https://e500web.github.io/)**<br>PC-E500 emulator ([source](https://github.com/e500web/e500web.github.io)) | Runs BASIC and machine code. Share programs as a URL or QR code, record video, play with a gamepad. You can also use your own ROM | PC, phone |
| **[BeepDump Web](https://e500web.github.io/romdump/)**<br>PC-E500 ROM dumper ([source](https://github.com/e500web/romdump)) | Drop in a recording of the ROM played through the buzzer and get a ROM file back. Experimental | Chrome on a PC |
| **[G850 Transfer Web](https://g850web.github.io/transfer/)**<br>PC-G850 file transfer ([source](https://github.com/g850web/transfer)) | Sends and receives BASIC, machine code and source files over 11-pin USB serial. The web version has not been tested on real hardware yet | Chrome / Edge on a PC |
| **[G850 RomDump Web](https://g850web.github.io/romdump/)**<br>PC-G850 ROM dumper ([source](https://github.com/g850web/romdump)) | Dumps the ROM over 11-pin USB serial. The web version has not been tested on real hardware yet | Chrome / Edge on a PC |

Your ROMs, recordings and dumps are never uploaded anywhere.

## SHARP PC-E500 series

<img src="https://raw.githubusercontent.com/litchi-gh/pc-e500_emulator_pockecom/main/app/manual/images/window-body.png" width="480" alt="PokeComE500 (PC-E500)">

| Project | Description |
|---|---|
| **[PokeComE500](https://github.com/litchi-gh/pc-e500_emulator_pockecom)**<br>Emulator | Runs the PC-E500 series on a PC with the original ROM. Emulates everything from the CPU (SC62015) to the LCD, keys and peripherals. GUI on Windows / Ubuntu, plus a command line and an MCP server for AI tools |
| **[PC-E500 DevTools](https://github.com/litchi-gh/pc-e500_tools)**<br>VS Code extension, assembler | Write code in VS Code, run and debug it in the emulator, then send it to the real machine. Includes the `e500asm` cross assembler, a disassembler, a handbook and hardware/ROM analysis docs (in Japanese) |
| **[PC-E500 Games](https://github.com/litchi-gh/pc-e500_games)**<br>Machine code, BASIC | "PokeRacer", a behind-the-car racing game, "KAMIHIKOU", a paper-plane flight through a wireframe tunnel, and more |
| **[BEEP ROMDump](https://github.com/litchi-gh/pc-e500_beep_romdumper)**<br>ROM dumper | Dumps the ROM with no peripherals: the pocket computer plays its ROM through the buzzer, you record it with a smartphone, and the PC app turns the recording back into a ROM file |
| **[PC-E500 on Tang Nano 20K](https://github.com/litchi-gh/pc-e500_fpga)**<br>FPGA | An SC62015 written from scratch in Verilog, running the original ROM on a Tang Nano 20K. OLED display, BEEP, and SAVE / LOAD to microSD (CE-140F compatible) work on the real board. Development has ended |

## SHARP PC-G850 series

<img src="https://raw.githubusercontent.com/litchi-gh/pc-g850_emulator_pockecom/main/app/manual/images/window-body.png" width="480" alt="PokeComG850 (PC-G850V)">

| Project | Description |
|---|---|
| **[PokeComG850](https://github.com/litchi-gh/pc-g850_emulator_pockecom)**<br>Emulator | Runs the PC-G850 series on a PC with the original ROM. Emulates everything from the CPU (Z80) to the LCD, keys and the 11-pin interface. ROMs of the PC-E200 family, PC-G813 and PC-G815 run too. Its window matches PokeComE500 |
| **[PC-G850 DevTools](https://github.com/litchi-gh/pc-g850_tools)**<br>VS Code extension, assembler | Run and debug ASM, BASIC and C in the emulator. Includes the `g850asm` Z80 cross assembler, a disassembler, apps for 11-pin transfer and ROM dumping, and a Z80 assembly course (in Japanese) |
| **[PC-G850 Games](https://github.com/litchi-gh/pc-g850_games)** | PokeRacer, ported to the PC-G850 / G850S / G850V / G850VS |

## Electronics and hardware

| Project | Description |
|---|---|
| **[SR510 Label](https://github.com/litchi-gh/SR510Label)** | An unofficial label app that drives the KING JIM TEPRA PRO SR510 from Windows 11 over WinUSB. The official driver only supports 32-bit Windows |
| **[Dreamcast keyboard to USB](https://github.com/litchi-gh/pico_dc_keybord_convert)** | Firmware for a Raspberry Pi Pico / RP2040-Zero that turns the Dreamcast HKT-4000 keyboard into a USB keyboard for PCs |
| **[OpenWrt for Archer C3150 V2](https://github.com/litchi-gh/openwrt-tplink-archer-c3150-v2)** | An experimental OpenWrt port to the TP-Link Archer C3150 V2, with a staged, recovery-first installer |

I'm also building a "next-generation pocket computer" board that runs the PC-E500 on an ESP32-S3. The source will be published later.

---

<sub>These are personal projects, not affiliated with SHARP, KING JIM or any other company.</sub>
