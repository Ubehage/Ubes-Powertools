# Ubes PowerTools

Small, portable Windows tools for pushing a PC to its limits and watching what happens:
Load the CPU, memory, disk and graphics card, flood the desktop with windows, and watch it all live.
A few everyday helpers are included too: a file copier that survives a failing disk, a disk editor, an ISO editor, a bit flipper, one that keeps the PC awake, and two ways to shut it down.
Inspired by the old Windows 2000 Resource Kit.

Every tool is a single program: no installer, no runtimes, nothing to set up. Most are written in VB6; Consume, CPU-Stress-64bit and EasyCopy-64bit are built with UBE-Basic and run on Linux too.
This repository holds only the ready-to-run EXEs; each tool's source code is in its own repository, linked below.

## Vision
- Empower the user to destroy their own PC, with a safety switch at hand.


## Included products
- CPU-Stress
  - Loads the CPU one processor thread at a time, or all of them at once. Click a thread in the overview to start or stop it.
  - Can run your own stress code: a short assembly script written in the built-in editor.  
    [CPU-Stress Repository](https://github.com/Ubehage/CPU-Stress)
- CPU-Stress-64bit
  - CPU-Stress as native 64-bit programs for Windows (`CPU-Stress-64bit.exe`) and Linux (`CPU-Stress-64bit`).
  - The same functions and the same version number. Scripts can use the 64-bit registers.  
    [CPU-Stress-64bit Repository](https://github.com/Ubehage/CPU-Stress-64bit)
- MemEater
  - Eats memory: all of the RAM in one click, or 1 GB at a time, also beyond the RAM and into the page file.
  - Can lock what it eats in RAM. Everything is given back with one click, and always when MemEater closes.  
    [MemEater Repository](https://github.com/Ubehage/MemEater)
- Consume
  - The memory eater for the console: takes all the memory there is, or a set amount, until its window is closed.
  - Can lock what it eats in RAM. For Windows (`Consume.exe`) and Linux (`consume`), native 64-bit.  
    [Consume Repository](https://github.com/Ubehage/Consume-64bit)
- DiskFiller
  - Makes a drive look full in a second without writing the data, and keeps it at the level you choose.
  - Gives the space back with one click. Even if DiskFiller crashes, Windows frees the space by itself.  
    [DiskFiller Repository](https://github.com/Ubehage/DiskFiller)
- GPU-Stress
  - Puts the graphics card under 3D and 2D load that you turn up step by step.
  - A short self-running demo in three scenes and four levels, from light to extreme, that ends with a score.  
    [GPU-Stress Repository](https://github.com/Ubehage/GPU-Stress)
- WindowFun
  - Fills the screen with windows that multiply: close a level, and twice as many windows open in the next one.
  - Made for fun, and a hard test of how Windows copes with thousands of windows.  
    [WindowFun Repository](https://github.com/Ubehage/WindowFun)
- StressMonitor
  - Shows every processor thread, memory, disks, network and GPU live, to watch while the other tools run.
  - Uses so little of the PC itself that it does not disturb the test.  
    [StressMonitor Repository](https://github.com/Ubehage/StressMonitor)
- PowerHold
  - Keeps the PC awake and the display on during a long stress run, until you stop it or for a set time.
  - Shows when Windows would otherwise sleep, turn the display off or start the screensaver. Changes no settings.  
    [PowerHold Repository](https://github.com/Ubehage/PowerHold)
- EasyCopy3
  - Copies files and folders and handles every error, so the copy can always go on, even from a failing disk.
  - Copy jobs that queue per disk, one UAC prompt per session, and a copy window for each job.  
    [EasyCopy3 Repository](https://github.com/Ubehage/EasyCopy-3)
- EasyCopy-64bit
  - EasyCopy3 as native 64-bit programs for Windows (`EasyCopy-64bit.exe`) and Linux (`EasyCopy-64bit`).
  - The same functions and the same version number.  
    [EasyCopy-64bit Repository](https://github.com/Ubehage/EasyCopy-3-64bit)
- DiskEditor
  - Shows disks, volumes and files sector by sector, in hex and as text, and explains the MBR, GPT, FAT and exFAT structures it finds.
  - Changes bytes and writes them back after a confirmation. The disk Windows runs from is refused unless you allow it.  
    [DiskEditor Repository](https://github.com/Ubehage/Disk-Editor)
- ISOEditor
  - Opens, changes and creates ISO images: their files and folders, their boot setup (BIOS and UEFI), and their bytes.
  - Edits floppy images too, opens CD images (BIN/CUE, CloneCD, NRG) and exports their audio tracks to MP3 and WAV.
  - Copies the boot setup from another image, or sets up UEFI from a folder. Every saved image is read back and compared before it replaces the old one.  
    [ISOEditor Repository](https://github.com/Ubehage/ISO-Editor)
- Bit Manipulator
  - Flips or removes a single bit anywhere in a file, in place or in a new copy, to see how programs handle a damaged file.  
    [Bit Manipulator Repository](https://github.com/Ubehage/Ubehage-s-Bit-Manipulator)
- ShutdownTimer
  - Shuts down, restarts, hibernates or logs off the PC after the hours, minutes and seconds you set.
  - Can force open programs to close, and install pending Windows updates on the way down.  
    [ShutdownTimer Repository](https://github.com/Ubehage/ShutdownTimer-v2)
- Reboot and Shutdown
  - Restarts the PC, waits for Windows to start and for you to log in, and then shuts it down.
  - On newer Windows versions, pending updates are installed during the restart.  
    [Reboot and Shutdown Repository](https://github.com/Ubehage/Reboot-and-Shutdown)
  
## Safety notice
- These programs all have the ability to crash Windows or potentially cause heat damage.
- Always save your work before testing.
- Use at your own risk.

## License
- MIT License. All code is free to use and modify.



