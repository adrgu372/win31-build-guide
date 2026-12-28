# Assemble and run the experimental runtime

Use a fresh writable directory, not the original source or a production installation. The tested host was Linux with DOSBox 0.74-3. Standard Mode was used. This is a minimal, incomplete runtime, not a Windows installer.

## 1. Create a runtime directory

~~~sh
mkdir -p "$HOME/win31-runtime/WINDOWS/SYSTEM"
~~~

Copy the following files from the successful local build tree to WINDOWS, retaining their DOS filenames (case-insensitive within DOSBox). The paths in the table are relative to the build-tree root. Use retail builds for the normal run; preserve debug builds separately.

| Output | Location / notes |
| --- | --- |
| KRNL286.EXE | win31/core/kernel/retail2 |
| KRNL386.EXE | win31/core/kernel/retail3 |
| WIN386.EXE | win31/win386r (Enhanced Mode not validated) |
| USER.EXE, GDI.EXE | respective core user and gdi retail directories |
| DOSX.EXE | win31/core/dosx/retail |
| SYSTEM.DRV | win31/core/system |
| VGA.DRV | win31/drivers/display/4plane/vga (retail) |
| KEYBOARD.DRV | KBD.DRV from the successful keyboard build, renamed |
| MOUSE.DRV | win31/drivers/mouse/801 |
| COMM.DRV | win31/drivers/comm |
| VGASYS.FON | win31/core/fonts/system/vga |
| VGAFIX.FON, VGAOEM.FON | win31/core/fonts/fixed/vga |
| WIN.COM | win31/core/winoldap/setup in retained worker |
| WSWAP.EXE, DSWAP.EXE | win31/core/winoldap/swapper |
| WINOLDAP.MOD | win31/core/winoldap/woa286rm |
| PROGMAN.EXE | win31/core/shell/progman |
| SHELL.DLL | win31/core/shell/library |
| WINFILE.EXE | win31/core/shell/winfile/lfn |
| CALC.EXE, NOTEPAD.EXE | win31/apps/calc and win31/apps/notepad |
| MMSOUND.DRV | successful SONIC MMSOUND driver build |

Copy available support modules from successful builds, including COMMDLG.DLL, LZEXPAND.DLL, VER.DLL, TOOLHELP.DLL, DDEML.DLL, OLECLI.DLL and OLESVR.DLL as appropriate. For the Control Panel, MAIN.CPL and CPWIN386.CPL go in WINDOWS\SYSTEM; merely having these files did not make Control Panel functional in the experiment. Keep support DLLs and drivers in the system directory as well if your loader configuration requires it. Do not replace good files with artifacts from failed builds.

## 2. Configure Windows

Use the local snapshot's WIN.SRC in win31/apps/setup as the starting point for WIN.INI. SYSTEM.INI was assembled manually. The core of the tested boot configuration was:

~~~ini
[boot]
shell=PROGMAN.EXE
display.drv=VGA.DRV
system.drv=SYSTEM.DRV
keyboard.drv=KEYBOARD.DRV
mouse.drv=MOUSE.DRV
comm.drv=COMM.DRV
fonts.fon=VGASYS.FON
fixedfon.fon=VGAFIX.FON
oemfonts.fon=VGAOEM.FON
sound.drv=MMSOUND.DRV
network.drv=
drivers=

[keyboard]
type=4
subtype=0
~~~

This is a minimal starting configuration, not a complete copy of every INI entry used during testing. Add locally available keyboard and language support only when the corresponding binaries exist. Do not point at missing driver modules. For an ordinary emulated PS/2 mouse, MOUSE.INI may use [mouse] and MouseType=PS2. Physical mouse motion was not validated during the remote session.

## 3. Boot in Standard Mode

~~~sh
dosbox \
  -c "mount c \"$HOME/win31-runtime\"" \
  -c 'c:' \
  -c 'cd \WINDOWS' \
  -c 'SET PATH=C:\WINDOWS;C:\WINDOWS\SYSTEM;Z:\' \
  -c 'WIN /S'
~~~

