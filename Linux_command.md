* [patch create/apply](https://www.shellhacks.com/create-patch-diff-command-linux/)

* sed (https://unix-man.livejournal.com/11938.html)
  * sed '0,/TEST2/s/TEST2/TEST/' -i /tmp/test.txt  # первое вхождение

* создание символической ссылки /etc/mtab на /proc/mounts. Для этого выполните:
``` bash
ln -s [path of the target file/directory] [symbolic name]
```

* [how-to-make-partitions-mount-at-startup](https://askubuntu.com/questions/164926/how-to-make-partitions-mount-at-startup)

* VNC
* start vncserver
```
vncserver
```

* https://stackoverflow.com/questions/3657860/bash-append-text-to-last-line-of-file

# how to know current shell
* https://www.cyberciti.biz/tips/how-do-i-find-out-what-shell-im-using.html
  * echo "$SHELL"

# Как узнать где расположен header. (how to find path to header file)
* https://askubuntu.com/questions/706512/cant-access-cairo-h
*  apt-file search --regex  /cairo.h

# [инфа о диске и партициях](https://www.binarytides.com/linux-command-check-disk-partitions/)
# [обработка ошибок в BASH](https://www.xmodulo.com/catch-handle-errors-bash.html)
# Удалить ключ ssh соответствующего IP
* ssh-keygen -f "/home/user/.ssh/known_hosts" -R "10.0.0.1"
# Проброс порта 8086
* Задача: подключиться с ПК (Windows) к JUNO подключенное к ПК (Linux)
* На ПК(Linux):
    * sudo apt install socat
    * socat TCP-LISTEN:8086,fork TCP4:10.0.0.1:22
* На ПК(Windows):
    * подключиться программой WinScp к ПК(Linux).
        * 192.168.171.119:8086
        * имя пользователя/ пароль : root/root
# Patch
* patch -p1 -i ./patch
   * -p3 tells the patch command to skip 3 leading slashes from the filenames present in the patch file. In our case, the filename in patch file is “/usr/src/openvpn-2.3.2/aclocal.m4”, since you have given “-p3”, 3 leading slashes, i.e. until /usr/src/ is ignored
# SYSTEMD
* [Listing Running Services Under SystemD in Linux](https://www.tecmint.com/list-all-running-services-under-systemd-in-linux/)

* systemctl list-units --type=service
* systemd-analyze blame

* https://www.tecmint.com/manage-services-using-systemd-and-systemctl-in-linux/

# What is the difference between the Bash operators [[ vs [ vs ( vs ((?
https://unix.stackexchange.com/questions/306111/what-is-the-difference-between-the-bash-operators-vs-vs-vs

# Как узнать размер каталога
* https://itproffi.ru/kak-uznat-razmer-papki-v-linux/
* du -hs /home

# kpartx
https://www.ullright.org/ullWiki/show/mount-disk-image-files-kpartx

# Change hostname
https://www.cyberciti.biz/faq/ubuntu-change-hostname-command/

# diff
diff -y -W 70 alpha1 alpha2

# Отключение буферизации stdout
stdbuf -o 0 <path to app>

# Ubuntu Linux Change Hostname (computer name)
* https://www.cyberciti.biz/faq/ubuntu-change-hostname-command/

# Light locker (Savescreen + setting)
* sudo apt-get install light-locker
* sudo apt-get install light-locker-settings

# DM (Display Manager)
* https://askubuntu.com/questions/932103/how-can-i-know-the-display-manager-its-being-used
* https://wiki.archlinux.org/index.php/Display_manager_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)#%D0%97%D0%B0%D0%BF%D1%83%D1%81%D0%BA_%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BC%D0%B5%D0%BD%D0%B5%D0%B4%D0%B6%D0%B5%D1%80%D0%B0
* https://help.ubuntu.ru/wiki/lightdm

# Монтирование удаленных SMB каталогов
*https://www.oslogic.ru/knowledge/629/montirovanie-rassharennyh-setevyh-papok-v-ubuntu/
* sudo mount -t cifs //192.168.171.2/MentorProjects /mnt/share -o username=v.golovachenko,noexec,vers=2.0
* sudo umount /mnt/share

# Инофрмация о разделах диска (partion)
* sudo lsblk -o name,mountpoint,label,size,uuid

# kill
* kill -l - выдаёт список возможных сигналов
# scp
* выполнение операции без ввода пароля для входа на удаленную машину
```
sshpass -p "root" scp ./app_fpga_reg root@192.168.1.69:/home/root
```

# tar
* tar -czvf filename.tar.gz /path/to/dir1
* tar -xvzf community_images.tar.gz
   * f: this must be the last flag of the command, and the tar file must be immediately after. It tells tar the name and path of the compressed file.
   * z: tells tar to decompress the archive using gzip
   * x: tar can collect files or extract them. x does the latter.
   * v: makes tar talk a lot. Verbose output shows you all the files being extracted
* tar -cvf myfolder.tar myfolder
   * без компресии

#Распаковка .ISO с помощью командной строки#
```
sudo mkdir /mnt/iso
sudo mount -o loop /home/tim/Downloads/image1.iso /mnt/iso
sudo umount -o /mnt/iso
```

# Bash parser input arguments
```
#---- Parser input arguments: begin
# A POSIX variable
OPTIND=1         # Reset in case getopts has been used previously in the shell.

# Initialize our own variables:

while getopts "hscp:f:d:" opt; do
    case "$opt" in
    c)  CLEAR_DEV="on"
        ;;
    s)  STRIP_EMMC="on"
        ;;
    p)  PASS=$OPTARG
        ;;
    f)  EMMC_FILE=$OPTARG
        if [ `echo "$EMMC_FILE" | grep -Eo '.{5}$'` != ".emmc" ]; then
            echo "Bad name of file emmc: try -h"
            exit 0
        fi
        ;;
    d)  DEV=$OPTARG
        if [ -z `find /dev -type b | grep "$DEV$"` ]; then
            echo "Bad device name: try -h"
            exit 0
        fi
        ;;
    *|h)
        echo "Usage: ./$SCRIPT_NAME [option]";
        echo "Mandatory option:";
        echo "    -h              help";
        echo "    -s              strip emmc file";
        echo "    -c              clear device(/dev/sd*)";
        echo "    -p  <string>    password for run under root";
        echo "    -d  <string>    device(/dev/sd*)";
        echo "    -f  <string>    path to file *.emmc>";
        echo ""
        echo "Example: $SCRIPT_NAME -p user -d /dev/sdb -f ./falcon.emmc";
        echo "         $SCRIPT_NAME -s -p user -d /dev/sdb -f ./falcon.emmc";
        echo "         $SCRIPT_NAME -c -p user -d /dev/sdb";
        exit 0
        ;;
    esac
done

shift $((OPTIND-1))

[ "${1:-}" = "--" ] && shift
#----Parser input arguments: end
```
#### Bash
1. ! EXPRESSION	The EXPRESSION is false.
1. -n STRING	The length of STRING is greater than zero.
1. -z STRING	The lengh of STRING is zero (ie it is empty).
1. STRING1 = STRING2	STRING1 is equal to STRING2
1. STRING1 != STRING2	STRING1 is not equal to STRING2
1. INTEGER1 -eq INTEGER2	INTEGER1 is numerically equal to INTEGER2
1. INTEGER1 -gt INTEGER2	INTEGER1 is numerically greater than INTEGER2
1. INTEGER1 -lt INTEGER2	INTEGER1 is numerically less than INTEGER2
1. -d FILE	FILE exists and is a directory.
1. -e FILE	FILE exists.
1. -r FILE	FILE exists and the read permission is granted.
1. -s FILE	FILE exists and it's size is greater than zero (ie. it is not empty).
1. -w FILE	FILE exists and the write permission is granted.
1. -x FILE	FILE exists and the execute permission is granted.

####
ssh-keygen -f "/home/user/.ssh/known_hosts" -R 10.0.0.1

#### Регулярные выражения ####
$ - конец строки
*
? - 

#### обрезать строку вывода ####
```
echo "превед" | grep -Eo '^.{3}' - оставяет первые 3 символа
echo "превед" | grep -Eo '.{3}$' - оставляет последние 3 символа
```

#### Автомантирование чарез fstab ####
* sudo blkid
```
(пример вывода)
/dev/sda1: UUID="00a4ad8e-dbcc-4c32-a0b4-074b5ee2bfb4" TYPE="ext4"  
/dev/sda2: LABEL="Win7" UUID="0E42D6D242D6BE21" TYPE="ntfs"  
/dev/sda3: LABEL="Shared" UUID="7ECCC7F5CCC7A62D" TYPE="ntfs"  
/dev/sda4: UUID="1050e484-896f-42a9-bdb3-49eb1255cc77" TYPE="swap"  
/dev/sr0: LABEL="DrWebLiveCD" TYPE="iso9660"  
/dev/sdb1: LABEL="TRENDNET8GB" UUID="355B-FE37" TYPE="ext4" 
```
* sudo mc -e /etc/fstab
* добавляем в конец файла:
```
#мантирую раздел /dev/sdb1 в /mnt/hdd2
UUID="355B-FE37" /mnt/hdd2 ext4 defaults 0 0 
```
* сохраняем
* sudo mount -a 



#### Чтение значений из бинарного файла: ####
```
hexdump -v -e '/1 "%02X\n"' /usr/local/bin/fpga_firmware_juno.bit | while read c; do echo $c; sleep 0.25; done
```
#### Для установки часового пояса необходимо выполнить в консоли команды: ####
```
    mv /etc/localtime /etc/localtime.old 
    ln -s /usr/share/zoneinfo/Europe/Kiev /etc/localtime 
    hwclock --systohc --utc
    ntpdate pool.ntp.org
    chkconfig --add ntpdate
```
#### Отключить/Включить синхронизацию времени через интернет
```
   sudo systemctl stop ntp
```
```
   sudo systemctl start ntp
```

#### Как переименовать файл/каталог? ####
```
    mv [source] [destination]
```

#### Как сделать наш файл исполняемым? ####
```
    chmod +x hello.sh
```
### Изменить права на файл/каталог ###
```
chown [владелец/группа владельца] [имя файла]
```
* chown jerry:clients demo.txt

#### linux show kernel configuration: ####
```
    cat /boot/config-`uname -r`
```

#### What's the CONFIG_OF in linux? ####
    OF - Open Firmware. Openfirmware provides a good description of the devices connected to the platform.

#### Print all or part of environment. ####
```
    printenv
```

#### DISPLAY ####
* Допустим я подключаюсь по ssh к некому удалённому компу и хочу запустить программу с GUI, только так чтоб
* GUI выводились на монитор подключенный к удаленному компу.
* Для этого делаем следующее:
```
   DISPLAY=:0 <путь к некой программе>
```

#### Set IP address ####
```
ifconfig eth0 192.168.1.5 netmask 255.255.255.0 up
```

#### while true ####
while true; do foo; sleep 2; done


### посмотреть версию дистрибутива linux ###
cat /etc/*-release

### Как узнать список запущенных процессов в Ubuntu? ####
* ps -la // Для получения основных сведений о процессах, запущенных текущем пользователем
* ps -ela  // Для всех пользователей
* ps -a  // Базовая информация для текущего пользователя

### Удаление пакета с конфигурационными файлами ####
apt-get remove --purge packagename

### Список установленных пакетов ####
dpkg -l

### Как посмотреть занятое и свободное пространство жесткого диска? ###
df -h

### Ubuntu: добавление нового жесткого диска и перенос /home ###
https://rtfm.co.ua/ubuntu-dobavlenie-novogo-zhestkogo-diska-i-perenos-home/

### Информация о дисках, разделах и т.д. ###
https://linux-notes.org/kak-uznat-informatsiyu-o-zhestkih-diskah-serijny-j-nomer-model-interfejs/
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL
hdparm -i /dev/sdf

### passwd ###
* passwd не ругается на сложность пароля, если его запустить от рута: sudo passwd username

### date ###
* convert date to linux timestamp: date +%s
* convert linux timestamp to date: date -d @1332468005 '+%Y-%m-%d %H:%M:%S'
* sudo date +%T -s "11:02:00"  -установка времени