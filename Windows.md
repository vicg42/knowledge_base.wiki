# [Windows Subsystem Linux (WSL)](https://github.com/vicg42/knowledge_base/wiki/windows%E2%80%90subsystem%E2%80%90linux)
# [Cholocatey](https://github.com/vicg42/knowledge_base/wiki/Windows-Cholocatey)
# [Windows terminal](https://github.com/vicg42/knowledge_base/wiki/Windows-terminal)
# SSH
* ssh-keygen -f "C:\\Users\\vicg/.ssh/known_hosts" -R "192.168.1.1"
# [Help Windows калькулятор](https://johnas42.wordpress.com/2017/05/27/%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D0%B2-%D0%BA%D0%B0%D0%BB%D1%8C%D0%BA%D1%83%D0%BB%D1%8F%D1%82%D0%BE%D1%80%D0%B5-windows-10-%D1%81-%D0%BA%D0%BB%D0%B0%D0%B2%D0%B8%D0%B0%D1%82%D1%83%D1%80%D1%8B/)
# Gstreamer
* cmd
   * %GSTREAMER_1_0_ROOT_X86_64%/bin/gst-launch-1.0 -v udpsrc port=6004 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! glimagesink
* Powershell
   * Join-Path $env:GSTREAMER_1_0_ROOT_X86_64 '\bin\gst-launch-1.0' -v udpsrc port=6004 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! glimagesink
# DOS CMD
* https://www.celitel.info/klad/nhelp/helpbat.php?dcmd=ex_string

# Window10 - автозапуск программ
* Win + R
* shell:startup

## 7zip из консоли: пример bat файла
```
rem@echo off

set source="d:\Work\Axonim\prj\Adani_BD\bcu\_finish\_tmp\"
set destination="d:\Work\Axonim\prj\Adani_BD\bcu\_finish"
set dd=%DATE:~0,2%
set mm=%DATE:~3,2%
set yyyy=%DATE:~6,4%
set curdate=%yyyy%.%mm%.%dd%

7z.exe a -tzip -ssw -mx0 -r0 %destination%\bcu_%curdate%.zip %source%\*
```

## PING ##
* ping -S 192.168.1.169 192.168.1.200 - пингует устройство (192.168.1.200) с сетевой карты (адрес 192.168.1.169)

## DOS command
* change directory
```
cd /d d:/Work
```
## Totalcomander ##
* CTRL + стрелка вверх - переход к панели с путём к текущему каталогу
* CTRL + стрелка вниз - переход к командной строке