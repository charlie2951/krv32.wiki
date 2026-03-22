# Register Write back logic

```verilog
wire write_reg_en = ((isItype|isRtype|isJAL|isJALR|isLUI|isAUIPC) &(state==EXECUTE2))|(isLtype & (state==WAIT_LOADING));
//Using Behavioral style to meet timing in datapath
always @(*) begin
    if(isItype | isRtype)
        write_reg_data = alu_result;
    if(isLtype)
        write_reg_data = load_data_tmp;
    if(isLUI)
        write_reg_data = U_data;
    if(isJAL|isJALR)
        write_reg_data = pcplus4;
    if(isAUIPC)
        write_reg_data = pcplusimm;
   
end
  always @(posedge clk)
  begin
    if (write_reg_en)
      if (rd != 0)
        regfile[rd] <= write_reg_data;
  end
