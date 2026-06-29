Currently, we are porting it as a secondary bootloader (Android boot.img).

```
-1: BootROM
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
make HOSTCC=clang mt6589_lenovo_blade_defconfig
make HOSTCC=clang CROSS_COMPILE=arm-linux-gnueabi- CC=clang AR=llvm-ar LD=ld.lld
./scripts/gen_compile_commands.py
# TODO: create mtk boot.img
```

You may like `make -j10`.