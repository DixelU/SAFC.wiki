# Building from source

The current main application is a Windows C++ program using MSVC, FreeGLUT/OpenGL, Windows APIs, and vcpkg dependencies. The checked-in Visual Studio solution is the build entry point documented here.

## Clone with the shared utility headers

```powershell
git clone --branch develop --recurse-submodules https://github.com/DixelU/SAFC.git
cd SAFC
```

For an existing clone:

```powershell
git submodule update --init --recursive
```

The `utility` submodule is required by current development sources. Do not substitute an arbitrary utility revision for the one recorded by the checkout.

## Match the toolchain to the checkout

As checked at [`c72562d`](https://github.com/DixelU/SAFC/commit/c72562d42f89b6240a5ac2389468e8ea965aa459), the [Visual Studio project](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/_SAFC_.vcxproj) requests:

- MSVC platform toolset **v145**.
- Windows SDK **10.0.26100.0**.
- C++23 mode (`stdcpp23`).
- Static vcpkg triplets: `x64-windows-static` or `x86-windows-static`.

Install the matching C++ build components, or deliberately retarget a local copy and validate that configuration yourself. Older README text mentions MSVC 2022; the project file in the version being built is the more precise reference. Toolchain changes are separate from a wiki update.

## Dependencies

From a configured vcpkg installation, install the architecture you intend to build:

```powershell
vcpkg install boost:x64-windows-static freeglut:x64-windows-static libarchive:x64-windows-static
vcpkg integrate install
```

For a 32-bit build, use the corresponding `x86-windows-static` triplets. The project uses classic vcpkg integration, not a manifest. The repository's [dependency list](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/dependencies.txt) lists both architectures.

## Build

Open `_SAFC_.sln`, select **Release / x64**, and build. Alternatively, from a Visual Studio Developer PowerShell with MSBuild available, run this from the repository root:

```powershell
MSBuild.exe .\_SAFC_.sln /m /t:Build /p:Configuration=Release /p:Platform=x64 /verbosity:minimal
```

The expected executable is `x64\Release\SAFC.exe`. For the solution's 32-bit configuration, use `/p:Platform=x86` with the x86 dependencies. The solution maps `x86` to the project's `Win32` configuration.

## Build caveats

- A missing utility header usually means the submodule was not initialized.
- Missing `GL/freeglut.h` or unresolved external symbols usually require checking vcpkg integration, architecture, and installed triplets first.
- Some library-directory entries in the project refer to `C:\dev\vcpkg\installed`. Review them if your installation differs.
- CMake files exist, but their current source lists do not include the full Visual Studio build and dependency setup. They are not a verified replacement for the solution build or evidence of a working Linux port.
- A successful build does not test GUI interaction, MIDI-device playback, file preservation, or performance on large scores. Check those separately with representative files.

The commands above document the current source configuration; no clean-machine build was performed as part of this documentation update.
