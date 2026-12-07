# Cemu-WiiRemote

## ONM Cemu 2.6 — Wii Remote Enhanced v0.4.0 (experimental)

The Windows build adds an independent adaptation of the discovery technique used in [Dolphin's Windows Wii Remote backend](https://github.com/dolphin-emu/dolphin/blob/master/Source/Core/Core/HW/WiimoteReal/IOWin.cpp). It preserves Cemu's standard Wiimote HIDAPI option and Wii U emulation. The new **Wiimote (Dolphin)** option resolves Bluetooth association endpoints and uses native Windows HID communication. This is not a complete port of Dolphin's GPL code; the Cemu modifications retain MPL-2.0.

### Windows executable

Open [Actions](https://github.com/Grimforsaken/Cemu-WiiRemote/actions), select the v0.4 build, and download the artifact named `ONM-Cemu-2.6-Wiimote-v0.4.0-Windows-x64` only after a successful run. The workflow checks the exact source hashes, applies both patches, and compiles the changed source. Do not replace a working installation or delete your mlc01 folder.

### Hardware test

1. Close Dolphin and stock Cemu. Start the experimental Cemu executable in a separate folder.
2. Open Input Settings, select Wii Remote emulation, then Add Controller > Wiimote (Dolphin).
3. Press 1+2 on the Wii Remote; the controller list refreshes automatically. Select the remote and add it.
4. Test buttons, tilt steering and reconnection in Mario Kart 8.

Only one Wii Remote backend can own discovery in a process. Restart Cemu to change backends; an old saved standard Wiimote profile may activate the original backend at startup. Use a fresh controller profile for testing. The changes have been checked against the supplied Cemu 2.6 source; compilation and physical-controller compatibility are not yet confirmed.
