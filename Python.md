# Управление версиями python
* https://www.fosslinux.com/39384/switching-between-python-2-and-3-versions-on-ubuntu-20-04.htm

# PIP
* install modules :  python -m pip install package name
* uninstall modules :  python -m pip uninstall package name
* List of istalled modules:  python -m pip list
* install modules serial:  python -m pip install pyserial

# Install
* https://packaging.python.org/guides/installing-using-linux-tools/

# List of istalled modules:
* python
* help('modules')

# 
* https://libraries.io/pypi/paho-mqtt/1.4.0

# Действия для запуска set_sensor.py
* sudo apt-get install python3
* sudo apt-get install python3-pip
* sudo apt-get install python3-tk
* pip3 install paho-mqtt

```
import paho.mqtt.client as mqtt
from tkinter import *
mqttClient = mqtt.Client("client_name")
mqttClient.connect("10.0.0.1")
mqttClient.loop_start()
mqttClient.publish("/debug_manual_sensor_ctrl/md_null", payload="", qos=0, retain=False)

window = Tk()

window.title("OV manual control")
def sendGain(gainVal):
    print(str(gainVal))
    mqttClient.publish("/debug_set_gain/md_null", payload=str(gainVal), qos=0, retain=False)
def sendExpo(expoVal):
    print(str(gainVal))
    mqttClient.publish("/debug_set_exposure/md_null", payload=str(expoVal), qos=0, retain=False)
scaleGain = Scale(from_=0, to=1020,
    command=sendGain,orient=HORIZONTAL,label="GAIN",length=400)
scaleExpo = Scale(from_=1500, to=4000,
    command=sendGain,orient=HORIZONTAL,label="EXPO",length=400)
scaleExpo.grid(column=0, row=1)
scaleGain.grid(column=0, row=0)
window.mainloop()
```
