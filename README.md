# Hand Gesture Light Detector

Real-time C++ hand-gesture light controller using OpenCV and LibTorch. It captures webcam input, detects hand/finger patterns, maps gestures to 3 light states, and controls outputs via simulation console output, serial (e.g. Arduino), or HTTP webhook. An on-screen HUD shows FPS and the detected gesture.

## What it does

| Gesture | Lights |
|---------|--------|
| Fist (0 fingers) | All lights OFF |
| Open palm (4–5 fingers) | All lights ON |
| One finger | Light 1 ON |
| Two fingers | Light 2 ON |
| Three fingers | Light 3 ON |

Finger counting is done geometrically (skin-color segmentation + contour convexity defects), so **no trained ML model is required to run**. A TorchScript model can optionally be dropped in at `model/gesture_model.pt` to replace/augment the classifier.

## Prerequisites

- **Windows 10 / 11** (64-bit)
- **Visual Studio 2022 or 2026** with the "Desktop development with C++" workload (MSVC compiler)
- **CMake 3.18+** (installed and on PATH)
- **A webcam** (the app opens camera device 0 by default)
- **Optional**: An Arduino on a COM port if you want serial output instead of simulation mode

## Step 1 — Get the code

```powershell
# Option A: clone with git
git clone <repository-url>
cd Hand_and_Gesture_detector

# Option B: download the ZIP, extract it, and open the folder
```

## Step 2 — Install the dependencies

The build expects these on your machine:

| Dependency | Where to put it | Notes |
|------------|-----------------|-------|
| LibTorch (CPU) | `C:/Libandtools/libtorch` | Download from pytorch.org, extract the `libtorch` folder |
| OpenCV 4.x (MSVC, x64) | `C:/Libandtools/opencv` | Pre-built Windows lib; the repo expects `opencv/build/x64/vc16/` |
| vcpkg | `C:/vcpkg` | Used only to fetch `cxxopts` and `spdlog` (header/libs) |

### LibTorch
1. Go to https://pytorch.org/get-started/locally/
2. Select: PyTorch → LibTorch → Windows → LibTorch (CPU)
3. Download the zip and extract it to `C:/Libandtools/libtorch`

### OpenCV
1. Download the pre-built OpenCV for Windows (e.g. from opencv releases or https://github.com/opencv/opencv/releases)
2. Extract so that `C:/Libandtools/opencv/build/x64/vc16/bin/opencv_world4120.dll` exists (version number may differ slightly — see note below)

### vcpkg
1. Download https://github.com/microsoft/vcpkg
2. Extract to `C:/vcpkg`
3. Run once: `.\vcpkg\bootstrap-vcpkg.bat`

> **DLL version note:** The CMakeLists.txt post-build step copies `opencv_world4120.dll`. If your OpenCV build produces a different version (e.g. `opencv_world4130.dll`), edit `CMakeLists.txt` and change `opencv_world4120.dll` to match your installed file.

## Step 3 — Build

Open a PowerShell or Developer Command Prompt for VS, then:

```powershell
cd Hand_and_Gesture_detector
cmake --preset windows-release
cmake --build build --config Release
```

This:
1. Runs vcpkg to install `cxxopts` and `spdlog`
2. Configures CMake for Visual Studio 2026 x64 Release
3. Compiles `hand_gesture_detection.exe` into `build/Release/`
4. Copies all required DLLs (LibTorch + OpenCV) next to the `.exe`

### Alternative: build via Visual Studio IDE
1. Open `build/hand_gesture_detection.slnx` in Visual Studio
2. Set Configuration to **Release** and Platform to **x64**
3. Build → Build Solution

## Step 4 — Run

From the `build/Release` folder:

```powershell
# Simulation mode (prints light states to console — no hardware needed)
hand_gesture_detection.exe

# Specify camera, size, confidence threshold
hand_gesture_detection.exe --camera 0 --width 640 --height 480 --threshold 0.7

# Serial mode for Arduino (e.g. COM3 at 9600 baud)
hand_gesture_detection.exe --serial COM3 --baud 9600

# With a TorchScript model
hand_gesture_detection.exe --model model\gesture_model.pt
```

### Controls in the window
| Key | Action |
|-----|--------|
| `Q` / `ESC` | Quit |
| `D` | Toggle debug mode (shows contour/finger info) |
| `M` | Toggle horizontal mirror |

### Command-line options
```
--model      Path to TorchScript model (.pt)        [default: model/gesture_model.pt]
--camera     Camera device ID                       [default: 0]
--width      Frame width                            [default: 640]
--height     Frame height                           [default: 480]
--threshold  Confidence threshold 0.0–1.0           [default: 0.7]
--smoothing  Smoothing window (frames)              [default: 5]
--serial     Serial port for Arduino (e.g. COM3)    [default: none]
--baud       Serial baud rate                       [default: 9600]
--debug      Enable debug mode                      [default: false]
--no-mirror  Disable horizontal mirror              [default: false]
--help       Print help
```

## Step 5 — Using with Arduino (optional)

Wire three LEDs (or relays) to Arduino pins and flash a sketch that reads `L1,0,0\n`-style commands over serial. The app sends lines like:

```
L1,0,0   # light 1 on
L0,1,0   # light 2 on
L0,0,1   # light 3 on
L1,1,1   # all on
L0,0,0   # all off
```

Run with `--serial COM3 --baud 9600` (match your Arduino's port and baud).

## Project structure

```
Hand_and_Gesture_detector/
├── CMakeLists.txt          # CMake build script
├── CMakePresets.json       # CMake configure preset (windows-release)
├── vcpkg.json              # vcpkg dependencies (cxxopts, spdlog)
├── README.md               # this file
├── include/
│   ├── app.hpp             # main application class
│   ├── camera.hpp          # webcam capture (OpenCV)
│   ├── hand_detector.hpp   # skin-segmentation + finger counting
│   ├── gesture_classifier.hpp  # optional TorchScript model wrapper
│   ├── light_controller.hpp  # simulation / serial / HTTP output
│   ├── gesture_types.hpp   # gesture enum, light state, config
│   ├── logger.hpp          # tiny timestamped logger
│   └── cxxopts.hpp         # vendored CLI parser
├── src/
│   ├── main.cpp            # entry point + CLI parsing
│   ├── app.cpp             # run loop, HUD, gesture→light mapping
│   ├── camera.cpp
│   ├── hand_detector.cpp
│   ├── gesture_classifier.cpp
│   └── light_controller.cpp
├── model/                  # drop your .pt model here (optional)
└── build/                  # generated by CMake
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Failed to open camera device 0` | No webcam found or it's in use by another app. Close other camera apps and try `--camera 1` |
| `opencv_world4130.dll` not found | Your OpenCV version differs from 4.12. Edit `CMakeLists.txt` post-build copy to match your `opencv_worldXXXX.dll` file |
| `Failed to load model` | Expected if you don't have `model/gesture_model.pt` — the app falls back to geometric finger counting. To use a model, place a valid TorchScript `.pt` file there |
| `cxxopts` / `spdlog` not found | Make sure vcpkg is at `C:/vcpkg` and you ran `bootstrap-vcpkg.bat`, or remove the vcpkg toolchain lines from `CMakeLists.txt` |
| Link errors about `torch.lib` | Confirm LibTorch is extracted to `C:/Libandtools/libtorch` and `Torch_DIR` points to its `share/cmake/Torch` folder |

## License

MIT — see `LICENSE`.