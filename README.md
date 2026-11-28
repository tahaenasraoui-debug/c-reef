# c-reef

[![CI](https://github.com/tahaenasraoui-debug/c-reef/actions/workflows/ci.yml/badge.svg)](https://github.com/tahaenasraoui-debug/c-reef/actions/workflows/ci.yml)
![Language](https://img.shields.io/badge/Language-C99-00599C?style=flat-square&logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-FCC624?style=flat-square&logo=linux&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(libc%20%2B%20libm)-success?style=flat-square)
![FPS](https://img.shields.io/badge/Framerate-30%20FPS-00C7B7?style=flat-square)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**`c-reef`** is a zero-dependency, 30 FPS Linux and Windows terminal ASCII aquarium written in pure **C99**. It features a flicker-free double-buffered ANSI rendering engine, 12 marine species (10 fish + 2 benthic invertebrates) with custom autonomous physics, swaying sinusoidal kelp forests, rising air bubbles, and a built-in **procedural underwater acoustics synthesizer** (100% natural, instrument-free ocean surf and bubble physics on Linux).

---

## Visual Preview

```text
                                 /|
   ><>  ><>                 ____/ |_____
     ><>                   /  o         \______===>          .
                          |   \____  ___/                   o
          _.-""\           \_______|_/                       .
        .' |   |`>==<                                       (
       < (o| | | )==<                      / \               )
        `'-|___|/                         /   \             {
                                         | o o |             }
  {              _.-""""-._              / / | \ \          (     (\       /)
   }            < (o)(o)   >==<         ( ( ( ) ) )          )     \.-'""'-./
  (              `'-....-'`                                 {     < ( o  o ) >
.__}_~._O_~._.~_._~.___o_~._@_.~_._~.__._~_O_.__~._._~_o_.__.}__~_._/'-.__.-'\_
~._~_o_._.~_@._~_.__.~_._~_O_._~_.__~_._~_._o_~_.__._~_._@_.~_._~_./ /  ||  \ \
```

---

## Key Features

* **Zero External Dependencies:** Built strictly with standard C99, `<math.h>`, POSIX system calls (`ioctl`, `sigaction`, `clock_nanosleep`, `write`) on Linux, and native Win32 Console APIs (`ENABLE_VIRTUAL_TERMINAL_PROCESSING`, `SetConsoleOutputCP`, `GetConsoleScreenBufferInfo`, `QueryPerformanceCounter`) on Windows. No `ncurses` required.
* **Zero-Flicker Alternate Screen Rendering:** Maintains separate 2D character and ANSI color matrices in memory. Renders inside the terminal's alternate screen buffer (`\x1b[?1049h`) with explicit per-row coordinate addressing (`\x1b[row;1H`) and single-pass writes—eliminating flicker and line-wrap scrolling.
* **True Sprite Transparency & Edge Clipping:** Internal whitespace (`' '`) inside multi-line sprite bounding boxes never overwrites background kelp, rising bubbles, or overlapping fish. Sprites enter and exit terminal borders seamlessly.
* **Dynamic Terminal Resizing:** Adapts in real time via `SIGWINCH` (`ioctl`) on Linux and console buffer polling (`GetConsoleScreenBufferInfo`) on Windows when you resize or tile your terminal window.
* **Procedural Halal Ocean Ambience (opt-in with `--sound`, Linux):** Forks a lightweight background PCM synthesizer piped to `aplay` that mathematically generates low-pass filtered brown noise (deep ocean swells) and natural Minnaert bubble resonance—100% free of musical instruments or external audio files. (On Windows, `--sound` prints a note and runs silently.)

---

## Marine Roster & Autonomous Behaviors

| # | Species | Height | ANSI Color | Behavior & Zone |
| :- | :--- | :---: | :--- | :--- |
| **1** | **Schooling Minnow / Neon Tetra** | 1 line | Electric Blue (`\x1b[94m`) | Spawns and zips rapidly in tight synchronized packs of 3–5. |
| **2** | **Guppy / Fancy Tail** | 2 lines | Neon Magenta (`\x1b[95m`) | Frantic, high-frequency sinusoidal vertical flutter. |
| **3** | **Spiky Round Pufferfish** | 3 lines | Bright Yellow (`\x1b[93m`) | Slow, buoyant drift across mid-water. |
| **4** | **Classic Angelfish** | 4 lines | Coral Gold (`\x1b[33m`) | Elegant, steady mid-water cruiser. |
| **5** | **True Striped Clownfish** | 4 lines | Vivid Orange (`208`) + White (`97m`) | Multi-colored sprite rendering with distinct white vertical bar bands. |
| **6** | **Moray Eel / Ribbon Fish** | 2 lines | Olive Green (`\x1b[32m`) | Undulates per-line with a sinusoidal wave along the lower third of the tank. |
| **7** | **Swordfish / Marlin** | 4 lines | Deep Ocean Blue (`\x1b[34m`) | High-velocity pelagic swimmer with a long piercing bill. |
| **8** | **Flatfish / Flounder** | 3 lines | Mottled Gray (`\x1b[90m`) | Skims right above the sand and boulders along the seabed. |
| **9** | **Sleek Hunter / Pelagic Tuna** | 5 lines | Silver Gray (`\x1b[37m`) | Heavy, fast-moving open-water predator. |
| **10** | **Great Apex Shark** | 6 lines | Dark Slate (`\x1b[90m`) | Massive, rare slow patrol through the deep/middle water column. |
| **A** | **Deep-Water Squid** | 7 lines | Violet / Purple (`\x1b[35m`) | Propels diagonally upward in bursts before coasting gently downward. |
| **B** | **Seabed Crab** | 5 lines | Crimson (`\x1b[91m`) | Scuttles along the bottom sand row while snapping its pincers (2-frame animation). |

---

## Windows Download / Releases

Prebuilt static `c-reef.exe` binaries (x86_64) and `SHA256SUMS.txt` are available on the [**Latest GitHub Release**](https://github.com/tahaenasraoui-debug/c-reef/releases/latest).

1. Download `c-reef.exe` from [Releases](https://github.com/tahaenasraoui-debug/c-reef/releases/latest).
2. Run it in Windows Terminal, PowerShell, or Command Prompt:
   ```powershell
   .\c-reef.exe
   ```
   *(Procedural ALSA `--sound` audio is Linux-only; on Windows `--sound` prints a short notice and runs silently.)*

---

## Compilation & Usage

### Prerequisites
* **Linux / POSIX:** A UTF-8 terminal emulator, `gcc` (or `clang`), `make`, and optionally `alsa-utils` (`aplay`) for `--sound`.
* **Windows / Cross-Compile:** MinGW-w64 (`x86_64-w64-mingw32-gcc`) via `make windows` on Linux or MSYS2 MINGW64 on Windows.

### Clone & Build
```bash
git clone https://github.com/tahaenasraoui-debug/c-reef.git
cd c-reef
make
```
*(Or compile directly with `gcc -std=c99 -O2 -Wall -Wextra -Wpedantic aquarium.c -o c-reef -lm`, or cross-compile `c-reef.exe` with `make windows`.)*

Run `make test` for the CLI/PTY test suite or `make test-asan` for the ASan/UBSan run.

### Run
```bash
./c-reef            # silent
./c-reef --sound    # with procedural ocean ambience (needs aplay)
```

Optional system-wide install: `sudo make install` (`PREFIX=~/.local make install` for a user install).

### Options
| Flag | Effect |
| :--- | :--- |
| `-s`, `--sound` | Play the procedural ocean ambience (off by default). |
| `-h`, `--help` | Show usage. |

Set `NO_COLOR=1` to disable all colors. The terminal must be at least 30x12; smaller windows show a notice instead of the tank and the animation resumes when you enlarge them.

### Controls
* **`q`:** Quits with the same clean shutdown as `Ctrl + C`.
* **Resize Window:** Freely resize or tile your terminal; `c-reef` adapts automatically via `SIGWINCH`.
* **`Ctrl + C`:** Cleanly terminates the simulation, stops the background audio child process (if `--sound` is on), restores the terminal cursor (`\x1b[?25h`), exits the alternate screen buffer (`\x1b[?1049l`), and resets ANSI styling (`\x1b[0m`).

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome. For larger changes or new features, please open an issue first to discuss the approach before writing code.

1. Fork the repository and create a branch from `main` (e.g., `git checkout -b fix/short-description` or `feat/short-description`).
2. Keep pull requests focused on a single change and follow the existing code style.
3. Run the local checks before opening a PR:

   ```bash
   make CFLAGS="-std=c99 -O2 -Wall -Wextra -Wpedantic -Werror"
   make test
   make test-asan
   ```

4. Open a Pull Request describing what changed and why (link any related issue).

Keep the zero-dependency pure C99 constraint and ensure clean builds under `-Wall -Wextra -Wpedantic -Werror`.

When reporting bugs, please include steps to reproduce, expected vs. actual behavior, and your environment details (OS, terminal emulator, and compiler version).

---

## License

Distributed under the [MIT License](LICENSE).
