# SpaceMap

[![CI](https://github.com/Ethan-da-Tech-Wizard/space_map/actions/workflows/ci.yml/badge.svg)](https://github.com/Ethan-da-Tech-Wizard/space_map/actions/workflows/ci.yml)
![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![Qt 6](https://img.shields.io/badge/Qt-6-41CD52?logo=qt&logoColor=white)
[![License: MIT / Apache-2.0](https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-blue.svg)](LICENSE)

A native C++20 and Qt 6 disk-space explorer with parallel filesystem scanning, directory summaries, and interactive treemap views.

![SpaceMap scanning a directory with treemap and tree views](docs/spacemap-scan.png)

[Project guide](docs/PROJECT_GUIDE.md) · [Every file explained](docs/FILE_GUIDE.md) · [Security policy](SECURITY.md) · [Licenses and dependencies](docs/LICENSE_REVIEW.md)

## Quickstart

Install a C++20 compiler, CMake 3.16+, and Qt 6 Widgets (`qt6-base-dev` on Debian/Ubuntu, `qt6-base` on Arch Linux), then build:

```sh
cmake -S . -B build
cmake --build build --parallel
./build/SpaceMap
```

### CLI modes

SpaceMap ships with built-in self-tests, a headless benchmark runner, and opt-in Linux elevation:

```sh
# Run the built-in self-test suite (2 suites, 27 assertions; requires a Debug build for assert())
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF
cmake --build build-debug --parallel
QT_QPA_PLATFORM=offscreen ./build-debug/SpaceMap --test-only

# Benchmark parallel scan throughput headlessly on any directory
./build/SpaceMap --benchmark /path/to/scan

# Opt-in Linux Polkit elevation (pkexec) to inspect protected system directories
./build/SpaceMap --elevate
```

For architecture details, platform notes, and packaging guidance, see [PROJECT_NOTES.md](PROJECT_NOTES.md).

## Repository layout

| Path | Role |
| --- | --- |
| [CMakeLists.txt](CMakeLists.txt) | CMake build definition, Qt 6 discovery, and compiler/hardening flags. |
| [src/](src/) | Application source, Qt UI, parallel scanner, and OS-specific backends. |
| [docs/](docs/) | Project guide, file-by-file reference, license review, and screenshots. |
| [super_indepth_code_explainer/](super_indepth_code_explainer/) | Deep-dive walkthroughs of SpaceMap's internals and design decisions. |
| [.github/workflows/](.github/workflows/) | Continuous integration (`ci.yml`) and release automation (`release.yml`). |
| [SECURITY.md](SECURITY.md) | Trust model, `pkexec` elevation scope, and vulnerability reporting. |

## Scope and current limits

- Requires Qt 6 Widgets (`find_package(Qt6 REQUIRED COMPONENTS Widgets)`).
- Always review deletion actions carefully before removing files, especially when running with `--elevate`.
- Release packaging bundles third-party runtime dependencies under their own licenses; see [docs/LICENSE_REVIEW.md](docs/LICENSE_REVIEW.md).

## Projects by Ethan-da-Tech-Wizard

This repository is part of a suite of systems, tools, and experiments maintained at [github.com/Ethan-da-Tech-Wizard](https://github.com/Ethan-da-Tech-Wizard):

- [ashr](https://github.com/Ethan-da-Tech-Wizard/ashr) — Phone-in-the-loop agent supervisor.
- [lucy-compatibility](https://github.com/Ethan-da-Tech-Wizard/lucy-compatibility) — Minecraft mod compatibility checker & Radical Red registry audit.
- [twu-wasm-engine](https://github.com/Ethan-da-Tech-Wizard/twu-wasm-engine) — WebAssembly sandbox execution engine & celestial simulation in Rust.
- [lantern-runelite-remote](https://github.com/Ethan-da-Tech-Wizard/lantern-runelite-remote) — View and control your RuneLite window from iOS.

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT License ([LICENSE-MIT](LICENSE-MIT))

at your option. Third-party libraries, media, data, models, and tools retain their own terms. See the [license review](docs/LICENSE_REVIEW.md) and [dependency inventory](docs/DEPENDENCIES.csv).
