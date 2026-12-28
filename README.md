# Duskcrate

A two-deck DJ app for the music you already have. It was called PHASE until version 1.2.0.

- NightDrive: the Auto DJ
- StemShift: vocals, drums, bass and music on their own knobs, live
- CrateSight: tempo, key, energy and sections of every song
- VoxFlip: mash-ups
- CrateMatch: the songs that fit the one playing
- CueSpark: jump points put on the pads for you
- SetScape: the timeline
- AfterTaste: learns from the transitions you like

More: https://duskcrate.vercel.app

This place only has the installers. Get the newest one under [Releases](https://github.com/euromoods/phase-dj-releases/releases/latest). From 1.2.0 on, the app updates itself.

The installer has no publisher certificate yet, so Windows may ask once before it opens: More info, then Run anyway.

In the browser: https://phase-dj.vercel.app

## System requirements

### Windows app

| | Minimum | Recommended |
|---|---|---|
| **Good for** | Mixing, NightDrive, recording, DJ gear | Everything, with StemShift and VoxFlip |
| **System** | Windows 10, 64-bit | Windows 11, 64-bit |
| **Processor** | Intel or AMD x64, 4 cores | 6 cores, Intel Core i5 12th gen class or newer |
| **Memory** | 8 GB | 16 GB |
| **Graphics** | Built-in graphics | Separate graphics card with 6 GB of its own memory or more, and WebGPU support |
| **Free disk space** | 3 GB | 5 GB on an SSD, plus room for songs and recordings |
| **Screen** | 1280 x 720 | 1920 x 1080 |
| **Sound** | Any sound output | Audio interface or DJ controller with 4 outputs, for headphone cueing |
| **Internet** | Not needed for your own music files | Needed for YouTube, SoundCloud and Spotify links, finding lyrics, and updates |

Windows on ARM has not been tested.

### What StemShift needs

- STEMS uses the graphics card. In our test, two split songs took about 2.2 GB of memory and 3.8 GB of graphics memory. Duskcrate gives most of it back after STEMS is switched off
- Without WebGPU, the processor splits the whole song first, which takes much longer. VoxFlip needs WebGPU

### In the browser

- **Computer:** a current version of Chrome or Edge. DJ gear only works in these two, on a computer. The memory, processor and graphics needs are the same as above
- **First use of StemShift:** downloads about 400 MB, once. The Windows app has these files inside
- **Mac:** use the browser version. Its lowest usable Mac has not been measured

### DJ gear (optional)

- **Controllers and players:** USB, with MIDI or HID
- **Turntables:** a control record (Serato, Traktor, rekordbox or Mixvibes), and an audio interface or DJ mixer with USB and one stereo input for each deck

### How these numbers were made

Memory was measured with PHASE 1.2.0 on one computer: Core i5-12400, 32 GB of memory, GeForce RTX 5060 Ti. The app used about 0.9 GB of memory with 10 songs and STEMS off, and takes about 1 GB on the disk. The minimum and recommended columns are estimates from those numbers, not tests on slower computers.
