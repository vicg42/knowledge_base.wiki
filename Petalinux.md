# Petalinux without internet
* Extract the downloaded tar contents of sstate-cache at any location
* petalinux-config
  * petalinux-config ---> Yocto Settings ---> Add pre-mirror url ---> file:///opt/xilinx/petalinux/sstate-rel-v2018.2/downloads
  * petalinux-config ---> Yocto Settings ---> Local sstate feeds settings ---> local sstate feeds url ---> /opt/xilinx/petalinux/sstate-rel-v2018.2/aarch64
  * petalinux-config ---> Yocto Settings ---> [*] Enable BB NO NETWORK

# Create project from bsp file
* petalinux-create -t project -s mzboard.bsp
* cd ./mzboard
* petalinux-config
* petalinux-build
* petalinux-package --boot --fsbl . /images/linux/zynq_fsbl. elf --u-boot --force
* В результате в каталоге ./images/linux/ сгенеряться все необходимые файлы

# Update hdf
*petalinux-config --get-hw-description=./images/linux/ -v
