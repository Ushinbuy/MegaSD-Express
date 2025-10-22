# MegaSD

This board allows you to use an `M2 SSD` as a `microSD Express` card. It switches the PCIe lane from the `SD Express` or `microSD Express` card slots to the `M2 SSD` (type M or B+M) after successful initialization via the SDIO protocol.

### Notes:
* The SSD is powered by `USB PD`.
* If the switch is in the DIS position, the PCIe lane is not switched to the M2.
* Do not connect SD and microSD cards simultaneously.
* Please pay attention to the PCB stackup if you are ordering a PCB from Gerber files!

![MegaSD Boarfd view](Pictures/MegaSdBoard.png)