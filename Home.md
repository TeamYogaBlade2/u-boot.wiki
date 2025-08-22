Welcome to the u-boot wiki!

## porting priority

1. Display (framebuffer)
2. USB
3. Buttons
3. eMMC

## Current status

| str | state |
| --- | ----- |
|  Y | Works |
|  N  | Not Working |
|  P  | Partial |
| N/A | Unknown, not checked. You can check it and report via issue(s) |

### b8000-f (b8000-h : N/A)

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

### b6000

N/A. I (akku) don't have it.