# Build procedure

This is a reconstruction of the successful and unsuccessful experiments on 28 December 2026, not a fully reproducible one-command release. The original source and tools are not distributed here. All paths refer to a separately obtained, authorized local working copy. These commands start the historical tools, not a new implementation. Some individual makefiles need adjustments described below.

## 1. Prepare a disposable build tree

The disc examined identifies itself as IBM OS/2 v2.x Windows 3.1 source code. Its extracted top-level directory contains four sibling directories: dos, sonic, win31 and winhelp. Mount their parent, not the inner win31 directory. Keep an untouched copy. Keep the runtime separate from the build. Reserve sufficient disk space for worker copies.

Linux example (replace the source path with your local path):

~~~sh
cp -a --reflink=auto /path/to/extracted/win31 "$HOME/win31-work"
dosbox -c 'mount d "/home/YOUR_USER/win31-work"' -c 'd:'
~~~

The path inside DOSBox should look like this:

- D:\DOS
- D:\SONIC
- D:\WIN31
- D:\WINHELP

Use DOSBox 0.74-3, dynamic core and maximum cycles for compilation. In its configuration, under cpu, use core=dynamic and cycles=max. A fixed value in the hundreds of millions is not a useful performance target. A four-logical-CPU Linux host performed much better with four independent workers than sixteen.

## 2. Establish the toolchain

Use the matching historical toolchain in the authorized source snapshot. Do not mix arbitrary versions of host compilers or import libraries.

Observed versions:

| Tool | Version observed |
| --- | --- |
| MASM | 5.10A |
| Microsoft C optimizing compiler | 6.00A |
| NMAKE | 1.12 / 1.20 (different components) |
| Microsoft segmented linker | 5.10 / 5.20.034 |
| XMSMAKE | 1.04 |
| Windows resource compiler | 3.10 |

Tool locations: D:\DOS\TOOLS\BIN for DOS components; D:\WIN31\DEV\TOOLS for the Windows core; D:\SONIC\TOOLS\BIN for multimedia; and independent WIN386R/WIN386D tool directories. The original SETENV.BAT files describe their INCLUDE/LIB/PATH variables. The original master BUILD.BAT references historical source-control servers, migration tools and network-drive variables; do not assume all of those services exist today.

## 3. Bootstrap DOS components

Inside DOSBox:

~~~bat
D:
CD \DOS\DEV
CALL SETENV
CD HIMEM
NMAKE
DIR HIMEM.SYS
~~~

This bootstrap was completed successfully; HIMEM.SYS was approximately 14 KiB. Build RAMDRIVE and EMM386 in their sibling directories with their own makefiles and matching DOS tool environment. The segmented linker can warn about a missing stack segment for a driver; inspect the final file and full log rather than treating every warning as fatal.

## 4. Set up Windows build environment

Switch to the Windows environment, from the root of the local tree:

~~~bat
D:
CD \WIN31
CALL SETENV
CD CORE
XMSMAKE INC
XMSMAKE LIBW
~~~

The core makefile has explicit INC and LIBW targets. Build and expose generated headers and import libraries before compiling consumers. Inspect the migration sections of the original makefiles to determine which generated files belong in DEV\INC and DEV\LIB. Historical migration commands may need replacement with local file copying; do not rely on successful migration if the log contains errors.

In the actual experiment the initial library rebuild emitted multiply-defined WEP and __GP symbols. Some import libraries subsequently came from files already present in the local snapshot (see Troubleshooting). This was not a clean, all-from-source library rebuild.

## 5. Resolve bootstrap dependencies

Before dependent builds, verify the following files are available to the appropriate tool:

- TDB.INC from WIN31\CORE\KERNEL in the effective include path, including WIN31\DEV\INC.
- DLGS.H and CDERR.H from WIN31\SDK\COMMDLG in WIN31\DEV\INC.
- Compiler-runtime libraries (including SDLLCEW.LIB, MDLLCEW.LIB and LDLLCEW.LIB) from the matching local SONIC\TOOLS\LIB and CORE\LIBW\CLIB directories in WIN31\DEV\LIB.
- Local import libraries for KERNEL, USER, GDI, DLLW and LIBW (the experiment used bundled copies when necessary). Record provenance; these are not newly compiled artifacts.

