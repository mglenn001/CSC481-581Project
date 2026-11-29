# CSC481-581Project
The Game Engine Construction Project is designed to help you gain comprehensive, hands-on experience in the design, development, integration, and testing of a functional game engine. You will also implement individual games using your team engine to showcase system functionalities. This project allows you to develop and demonstrate competencies in game engine architecture, system implementation, and problem-solving as applied to real-world game development scenarios.

## Team 8

Sabah Afroz, safroz

Mia Glenn, mglenn2

Tram Nguyen, tnnguy22

##  Setup Instructions

Follow these steps to clone, build, and run the project on your machine:

### 1. Clone the repository

```bash
git clone https://github.com/mglenn001/CSC481-581Project.git
```

----------

### 2. Install SDL3

> SDL3 is the latest major release. You’ll need both SDL3 and optionally `SDL3_image` if the sprite sheet is in PNG format.

#### On **macOS** (with Homebrew):

```bash
brew install sdl3

```

#### On **Ubuntu/Debian**:

```bash
sudo apt install libsdl3-dev

```

#### On **Arch Linux**:

```bash
sudo pacman -S sdl3

```

#### On **Windows**:

Use [MSYS2](https://www.msys2.org/) or [vcpkg](https://vcpkg.io/) for easiest installation.

```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL3

```

Then launch the MinGW64 shell and continue.

----------

### 3. Install Matplotlib

> Graphs need matplotlib.

#### In the **Terminal**:

```bash
pip3 install matplotlib

```

----------

### 4. Build the project

```bash
mkdir build && cd build
cmake ..
make

```

#### To run the **tests**:

```bash
make check          # Rebuilds and runs the networked event and replay tests
make test           # Runs the tests without rebuilding

```

> Ensure `SDL3_DIR` is correctly set if CMake cannot find SDL.

----------

### 5. Run the program (from the build folder)

The `main.cpp` file is a platformer base built to test the Milestone 1–4 engine systems (physics, collisions, scaling, timeline, events, replay, and peer-to-peer networking). It also serves as a clean starting point that teammates can reuse in their own individual repositories.

No need to run `./server` command because this is Peer-to-Peer. You can add the network data format name after the client ID.

#### On the **first terminal**:

```bash
./main 1            # TEXT (default)
./main 1 text
./main 1 binary

```

#### On the **second terminal**:

```bash
./main 2

```

#### On the **third terminal**:

```bash
./main 3

```

You should see Game Engine window(s) open.

----------

### 6. Run the game (from the build folder)

The `space_invaders.cpp` file is a simple, single-player Space Invaders game that combines the core Milestone 1–4 engine modules with the new Milestone 5 systems (custom memory pool and input chords). Its straightforward single-file structure makes it easy for teammates to reuse and modify in their own individual repositories.

#### In the **terminal**:

```bash
./space_invaders

```

----------

### 7. Run the experiments (from the build folder)

#### In the **terminal**:

```bash
python3 ../experiments/run_experiments.py --quick      # short test, a few minutes
python3 ../experiments/run_experiments.py              # full run (100,000 iterations x 5 trials)
python3 ../experiments/analyze.py                      # .csv files and graphs in results folder

```

Each experiment changes one factor and keeps the others fixed. Every condition is run with both formats, 5 times each (the order of the formats alternates between trials).

## Game Control

**Main Engine** (`./main`)

* **A** — Move Left
* **D** — Move Right
* **W** — Jump
* **Hold Shift** — Run
* **T** — Toggle Resolution Scaling (Proportional vs. Pixel)
* **P** — Pause / Unpause
* **+ / -** — Increase / Decrease game speed and replay speed (0.5x, 1x, 2x) during playback
* **R** — Start / Stop recording a replay
* **V** — Play the replay / Stop playback (the live game is frozen while it plays)

**Space Invaders** (`./space_invaders`)

* **A** — Move Left
* **D** — Move Right
* **A + D** — Activate Shield (1.5s duration, 5s recharge)
* **Double-tap A / D** — Dash Left / Dash Right
* **Space** — Shoot
* **P** — Pause / Unpause
* **Enter** — Start / Restart game
* **Esc** — Quit