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
