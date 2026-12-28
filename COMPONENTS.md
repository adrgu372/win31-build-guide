# Component reference

Exact directory, arguments, extra includes, output and size for each component built in the second reproduction (macOS, 28 December 2026). Read [BUILD.md section 9](BUILD.md#9-second-reproduction-one-environment-for-almost-everything) first: every command below assumes that environment.

- "Make" is what follows `XMSMAKE` inside the listed directory. An empty cell means no arguments.
- Sizes are evidence of one build, not required values.
- "Runs" means the program was started in the rebuilt Windows and its window was seen. It does not mean that its functions were tested.
- Every listed Windows module had a clean log: no unresolved externals, no fatal errors.

## Core

| Component | Directory (under WIN31) | Make | Output | Bytes | Runtime |
| --- | --- | --- | --- | ---: | --- |
| Kernel 386 retail | CORE\KERNEL | `386P=1 DEST=RETAIL3 A1FLAGS="-DPROTECTMODE -DPM386" CFLAGS=-DPM386 BREAK=` | RETAIL3\KRNL386.EXE | 75,490 | Boots |
| GDI retail | CORE\GDI | `RETAIL=1` | RETAIL\GDI.EXE | 220,800 | Boots |
| GDI debug | CORE\GDI | | DEBUG\GDI.EXE | 230,944 | Not run |
| USER retail | CORE\USER | `RETAIL=1` | RETAIL\USER.EXE | 264,016 | Boots |
| USER debug | CORE\USER | | DEBUG\USER.EXE | 280,816 | Not run |
| DOSX retail | CORE\DOSX | `SRC=".." DEST="retail" OPTIONS=""` | RETAIL\DOSX.EXE | 32,682 | Boots |
| SYSTEM | CORE\SYSTEM | `-f system` (there is no default makefile) | SYSTEM.DRV | 2,304 | Boots |
| WINOLDAP | CORE\WINOLDAP\WOA286RM | `-f winnewap` | WINOLDAP.MOD | 31,232 | DOS prompt runs |
| Swappers | CORE\WINOLDAP\SWAPPER | first `-f winoldap`, then no arguments | WSWAP.EXE, DSWAP.EXE | 16,302 / 27,474 | DOS prompt runs |
| WIN.COM | CORE\WINOLDAP\SETUP | | WIN.COM (VGA logo) | 44,170 | Boots |
| Grabbers | CORE\WINOLDAP\GRABBERS | | VGA\VGACOLOR\VGACOLOR.2GR and 7 others | 4,484 | DOS prompt runs |
| TOOLHELP | CORE\DEBUG\TOOLHELP (not CORE\TOOLHELP) | | TOOLHELP.DLL | 14,128 | Not exercised |
| LZEXPAND | CORE\LZ\LIBS, then CORE\LZ\LZEXPAND | `/a winlza`, then `/a lzexpand` | LZEXPAND.DLL | 9,936 | Loaded by Control Panel |
| COMPRESS, EXPAND | CORE\LZ\LIBS, then CORE\LZ\DOS | `/a doslzas`, then `/a` | DOS programs | 15,259 / 15,285 | Not run |
| Language DLLs | CORE\LANGUAGE | | LANGSPA, LANGENG, LANGDUT, LANGSCA, LANGGER, LANGFRN | 3,072 each | Not run |

## Shell (CORE\SHELL)

| Component | Directory | Output | Bytes | Runtime |
| --- | --- | --- | ---: | --- |
| Shell library | LIBRARY | SHELL.DLL | 41,600 | Boots |
| Program Manager | PROGMAN | PROGMAN.EXE | 115,312 | Runs |
| Task Manager | TASKMAN | TASKMAN.EXE | 3,744 | Not exercised |
| File Manager | WINFILE | LFN\WINFILE.EXE | 146,864 | Runs, also in Enhanced Mode |
| Control Panel | CPL | CONTROL.EXE | 15,872 | Runs |
| Main applets | CONTROL (**two passes**, see below) | MAIN.CPL | 148,560 | Runs, nine icons |
| Print Manager | PRINTMAN | PRINTMAN.EXE | 43,248 | Runs |
| Screen saver library | SCRNSAVE\COMMON (build first) | SCRNSAVE.LIB | - | - |
| Screen savers | SCRNSAVE\DEFAULT, MYSTIFY, STARS, MARQUEE, FLYWIN | SCRNSAVE, SSMYST, SSSTARS, SSMARQUE, SSFLYWIN .SCR | 5,328 to 19,456 | Mystify runs; others not run |

### MAIN.CPL needs two passes

A clean build in CORE\SHELL\CONTROL reports success but leaves MAIN.CPL at 107,927 bytes **with no resources**. MAIN.TMP and MAIN.CPL are written within the same two-second DOS timestamp, so make considers MAIN.CPL current and skips the final `rc -31 control.res main.cpl`. Run make, touch MAIN.TMP from the host, and run make again:

~~~sh
touch /path/to/work/win31/core/shell/control/MAIN.TMP
~~~

The complete file is 148,560 bytes. The `control.exe` target in that same makefile is obsolete (CPMAIN.C is absent); CONTROL.EXE comes from the CPL directory.

## SDK libraries (SDK)

| Component | Directory | Make | Output | Bytes |
| --- | --- | --- | --- | ---: |
| Common dialogs | COMMDLG | | COMMDLG.DLL | 89,248 |
| OLE client | OLE\CLIENT | `RETAIL=1` | RETAIL\OLECLI.DLL | 83,456 |
| OLE server | OLE\SERVER | `RETAIL=1` | RETAIL\OLESVR.DLL | 24,064 |
| DDEML | DDEML | | RETAIL\DDEML.DLL | 36,864 |
| Version library | VER | `ver.dll` | VER.DLL | 9,008 |

## Applications (APPS)

"OLE" means OLE.H must be reachable: prepend `D:\WIN31\SDK\OLE\CLIENT` to INCLUDE. "TOOLHELP" likewise means `D:\WIN31\CORE\DEBUG\TOOLHELP`. Without them the build fails with C1024.

| Component | Directory | Extra | Bytes | DLLs beyond the core | Runtime |
| --- | --- | --- | ---: | --- | --- |
| Shared objects | COMMON (build first) | | - | - | - |
| Minesweeper | GAMES\WINMINE | | 27,776 | SHELL | Runs |
| Solitaire | GAMES\SOL | | 180,688 | SHELL | Runs |
| Calculator | CALC | | 43,072 | SHELL, WIN87EM | Needs WIN87EM.DLL |
| Notepad | NOTEPAD | | 32,736 | COMMDLG, SHELL | Runs |
| Clock | CLOCK | | 16,416 | COMMDLG, SHELL | Runs |
| Character Map | CHARMAP | | 22,016 | - | Runs |
| Clipboard Viewer | CLIPBRD | | 18,512 | COMMDLG, SHELL | Runs |
| Cardfile | CARDFILE | OLE, TOOLHELP | 93,184 | COMMDLG, SHELL, OLECLI | Runs |
| Calendar | CALENDAR | | 59,824 | COMMDLG, SHELL | Runs |
| Object Packager | PACKAGER | OLE, TOOLHELP | 76,480 | COMMDLG, SHELL, OLECLI, OLESVR, TOOLHELP | "Failed to register server" (see Troubleshooting) |
| Recorder | RECORDER | | 39,152 | RECORDER.DLL (10,414, same build), COMMDLG, SHELL | Runs |
| Sysedit | SYSEDIT | | 18,896 | SHELL | Runs |
| Write | WRITE | OLE | 244,976 | OLECLI, COMMDLG, SHELL | Runs |
| Paintbrush | PBRUSH | OLE | 183,376 | PBRUSH.DLL (6,766, same build), OLESVR, COMMDLG, SHELL | Runs |
| Terminal | TERMINAL | make `/f terminal.mak` | 148,160 | COMMDLG, SHELL | Runs |
| Tutorial | TUTOR | | 124,416 | WINTUTOR.DAT (bundled file, not rebuilt) | Runs |
| Winver | SETUP\WINVER | | 3,904 | - | Runs in both modes |
| Swapfile | SETUP\SPART | | 38,528 | - | Not run |
| Setup, retail | SETUP\COMMON, then SETUP\DOS, SETUP\WIN and SETUP | | 422,080 | LZEXPAND, VER, .INF files | Not run |

SETUP.EXE contains the DOS half as its stub. MKINF (SETUP\DOS\MKINF) also builds, and generated SETUP.INF and CONTROL.INF.

## Multimedia (SONIC)

Pass `DEBUG=NO`. Set these before the normal paths:

~~~text
INCLUDE  D:\SONIC\INC;D:\SONIC\MMSYSTEM;D:\SONIC\TOOLS\INC;D:\SONIC\RINC;D:\SONIC\TIMER\VTDAPI;D:\SONIC\VADLIBD;D:\SONIC\VSBD
LIB      D:\SONIC\MMSYSTEM
~~~

Do not put SONIC\DDK ahead of SONIC\MMSYSTEM: it holds the external MMDDK.H and MCISEQ then fails with C2061 on `HWAVE`. (MMSOUND itself also built with SONIC\DDK in the path.) SONIC\MMSYSTEM is needed in LIB because MMSYSTEM.LIB is not in SONIC\TOOLS\LIB.

| Component | Directory | Output | Bytes |
| --- | --- | --- | ---: |
| Sound driver | MMSOUND | MMSOUND.DRV | 3,440 |
| MMSYSTEM | MMSYSTEM, targets `mmsystem.dll mmsystem.sym mmsystem.lib` | MMSYSTEM.DLL | 61,648 |
| MMTASK | MMSYSTEM\MMTASK | MMTASK.TSK | 1,104 |
| Timer | TIMER | TIMER.DRV | 4,192 |
| Timer VxD | TIMER\VTDAPI, targets `..\..\bin\vtdapi.386 ..\..\bin\vtdapi.sym` | VTDAPI.386 | 5,244 |
| MCI drivers | MCICDA, MCISEQ, MCIWAVE | .DRV | 13,824 / 25,264 / 28,160 |
| Sound Recorder | SOUNDREC, and SOUNDREC\FONT for WAVELINE.FON | SOUNDREC.EXE | 51,305 |
| Media Player | MPLAYER | MPLAYER.EXE | 33,312 |
| Sound Blaster 1.0, 1.5 | SNDBLST1, SNDBLST2 | SNDBLST.DRV, SNDBLST2.DRV | 13,808 / 14,464 |
| AdLib, MPU-401, PC speaker | ADLIB, MPU401, SPEAKER | MSADLIB.DRV, MPU401.DRV, SPEAKER.DRV | 22,064 / 7,088 / 7,824 |
| Card VxDs | VADLIBD, VSBD, targets `..\bin\NAME.386 ..\bin\NAME.sym` | VADLIBD.386, VSBD.386 | 5,542 / 5,650 |
| Control Panel applets | CPL\DRIVERS, CPL\SOUND, CPL\MIDI | DRIVERS.CPL, SND.CPL, MIDIMAP.DRV | 41,440 / 8,192 / 52,784 |

MMSYSTEM built with XMSMAKE and the stock compiler; the C1060 failure of the first experiment did not occur. SONIC\MMSYSTEM contains a 1992 LIBENTRY.OBJ: rename it to force a rebuild from LIBENTRY.ASM. The explicit targets avoid default goals that write into the shared ..\inc and ..\lib directories.

Sound Recorder, Media Player and the Drivers and Sound applets run. **No audio playback was tested.**

## Enhanced Mode (WIN31\WIN386R)

Use this directory's own TOOLS, LIB, INCLUDE and DOSINC, not the environment of the other components, and its own TOOLS\XMSMAKE. Where a directory has no makefile, the master makefile copies WIN386R\NOMAKE there as MAKEFILE. Order:

1. VMM\DEBUG and VMM\MMGR with `BLDALL=T`; VMM\LOADER with `BLDALL=T BLDINTL=T`; VMM with `BLDALL=T BLDINTL=T norecur`.
2. Each VxD with `BLDALL=T BLDINTL=T`: under VXD, the directories BIOSXLAT, DEBUG, DOSMGR, DOSNET, EBIOS, PAGESWAP, PAGEFILE, REBOOT, SHELL, VCD, COMBUFF, VDMAD, VFD, VKD, VMCPD, PARITY, VDD\VGA, VMD, VMPOLL, VNETBIOS, VPICD, VPROD, VSD, VTD, V86MMGR, CDPSCSI, BLOCKDEV, WDCTRL, INT13 and QEMMFIX.
3. In VMM, target `win386`, which links WIN386.EXE.
4. VMDOSAPP\GRABBER, VMDOSAPP, VMDOSAPP\FONTS and VMDOSAPP\FONTS\SELECT.
5. PIFEDIT, WINMEM32 and W386CPL.

| Output | Bytes | Runtime |
| --- | ---: | --- |
| WIN386.EXE | 544,789 | Boots Enhanced Mode |
| WINOA386.MOD | 49,248 | DOS prompt runs |
| VGA.3GR | 16,384 | DOS prompt runs |
| PIFEDIT.EXE | 55,168 | Runs |
| WINMEM32.DLL | 4,320 | Not run |
| CPWIN386.CPL | 104,816 | Not exercised |

VXD\FASTDISK, VXD\VHD, VXD\VPD and the CPQAVDD display VxD were not attempted.

## WinHelp (WINHELP\HELP3.1)

WINHELP.EXE (256,480 bytes) builds with yet another toolchain and runs, displaying a bundled .HLP file.

- Environment: PATH `D:\WINHELP\THCTOOLS\BINR;D:\WINHELP\THCTOOLS\BIN`, LIB and INCLUDE from WINHELP\THCTOOLS, `CL=used`, `MASM=used`, and INIT pointing to a private directory with a TOOLS.INI. Run `nmake winhelp` in WINHELP\HELP3.1.
- INC\VERNUM.H lacks a macro that the source uses: an empty-string `szVerUser` definition was added.
- SRC\HC, SRC\FORAGE and SRC\SHED are missing from the snapshot, but the parent makefile includes them unconditionally. Placeholder makefiles there let it continue.
- Empty NWINLIB before rebuilding, otherwise LIB fails with U1151.
- The last step stamps a header checksum. Do not run RC on the finished EXE or alter its header.
- The DOS stub, WINEXEC.EXE, is a bundled binary.

## Not built

| Item | Reason |
| --- | --- |
| WIN87EM.DLL, REGEDIT, the help compiler | Source not found in the snapshot |
| .HLP files | Not attempted; the snapshot has help sources and a bundled HC31.EXE |
| Printer, network and power drivers; other displays and mice | Not attempted |
| KRNL286, WIN386D, debug SETUP, MSD, Sherlock, EMM386, RAMDRIVE | Not attempted in this reproduction |
