---
name: qt-env-setup
description: >
  Set up a complete VS Code development environment for Qt C++ projects using CMake and MSVC.
  Use this skill whenever the user needs to configure a Qt project for VS Code, set up CMake for Qt,
  create build/debug configurations for Qt, wants 'F5 to run' their Qt app, or asks about
  configuring IntelliSense for Qt headers. Also use when the user says "set up Qt environment",
  "configure Qt for VS Code", "get Qt working in VS Code", or mentions needing CMakeLists.txt,
  tasks.json, launch.json, or c_cpp_properties.json for a Qt project.
---

# Qt Development Environment Setup for VS Code

Set up a complete, end-to-end Qt C++ development environment in VS Code using CMake + MSVC.

## Overview

This skill produces 5-6 files for a Qt project:

| File | Purpose |
|------|---------|
| `CMakeLists.txt` | Build definition (AUTOMOC/AUTOUIC/AUTORCC, Qt modules, source files) |
| `.vscode/tasks.json` | `Ctrl+Shift+B` → CMake configure + build |
| `.vscode/launch.json` | `F5` → build + run with Qt DLLs in PATH |
| `.vscode/c_cpp_properties.json` | IntelliSense for Qt headers and MOC/UIC generated files |
| `build.bat` | Double-click build (standalone, no VS Code needed) |
| `build/Debug/run.bat` | Double-click run with Qt DLLs deployed |

## Step 1: Detect installed tools

Always start by locating the three required components. Do not assume paths — search for them.

### Find Qt

Search common install locations. Order of priority:

1. Check `D:/qtinstaal/` (common for online installer)
2. Check `D:/Qt/` (common for offline installer)
3. Check `C:/Qt/`
4. Fallback: `find /d /c -maxdepth 4 -name "qmake.exe" 2>/dev/null | head -5`

Once a Qt directory is found, identify the MSVC-compatible subdirectory:
```bash
ls "<qt_root>/6.X.Y/" | grep msvc
```

The target is something like `D:/qtinstaal/6.11.1/msvc2022_64`. Use the **highest version number** with `msvc` in the name. Never use `mingw` or `android` variants for MSVC builds.

Verify the installation has the required components:
- `bin/` — Qt DLLs, qmake, moc, uic, rcc
- `include/` — Qt headers
- `lib/` — Qt .lib files
- `plugins/platforms/qwindows.dll` — Windows platform plugin

### Find MSVC

Check for Visual Studio 2022 first, then 2019:

```bash
find "D:/Program Files/Microsoft Visual Studio/" -maxdepth 4 -name "vcvars64.bat" 2>/dev/null
# or
find "C:/Program Files/Microsoft Visual Studio/" -maxdepth 4 -name "vcvars64.bat" 2>/dev/null
```

Also check for the compiler directly:
```bash
find "D:/Program Files/Microsoft Visual Studio/" -name "cl.exe" -path "*/Hostx64/x64/*" 2>/dev/null
```

### Find CMake

Qt often bundles CMake. Check:
1. `<qt_root>/Tools/CMake_64/bin/cmake.exe`
2. System PATH: `which cmake`

### Report findings to user

Before generating any files, summarize what was found:
```
Found:
  Qt:      D:/qtinstaal/6.11.1/msvc2022_64
  MSVC:    D:/Program Files/Microsoft Visual Studio/2022/Community
  CMake:   D:/qtinstaal/Tools/CMake_64/bin/cmake.exe
```

If any component is missing, tell the user what to install and stop.

## Step 2: Scan the project

### Understand project structure

Determine if files are in a flat layout or organized by subdirectories (e.g., `src/core/`, `src/battle/`).

### Find all source files

```bash
find <project> -name "*.cpp" -o -name "*.h" -o -name "*.ui" | sort
```

Also check for `.qrc` resource files.

### Determine Qt modules needed

Look at the `#include` directives in the source files:
- `<QWidget>`, `<QPushButton>`, `<QLabel>` → `Widgets`
- `<QApplication>` → `Widgets` (transitive)
- `<QGraphicsView>`, `<QGraphicsScene>` → `Widgets`
- The minimum is almost always: `Core Gui Widgets`

### Identify the include root

