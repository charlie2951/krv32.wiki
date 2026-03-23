## Steps for adding Custom IP to work with KRV-32!

KRV-32 supports a local bus interface which includes 32-bit address, data_in, data_out, 1-bit read_strobe and 4-bit write_strobe signals. Any peripheral wants to communicate with KRV-32, must have this bus interface.<p>

The following example shows how to add GCD IP, which calculates the greatest common divisor of two numbers. It accept two 32-bit number and produce result. The status signals `start` and `done` are used to start the calculation and to read the status i.e. computation is finished or not. After computation, the `done` signal will go high. 

### Step 1: Developing your IP
The following Verilog code implements the GCD ip.

```verilog
module gcd_32bit (
    input wire clk,
    input wire reset,
    input wire start,      // Now treated as an edge-triggered event
    input wire [31:0] data_a,
    input wire [31:0] data_b,
    output reg [31:0] gcd_out,
    output reg done
);

    // State Encoding
    parameter IDLE   = 2'b00, CALC   = 2'b01, FINISH = 2'b10;

    reg [1:0] state;
    reg [31:0] a, b;
    reg start_ff; // Flip-flop to store the previous state of 'start'
    wire start_pulse;

    // Edge Detection Logic (Rising Edge)
    assign start_pulse = start && !start_ff;

    always @(posedge clk or posedge reset) begin
        if (reset) begin
            state <= IDLE;
            done <= 1'b0;
            gcd_out <= 32'b0;
            start_ff <= 1'b0;
        end else begin
            start_ff <= start; // Update history for edge detection

            case (state)
                IDLE: begin
                    done <= 1'b0;
                    if (start_pulse) begin // Trigger only on the transition
                        a <= data_a;
                        b <= data_b;
                        state <= CALC;
                    end
                end

                CALC: begin
                    if (a == 0) begin
                        gcd_out <= b;
                        state <= FINISH;
                    end else if (b == 0) begin
                        gcd_out <= a;
                        state <= FINISH;
                    end else if (a > b) begin
                        a <= a - b;
                    end else if (b > a) begin
                        b <= b - a;
                    end else begin
                        gcd_out <= a; // a == b
                        state <= FINISH;
                    end
                end

                FINISH: begin
                    done <= 1'b1;
                    state <= IDLE;
                end

                default: state <= IDLE;
            endcase
        end
    end
endmodule
```
A testbench is also attached to verify the IP.

```verilog
`timescale 1ns / 1ps
`include "gcd.v"
module gcd_tb;

    // Inputs
    reg clk;
    reg reset;
    reg start;
    reg [31:0] data_a;
    reg [31:0] data_b;

    // Outputs
    wire [31:0] gcd_out;
    wire done;

    // Instantiate the Unit Under Test (UUT)
    gcd_32bit uut (
        .clk(clk), 
        .reset(reset), 
        .start(start), 
        .data_a(data_a), 
        .data_b(data_b), 
        .gcd_out(gcd_out), 
        .done(done)
    );

    // Clock generation (100MHz)
    always #5 clk = ~clk;

    initial begin
        // Initialize Inputs
        clk = 0;
        reset = 1;
        start = 0;
        data_a = 0;
        data_b = 0;

        // Wait for global reset
        #20;
        reset = 0;
        #10;

        // --- Test Case 1: GCD of 48 and 18 (Result should be 6) ---
        data_a = 48;
        data_b = 18;
        start = 1;      // Set start high
        #40;            // Keep start high for 4 clock cycles to test edge trigger
        start = 0;
        
        wait(done);     // Wait for the done signal
        $display("Test 1: GCD(48, 18) = %d | Expected: 6", gcd_out);
        #20;

        // --- Test Case 2: GCD of 101 and 10 (Result should be 1 - Prime) ---
        data_a = 101;
        data_b = 10;
        start = 1;
        #10;            // Pulse start for only 1 cycle
        start = 0;
        
        wait(done);
        $display("Test 2: GCD(101, 10) = %d | Expected: 1", gcd_out);
        #20;

        // --- Test Case 3: Large Numbers (45,000 and 15,000) ---
        data_a = 45000;
        data_b = 15000;
        start = 1;
        #10;
        start = 0;

        wait(done);
        $display("Test 3: GCD(45000, 15000) = %d | Expected: 15000", gcd_out);
        
        #50;
        $finish;
    end
      
    initial begin
        $dumpfile("test.vcd");
        $dumpvars;
    end
endmodule
```

### Step 2: Adding a bus interface to your IP

