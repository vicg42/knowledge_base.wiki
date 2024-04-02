# Shortcut
* Ctrl + ` : To Focus on Integrated Terminal
* Ctrl + 0 : To Focus on Explorer
* Ctrl + 1 : To Focus on Editor (If editor-2 command would be ctrl+2)

# Set user mac address
1. run wsl
1. `cp /mnt/<path to directory with config files wsl> ./`
1. `sudo ./config-mac-wsl.sh`
1. Open PowerShell in administrator mode
1. `wsl --shutdown`
1. run wsl
1. `ifconfig -a`
```
eth0: flags=5123<UP,BROADCAST,MASTER,MULTICAST>  mtu 1500
        ether 00:15:5d:2a:fc:a4  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```


## [scripts for change mac wsl](https://github.com/vicg42/knowledge_base/tree/master/wsl/wsl-set-mac-for-license)