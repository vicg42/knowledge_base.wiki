## Как просмотреть все свойства BITSTREAM.CONFIG
1. Компилирум проект
2. открыть (слева) Implementation/Open implemented desing и в закладке TCL Console ввести скроку:
```
foreach property [list_property [current_design]] { puts "default of $property is [list_property_value -default $property [current_design]]"}
```

## Как просмотреть список свойств IP коры в Block Dising
```
list_property [get_bd_cells axi_vdma_0] 
```
- where axi_vdma_0 is the component name in the Vivado design tools

выводим список свойств в столбик:
```
foreach i [list_property [get_bd_cells axi_vdma_0]] { puts "$i"}
```