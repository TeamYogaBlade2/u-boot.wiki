Welcome to the u-boot wiki!

## porting priority

1. Display (framebuffer)
2. USB
3. Buttons
3. eMMC

## Current status

| str | state |
| --- | ----- |
|  Y  | Works |
|  N  | Not Working |
|  P  | Partial |
| N/A | Unknown, not checked. You can check it and report via issue(s) |

### SoC

| feat       | state | info |
| ---------- | ----- | ---- |
| CPU        |   P   | From postmarketOS mainline support information. Probably enough for U-Boot. |
| DRAM       |   P   | No initialization is implemented. |
| Clock      |   P   | DeviceTree uses fixed-clock. Driver (WIP) is based on MT6580. |
| Timer      |   Y   | Mainline |
| IRQ        |   Y   | Mainline |
| GIC        |   Y   | Mainline |
| UART       |   Y   | Mainline |
| Watchdog   |   Y   | Mainline |
| USB Host   |   N   | not interested... |
| USB Gadget |   N   | Check https://github.com/TeamYogaBlade2/u-boot/wiki/USB |
| GPIO       |   N   | LED, buttons? |
| DMA        |   N   | needed by USB (optional) |
| I2C        |   N   | needed by USB. almost same as MT7623. |

[<img height="500" alt="image" src="https://github.com/user-attachments/assets/ebe495e2-0ac2-4d5c-b815-3ca67f99b8c6" />](https://users.nik.uni-obuda.hu/sima/letoltes/Processor_families_Knowledge_Base_2019/MediaTek's_%20mobile_processor_lines_2019_01_18.pdf)

### Boards

#### b8000-f (b8000-h : N/A)

| feat           | state | info |
| -------------- | ----- | ---- |
| 0th bootloader |  N/A  | Probably it can't replace preloader. |
| 1st bootloader |  N/A  | At least it definitely doesn't work with the current config. |
| 2nd bootloader |   P   | Current target. |
| boot           |   Y   | |
| display        |   P   | At least simple-framebuffer works. |
| eMMC           |   N   | |
| SD Card        |   N   | |
| USB            |   N   | |
| USB Networking |   N   | Low priority, may be implemented. |
| UART           |  N/A  | I can't access it because I haven't disassembled it. |
| Buttons        |   N   | volume up/down and power buttons |
| Reboot         |   N   | |

#### b6000

N/A. I (akku) don't have it.