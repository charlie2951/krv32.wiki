# Controlling State Machine

```verilog
always @(posedge clk)
  begin
    if(rst)
    begin
      addr <= boot_en ? 32'hA0000000 : 32'h00000000;//selection between BOOT and normal mode
      state <= RESET;
      data <= 32'h00000000;
    end
    else
    case(state)
      RESET: //If reset is pressed
      begin
        if(rst)
          state <= RESET;
        else
          state <= WAIT;
      end
WAIT:
      begin//this state provides 1 cycle delay to fetch data from progmem
      
        state <= FETCH;
        //loc <= 0; //reset the loc to point 1st mem location
      end

FETCH: //Fetch data from progmem RAM
      begin
        data <= mem_rdata; //latch mem read data into reg
        state <= DECODE;
      end

DECODE: //Decoding of different instructions and generating a signal
      begin
        data_rs1 <= regfile[data[19:15]];
        data_rs2 <= regfile[data[24:20]];
        state <= ~isSystype? EXECUTE:  HLT;
      end

EXECUTE:
begin
    // Register heavy combinational outputs
    alu_result_reg   <= alu_result;
    branch_taken_reg <= (isBtype & TAKE_BRANCH);
    jal_reg          <= isJAL;
    jalr_reg         <= isJALR;

    pcplusimm_reg    <= pcplusimm;
    pcplus4_reg      <= pcplus4;

    state <= EXECUTE2;
end

EXECUTE2:
begin
    // Small mux only (fast)
    next_pc <= branch_taken_reg | jal_reg ? pcplusimm_reg :
               jalr_reg ? alu_result_reg :
               pcplus4_reg;

    
    state <= EXE3;
end

EXE3: begin
state <= !(isStype|isLtype|isJAL|isJALR) ? WAIT : BYTE;
addr <= next_pc;   // PC updated here
end
   
BYTE://state value is 5
      begin
        //give one intermediate clock delay
        state <= WAIT_LOADING;
      end
WAIT_LOADING:
        state <= WAIT;

    endcase
  end
 
```