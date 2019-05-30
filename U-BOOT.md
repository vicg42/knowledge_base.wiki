# Full help (https://www.denx.de/wiki/view/DULG/UBoot)

# uImage.FIT/howto.txt
* [howto.txt](https://github.com/Xilinx/u-boot-xlnx/blob/master/doc/uImage.FIT/howto.txt)
* [source_file_format](https://android.googlesource.com/device/ti/bootloader/uboot/+/6671d3fe57d47e341530a7c6deb3c8d43bad202e/doc/uImage.FIT/source_file_format.txt)
* [command_syntax_extensions.txt](https://github.com/siemens/u-boot/blob/master/doc/uImage.FIT/command_syntax_extensions.txt)
* [fdt-control](https://github.com/qemu/u-boot/blob/master/doc/README.fdt-control)
* [u-boot bootm](https://www.denx.de/wiki/view/DULG/UBootCmdGroupExec#Section_5.9.4.2.)
* example файла *.its
```
/dts-v1/;

/ {
	description = "Update system Device Tree fitImage";
	#address-cells = <1>;

	images {
		fdt@new-fdt {
			description = "new system Flattened Device Tree blob";
			data = /incbin/("./system_update.dtb");
			type = "flat_dt";
			arch = "arm";
			compression = "none";
			hash@1 {
				algo = "sha1";
			};
		};
	};

	configurations {
		default = "conf@update-dtb";
		conf@update-dtb {
			description = "1 update FDT blob";
			fdt = "fdt@new-fdt";
			hash@1 {
				algo = "sha1";
			};
		};
	};
}; 
```
* пример использования *.its
```
#!/bin/bash
#
# authors:    Victor Golovachenko
#

SCRIPT_NAME=`basename "$0"`

if [ -n "$1" ]; then
    if [ "$1" == "-h" ]; then
        echo "Usage: ./$SCRIPT_NAME [option] <path to derictory with new dts file>";
        echo "Mandatory option:";
        echo "    -h           help";
        echo "";
        echo "Example using:";
        echo "    sudo ./$SCRIPT_NAME ./imges/linux";
        echo "";
        exit 0
    else
        PATH_2_DTS=$1
    fi
else
    echo "Bad argument: try -h"
    exit 1
fi


dtc -I dts -O dtb -o $PATH_2_DTS/system_update.dtb $PATH_2_DTS/system_update.dts || exit 1

mkimage -f $PATH_2_DTS/system_update.its $PATH_2_DTS/system_update.img || exit 1 
```
* [Использование пользовательских скриптов для U-BOOT](https://www.denx.de/wiki/view/DULG/UBootCmdGroupExec#Section_5.9.4.1.)
