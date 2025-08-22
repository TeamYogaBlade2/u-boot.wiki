MT6589's USB is based on Mentor Graphics (INVENTRA?) IP core.

## lsusb (akku, b8000-f)

fastboot
```
Bus 001 Device 102: ID 0bb4:0c01 HTC (High Tech Computer Corp.) Dream / ADP1 / G1 / Magic / Tattoo / FP1
```

TWRP recovery
```
Bus 001 Device 104: ID 17ef:7495 Lenovo Yoga_B6-8
```

preloader
```
Bus 001 Device 107: ID 0e8d:2000 MediaTek Inc. MT65xx Preloader
``` 

## Downstream kernel

```
CONFIG_USB_MTK_HDRC=y
CONFIG_USB_MTK_HDRC_GADGET=y
# CONFIG_USB_MTK_OTG is not set
CONFIG_USB_MTK_DEBUG_FS=y
CONFIG_USB_MTK_DEBUG=y
# CONFIG_USB_MTK_HDRC_HCD is not set
#
# MediaTek OFN / Jogball Related Drivers
#
CONFIG_MTK_PMIC_WRAP=y
CONFIG_USB_MTK_ACM_TEMP=y
CONFIG_ION_MTK=y
CONFIG_USB_MTK_OTG=y
CONFIG_USB_MTK_HDRC_HCD=y
# CONFIG_USB_MTK_DEBUG_FS is not set
# CONFIG_USB_MTK_DEBUG is not set
```
https://github.com/TeamYogaBlade2/linux/blob/0e300975b152c52e3abe44b3fb07437c2b015036/arch/arm/boot/dts/mediatek/mt6589-blade10.dtsi