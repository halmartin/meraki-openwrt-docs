# Overview

## Z1

"Teleworker" device with 802.11n and an integrated 5 port Gigabit switch.

Any Ethernet port can be used for tftp booting in U-Boot.

This device does not have secure boot, but cannot be flashed without hardware modification.

|||
|--|--|
|Model|Z1|
|CPU|Qualcomm Atheros AR9344|
|Flash MB|128 NAND|
|RAM MB|128|
|WLAN Hardware|Qualcomm Atheros AR9344, AR9280|
|WLAN 2.4GHz|b/g/n|
|WLAN 5.0GHz|a/n|
|Ethernet 1Gbit ports|5|

# Disclaimer

The following instructions are provided AS-IS and the author assumes no liability for any damages incurred.

Disassembling your devices and flashing bootloaders/firmwares will VOID any remaining warranty. Incorrectly flashing your device will lead to a brick that is only recoverable via hardware methods.

By continuing, you acknowledge that you understand the risks and hereby assume all responsibility for any damages or loss of functionality that may result.

# Disassembly

Remove the four torx screws on the bottom of the device under the rubber feet.

Using a guitar pick or similar plastic tool, insert it on the side between the metal bottom case and the side, pry up gently.

# Installation

The Meraki Z1 ships with a proprietary bootloader (nandloader) that directly
loads the Meraki firmware from NAND. There is no console and no way to
interrupt boot.

Meraki have also disabled the console in their firmware. At this time there
is no known workaround.

You will need:
* 3.3V SPI flash chip with at least 8MB (16MB recommended) in SOIC8 or SOIC16 package
* 200-300 Ohm 0.25W resistor
* soldering iron
* SPI programmer (ch341a, Raspberry Pi, etc)

## SPI

You need to *add* a pre-programmed SPI flash to the device, along with the resistor.

Choose one:
* SOIC8 package: U15
* SOIC16 package: U6

![Z1 SPI](images/Z1-SPI.jpg "Z1 unpopulated SPI footprint")

There is an unpopulated 4 pin connector with 2.54mm pitch near the SPI 
footprint on the PCB. After programming your SPI flash and soldering it,
you need to solder the 200-300 Ohm resistor between the leftmost (square)
pad (Vcc) and the CLK pin (SOIC8: pin 6, SOIC16: pin 16). Pin 16 of the SOIC16
footprint is connected to pin 6 of the SOIC8 so it's probably easier 
to solder the resistor to that contact in all cases.

![Z1 SPI annotated](images/Z1-SPI-close.jpg "Z1 SPI annotated")

![Z1 SPI SOIC16](images/Z1-SPI-SOIC16.jpg "Z1 SPI SOIC16")

The SPI chip is **permanently** installed in the router, you do not remove it after installing OpenWrt!

## Images

Four SPI ROM images are included in this repository. They are gzip compressed
and MUST be decompressed before writing to the SPI flash.

It is _recommended_ that you install a 16MB/128Mbit SPI flash, as this allows for a larger initramfs image. However, 8MB is possible, as after the `sysupgrade` the SPI only stores the `kernel`; `rootfs` and `rootfs_data` are stored on the internal NAND.

**Note**: the initramfs image loses all settings on reboot, it is only provided
for you to boot the router without UART and run sysupgrade over SSH.

The MAC address of the router in the above dump is random. It will be corrected
to the label MAC address when you run `sysupgrade`

----

Suitable for 8MB (64Mbit) SPI flash:

`Z1_uboot_art_8MB.bin.gz` contains only U-Boot and ART. You must use UART to
tftpboot the Z1-NOR initramfs image from U-Boot before running `sysupgrade`. 

`Z1_uboot_art_initramfs_8MB.bin.gz` contains U-Boot, ART, and an OpenWrt
initramfs image for the Z1-NOR. If you flash this, the router will automatically
boot the initramfs image, from which you run `sysupgrade` to install OpenWrt.

----

Suitable for 16MB (128Mbit) SPI flash:

`Z1_uboot_art_16MB.bin.gz` contains only U-Boot and ART. You must use UART to
tftpboot the Z1-NOR initramfs image from U-Boot before running `sysupgrade`

