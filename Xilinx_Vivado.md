##
```tcl
if { [lindex $tcl_platform(os) 0]  == "Windows" } {
	if {[string length [pwd]] < 90} {
		puts "Project path length ok."
	} else {
		error "Path to project is too long, please reduce the path and try again."
	}
}
```

## Выводит в столбик все примитивы с именами `*idelay_rxd*`
```
foreach i [get_cells -hierarchical *idelay_rxd*] { puts "$i"}
```

## Tcl
* [write_project_tcl](https://www.xilinx.com/support/answers/56421.html)
* write_bd_tcl -force -no_ip_version ./prj_create.tcl

## Сохранение и просмотр времянок Отладчиком Xilinx Vivado(что то в духе ChipScoupe)
###  Сохранение времянок
* cd <путь куда будем сохранять>
* write_hw_ila_data <имя файла>.ila [upload_hw_ila_data hw_ila_1]
###  Просмотр времянок
* Запустить Vivado
* Открыть Hardware Manager
* В TCL console:
    * cd <путь куда к файлу *.ila>
    * display_hw_ila_data  [read_hw_ila_data ./get_data_bd.ila]


## Write debug probes to file .ltx Vivado
* open synthesized desing or implemmented desing
* write_debug_probes -force filename.ltx

## Vivado mode
* gui
* tcl
  * %XILINX_VV%bin\vivado.bat -mode tcl -source run.tcl
* batch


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

## Source Synchronus
```
----------                     ---------
|         | ------> CLK-----> |         |
|   SRC   |                   |  DST    |
|   DEV   |-------> DATA----> |  DEV    |
 ----------                    ---------
```
Это когда источник генерит и данные и clk для этих данных.

А если так
```
----------                     ---------
|         | <----- CLK <----- |         |
|   SRC   |                   |   DST   |
|   DEV   |-------> DATA----> |  DEV    |
 ----------                    ---------
```
то это похоже System Synchronus

## что такое slack
https://www.xilinx.com/itp/xilinx10/isehelp/pta_p_period_path.htm

## Block Desing
* Модуль Utility Vector Logic: различные логические операции.
* Модуль ConCat:  склеивание шин данных
