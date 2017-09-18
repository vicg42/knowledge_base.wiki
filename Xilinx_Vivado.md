## Как просмотреть все свойства BITSTREAM.CONFIG
1. Компилирум проект
2. открыть (слева) Implementation/Open implemented desing и в закладке TCL Console ввести скроку:
```
foreach property [list_property [current_design]] { puts "default of $property is [list_property_value -default $property [current_design]]"}
```