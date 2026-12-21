# MinGW Build Scripts  <img src="./assets/mingw-w64.svg" width="38">

This is a collection of bash scripts to build a portable [MinGW-w64](https://mingw-w64.org) toolchain
using either the [GCC](https://gcc.gnu.org/) or [LLVM](https://llvm.org/) compiler.
It includes toolchains for i586 (Win32), i686 (Win32), x86_64 (Win64), and (experimental) arm64 (Windows on ARM64).  
It primarily targets legacy Windows like Windows NT 4.0, Windows 2000, and XP, since the latest upstream MinGW only targets Vista+.  
The Windows-hosted builds also *run* on those old versions (down to 2000), not just produce binaries for them.  

It currently contains four bash scripts, that can be run on Ubuntu or Debian:  

`gcc_linux.sh`:  Creates a MinGW/GCC build that runs on Linux.  
`gcc_win.sh`:    Creates a MinGW/GCC build that runs on Windows.  
`llvm_linux.sh`: Creates a MinGW/LLVM build that runs on Linux.  
`llvm_win.sh`:   Creates a MinGW/LLVM build that runs on Windows.  

The GCC toolchains also bundle [GDB](https://sourceware.org/gdb/) for source-level debugging (a cross-debugger in the Linux builds, `gdb.exe` in the Windows builds).  

I use it with [GN-Legacy](https://github.com/Alex313031/gn-legacy#readme) on Linux to compile many of my Win32 projects, that I specifically code to be compatible with legacy Windows for fun.  

## Patches

This is a fork of [Zeranoe's mingw-w64-build repo](https://github.com/Zeranoe/mingw-w64-build#readme), and is specifically designed to support very old
versions of Windows (via patching), and provide much more customizability including many [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) optimization options.  
See the [./patches](./patches/README.md) subdirectory for more info.  

<table>
  <tr>
    <td align="center" valign="middle"><img src="./assets/WinNT4Workstation_Logo.svg" height="64"></td>
    <td align="center" valign="middle"><img src="./assets/Win2000_Logo.svg" height="64"></td>
    <td align="center" valign="middle"><img src="./assets/WinXP_Logo.svg" height="64"></td>
    <td align="center" valign="middle"><img src="./assets/WinVista_Orb.svg" height="64"></td>
  </tr>
</table>

## Default Branches
* [MinGW-w64](https://mingw-w64.org) __14.x__ -> https://github.com/mingw-w64/mingw-w64/tree/v14.x
* [Binutils](https://www.gnu.org/software/binutils/) + [GDB](https://sourceware.org/gdb/) __2.46__ -> https://github.com/RTEMS/sourceware-mirror-binutils-gdb/tree/binutils-2_46-branch
* [GCC](https://gcc.gnu.org/) __16.x__ -> https://github.com/gcc-mirror/gcc/tree/releases/gcc-16
* [LLVM](https://llvm.org/) __23.x__ -> https://github.com/llvm/llvm-project/tree/release/23.x
* [UASM](https://www.terraspace.co.uk/uasm.html) __2.62__ (GCC toolchains only) -> https://github.com/Terraspace/UASM/tree/v2.62

## Target Platforms

The i586 build targets Pentium and Windows NT 4.0. It lacks MMX and SSE instructions.  
The i686 build targets Pentium III and Windows 2000 by default. It has SSE instructions by default.  
The x86_64 (x64) build targets Windows Server 2003 by default. It has SSE2 instructions by default.  
The arm64 (aarch64) build targets ARMv8-A and Windows 10+ with the UCRT. Request it with `--arm` (or the `arm64`/`aarch64` arch keyword); `--all` covers only the three x86 archs.  

 - There are flags to control the minimum Windows target, and to adjust SIMD options, all the way from SSE to SSE4 to AVX, AVX2, and (experimental) AVX-512
 - The LLVM toolchains ship a clang config file (`bin/<arch>-w64-windows-gnu.cfg`) holding the `-march` the toolchain was built with, so that baseline is also the default for your own code (stock clang would default 32-bit targets to Pentium 4/SSE2). Your own `-march=`/`-msse*` flags still override it; `--no-default-config` disables it.
 - Every x86 toolchain ships a MASM-compatible assembler for `ml`/`ml64`-syntax sources: `llvm-ml`/`llvm-ml64` in the LLVM toolchains, and `uasm` in the GCC toolchains (GNU `as` only takes GAS syntax).
 - arm64 is a cross TARGET in all four scripts: the toolchain itself always runs on x64 (Linux x64 for the `*_linux` scripts, x64 Windows .exe for the `*_win`
   scripts — which also run on a WoA box via its built-in x64 emulation). The LLVM flavor supports the target fully; the GCC flavor's aarch64-w64-mingw32
   target has solid C but no C++ exceptions/SEH yet (upstream work, expected around GCC 17), and no `_Decimal32`/`_Decimal64`/`_Decimal128` (libbid does not
   understand the target's 64-bit `long double`; decimal float is configured off — the MSVC WoA ABI has no decimal types either).

## Usage
`mingw_*.sh` __&lt;arch&gt; [options]__

To install prerequisites the script(s) needs to run, use the `--deps` flag.  

Some common options are:  

`--all` - Build for all architectures.  
`--package` - Package the build(s) into .zip files, ready for distribution.  
`--deps` - Install build deps like zip, make, autoconf, curl, etc.  
`--clean` - Nuke all sources and build output.  
`--incremental` - Fast rebuild loop for iterating on patches: reuses existing sources/build/prefix, re-applies patches, and rebuilds only what changed (implies `-c` and `--keep-artifacts`).  
`--debug` - Make a debug build instead of a release build, for debugging issues in the CRT itself.  
`--verbose` - Verbose logging output  
`--jobs` - Adjust number of concurrent build jobs (default is num. CPUs)  

&nbsp;&ndash;&nbsp;See `--help` for all build options.  

### Host Platforms
The scripts should run on Ubuntu, Debian, Cygwin, MSYS2, macOS (with Homebrew), and other __bash__ based shells.  
The host tools compile with SSE3 by default: Any reasonably modern OS/Machine should handle it.  

It uses `config.guess` in [./assets](./assets/config.guess) to auto-configure for your platform.

### Default Prefix
Run a script with `--help` to see the current install prefix for a given script.  

It does not need to be "installed", the prefix simply chooses where to put built files: the toolchain is fully portable.  
One can run --package, and simply copy the .zip somewhere, and unpack it.
Then, add the dir `<where_you_extracted_it>/bin` to your `$PATH`. And add/update the `$MINGW_HOME` environment variable to point to `<where_you_extracted_it>`.

## Resources
These are repos that helped me when creating this repo:

[w64devkit](https://github.com/skeeto/w64devkit) - A small native MinGW toolchain for Windows with extra utilities. More complete than mine, but doesn't build easily or support anything older than XP.
                                                   Some patches and sources were adapted from this repo.

[llvm-mingw-xp](https://github.com/mon/llvm-mingw-xp) - LLVM MinGW toolchain that runs on XP, was used for helping with cross compilation and the LLVM wrapper.

See [assets](./assets/README.md) for more info.

## License
This repo is licensed under the GNU GPL 3.0 or later.  
A copy of the license can be found in the [LICENSE.md](./LICENSE.md) file.

LLVM is licensed under the [ISC License](https://en.wikipedia.org/wiki/ISC_license).

MinGW is licensed under the [Zope Public License](https://en.wikipedia.org/wiki/Zope_Public_License).

GCC/GDB/Binutils are licensed under the [GNU GPL 2.0 License](https://en.wikipedia.org/wiki/GNU_General_Public_License#Version_2).