A successful initial result is the startup logo followed by Program Manager, with a working keyboard. Use Program Manager > File > New to create groups and program items for the files you have actually built. For example, add C:\WINDOWS\CALC.EXE and C:\WINDOWS\NOTEPAD.EXE. The original experiment also successfully loaded a generated GRP file, but no group-generation code is published.

## 4. Supply Calculator's missing floating-point runtime

The source snapshot included WIN87EM.LIB, not the corresponding functioning WIN87EM.DLL. Microsoft Product Support Services Application Note WW0548, revision May 1992, contains an updated Win16 WIN87EM.DLL for Windows 3.1. The test used the copy obtained by the experimenter from the vintage documentation archive at https://www.conradshome.com/win31/archive/ . Obtain an authorized copy yourself.

Inspect your local archive before extracting; the file tested was a ZIP self-extracting archive. The original file was 12,800 bytes, NE format, and had the internal module name WIN87EM and an import of KERNEL. Do not run an old self-extracting program on the host.

~~~sh
unzip -l "$HOME/Downloads/ww0548.exe"
unzip -p "$HOME/Downloads/ww0548.exe" WIN87EM.DLL \
  > "$HOME/win31-runtime/WINDOWS/SYSTEM/WIN87EM.DLL"
file "$HOME/win31-runtime/WINDOWS/SYSTEM/WIN87EM.DLL"
~~~

The binary used in this experiment had SHA-256:

5972ed9c252114a56ae9e446cfafbda5aac5f86cf8144d11d0449fb609cbd6d9

The hash identifies that tested file; it is not an independent authenticity/signature check.

Start Calculator directly:

~~~sh
dosbox \
  -c "mount c \"$HOME/win31-runtime\"" \
  -c 'c:' \
  -c 'cd \WINDOWS' \
  -c 'SET PATH=C:\WINDOWS;C:\WINDOWS\SYSTEM;Z:\' \
  -c 'WIN /S CALC.EXE'
~~~

Calculator displayed its window and accepted keyboard input after this dependency was installed. No original binaries are supplied in this repository.

## 5. Test incrementally

Use Standard Mode before attempting WIN /3. Enhanced Mode showed a pink display during the experiment; no reliable fix has been validated. Use fresh snapshots for debug binaries and configuration changes.


## 6. Single-application runtime (validated)

Launching WIN /S CALC.EXE under the standard configuration launches Calculator but leaves Program Manager minimized after the application closes. To reproduce the behavior of an application-specific Windows runtime, set Calculator as the shell itself in a separate runtime copy.

~~~sh
TEST=$(mktemp -d "$HOME/win31-runtime-single.XXXXXX")
cp -a --reflink=auto "$HOME/win31-runtime/." "$TEST/"
sed -i 's/^shell=.*/shell=CALC.EXE/I' "$TEST/WINDOWS/SYSTEM.INI"
cp -v "$TEST/WINDOWS/SYSTEM/WIN87EM.DLL" "$TEST/WINDOWS/WIN87EM.DLL"

dosbox \
  -c "mount c \"$TEST\"" \
  -c 'c:' \
  -c 'cd \WINDOWS' \
  -c 'SET PATH=C:\WINDOWS;C:\WINDOWS\SYSTEM;Z:\' \
  -c 'WIN /S'
~~~

The relevant SYSTEM.INI setting is shell=CALC.EXE in [boot]. In the successful test, closing Calculator returned to DOS rather than displaying Program Manager. The WIN87EM.DLL was present in the copied runtime and was also placed next to Calculator, with the Windows directories on PATH.

This is a demonstrated single-application configuration of the rebuilt Windows 3.1 components, not evidence that Microsoft released a separate Windows 3.1 Runtime edition. The historical source still contains compatibility handling for older Runtime editions: core/kernel/LDAUX.ASM (around line 427) describes Excel 2.1 and earlier detecting Runtime through the MSDOS module. The kernel makefile also defines separate ROMWIN builds for 286 and 386, which are distinct from this runtime configuration and have not been tested.

## 7. Fuller desktop (second reproduction)

Tested on macOS with dosbox-staging 0.82.2 and 16 MB of memory. In addition to section 1:

