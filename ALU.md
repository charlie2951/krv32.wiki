# KRV-32 Arithmetic Logic Unit (RV32-I specs)

```verilog
 //  Design ALU using conditional operator
  wire [31:0] ADD = alu_in1 + alu_in2 ;
  wire [31:0] XOR = alu_in1 ^ alu_in2;
  wire [31:0] OR = alu_in1 | alu_in2;
  wire [31:0] AND = alu_in1 & alu_in2;
  wire [32:0] SUB = {1'b0,alu_in1} + {1'b1, ~alu_in2} + 1'b1; //2's comp additon=subtraction
  //shift operation(only SLL/SLLI and SRL/SRLI implemented)
  wire [31:0] shift_data_2 = isRtype ? alu_in2 : isItype ? {7'b0,alu_in2[4:0]}:0;//possible bug
  wire [31:0] SLL = alu_in1 << shift_data_2;//left shift
  wire [31:0] SRL = alu_in1 >> shift_data_2;//right shift
  wire [31:0] SRA = $signed(alu_in1) >>> shift_data_2;//right shift arithmetic(keep sign) BUG

  //branching
  wire EQUAL =  (SUB[31:0] == 0); //if A and B are same then Sub result is 0
  wire NEQUAL = !EQUAL;
  wire LESS_THAN = (alu_in1[31] ^ alu_in2[31])? alu_in1[31]:SUB[32];
  wire LESS_THAN_U = SUB[32];
  wire GREATER_THAN = !LESS_THAN;
  wire GREATER_THAN_U = !LESS_THAN_U;
  
  wire TAKE_BRANCH = ((funct3==3'b000) & EQUAL)  |
       ((funct3==3'b111) & GREATER_THAN_U)       |
       ((funct3==3'b001) & NEQUAL)               |
       ((funct3==3'b100) & LESS_THAN)            |
       ((funct3==3'b101) & GREATER_THAN)         |
       ((funct3==3'b110) & LESS_THAN_U) ;

//Branch prediction procedural block
always @(*) begin
case(funct3)
3'b000: begin
        if(EQUAL)
        TAKE_BRANCH = 1;
        end
3'b001: begin
        if(NEQUAL)
        TAKE_BRANCH = 1;
        end
3'b111: begin
        if(GREATER_THAN_U)
        TAKE_BRANCH = 1;
        end
3'b100: begin
        if(LESS_THAN)
        TAKE_BRANCH = 1;
        end
3'b101: begin
        if(GREATER_THAN)
        TAKE_BRANCH = 1;
        end
3'b110: begin
        if(LESS_THAN_U)
        TAKE_BRANCH = 1;
        end
default: TAKE_BRANCH = 0;
endcase
end

//Replacing ALU with procedural block - always @(*)
always @(*) begin
    if((isStype | isLtype | isJALR))
    alu_result =  ADD;
else
    case(funct3)
    3'b000: begin
        if((isRtype & ~funct7[5])|(isItype))
            alu_result =  ADD;
        else if(~(isStype|isLtype|isJALR) & funct7[5])
            alu_result = SUB[31:0];
    end
    3'b001: begin
            if(!isStype)
            alu_result =  SLL;
            end
    3'b010: begin
            if(!(isStype|isLtype))
            alu_result = {31'b0, LESS_THAN};
            end
    3'b011: begin
            alu_result = {31'b0, LESS_THAN_U};
            end
    3'b100: begin
            alu_result = XOR;
            end
    3'b101: begin
            if(~funct7[5]) 
            alu_result = SRL;
            else
            alu_result = SRA;
            end
    3'b110: begin
            alu_result = OR;
            end
    3'b111: begin
            alu_result = AND;
            end
     endcase
end

```