# Petalinux without internet
* Extract the downloaded tar contents of sstate-cache at any location
* petalinux-config
  * petalinux-config ---> Yocto Settings ---> Add pre-mirror url ---> file:///opt/xilinx/petalinux/sstate-rel-v2018.2/downloads
  * petalinux-config ---> Yocto Settings ---> Local sstate feeds settings ---> local sstate feeds url ---> /opt/xilinx/petalinux/sstate-rel-v2018.2/aarch64
  * petalinux-config ---> Yocto Settings ---> [*] Enable BB NO NETWORK