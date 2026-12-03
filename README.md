# chipper

a CHIP-8 interpreter that runs in the browser. the emulator core grew into Khatam-V's web player

**[▶ Run it in your browser](https://hexa3.github.io/chipper/)** · [writeup](https://sheheryar.xyz/chipper/) · [▶ Play Starfall on Khatam-V](https://hexa3.github.io/khatam-v/) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/corax-test.png" width="700" alt="chipper running the Corax+ opcode test: every opcode marked as passing, with the ROM picker, pause, reset, speed slider and the on-screen hex keypad below">

*the Corax+ opcode test, every opcode ticked. the keypad at the bottom is for phones*

## What is it?

[CHIP-8](https://en.wikipedia.org/wiki/CHIP-8) is a tiny virtual machine from the 70s, made so people could write games for the [COSMAC VIP](https://en.wikipedia.org/wiki/COSMAC_VIP) without writing raw machine code. 35 opcodes, a 64x32 screen, 16 keys and one beep. its basically the "hello world" of emulators.

chipper started as a C/SDL2 version (its still in `native/`), then i moved the core to JavaScript so it runs on a web page, including on phones.

## Features

- the full base CHIP-8 instruction set (35 opcodes)
- original COSMAC VIP quirks: VF reset, shifts that use VY, display wait, and FX55/FX65 that increment I
- a fixed 60 Hz timer with a square wave beep
- keyboard input (`1234 / QWER / ASDF / ZXCV`) and an on-screen keypad for touch screens
- built-in test ROMs, plus loading ur own `.ch8` file
- adjustable instructions per frame, pause and reset
- `?rom=` in the URL picks a ROM, like [`?rom=3-corax+.ch8`](https://hexa3.github.io/chipper/?rom=3-corax+.ch8)

it passes the IBM logo, Corax+ and Flags tests from [Timendus/chip8-test-suite](https://github.com/Timendus/chip8-test-suite).

<img src="docs/ibm-logo.png" width="700" alt="The IBM logo test ROM drawn on chipper's 64x32 screen">

*the IBM logo. if this one draws, ur clear, jump, draw and a couple of register opcodes work*

## Where it went next: Khatam-V

the emulator core grew into Khatam-V's web player. [Khatam-V](https://github.com/hexa3/khatam-v) is my game console on one Tiny Tapeout chip, with a RISC-V CPU, a GPU that draws islamic star patterns with no framebuffer, and a sound chip.

i kept chipper's page (canvas, keypad, sound, the fixed timestep loop and the file loader) and swapped the CHIP-8 core for one that copies the Verilog: the CPU, the SPI flash timing, the GPU and the sound chip, all counted in 25 MHz clocks.

<img src="docs/khatam-v-player.png" width="700" alt="The Khatam-V web player running Starfall: blue eight-pointed stars on white, a yellow falling star and an orange lantern at the bottom">

*Starfall on the Khatam-V web player. [play it here](https://hexa3.github.io/khatam-v/), the code is in [khatam-v/web](https://github.com/hexa3/khatam-v/tree/main/web)*

## Files

| path | what it is |
|---|---|
| [`index.html`](index.html) | web UI: canvas, controls, keypad and sound |
| [`chip8.js`](chip8.js) | interpreter core |
| [`native/chip8.c`](native/chip8.c) | the original C/SDL2 version |
| [`roms/`](roms) | test ROMs from Timendus/chip8-test-suite (GPL-3.0) |

## Running it locally

```sh
python3 -m http.server   # then open http://localhost:8000
```

native version (needs [SDL2](https://www.libsdl.org/)):

```sh
gcc -O2 native/chip8.c -o chip8 $(pkg-config --cflags --libs sdl2)
./chip8 roms/2-ibm-logo.ch8
```

## Acknowledgments

test ROMs and a lot of the quirk docs come from [Timendus/chip8-test-suite](https://github.com/Timendus/chip8-test-suite). huge props, its the best way to find out ur emulator is lying to u.

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/chipper)
