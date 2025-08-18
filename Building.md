Currently, we are porting it as a secondary bootloader (Android boot.img).

```
-1: on-chip loader
0: preloader
1: LittleKernel
2: Android boot.img -> U-Boot
```

```
export ARCH=arm
export CROSS_COMPILE=arm-none-eabi-
make yoga-tablet-10_defconfig
make
```

You may like `make -j10`.