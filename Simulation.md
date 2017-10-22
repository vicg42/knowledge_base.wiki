## Verilog - Random генерация 1 битового сигнала ##
```
    while(1) begin
        @(posedge clk);
        aso_src0_ready = 1'b0; #($urandom_range(10,150)*1ns);
        @(posedge clk);
        aso_src0_ready = 1'b1; #($urandom_range(10,150)*1ns);
    end
```    
