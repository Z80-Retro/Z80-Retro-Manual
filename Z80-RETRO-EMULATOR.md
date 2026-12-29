# Using the Etched Pixels Emulator Kit

[Back](./README.md)

The Etched Pixels Emulator kit supports the "Z80-Retro!" along with many other
homebrew projects.  

## Clone and Build

Clone the Etched Pixels Emulator Kit github repository here from here:
[https://codeberg.org/EtchedPixels/EmulatorKit](https://codeberg.org/EtchedPixels/EmulatorKit)

```bash
$ cd ${HOME}/retro/
$ git clone https://codeberg.org/EtchedPixels/EmulatorKit
$ cd ${HOME}/retro/EmulatorKit
$ make 2063 2063_sdl2
```

## Preparing the firmware and the SDCard image

You will need to prepare the firmware image and the SD Card image for use
with the emulator.  As we don't have a real formatted SD Card to work with
we need to create an sdcard.img file that will have the correctly formatted
partitions on it.

### Build the 2063-Z80-cpm Project

First do a build of the whole project from the root directory of the
2063-z80-cpm project.

```bash
$ cd 2063-Z80-cpm
$ make clean
$ make
```

This will create the following binaries needed for the next steps:

- 2063-Z80-cpm/boot/firmware.bin
- 2063-Z80-cpm/filesystem/drive.img

### Create the SD Card Image

The image is built directly in an ordinary file, so `sudo` is not needed.  These
steps are written for a Linux host.

Start by making a new folder so that we don't overwrite anything important.

```bash
$ mkdir ${HOME}/retro/emulator
$ cd ${HOME}/retro/emulator
```

Copy the `firmware.bin` file into the working directory and truncating it to 16KB.

```bash
$ cd ${HOME}/retro/emulator
$ cp ../2063-Z80-cpm/boot/firmware.bin ./
$ truncate --size=16K firmware.bin
```

Copy the `drive.img` to the working directory.

```bash
$ cd ${HOME}/retro/emulator
$ cp ../2063-Z80-cpm/filesystem/drive.img ./
```

Create the `sdcard.img` file in the working directory, partition it and copy the
CP/M file system on to it.

```bash
$ cd ${HOME}/retro/emulator
$ truncate -s 500M sdcard.img
$ printf 'label: dos\nstart=2048, size=128MiB, type=db\ntype=0c\n' | /usr/sbin/sfdisk sdcard.img
$ dd if=drive.img of=sdcard.img bs=512 seek=2048 conv=notrunc
```

- `truncate` creates an empty 500MB image file.
- `sfdisk` creates a 128MB CP/M partition starting at sector 2048, and a second
  partition filling the rest of the image.
- `dd` copies the `drive.img` CP/M file system to the start of the first
  partition.  `conv=notrunc` stops `dd` from cutting the image file short.

**Note:** The second partition is completely optional.  It is typed as FAT32 here,
but you can change the type if required.  To leave it out, remove `\ntype=0c`
from the `sfdisk` line.

Now you have the sdcard image ready for use with the emulator.

## Running the Emulator

To distinguish this "Z80-Retro!" project from a different
Z80-Retro project, the author has named the emulator `2063` after the board
number.

For convenience make a couple of symlinks.

```bash
$ cd ${HOME}/retro/emulator
$ ln -s <path/to/emulator-kit/>2063
$ ln -s <path/to/emulator-kit/>2063_sdl2
```

Run the emulator in text only mode.

```bash
$ cd ${HOME}/retro/emulator
$ ./2063 -r firmware.bin -S sdcard.img
```

```text
Z80 Retro Board 2063.3
git: v20230317.1-0-g8bcf644 2023-03-17 22:20:02 -0500
build: 2023-04-23 18:03:16+12:00

Booting SD card partition 1

Partition Table:
C1BE: 00 20 21 00 DB 71 21 10 00 08 00 00 00 00 04 00
C1CE: 00 71 22 10 0C BC 3D 3F 00 08 04 00 00 98 0B 00
C1DE: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
C1EE: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00

Partition 1 starting block number: 00000800
Partition 1 number of blocks:      00040000

Loading 0x20 512-byte blocks into 0xC000 - 0xFFFF
................................

Z80 Retro BIOS Copyright (C) 2021 John Winans
CP/M 2.2 Copyright (C) 1979 Digital Research
git: v20230317.1-0-g8bcf644 2023-03-17 22:20:02 -0500
build: 2023-04-22 17:56:49+12:00

NOTICE: rw_dmcache library installed.

a>
```

Run the emulator in text + graphics mode

```bash
./2063_sdl2 -r firmware.bin -S sdcard.img -T

```

Exit the emulator by typing `CTRL+\`  or in graphics mode by closing the
TMS9918 window.

<!-- vim: set tw=80 cc=80 ft=markdown et: -->
