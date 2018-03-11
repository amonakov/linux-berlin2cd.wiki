## Status info and Linux 4.15 kernel patches for the Marvell Armada 1500 mini SoC found in Google Chromecast (1st generation) and Valve Steam Link devices.

This SoC is also referenced to as BG2CD, berlin2cd and MV88DE3005. In a few places its predecessor's id MV88DE3100 is carried over from earlier development.

I'm testing this on the Steam Link where replacement kernels can be loaded via [kexec](https://github.com/amonakov/kexec-module/). Devicetree board info: [berlin2cd-valve-steamlink.dts](https://github.com/amonakov/linux-berlin2cd/blob/4.15-berlin2cd/arch/arm/boot/dts/berlin2cd-valve-steamlink.dts).

Some patches are available on the [4.15-berlin2cd-v2 branch](https://github.com/amonakov/linux-berlin2cd/commits/4.15-berlin2cd-v2) and [are being upstreamed](http://lists.infradead.org/pipermail/linux-arm-kernel/2018-March/565397.html):
- netconsole support (accepted to 4.16 via net-next)
- berlin2cd.dtsi updates (warnings, thermal sensor)
- GPIO restart
- USB initialization bugfix

### Major devices without a mainline driver
- frame buffer and HDMI Tx
- audio
- hardware video decoding (Marvell Vmeta)
- DMA controller
- internal NAND flash controller
  - there's a patch by Antoine Ténart, but it seems it may become obsolete soon due to marvell_nand rework
  - access to internal flash is not required to have fun

### Misc TODO
- NFC (Near Field Communication) on SDIO
- cpuidle and suspend
  - pxa168_eth is missing pm hooks for suspend
- cpufreq and voltage scaling (not terribly useful on the Link though)
  - 88PG868 voltage regulator: [patch](https://patchwork.kernel.org/patch/10269327/)
- dw_wdt watchdog timeout seems to hang rather than reboot the device

### Driver exists, but not wired up in DT
- Vivante 3D GPU

### Devices that appear on other Armada SoCs but apparently not on Berlin:
- coherency fabric (?)
- Marvell XOR dma engine (memset/memcpy/xor/crc32) 
- CESA hwcrypto