After successful verification, you need to add a bus interface so that KRV-32 can talk to your IP. You need to specify a base address for your IP. I have taken a base address of 0x1200_0000 for this custom IP. Remember, while selecting base address, make sure that no other peripheral is using it. Otherwise, there will be a signal clash and system will not work. Each input and output port should be assigned to a register. Details of Register mapping for this IP is given below:


<!--StartFragment--><html><head></head><body>
Address | Offset | Register Name | Description
-- | -- | -- | --
0x12000000 | +0x0 | REG_A | Input A (Read/Write)
0x12000004 | +0x4 | REG_B | Input B (Read/Write)
0x12000008 | +0x8 | REG_CTRL | Bit 0: Start (W), Bit 1: Done (R)
0x1200000C | +0xC | REG_RES | GCD Result (Read Only)

The Verilog code for the bus interface is given below.

```verilog
module gcd_riscv_wrapper (
    input  wire        clk,
    input  wire        reset,
    
    // RISC-V Bus Interface
    input  wire [31:0] addr,
    input  wire [31:0] data_in,
    output reg  [31:0] data_out,
    input  wire        rd_strobe,
    input  wire [3:0]  wr_strobe, // 4-bit for byte-enables
    output wire        ready      // Optional: Bus wait-state
);

    localparam BASE_ADDR = 32'h12000000;

    // Internal Registers
    reg [31:0] reg_a;
    reg [31:0] reg_b;
    reg        reg_start;
    wire [31:0] gcd_res;
    wire        gcd_done;

    // Instantiate the GCD Core
    gcd_32bit gcd_core (
        .clk(clk),
        .reset(reset),
        .start(reg_start),
        .data_a(reg_a),
        .data_b(reg_b),
        .gcd_out(gcd_res),
        .done(gcd_done)
    );

    // Write Logic (Decoding + Byte Enables)
    always @(posedge clk ) begin
        if (reset) begin
            reg_a     <= 32'b0;
            reg_b     <= 32'b0;
            reg_start <= 1'b0;
        end else begin
            reg_start <= 1'b0; // Pulse start for only one cycle
            
            if (|wr_strobe && (addr[31:4] == BASE_ADDR[31:4])) begin
                case (addr[3:0])
                    4'h0: if(wr_strobe[0]) reg_a <= data_in; // Simple word write
                    4'h4: if(wr_strobe[0]) reg_b <= data_in;
                    4'h8: if(wr_strobe[0]) reg_start <= data_in[0];
                    default: ;
                endcase
            end
        end
    end

    // Read Logic
    always @(posedge clk) begin
        if (rd_strobe && (addr[31:4] == BASE_ADDR[31:4])) begin
            case (addr[3:0])
                4'h0:    data_out <= reg_a;
                4'h4:    data_out <= reg_b;
                4'h8:    data_out <= {30'b0, gcd_done, 1'b0}; // Status bit
                4'hC:    data_out <= gcd_res;
                default: data_out <= 32'h0;
            endcase
        end else begin
            data_out <= 32'h0;
        end
    end

    assign ready = 1'b1; // GCD is always ready for bus transactions

endmodule
```
### Step 3: Add the source to your Vivado project

Copy the RTL file `gcd.v` and `gcd_bus_interface.v` to `src/RTL` directory. Also include them in `tcl` file as shown below.<p>

```tcl
set rtl_files [list \
    $RTL_DIR/top_nexys4ddr.v \
    $RTL_DIR/cpu.v \
    $RTL_DIR/progmem.v \
    $RTL_DIR/gcd.v \
    $RTL_DIR/gcd_wrapper.v \
   ....... other file... as it is
```
### Step 4: Include it in the `top module`
  
1. Create one wire so that cpu can read when the flag is true i.e. when the corresponding address matches<p>
` wire isGCD = (addr[31:16]==16'h1200); // GCD custom ip` <p>
2. Declare a 32 bit wire to read data from GCD wrapper <p>
  `wire [31:0] gcd_rdata;` <p>
3. Include this in `cpu_rdata` section <p>

```verilog
wire [31:0] cpu_rdata = isMEM ? mem_rdata:
                         isBOOT ? boot_rdata:
                         isGPIO ? gpio_rdata:
                        isUART0 ? uart0_data:
                        isUART1 ? uart1_data:
			isTIMER0 ? timer0_rdata:
                        isTIMER1 ? timer1_rdata:
			isI2C0 ? i2c0_rdata:
                        isI2C1 ? i2c1_rdata:
                        isGCD ? gcd_rdata : //for your custom GCD ip, keep others as it is
                        iscrypto?crypto_data:32'h0;
```
<p>
4.  Instantiate `GCD wrapper module` in `top` module at bottom just before `endmodule` <p>

