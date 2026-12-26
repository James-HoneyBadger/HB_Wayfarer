# HB Wayfarer

<!-- hbu-portfolio-badges -->
[![Host Checks](https://github.com/James-HoneyBadger/HB_Wayfarer/actions/workflows/host-checks.yml/badge.svg?branch=main)](https://github.com/James-HoneyBadger/HB_Wayfarer/actions/workflows/host-checks.yml) [![License](https://img.shields.io/github/license/James-HoneyBadger/HB_Wayfarer)](https://github.com/James-HoneyBadger/HB_Wayfarer/blob/main/LICENSE)
<!-- /hbu-portfolio-badges -->

[Project Wiki](https://github.com/James-HoneyBadger/HB_Wayfarer/wiki)

Keeping an original HP 620LX palmtop useful.

Wayfarer is James Temple's hardware-focused preservation and development project for the HP 620LX: Windows CE 2.0, NetBSD/hpcsh, CompactFlash storage, native applications and a SuperH cross-development toolchain. It is not a new BSD distribution or a replacement firmware.

## What works

- NetBSD 10.2/hpcsh boots to login on the physical 620LX from both the original 512 MB card and a separate 2 GB CompactFlash card.
- Keyboard, display, FFS root/work filesystems and swap have been demonstrated.
- The 2 GB card shares a FAT16 partition with Windows CE; a file written in NetBSD was opened in Pocket Word.
- A native Windows CE MessageBox demonstration and a read-only file attribute diagnostic ran on the physical device.
- The portable C Life demonstration passes host regression tests.

Physical Ethernet, automatic mounting after reboot, reverse CE-to-NetBSD file exchange and native SuperH qualification of the Life demonstration remain open. See the dated evidence rather than treating host tests as device qualification.

## Getting started

Read the [user guide](docs/USER_GUIDE.md) before preparing a card. Existing working media should be preserved.

- [Hardware inventory](docs/hardware.md) · [First boot](docs/first-boot.md) · [2 GB card qualification](docs/cf-qualification-20261209.md)
- [Networking](docs/networking.md) · [Driver research](docs/driver-research.md) · [Qualification checklist](docs/qualification.md) · [Development plan](docs/development-plan.md)

For emulator and ROM tooling, see [HB Odyssey](https://github.com/James-HoneyBadger/HB_Odyssey). Wayfarer was previously called HB NetBSD/SuperH.

## License

Original project code, scripts and documentation are [MIT](LICENSE), copyright (c) 2026 James Temple, subject to the scope and existing rights in [NOTICE.md](NOTICE.md). NetBSD, Windows CE and third-party materials retain their own terms. No firmware, proprietary binaries or disk images are supplied.

Maintained by James Temple as a personal retrocomputing and preservation project.
