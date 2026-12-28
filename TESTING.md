# Test record — 28 December 2026

Host: Linux; DOSBox 0.74-3 for compilation and initial runtime. DOSBox-X was also used for input diagnostics. Four logical CPUs were visible. This is a lab notebook, not a certification of a complete distribution.

## Build evidence

| Component | Result | Evidence |
| --- | --- | --- |
| HIMEM, EMM386, RAMDRIVE, INC | Command-level PASS | Stage completed |
| LIBW | Partial / bundled dependencies | Command-level PASS after bootstrap; imported pre-existing libraries were used |
| KERNEL | PASS | Four NE kernel variants, retail and debug for 286/386; fresh artifacts absent from original tree |
| GDI, USER | PASS | Retail and debug NE executables verified; retail participated in boot |
| LZ, TOOLHELP, OLE, DDEML, COMMDLG, VER | Command-level PASS | Repaired core/SDK stage after missing header/runtime library issues |
| SHELL | PASS | Program Manager and Control Panel executable created |
| WINOLDAP | PASS | WIN.COM and associated swapper binaries found in retained worker |
| FONTS, SYSTEM, DOSX, LANGUAGE | Command-level PASS | Core stage; LANGUAGE produced no promoted artifacts |
| DISPLAY, KEYBOARD, MOUSE | Command-level PASS | Selected runtime driver build; motion not yet confirmed |
| CALC, NOTEPAD | PASS | Application build; Calculator runtime confirmed |
| WIN386R / WIN386D | Command-level PASS | WIN386.EXE, approximately 533 KiB / 1.2 MiB |
| MMSOUND | PASS | Driver built after include/resource fixes |
| MMSYSTEM | FAIL | Compiler C1060 |
| Full distribution | Not completed | Many applications and drivers still require repair |

Kernel artifacts measured on host:

| Build | Bytes |
| --- | ---: |
| KRNL286 retail | 71,730 |
| KRNL286 debug | 87,330 |
| KRNL386 retail | 75,490 |
| KRNL386 debug | 91,858 |

These sizes are evidence of one build, not required reproducibility targets.

## Runtime evidence

- Standard Mode (WIN /S): startup logo, Program Manager at 640x480, groups and application launching.
- Calculator: initially missing WIN87EM.DLL; opened and accepted keyboard input after the external WW0548 dependency was supplied.
- Single-application runtime: WIN /S CALC.EXE left Program Manager minimized on exit. With CALC.EXE configured as the [boot] shell and WIN87EM.DLL accessible, Calculator launched directly and the experimenter confirmed runtime-like exit back to DOS. The working original source-based reconstruction is therefore validated for this use case; it is not a claim of a separate official Runtime edition or a worldwide first.
- Notepad debug test: initialization, ShowWindow, message loop and timer/key/click events observed. Comprehensive editing not tested.
- Control Panel: opens but reports missing/unloadable .CPL modules; unresolved.
- Mouse: click messages reached the application, coordinates stayed fixed. Independent DOS motion test also failed during RustDesk use. Test with physical mouse before modifying Windows input code further.
- Enhanced Mode: pink display reported; not considered a runtime pass.

## Next steps

1. Confirm mouse motion with local physical input (not remote desktop).
2. Diagnose MAIN.CPL loading and dependencies.
3. Rebuild remaining application targets using the repaired stage outputs.
4. Address the MMSYSTEM compiler memory issue.
5. Assemble and test a separate Enhanced Mode runtime.
6. Re-run the manual instructions on a fresh authorized snapshot and document every environment adjustment and artifact checksum.

No full clean rebuild or distributable operating system is claimed.

# Second reproduction — 28 December 2026 (macOS)

Performed separately from the record above. Host: Apple Silicon, macOS 27.3; dosbox-staging 0.82.2 for both compilation and runtime. Programs were started one by one on disposable copies of the runtime, and each window was captured.

## Results

| Area | Result | Evidence |
| --- | --- | --- |
| KRNL386, GDI, USER retail | PASS | Boot in Standard and Enhanced Mode |
| KRNL386 sizes | Same as the first record | Retail 75,490 and debug 91,858 bytes. Only sizes were compared, not contents |
| Boot log | PASS | `WIN /S /B` and `WIN /3 /B` with no `LoadFail` entries |
| Program Manager, File Manager, Print Manager | PASS | Windows displayed |
| Control Panel | PASS | Nine applets, eleven with multimedia. Individual dialogs not tested |
| Minesweeper, Solitaire, Notepad, Write, Paintbrush, Terminal, Cardfile, Calendar, Clock, Character Map, Clipboard Viewer, Recorder, Sysedit, Tutorial, Winver | PASS | Windows displayed |
| WinHelp | PASS | Bundled CALC.HLP displayed |
| Mystify screen saver | PASS | Animation displayed |
| MMSYSTEM, Sound Recorder, Media Player | PASS | Compiled and windows displayed; playback not tested |
| PIF Editor | PASS | Window displayed |
| Enhanced Mode | PASS | Winver, File Manager and a DOS prompt; normal colors |
| Mouse | PASS | Pointer motion and menu use by a local user |
| Calculator | Blocked | Builds; WIN87EM.DLL was not installed |
| Object Packager | Partial | Builds and starts; "Failed to register server" |
| SETUP, SWAPFILE, language DLLs, debug binaries | Build only | Not run |

## Limits

- "PASS" means started and displayed, not functionally tested.
- C runtime and import libraries were the bundled ones. The Tutorial data file and the WinHelp DOS stub were bundled too.
- This was not a clean single-pass build. Some intermediate files (including fonts, debug kernel and GDI objects) came from an earlier partial attempt on the same host; the affected GDI binary was relinked with the correct libraries.
- No source file was edited except the WinHelp header described in [COMPONENTS.md](COMPONENTS.md#winhelp-winhelphelp31).

## Items from the first record that are now resolved or narrowed

1. Mouse motion works with local input.
2. MAIN.CPL loads when it contains its resources and VER.DLL and LZEXPAND.DLL are present.
3. Most remaining applications build.
4. MMSYSTEM compiles.
5. Enhanced Mode boots.

Still open: a clean rebuild from a fresh snapshot with checksums, and rebuilding the import libraries from source.
