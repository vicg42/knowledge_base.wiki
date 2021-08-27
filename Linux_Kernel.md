##
* Install the kernel image and modules:
* $ kver=$(strings arch/arm64/boot/Image | grep -i "Linux version" | awk '{print $3}')
* $ sudo cp arch/arm64/boot/Image.gz /media/user/rootfs/boot/Image.gz-${kver}
* $ sudo ln -fs /boot/Image.gz-${kver} /media/user/rootfs/boot/Image.gz
* $ sudo make ARCH=arm64 modules_install INSTALL_MOD_PATH=/media/user/rootfs

* Install the device trees:
* $ sudo cp arch/arm64/boot/dts/freescale/*imx*var*.dtb /media/user/rootfs/boot/

## Image vs zImage vs uImage
* Image
  * the generic Linux kernel binary image file.

* zImage
  * a compressed version of the Linux kernel image that is self-extracting.

* uImage
  * an image file that has a U-Boot wrapper (installed by the mkimage utility) that includes the OS type and loader information. A very common practice (e.g. the typical Linux kernel Makefile) is to use a zImage file. Since a zImage file is self-extracting (i.e. needs no external decompressors), the wrapper would indicate that this kernel is "not compressed" even though it actually is.

* Image.ub
  * PetaLinux build Image (which have kernel image, ramdisk and dtb)

## get_user/put_user
* get_user - Получает простую переменную из пространства пользователя.
* put_user - Помещает простую переменную в пространство пользователя.

# pr_debug() in Linux Kernel
* При собрке ядра нужено установить CONFIG_DYNAMIC_DEBUG=y
* При компиляции драйвера использовать
```
 CFLAGS_[filename].o := -DDEBUG
```
* пример:
```
 CFLAGS_user_driver.o := -DDEBUG
```