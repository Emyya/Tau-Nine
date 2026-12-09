<p align="center">
  <img src="extra/tauonmb.svg" width="128" alt="Tauon icon">
</p>

<p align="center">
  <b>TAUON</b>　// A powerful and streamlined music player for the desktop.
</p>

<p align="center">
  <a href="https://github.com/Taiko2k/Tauon">Original Tauon repository</a>
</p>

<p align="center">
  <i>Tau Nine is a fork of Tauon v13.1.1 that brings back the classic tabbed settings window<br>
  from before v10 (one page at a time), while keeping every v13 option.</i>
</p>

<p align="center">
  <img src="https://tauonmusicbox.rocks/_astro/main-screen.C2kzKk6w_Zwao8B.webp" alt="Tauon music player">
</p>

## Building

Tau Nine builds the same way as Tauon v13: a small native launcher (`tauon`) embeds
Python and runs the UI. CMake builds the launcher, the Phazor audio library and the
translations; `pip` drives it. [BUILDING.md](BUILDING.md) has the full upstream notes.

### Get the source

The audio backend needs two submodules (kissfft and miniaudio):

```sh
git clone --recurse-submodules https://github.com/Emyya/Tau-Nine.git
cd Tau-Nine
```

On Windows, if the clone sits in a deep folder and git reports `Filename too long`,
run `git config core.longpaths true` and then `git submodule update --init --recursive`.

### Windows (MSYS2)

1. Install [MSYS2](https://www.msys2.org/) (or `winget install MSYS2.MSYS2`), then open the
   **MSYS2 CLANG64** shell. Run the remaining steps in that shell, from the `Tau-Nine` folder.

2. Update MSYS2 and install the build dependencies (Clang, CMake, SDL3, GTK/Pango, Python,
   codecs and so on; about 450 MB download, 2.2 GB installed):

   ```sh
   pacman -Syu
   pacman -S --needed git $(tr -d '\r' < extra/msyspac.txt | tr '\n' ' ')
   ```

   If `pacman -Syu` closes the shell after updating its core packages, open it again and
   repeat the command.

3. Create a virtual environment that reuses MSYS2's PyGObject and Pillow, and point the
   build at the CLANG64 prefix:

   ```sh
   python -m venv --system-site-packages .venv
   export CMAKE_PREFIX_PATH="$MSYSTEM_PREFIX"
   export CFLAGS="-I$MSYSTEM_PREFIX/include"
   ```

4. Install the Python dependencies, then build Tau Nine as an editable install:

   ```sh
   .venv/bin/python -m pip install scikit-build-core
   mkdir -p build
   .venv/bin/python -c 'import tomllib; p = tomllib.load(open("pyproject.toml", "rb"))["project"]; print("\n".join(p["dependencies"] + p["optional-dependencies"]["all"]))' > build/requirements.txt
   .venv/bin/python -m pip install -r build/requirements.txt
   .venv/bin/python -m pip install --no-build-isolation --no-deps -C build-dir=build/editable -e .
   ```

5. Let the embedded Python find MSYS2's DLLs. The launcher removes the working folder from
   the DLL search and Python ignores `PATH` for DLLs, so without this it stops with
   `DLL load failed while importing _ctypes`:

   ```sh
   echo "import os; os.add_dll_directory('C:/msys64/clang64/bin')" \
     > "$(ls -d .venv/lib/python3*/site-packages)/zz_msys_dlls.pth"
   ```

   Change the path if MSYS2 is not installed in `C:\msys64`.

6. Run it:

   ```sh
   .venv/bin/tauon.exe
   ```

### Linux and macOS

Install the dependencies listed in [BUILDING.md](BUILDING.md) for your system, then:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install scikit-build-core
python -m pip install --no-build-isolation -C build-dir=build/editable -e ".[all]"
.venv/bin/tauon
```

### Working on it

- Python changes (the settings window lives in `src/tauon/t_modules/t_main.py`, class `Over`)
  apply on the next launch, with no rebuild. Rerun the last `pip install ... -e .` command
  only after changing native code (`src/tauon_native`, `src/phazor`).
- To test without touching your real library and settings, use a throwaway profile:
  `TAUON_USER_DATA_DIR=/some/folder .venv/bin/tauon` (add `.exe` on Windows).
- After editing a translation in `locale/`, run `.venv/bin/python -m tools.i18n.compile_translations`.
  The compiled files go to `src/tauon/locale`, which takes precedence over the build's copy.
- Quick syntax check: `python -m py_compile src/tauon/t_modules/t_main.py`.
