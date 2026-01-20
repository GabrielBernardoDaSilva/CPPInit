# Modern C++ Project Bootstrap

### Clang · Ninja · CMake Presets · vcpkg · Sanitizers · clang-tidy

This repository contains a **single Bash bootstrap script** that generates a **fully configured modern C++ project** using best practices and production-grade tooling.

It is designed for **modern C++ (C++26)** development with:

- reproducible builds
- strong static analysis
- sanitizer support
- editor / LSP friendliness

Everything is created automatically with one command.

---

## 📜 The Bootstrap Script

This is the script responsible for generating the entire project structure:

## 📁 Generated Project Structure

```text
project/
├── src/main.cpp          # Entry point
├── CMakeLists.txt        # Top-level CMake config
├── CMakePresets.json     # Presets (dev/asan/tidy/rel)
├── vcpkg.json            # vcpkg manifest (dependencies)
├── .clang-tidy           # clang-tidy rules
├── .clangd               # clangd configuration
├── build.sh              # Convenience build script
└── build/                # Build output (ignored)
```

---

## 🛠 Requirements

Make sure the following tools are installed and available in your `PATH`:

- `cmake` (>= 3.24)
- `ninja`
- `clang`
- `clang++`
- `clang-tidy`
- `vcpkg`

You **must** set the `VCPKG_ROOT` environment variable:

```bash
export VCPKG_ROOT=/path/to/vcpkg
```

./create_project.sh myapp

## Installation

```bash
mkdir -p ~/.local/bin
cp cppinit ~/.local/bin/cppinit
sudo chmod +x ~/.local/bin/cppinit
```

To make it permanently available, add the following line to your shell configuration file (e.g., `~/.bashrc` or `~/.zshrc`):

```zsh
export PATH="$HOME/.local/bin:$PATH"

```
