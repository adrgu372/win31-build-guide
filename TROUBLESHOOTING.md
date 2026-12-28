# Troubleshooting notes

These are observations from the December 2026 experiment. Apply only relevant changes to your own disposable local working copy, and keep full build logs.

| Symptom | Finding / action | Status |
| --- | --- | --- |
| DOS mount says superuser required | Run the DOSBox MOUNT command inside DOSBox, not Linux mount. Check the actual host mount path. | Resolved |
| Build workers time out after 1800 seconds, linker displays prompts | Inspect link arguments and response files. Use the supported /BATCH option for the affected linker commands. Limit worker count. | Improved |
| MPLIB U2601: WEP / __GP multiply defined | Initial LIBW rebuild encountered duplicate definitions. Some compatible libraries from the local snapshot were used to unblock the build. | Workaround; not a clean rebuild |
| MASM A2116: TDB.INC not found | Supply the existing header from WIN31/CORE/KERNEL in the correct include path. | Resolved |
| LINK L2029: arithmetic helpers such as __aFlmul, __aFldiv, __ACRTUSED | These are compiler/DLL runtime symbols. Restore matching runtime libraries from authorized local tool directories; do not stub arithmetic helpers. | Resolved in GDI, DDEML, OLE, VER builds |
| LZ missing __dos_getftime or __dos_setftime | Correct the missing model-specific runtime library (MDLLCEW.LIB). | Resolved |
| VER unresolved LZREAD, LZCOPY, LZCLOSE, LZSEEK | Build LZ and promote its library before linking VER. | Resolved |
| SHELL C1024: DLGS.H not found | Restore DLGS.H and CDERR.H from the local SDK/COMMDLG directory into DEV/INC. | Resolved |
| WINOLDAP logo concatenation: Illegal Path | DOSBox 0.74-3 required the binary COPY concatenation operands without whitespace around plus signs. Verify WIN.COM and its size. | Resolved for VGA |
| MMSYSTEM C1024: MMSYSVER.H absent | Supply the matching multimedia header from SONIC/INC. | Header resolved |
| MMSYSTEM C1060: compiler out of far heap | Trying the large compiler pass (C1L.EXE) did not resolve it. | Open |
| MMSOUND missing MMSYSTEM.H, MMDDK.INC or RC preprocessing fails | Restore the correct multimedia headers, includes and MMSYSVER.VER to the effective multimedia include path. | MMSOUND built |
| WIN.COM displays logo then Executable Not Found | Include WSWAP.EXE, DSWAP.EXE and WINOLDAP.MOD from the successful retained worker. | Resolved |
| Boot log: Error loading (empty name) | A usable sound driver and sound.drv=MMSOUND.DRV were added. | Boot succeeded after this change |
| Calculator reports missing WIN87EM.DLL | See the verified WW0548 dependency in RUNTIME.md. | Resolved |
| Damaged library when using a Wine WIN87EM stub | The Wine copy was not a usable standalone Win16 DLL. Remove it. | Resolved |
| Downloaded file named WIN87EM.DLL is actually WOWEXEC | The inspected 8,960-byte file from a DLL download site contained an NE executable whose internal name was WOWEXEC. Check internal module names, not merely extensions; do not use that file. | Identified |
| Control Panel reports no CPL modules | MAIN.CPL and CPWIN386.CPL were present. The original UI gives this message for failed loads/initialization as well as missing modules. Check imports and CPL_INIT, not only file presence. | Open |
| Fixed mouse coordinates while clicks work | Both DOSBox and DOSBox-X failed to report motion in a DOS INT 33h test independent of Windows. Testing was via RustDesk on an X11 host. This points toward the remote input path; no confirmed physical-mouse result yet. | Open |
| WIN /3 pink graphics | Enhanced Mode binary exists but boot/display not validated. | Open |

## Findings from the second reproduction (macOS)

These add to the table above; its status column records the first experiment.

| Symptom | Finding / action | Status |
| --- | --- | --- |
| LINK L2029: DOSSETVEC, DOSEXIT, DOSQHANDTYPE, DOSWRITE | An OS/2 C runtime was linked. Put SONIC/TOOLS/LIB first in LIB; never rename the *LIBCE or *DLLCEMK files from DEV/LIB | Resolved |
| LINK L2029: ANSITOOEM, OEMTOANSI | The LIBW.LIB in use was incomplete: these are exported by the keyboard driver. Use the bundled LIBW.LIB from SONIC/TOOLS/LIB | Resolved |
| C1060 in USER (HELPCALL.C) | Use XMSMAKE and set MAKE=XMSMAKE | Resolved |
| C1060 in MMSYSTEM | Did not occur with XMSMAKE and the stock compiler. Cause of the original failure not isolated | Not reproduced |
| Control Panel reports no CPL modules | A one-pass build leaves MAIN.CPL without resources; see COMPONENTS.md. Also check VER.DLL and LZEXPAND.DLL, because CONTROL.EXE suppresses the loader's error box. That this explains the first experiment is an inference | Resolved here |
| WIN /3 pink graphics | Did not occur with the SYSTEM.INI in RUNTIME.md section 9. Cause not isolated | Not reproduced |
| Cannot find the file WINOLDAP.GRB | Install VGACOLOR.2GR and set 286grabber in SYSTEM.INI | Resolved |
| Object Packager: Failed to register server | OLESVR looks up the class in the registration database, which is normally loaded from SETUP.REG by REGEDIT. REGEDIT source was not found in the snapshot | Open |
| Sysedit: cannot open C:\CONFIG.SYS | The file does not exist in the DOSBox drive; harmless | Expected |
| C1024: OLE.H not found (Write, Paintbrush, Cardfile, Packager) | Add WIN31/SDK/OLE/CLIENT to INCLUDE | Resolved |
| C2061: HWAVE in MCISEQ | SONIC/DDK precedes SONIC/MMSYSTEM in INCLUDE; remove it | Resolved |
| A2116: mmddk.inc not found in MMSOUND | Add SONIC/DDK or SONIC/MMSYSTEM to INCLUDE | Resolved |
| MMSOUND stops after copying MMSOUND.RCV | TOUCH.EXE is missing from PATH; add SONIC/TOOLS/BIN | Resolved |
| CORE/SYSTEM fails immediately | No default makefile: use `-f system` | Resolved |
| TOOLHELP directory missing | The source is in CORE/DEBUG/TOOLHELP | Resolved |
| Starting a .SCR with WIN: no application is associated | Select it with SCRNSAVE.EXE in SYSTEM.INI, or copy it to an .EXE name and run it with /s | Expected |

## Build versus runtime success

A command-level PASS is not proof of a functioning binary: legacy makefiles can continue after ignored errors, return a misleading status, or copy stale files. Validate size, format, provenance, fresh timestamps, and actual execution. In particular do not count bundled libraries as built from source.

For the next diagnostic pass, prioritize the standard-mode runtime, test keyboard versus a physical mouse, inspect the Control Panel module-loading failures, and retry dependent application targets only after their libraries are validated.
