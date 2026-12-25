# HP 620LX inventory

- HP 620LX, Hitachi SH-3, 16 MB RAM.
- SiliconSystems 512 MB CF: owner reports successful NetBSD 10.2 boot,
  approximately 350 MB root and 32 MB swap.
- Verbatim 4 GB CF: earlier research media; not qualified for this setup.
- InnoDisk iCF4000 2 GB CF: boot and shared FAT16 transfer qualified on 2026-12-09; see [the recorded layout](cf-qualification-20261209.md).
- TRENDnet TE-CF100 10/100 Ethernet, FCC ID MQ4CFE100: detected on
  pcmcia1 as 0x0149:c1ab, not configured. See driver-research.md.
- USB CF reader: used for baseline preparation; spare-media preparation pending.

The installed system is 10.2; earlier 11.x downloads are not evidence
that the 10.2 installation files have been checksum-verified.
Preserve Windows CE data and the working 512 MB card.
