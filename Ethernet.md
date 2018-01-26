# Ethernet Frame
* [Подробное описание в Wiki](https://en.wikipedia.org/wiki/Ethernet_frame#Ethernet_II)
* MAC(DST) - 6byte
* MAC(SRC) - 6byte
* Length/Type - 2byte - отправка: first MSB(byte). если значение < 1500, то это поле Length. Иначе это поле Type
* Payload - (46...1500)byte
* CRC - 4Byte
# Генератор PAUSE FRAME
* https://github.com/archjeb/pfctest