| Files | Destination |
| --- | --- |
| COMMDLG, SHELL, VER, LZEXPAND, TOOLHELP, OLECLI, OLESVR, DDEML .DLL | WINDOWS\SYSTEM |
| MAIN.CPL (complete, 148,560 bytes), DRIVERS.CPL, SND.CPL | WINDOWS\SYSTEM |
| KBDUS.DLL, plus SSERIFE.FON, SERIFE.FON and COURE.FON | WINDOWS\SYSTEM |
| VGACOLOR.2GR | WINDOWS\SYSTEM |
| Applications, WINHELP.EXE, *.SCR, RECORDER.DLL, PBRUSH.DLL, WINTUTOR.DAT | WINDOWS |
| win31/apps/setup/CONTROL.SRC, renamed CONTROL.INI | WINDOWS |

Core modules (KRNL386, USER, GDI, drivers and fonts) were placed only in WINDOWS\SYSTEM, with WIN.COM in WINDOWS. Add `keyboard.dll=KBDUS.DLL` to `[keyboard]`, and list the fonts in the `[fonts]` section of WIN.INI, for example `MS Sans Serif 8,10,12,14,18,24 (VGA res)=SSERIFE.FON`.

Control Panel then shows Color, Fonts, Ports, Mouse, Desktop, Keyboard, Printers, International and Date/Time. With the multimedia files it also shows Drivers and Sound. MAIN.CPL imports VER and LZEXPAND; without either it cannot load.

`WIN /S /B` writes BOOTLOG.TXT. Search it for `LoadFail` before looking for more complicated causes.

## 8. DOS prompt

Without a grabber, starting COMMAND.COM reports `Cannot find the file WINOLDAP.GRB`. Install VGACOLOR.2GR and add this to `[boot]`:

~~~ini
286grabber=VGACOLOR.2GR
~~~

Restart Windows, then use File > Run > COMMAND.COM. The prompt ran in Standard and Enhanced Mode. Returning with `exit` was not verified.

## 9. Multimedia and Enhanced Mode

Copy to WINDOWS\SYSTEM: MMSYSTEM.DLL, MMTASK.TSK, the multimedia .DRV and .386 files, WIN386.EXE, WINOA386.MOD, VGA.3GR, the WIN386R fonts and CPWIN386.CPL. Copy SOUNDREC.EXE, MPLAYER.EXE, PIFEDIT.EXE and WAVELINE.FON to WINDOWS. Then extend SYSTEM.INI:

~~~ini
[boot]
drivers=mmsystem.dll
386grabber=VGA.3GR

[386Enh]
display=*vddvga
keyboard=*vkd
mouse=*vmd
network=*vnetbios,*dosnet
ebios=*ebios
device=vtdapi.386
device=*vpicd
device=*vtd
device=*reboot
device=*vdmad
device=*vsd
device=*v86mmgr
device=*pageswap
device=*dosmgr
device=*vmpoll
device=*wshell
device=*BLOCKDEV
device=*PAGEFILE
device=*vfd
device=*parity
device=*biosxlat
device=*vcd
device=*vmcpd
device=*combuff
device=*cdpscsi
local=CON
FileSysChange=off
Paging=no

[drivers]
timer=timer.drv
midimapper=midimap.drv
wave=sndblst2.drv
midi=msadlib.drv

[sndblst.drv]
port=220
int=7
dmachannel=1

[mci]
WaveAudio=mciwave.drv
Sequencer=mciseq.drv
CDAudio=mcicda.drv
~~~

The `[boot]` lines are additions to the existing section, not a replacement. SNDBLST2.DRV reads the `[sndblst.drv]` section too.

`WIN /3` then boots to a normally colored desktop, and Winver reports `386 Enhanced Mode Windows Version 3.10`. The pink display of the first experiment did not appear. The exact difference responsible was not isolated: the host, DOSBox version, SYSTEM.INI and grabber all differed. Paging was disabled, so swap files are untested. Sound drivers load, but playback was not tested. SETUP.INF also pairs the Sound Blaster drivers with VSBD.386, which was not enabled here.
