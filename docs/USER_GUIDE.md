# User guide

## What you need

An HP 620LX, its charger, a spare compatible CompactFlash card (the tested configuration used 2 GB), a CF reader and a host computer for file preparation. The project is for the physical HP 620LX; see [HB Odyssey](https://github.com/James-HoneyBadger/HB_Odyssey) if you want to experiment with an emulator.

## Start with the original system

1. Verify the device starts in Windows CE and back up its RAM data, settings and working CF card.
2. Keep the original card unchanged. Use a separate, disposable card for experiments.
3. Follow the [first-boot notes](first-boot.md) and the [upstream NetBSD hpcsh installation guide](https://wiki.netbsd.org/tutorials/how_to_install_netbsd_on_hpcsh/). Use matching NetBSD 10.2 bootloader, kernel and installation sets from official NetBSD sources; verify their checksums.
4. Study the [tested 2 GB layout](cf-qualification-20261209.md) before partitioning. The raw disk partition is reserved, not swap. Do not reuse geometry blindly on a different card.
5. Boot using HPCBOOT from the CE-readable FAT partition and record the installed release, mounts and swap. Preserve a rollback card.

No images or proprietary software are distributed, and these notes are not an automated installer.

## What you can do now

The tested layout has a small NetBSD root filesystem, an FFS work area and a FAT16 partition shared with CE. After verifying the actual device and mount, use the FAT16 area to transfer ordinary files. Halt NetBSD cleanly before returning to CE. NetBSD-to-CE transfer is documented; reverse transfer and automatic remount are not yet qualified.

Network access on the physical 620LX is not established. The [networking notes](networking.md) explain the PCMCIA investigation and the remaining acceptance tests.

## Develop on a host

Clone this repository and run the portable Life test using a C compiler and make:

```sh
git clone https://github.com/James-HoneyBadger/HB_Wayfarer.git
cd HB_Wayfarer
make test
```

The [development plan](development-plan.md) describes cross-building and native application work. Host success is not evidence that the application runs on SuperH or the physical machine.

## Where to look next

- [Hardware inventory](hardware.md)
- [Physical test evidence](qualification.md)
- [Networking and driver research](driver-research.md)
- [License and exclusions](../NOTICE.md)
