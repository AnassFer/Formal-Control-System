# Symbolic control

The circular-building dashboard synthesizes a safety controller for a ring of **N ≥ 3 rooms** and simulates their temperatures. The challenge uses a safe range of 17–22 °C, ten cells per room and heater settings of 0, 0.3 and 0.6. [Challenge report (PDF)](report/Circular%20Building%20Temperature%20Regulation%20Challenge%20Report.pdf)

## Build and launch

Run the commands from the repository root. The build requires C++17, CMake 3.21 or newer and Git. The first graphical build downloads GLFW, Dear ImGui and ImPlot. Use a graphical session with OpenGL 3.0 on Ubuntu or Windows, or OpenGL 3.2 on macOS.

### Ubuntu 22.04 or newer

```bash
sudo apt update
sudo apt install build-essential cmake git pkg-config \
  libgl1-mesa-dev xorg-dev libwayland-dev libxkbcommon-dev wayland-protocols
cmake -S . -B build-ubuntu -DCMAKE_BUILD_TYPE=Release
cmake --build build-ubuntu --parallel 2
./build-ubuntu/app/challenge/challenge_ui
```

If you see a GNOME `xsettings` schema error, run `XDG_SESSION_TYPE=x11 ./build-ubuntu/app/challenge/challenge_ui` in an X11 or XWayland session.

### Windows

Install Git for Windows, CMake on your PATH, and Visual Studio 2022 or Build Tools 2022 with **Desktop development with C++**, MSVC v143 and a Windows SDK. Run these commands in PowerShell.

```powershell
cmake -S . -B build-windows -G "Visual Studio 17 2022" -A x64
cmake --build build-windows --config Release --parallel 2
.\build-windows\app\challenge\Release\challenge_ui.exe
```

With **MSYS2 UCRT64**, use its terminal and Ninja instead.

```bash
pacman -S --needed git mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
cmake -S . -B build-ucrt -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-ucrt --parallel 2
./build-ucrt/app/challenge/challenge_ui.exe
```

### macOS

Install the Command Line Tools with `xcode-select --install`. Once the installer finishes, run `brew install cmake`. You can also install [CMake for macOS](https://cmake.org/download/) and add `/Applications/CMake.app/Contents/bin` to your PATH.

```bash
cmake -S . -B build-macos -DCMAKE_BUILD_TYPE=Release
cmake --build build-macos --parallel 2
./build-macos/app/challenge/challenge_ui
```

## Run the building experiment

1. Set **Rooms (N >= 3)**, **Solver**, **Reachability** and **RAM Budget (MiB)**. Choose **Temoin Compact O(1) (local contract)** for the report’s factorized controller or **Explicit Graph** for a small monolithic comparison.
2. Click **Synthesize Safety Controller** to see the winning domain and timing.
3. Set each room’s initial temperature, the horizon and the safe policy. Click **Run Closed-Loop Simulation** to plot temperatures and heater inputs. Use **Export Trajectory CSV** to save the run.

For a terminal run, use `challenge_cli` beside `challenge_ui`. These Ubuntu commands run the explicit solver for three rooms and the compact solver for six.

```bash
./build-ubuntu/app/challenge/challenge_cli 3 monotone 512 explicit
./build-ubuntu/app/challenge/challenge_cli 6 monotone 512 temoin
```

The arguments are room count, reachability method (`monotone` or `derivative`), RAM budget in MiB and solver (`explicit`, `bitset` or `temoin`). For a CLI-only build, add `-DSYMCTRL_BUILD_UI=OFF` to the CMake configuration command.

The same graphical build produces `robot_dashboard` and `robot_cli` under `app/robot` in the build directory (`app/robot/Release` with Visual Studio). For the thermostat examples, run the top-level `symctrl_cli --help` (`Release\symctrl_cli.exe --help` with Visual Studio).
