# Windows 3.1 build guide

A software archaeology experiment: rebuilding selected components of the historical IBM OS/2 v2.x Windows 3.1 source snapshot with its period toolchain under DOSBox on Linux, and assembling a minimal working Win16 environment.

**Documentation only.** No Microsoft or IBM source code, proprietary tools, patches containing proprietary code, binaries, ROMs, disk images, or automation scripts are hosted here. This is not a Windows distribution, a claim of open-source licensing for the historical code, or a VibeMach component. Obtain any third-party materials independently with appropriate permission. Windows and IBM product names are used for identification only.

## Working source-based reconstruction

**The original Windows 3.1 core is demonstrably functional when rebuilt from this historical source snapshot.** This project has reached a real Standard Mode desktop and executed a rebuilt application on the rebuilt KERNEL, USER and GDI components, rather than merely inspecting the sources or reproducing the user interface. A single-application runtime configuration was subsequently validated: Calculator starts directly and closing it returns to DOS. Some original bundled libraries and the external WW0548 update remain dependencies. This is the first verified working reconstruction in this project; no worldwide priority or complete clean build is claimed.

## Start here

1. [Build procedure](BUILD.md) — prepare a disposable source tree, configure DOSBox, bootstrap the DOS and Windows toolchains, build in dependency order, and check artifacts.
2. [Runtime setup](RUNTIME.md) — assemble a minimal Windows directory, configure Standard Mode, and supply Calculator's missing floating-point runtime.
3. [Troubleshooting](TROUBLESHOOTING.md) — linker errors, missing headers/libraries, startup failures, Control Panel and mouse diagnostics.
4. [Test record](TESTING.md) — successful and unsuccessful components, measurements, runtime evidence, and remaining work.
5. [Component reference](COMPONENTS.md) — directory, make arguments, includes, output sizes and runtime result for each component.

## Current status (28 December 2026)

- **Confirmed:** retail and debug 286/386 kernel builds, USER/GDI retail and debug builds, startup logo, Standard Mode desktop, Program Manager group loading, Calculator window and keyboard input, and single-application runtime with Calculator as the shell.
- **Build results only:** WIN386 retail/debug, selected drivers and SDK libraries. Command-level success is not a guarantee of runtime correctness.
- **Unresolved:** Control Panel applets, remote mouse motion, Enhanced Mode graphics, multimedia system compilation, the remaining applications and a complete clean rebuild.

### Second reproduction (macOS, 28 December 2026)

A separate run on Apple Silicon with dosbox-staging went further, using the same snapshot:

- **Confirmed at runtime:** Standard and Enhanced Mode, Control Panel, File Manager, WinHelp, a DOS prompt, and most bundled applications, including Minesweeper, Solitaire, Write and Paintbrush.
- **Compiled and loading, playback untested:** MMSYSTEM, Sound Recorder, Media Player and the sound card drivers.
- **Still open:** Object Packager registration, printer and network drivers, help files, and a clean single-pass rebuild. Calculator still needs an external WIN87EM.DLL.

The main lessons are to use the Windows libraries in SONIC\TOOLS\LIB and to run XMSMAKE throughout. See [BUILD.md section 9](BUILD.md#9-second-reproduction-one-environment-for-almost-everything) and the [test record](TESTING.md). The status list above describes the first experiment.

The examined extracted disc contained about 217 MiB across 15,071 files; the local CLOC report counted approximately 1.54 million recognized lines of code, including assembly. These are measurements of one snapshot, not estimates of Windows 3.1 as a whole.

The original build uses Microsoft C 6.00A, MASM 5.10A, segmented LINK and NMAKE/XMSMAKE. Modern parallelism was achieved by independent DOSBox workers with dependency barriers, not by using GNU Make on the original makefiles.

The instructions describe the experiment and a manual equivalent of the build waves. They have not yet been rerun from a completely fresh snapshot without the original orchestration. Some bundled libraries and an external Microsoft WW0548 floating-point update were required. See the individual documents for the distinctions.

## Reference

- [Conrad's Home — Windows 3.1 Archive](https://www.conradshome.com/win31/archive/), a useful reference for historical support notes such as WW0548.
- The local snapshot's own SETENV.BAT, BUILD.BAT and per-component makefiles are the primary references for the build procedure.
- https://archive.org/download/ibm-os2-v2.x-windows-3.1-source-code

Contributions are welcome in the form of independently written documentation, verified commands, and reproducible test results. Please do not upload third-party proprietary source code or binaries.