If files use includes like `#include "battle/BattleManager.h"`, the include root is the parent directory (e.g., `src/`). If they use `#include "BattleManager.h"`, the include root is the source directory itself.

## Step 3: Generate CMakeLists.txt

### Template

```cmake
cmake_minimum_required(VERSION 3.16)
project(<ProjectName> VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

set(CMAKE_PREFIX_PATH "<qt_msvc_path>")

find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets)

# Source files (organize by module with comments)
set(SOURCES
    src/core/main.cpp
    src/core/ImageCatcher.cpp
    ...
)

set(HEADERS
    src/core/ImageCatcher.h
    ...
)

set(UI_FILES
    src/pages/MainMenuPage.ui
    ...
)

set(RESOURCES
    Resource.qrc
)

add_executable(${PROJECT_NAME}
    ${SOURCES}
    ${HEADERS}
    ${UI_FILES}
    ${RESOURCES}
)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${CMAKE_SOURCE_DIR}/src
)

target_link_libraries(${PROJECT_NAME} PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Widgets
)

set_target_properties(${PROJECT_NAME} PROPERTIES
    WIN32_EXECUTABLE TRUE
)
```

### Key notes

- `CMAKE_PREFIX_PATH`: Set to the Qt MSVC directory, NOT the root Qt install path. Use forward slashes.
- `target_include_directories`: Set to the directory that serves as the base for `#include "module/header.h"` style includes.
- **Always add `src/` as an include directory** if files use `module/header.h` patterns.
- `WIN32_EXECUTABLE TRUE`: Prevents a console window from appearing alongside the GUI.
- List headers explicitly even if not compiled — AUTOMOC scans them for `Q_OBJECT`.
- Do NOT manually add `_ENABLE_EXTENDED_ALIGNED_STORAGE` — CMake's Qt6 targets add what's needed.

## Step 4: Generate .vscode/c_cpp_properties.json

### Template

```json
{
  "version": 4,
  "configurations": [
    {
      "name": "Qt MSVC 2022",
      "includePath": [
        "${workspaceFolder}/src",
        "${workspaceFolder}/build/<ProjectName>_autogen/include_Debug",
        "<qt_msvc_path>/include",
        "<qt_msvc_path>/include/QtCore",
        "<qt_msvc_path>/include/QtGui",
        "<qt_msvc_path>/include/QtWidgets"
      ],
      "defines": [
        "_DEBUG",
        "UNICODE",
        "_UNICODE",
        "QT_CORE_LIB",
        "QT_GUI_LIB",
        "QT_WIDGETS_LIB"
      ],
      "windowsSdkVersion": "10.0.26100.0",
      "compilerPath": "<path_to_cl.exe>",
      "cStandard": "c17",
      "cppStandard": "c++17",
      "intelliSenseMode": "windows-msvc-x64"
    }
  ]
}
```

### Key notes

- The autogen include path (`build/<ProjectName>_autogen/include_Debug`) is CRITICAL. Without it, IntelliSense cannot find `ui_*.h` and `moc_*.h` files generated by Qt's UIC and MOC.
- `compilerPath`: Use the full path to `cl.exe` found during detection.
- `windowsSdkVersion`: Check the actual SDK version installed (look in `C:/Program Files (x86)/Windows Kits/10/Include/`).

## Step 5: Generate .vscode/tasks.json

### Template

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "CMake: Configure",
      "type": "shell",
      "command": "<cmake_path>",
      "args": [
        "-B", "build",
        "-G", "Visual Studio 17 2022",
        "-A", "x64",
        "-DCMAKE_PREFIX_PATH=<qt_msvc_path>"
      ],
      "group": "build",
      "problemMatcher": [],
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      }
    },
    {
      "label": "Build",
      "type": "shell",
      "command": "<cmake_path>",
      "args": [
        "--build", "build",
        "--config", "Debug"
      ],
      "dependsOn": ["CMake: Configure"],
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": ["$msCompile"],
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      }
    }
  ]
}
```

### Key notes

- **Generator**: Always use `"Visual Studio 17 2022"` (for VS 2022) or `"Visual Studio 16 2019"` (for VS 2019). This generator does NOT require `vcvars64.bat` to be sourced — CMake finds VS via the registry.
- Do NOT use `"Ninja"` generator for VS Code tasks. Ninja requires the MSVC environment to be pre-configured (vcvars), which VS Code's task shell does not inherit.
- The `dependsOn` chain ensures `Configure` runs before `Build`. CMake configure is a no-op if nothing changed.
- `$msCompile` problem matcher parses MSVC error/warning messages for the VS Code Problems panel.

## Step 6: Generate .vscode/launch.json

### Template

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug (F5)",
      "type": "cppvsdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/Debug/<ProjectName>.exe",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [
        {
          "name": "PATH",
          "value": "<qt_msvc_path>/bin;${env:PATH}"
        }
      ],
      "console": "integratedTerminal",
      "preLaunchTask": "Build"
    }
  ]
}
```

