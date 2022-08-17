## [UVM](https://github.com/vicg42/knowledge_base/wiki/UVM-(universal-verification-methodology))
## SystemVerilog 
### Random real number
```
real r_num;
integer r_num_int;
real r_num_frac;

r_num_int = $random;
r_num_frac = ($urandom%1000)/10000.0;
r_num = $signed(r_num_int[3:0]) + r_num_frac;
```
## Xilinx compxlib ##
* Помощь по ключам программы compxlib
   * Например: %XILINX%\bin\nt64\compxlib -help sim

## ModelSim ShortKey ##
Чтобы просмотреть комбинации быстрых клавиш нужно активировать одно из оконо (wave,process...) и нажать CTRL+SHIFT+/

## Verilog - Random генерация 1 битового сигнала ##
```
    while(1) begin
        @(posedge clk);
        aso_src0_ready = 1'b0; #($urandom_range(10,150)*1ns);
        @(posedge clk);
        aso_src0_ready = 1'b1; #($urandom_range(10,150)*1ns);
    end
```    
## Modelsim ##
* если нужно использовать примитивы XILINX (buf,ibuf,...) то нужно указать путь к modelsim.ini в которой будет прописаны пути к различным библиотекам производителя (например unisim)
```
vsim -modelsimini d:/Work/lib/LIB_Xilinx/Vidado/QuestaSim/modelsim.ini -t 1ps -novopt -L unisim -lib work mac_rgmii_tb
```

* Изминение единиц времени в окне wave
```
view wave
config wave -timelineunits us
```

## Использование glbl.v (Xilinx) ##
```
file delete -force -- work

vlib work

vlog $env(XILINX)/verilog/src/glbl.v

vlog ./rgmii/mac_rgmii.v
vlog ./rgmii/crc.v
vlog ./rgmii/send_ethframe.v

vlog  ./mac_rgmii_tb.sv -sv

vsim -modelsimini d:/Work/lib/LIB_Xilinx/Vidado/QuestaSim/modelsim.ini -t 1ps -novopt -L unisims_ver -lib work mac_rgmii_tb work.glbl

do mac_rgmii_tb_wave.do
view wave
view structure
view signals
run 1000ns
```