```verilog
//instantiate your gcd ip
gcd_riscv_wrapper my_custom_ip(
.reset(!rst), //system reset is active low while your gcd ip having active high reset
.clk(clk),
.addr(addr),
.data_in(mem_wdata),
.data_out(gcd_rdata),//output from gcd
.rd_strobe(rstrb),
.wr_strobe(wr_strobe)

);
```

Now build the project and generate `MCS`. Upload the `MCS` into the board flash as discussed in `Preparing your board` section.

### Step 5: Create a driver API in C

Now your hardware is ready. But you need `C API driver` to access your hardware. A sample RISC-V C code is provided below as a `gcd ip driver`. Also, if you want, you can split it into `.h` and `.c` files, which is a standard practice in driver development.

### As a standalone C code (for beginners)

```c
#define GCD_BASE 0x12000000
#define REG_A    (*(volatile int*)(GCD_BASE + 0x0))
#define REG_B    (*(volatile int*)(GCD_BASE + 0x4))
#define REG_CTRL (*(volatile int*)(GCD_BASE + 0x8))
#define REG_RES  (*(volatile int*)(GCD_BASE + 0xC))

int find_gcd(int a, int b) {
    REG_A = a;
    REG_B = b;
    REG_CTRL = 1;              // Trigger Start
    while (!(REG_CTRL & 0x2)); // Poll Done bit (bit 1)
    return REG_RES;
}
```
### As a separate driver (Recommended)
 Save as `gcd_driver.h` inside `include` dir of `SDK`

```c
#ifndef GCD_DRIVER_H
#define GCD_DRIVER_H

#include <stdint.h>

// Base address as specified in the Verilog wrapper
#define GCD_BASE_ADDR 0x12000000

// Register Offsets
#define GCD_REG_A      0x00
#define GCD_REG_B      0x04
#define GCD_REG_CTRL   0x08
#define GCD_REG_RES    0x0C

// Control Bit Masks
#define GCD_START_BIT  (1 << 0)
#define GCD_DONE_BIT   (1 << 1)

// Hardware Register Structure
typedef struct {
    volatile uint32_t DATA_A;   // Offset 0x00
    volatile uint32_t DATA_B;   // Offset 0x04
    volatile uint32_t CTRL;     // Offset 0x08
    volatile uint32_t RESULT;   // Offset 0x0C
} gcd_regs_t;

// Pointer to the hardware instance
#define GCD_INST ((gcd_regs_t*)GCD_BASE_ADDR)

// Function Prototypes
uint32_t compute_gcd(uint32_t a, uint32_t b);

#endif // GCD_DRIVER_H
```
<p>

**Save as `gcd_driver.c` inside `include` <p>**

```c
#include "gcd_driver.h

uint32_t compute_gcd(uint32_t a, uint32_t b) {
    // 1. Load data into the registers
    GCD_INST->DATA_A = a;
    GCD_INST->DATA_B = b;

    // 2. Pulse the Start bit
    // The hardware edge-trigger will catch the 0 -> 1 transition
    GCD_INST->CTRL = GCD_START_BIT;

    // 3. Poll the Done bit (Bit 1 of CTRL register)
    // We wait until the hardware pulls this bit high
    while (!(GCD_INST->CTRL & GCD_DONE_BIT)) ;

    // 4. Read and return the result
    return GCD_INST->RESULT;
}
```
<p>

**Write the test script `test_gcd.c`** <p>

```c
#include "printf.h"
#include "gcd_driver.h"

int main() {
    uint32_t val1 = 3528; //number-1
    uint32_t val2 = 3780; //number-2
    uint32_t result;

    printf("Starting RISC-V GCD Hardware Test...\n");

    result = compute_gcd(val1, val2); //compute gcd

    printf("Inputs: %d, %d\n", val1, val2);
    printf("Hardware Calculated GCD: %d\n", result);
   
    while(1); //keep looping , its a standard practice in embedded system

    return 0;
}
```
This should be saved inside `SDK` where `Makefile` is present. Now put one entry in your `Makefile` so that compiler can find and compile your `gcd_driver` <p>

```
        $(INC_DIR)/seven_seg.o \
	$(INC_DIR)/printf.o \
	$(INC_DIR)/esp_wifi.o \
        $(INC_DIR)/gcd_driver.o \**
	$(INC_DIR)/thingspeak.o

```
<p>
Now `make APP=test_gcd` to build your app and generate hex file. Then upload `hex` file via `uart` in `boot` mode. See serial monitor for gcd result.

