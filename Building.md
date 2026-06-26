Currently, we are porting it as a secondary bootloader (Android boot.img).

```
-1: on-chip loader
0: preloader
1: LittleKernel
2: Android boot.img -> U-Boot
```

automatic
```sh
git clone https://github.com/TeamYogaBlade2/u-boot
# you may like
#  clone --filter=blob:none
#  clone --depth=1
cd u-boot
./build.sh
fastboot flash boot u-boot-mtk.img && fastboot reboot
```

manual
```sh
export ARCH=arm
export CROSS_COMPILE=arm-none-eabi-
make mt6589_lenovo_blade_defconfig
make
# TODO: create mtk boot.img
```

You may like `make -j10`.