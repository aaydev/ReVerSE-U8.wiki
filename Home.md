Welcome to the ReVerSE-U8 wiki!

# Control keys in U8-Speccy config:

* F3:  CPU Clock #1 7MHz (default) / 3.5MHz
* F4:  CPU Reset
* F5:  NMI
* F6:  divMMC off (defualt) / on
* F7:  Frame off (default) / on
* F8:  POST
* F9:  CPU Turbo Mode 14MHz (defualt) / 7MHz
* F10: GeneralSound Reset
* F11: SounDrive
* F12: Video Mode: Spectrum (defualt) / Pentagon

* Scroll Lock: Hard Reset
* Num. Lock: Kempston

# How to use divMMC

Format the sdcard to FAT16. Place files from [esxdos files](https://github.com/aaydev/ReVerSE-U8/tree/master/u8_speccy/softwares/sdcard-fat16).

0. Use Hard Reset
1. Press F9 to disable Turbo Mode
2. Select 48K mode
3. Press F6 to enable divMMC
4. Press Space + F5 to init divMMC
5. Press F4 to reset
6. Press F5 to open divMMC file browser

divMMC is able to proceed the FAT16 format only.

HEGluk is able to proceed the FAT32 format only.

Fatal is able to proceed FAT16 AND FAT32 formats.