For link commands which stop for interactive input, inspect their response files, then use the historical LINK /BATCH option where supported. Apply corrections only to the disposable copy. Do not blanket-change all compiler flags or ignore linker failures.

## 6. Build in dependency waves

The following command groups describe a manual equivalent of the staged experiment using the original makefile targets. They were not independently rerun as an exact manual batch. Check each component log before starting consumers.

Core preparation and LZ:

~~~bat
CD \WIN31\CORE
XMSMAKE DOSX
XMSMAKE FONTS
XMSMAKE KERNEL
XMSMAKE GDI
XMSMAKE USER
XMSMAKE LANGUAGE
XMSMAKE SYSTEM
XMSMAKE TOOLHELP
XMSMAKE LZ
~~~

Promote the generated import library LZEXPAND.LIB into the effective library directory before VER. Promote other generated libraries and headers according to the original MIGRATE sections. Build the SDK:

~~~bat
CD \WIN31\SDK
XMSMAKE OLE
XMSMAKE DDEML
XMSMAKE COMMDLG
XMSMAKE VER
~~~

After promoting these outputs (especially VER, COMMDLG and LZEXPAND import libraries), build the shell and startup components:

~~~bat
CD \WIN31\CORE
XMSMAKE SHELL
XMSMAKE WINOLDAP
XMSMAKE GRABBERS
~~~

WINOLDAP combines the startup binary and display-specific logo data. DOSBox 0.74-3's COPY /B needed concatenation operands written without spaces around the plus signs. Verify the resulting WIN.COM exists and is not just the first operand. Retain the full worker directory: WSWAP.EXE, DSWAP.EXE, WINOLDAP.MOD and WIN.COM are needed for runtime assembly.

Drivers and selected applications:

~~~bat
CD \WIN31\DRIVERS
XMSMAKE DISPLAY
XMSMAKE KEYBOARD
XMSMAKE MOUSE
XMSMAKE COMM
CD \WIN31\APPS
XMSMAKE CALC
XMSMAKE NOTEPAD
~~~

The original build also includes PIFEDIT, WINMEM32, W386CPL, and separate retail and debug WIN386 directories. These were built in the first staged experiment. Select the corresponding target from each local makefile. WIN386R and WIN386D both produced WIN386.EXE, but booting Enhanced Mode was not validated.

## 7. Multimedia sound driver

The boot attempt failed with a blank Error loading message before a sound driver was supplied. The MMSOUND target was successfully built after restoring the multimedia header/resource include paths. Use the SONIC-specific SETENV.BAT and inspect the MMSOUND makefile.

Ensure the effective multimedia include directories contain MMSYSVER.H and MMSYSVER.VER (SONIC\INC), MMSYSTEM.H / MMSYSTEM.INC and MMDDK.H / MMDDK.INC from the matching local multimedia tree. The snapshot uses SONIC\TOOLS\INC; the experiment also populated the INCLUDE directory used by its wrapper. Check which path is actually set by your environment. Build MMSOUND and verify its resource-linking phase. MMSYSTEM itself still failed with C1060 (far heap exhausted); it is not claimed to be rebuilt.

## 8. Parallel builds and verification

The original experiment ran isolated DOSBox workers; dependency barriers merged only the successful workers' outputs. A worker ran one original target, kept its complete log and build directory, and copied changed artifacts back into the next stage. Four workers were useful on the test host. Do not run dependent tasks in parallel without promoting headers and libraries first. No automation script is published here.

On Linux, inspect new files with:

~~~sh
find /path/to/work -type f -iname 'krnl*.exe' -exec file {} \;
find /path/to/work -type f -iname 'krnl*.exe' -exec sha256sum {} \;
~~~

NE format validation is necessary but does not demonstrate that the system can boot. Keep failed logs, do not promote failed artifacts, and keep retail/debug variants separate. See [RUNTIME.md](RUNTIME.md) for assembling the tested runtime.
