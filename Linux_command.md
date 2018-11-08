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
#### Как переименовать файл/каталог? ####
```
    mv [source] [destination]
```

#### Как сделать наш файл исполняемым? ####
```
    chmod +x hello.sh
```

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