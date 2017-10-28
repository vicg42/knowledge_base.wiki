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