`Z1_uboot_art_initramfs_16MB.bin.gz` contains U-Boot, ART, and an OpenWrt
initramfs image for the Z1-NOR. If you flash this, the router will automatically
boot the initramfs image, from which you run `sysupgrade` to install OpenWrt.

## U-Boot

The device runs at 560MHz stock. There are three U-Boot builds provided:
* 550MHz Core/400MHz AHB/200MHz Memory
  * `router-u-boot-meraki_z1-550MHz-stock.bin`
* 600MHz Core/400MHz AHB/200MHz Memory
  * `router-u-boot-meraki_z1-600MHz.bin`
* 650MHz Core/400MHz AHB/200MHz Memory
  * `router-u-boot-meraki_z1-650MHz.bin`

In my limited testing, 650MHz was not stable. Your unit might be different.

If you flash 650MHz and experience frequent crashes under load, you can
flash a lower clocked build and see if that's stable.

The SPI dumps provided in this repository use 550MHz for maximum stability and compatibility.

### Upgrade U-Boot

```
tftpboot router-u-boot-meraki_z1-550MHz_stock.bin
erase $uboot_addr +$uboot_size
cp.b $loadaddr $uboot_addr $uboot_size
# run md.b $uboot_addr 0x100 to confirm it was written
reset
```

**Note**: If you reflash U-Boot to change the device clock speed, you MUST
power cycle/cold boot the device after flashing, do not run `reset`

### Erase U-Boot environment

This should not be necessary, but in case you messed up the U-Boot environment
you can erase it and fall back to the default with:

```
erase 0x9F020000 +0x10000
reset
```

After rebooting, you can re-save the stock env with:
```
saveenv
```

You will need to run `setenv ethaddr <you_MAC_addr>` after resetting the environment or your Z1 will have a random MAC address. This can also be done from OpenWrt with `fw_setenv ethaddr <your_MAC_addr>`

## UART

UART on these devices is 115200 baud, 3.3V.

The UART header has the silk screen `UART`, 2.54mm pitch and is populated.

DO NOT CONNECT TO THE VCC PIN. You will cause permanent damage to the device!

The UART pinout is:
|Pin|Function|
|--|--|
|1|Vcc (DO NOT CONNECT)|
|2|Tx|
|3|Rx|
|4|Ground|

Vcc pin is closest to the USB port, Ground closest to the front of the device.

## ART

The ath9k driver spews errors all over the console if there is no valid
data on the ART mtd.

For this reason, the flashable images here include ART data _from my unit_
which will be automatically replaced with your unique ART data during
`sysupgrade`

**DO NOT** enable WiFi in the initramfs build as you do not have the correct 
calibration data for your unit!

# New U-Boot

The new U-Boot allows interrupting automatic boot.
Press any key during the count down to get a shell.

```
* * * * * * * * * * * * * * * * * * * *
* ┬─┐┌─┐┬ ┬─┬─┌─┐┬─┐ ┬ ┬ ┌┐ ┌─┐┌─┐─┬─ *
* ├┬┘│ ││ │ │ ├─ ├┬┘ │ │─├┴┐│ ││ │ │  *
* ┴└─└─┘└─┘ ┴ └─┘┴└─ └─┘ └─┘└─┘└─┘ ┴  *
*_.-._.-._.-._.-._.-._.-._.-._.-._.-._*
*._.-._.-._.-._.-._.-._.-._.-._.-._.-.*
*                                     *
*            ) ) > ┬ < ( (            *
*                 _│_                 *
*                |   \                *
*    ._,---------'    `--------.      *
*    +_      www.DEROWE.com     )     *
*    ´ `-----------------------´      *
*                                     *
* Router U-Boot 1.0.0-31ec9c0c-dirty  *
*       Build date: 2026-12-15        *
* * * * * * * * * * * * * * * * * * * *

  BOARD: Meraki Z1
    SOC: AR9344 rev. 2
    CPU: MIPS 74Kc
    RAM: 128 MB DDR2 32-bit CL3-4-4-10
  FLASH: 16 MB Macronix MX25L128
   PCIe: 168C:FF1C
    MAC: E0:55:3D:2A:70:F8
   UART: 113636 bps
 CLOCKS: CPU/RAM/AHB/SPI/REF
         550/400/200/ 25/ 40 MHz

Hit any key to stop booting:
```

It also supports networking (e.g. `tftpboot`) via any Ethernet port.