### Key notes

- **PATH is essential**. Without Qt's bin directory in PATH, the exe cannot find `Qt6Cored.dll`, `Qt6Guid.dll`, `Qt6Widgetsd.dll` at runtime. This is the #1 cause of "exe built but won't run".
- `cppvsdbg` is the Visual Studio debugger. For MinGW builds, use `cppdbg` (GDB) instead.
- `preLaunchTask: "Build"` ensures code is compiled before each debug session.
- The output path with VS generator is `build/Debug/<exe>` (with config subdirectory). For Ninja generator, it would be `build/<exe>`.

## Step 7: Generate build.bat

A standalone build script for double-click or terminal use outside VS Code.

```batch
@echo off
setlocal

set CMAKE_BIN=<cmake_path>
set QT_DIR=<qt_msvc_path>

if not exist "build\<ProjectName>.sln" (
    echo [INFO] Running CMake configure...
    "%CMAKE_BIN%" -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH=%QT_DIR%
    if errorlevel 1 (
        echo [ERROR] CMake configure failed.
        exit /b 1
    )
)

echo [INFO] Building...
"%CMAKE_BIN%" --build build --config Debug
if errorlevel 1 (
    echo [ERROR] Build failed.
    exit /b 1
)

echo [OK] Build succeeded. Output: build\Debug\<ProjectName>.exe
endlocal
```

**Important**: Use CRLF line endings. LF line endings (from bash `printf` or `echo`) cause cmd.exe to misparse the batch file.

## Step 8: Post-setup — deploy and test

After the first successful build:

### Deploy Qt DLLs

```bash
"<qt_msvc_path>/bin/windeployqt.exe" build/Debug/<ProjectName>.exe --debug --no-compiler-runtime --force
```

This copies Qt DLLs, platform plugins, image format plugins, and translations to the exe directory.

### Create run.bat

```batch
@echo off
start <ProjectName>.exe
```

Place this in `build/Debug/` alongside the deployed DLLs. After windeployqt, the DLLs are in the same directory, so no PATH manipulation is needed.

### Verify

1. Double-click `build/Debug/run.bat` — the app should launch
2. In VS Code, press `F5` — should build and launch with debugger attached
3. Press `Ctrl+Shift+B` — should build without running

## Common Issues

### "Cannot open ui_XXX.h"

The autogen include path is missing from `c_cpp_properties.json`. Add:
```
${workspaceFolder}/build/<ProjectName>_autogen/include_Debug
```

### Application crashes on startup (0xC0000005)

Check the `environment.PATH` in launch.json. Qt DLLs must be findable. Test by running `build/Debug/run.bat` outside VS Code first — if it also fails, run windeployqt.

### Application crashes when creating certain widgets (0xFFFFFFFFFFFFFFFF)

This is NOT an environment issue. Check for **uninitialized member pointers** in the widget class. Every `Type* m_member;` should be `Type* m_member = nullptr;`.

### LINK fatal error LNK1168: cannot open exe for writing

The exe is still running from a previous test. Kill it:
```bash
taskkill /f /im <ProjectName>.exe
```

### CMake configure fails with "Qt6 not found"

`CMAKE_PREFIX_PATH` is wrong. It must point to the MSVC-specific subdirectory (e.g., `D:/qtinstaal/6.11.1/msvc2022_64`), not the Qt root or the `bin/` subdirectory.

## Summary of the workflow

```
Detect tools → Scan project → Generate 5 files → Configure → Build → Deploy → Test
```

Ask the user to verify each step. Do not skip the deployment step — without windeployqt or PATH configuration, the app will silently fail to launch.
