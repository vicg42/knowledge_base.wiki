# [How install Chocolaty](https://chocolatey.org/install#individual)
# [Chocolaty Commands](https://docs.chocolatey.org/en-us/choco/commands/)

# Select packages
1. [Select needed packages](https://community.chocolatey.org/packages)
1. open builder on this page and press Generate Script
   1. Step 2: Choose Your Integration Method
      * Individual
   1. Step 3: Copy Your Script or Download Config
      * Copy Script
      * create `chocolatey-install-packages.ps1` and past this copy to this file
1. open Powershell as an administrative shell
   * Run `Get-ExecutionPolicy`. If it returns not RemoteSigned, then run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
1. `cd <path to chocolatey-install-packages.ps1>`
1. `./chocolatey-install-packages.ps1`
## uninstall
* uninstall all packages
    ```
    choco uninstall all
    ```

# my packages
1. [Login on Chocolatey package page](https://community.chocolatey.org/packages)
```
choco install vscode --version 1.85.2 -y
choco install git --version 2.43.0 -y
choco install googlechrome --version 120.0.6099.268 -y
choco install python --version 3.12.1 -y
#choco install mingw --version 13.2.0 -y
#choco install gstreamer-mingw --version 1.22.8 -y
#choco install llvm --version 17.0.6 -y
#choco install virtualbox --version 7.0.14 -y
#choco install graphviz --version 9.0.0 -y
#choco install docker-desktop --version 4.26.1 -y
#choco install k-litecodecpackfull --version 18.0.5 -y
choco install vnc-viewer --version 7.7.0 -y
choco install wsl2 --version 2.0.0.20210721 -y
choco install wsl-ubuntu-2204 --version 22.4.0.20220819 -y
choco install imagej --version 1.54 -y
choco install gtkwave --version 3.3.100 -y
choco install iverilog --version 11.0 -y
choco install winscp --version 6.1.2 -y
choco install 7zip --version 23.1.0 -y
choco install putty --version 0.80.0 -y
choco install wireshark --version 4.2.2 -y
choco install make --version 4.4.1 -y
choco install telegram --version 4.14.9 -y
choco install viber --version 18.8.0.4 -y
#choco install whatsapp --version 2.2306.9 -y
choco install expressvpn --version 12.70.0.10 -y
choco install qbittorrent --version 4.6.3 -y
choco install sumatrapdf --version 3.5.2 -y
choco install microsoft-windows-terminal --version 1.18.3181 -y
choco install chocolateygui --version 2.1.0 -y
```