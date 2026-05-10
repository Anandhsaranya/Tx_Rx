# Tx_Rx

## Transmitter Verilog Code:

```
module transmitter(
    input clk,
    input rst,
    input [7:0] data_in,
    output reg [7:0] tx_data
);

integer count;

always @(posedge clk or posedge rst)
begin
    if(rst)
    begin
        count <= 0;
        tx_data <= 0;
    end
    else
    begin
        count <= count + 1;

        // From 50th data onwards reverse bits
        if(count >= 49)
        begin
            tx_data <= {
                data_in[0],
                data_in[1],
                data_in[2],
                data_in[3],
                data_in[4],
                data_in[5],
                data_in[6],
                data_in[7]
            };
        end
        else
        begin
            tx_data <= data_in;
        end
    end
end

endmodule
```
## Receiver Verilog Code:
```
module top_module(
    input clk,
    input rst,
    input [7:0] data_in,
    output [7:0] final_output
);

wire [7:0] transmitted_data;

transmitter TX (
    .clk(clk),
    .rst(rst),
    .data_in(data_in),
    .tx_data(transmitted_data)
);

receiver RX (
    .clk(clk),
    .rst(rst),
    .rx_data(transmitted_data),
    .original_data(final_output)
);

endmodule
```

## Top Module:

```
module top_module(
    input clk,
    input rst,
    input [7:0] data_in,
    output [7:0] final_output
);

wire [7:0] transmitted_data;

transmitter TX (
    .clk(clk),
    .rst(rst),
    .data_in(data_in),
    .tx_data(transmitted_data)
);

receiver RX (
    .clk(clk),
    .rst(rst),
    .rx_data(transmitted_data),
    .original_data(final_output)
);

endmodule
```

## Test Bench:

```
module top_module(
    input clk,
    input rst,
    input [7:0] data_in,
    output [7:0] final_output
);

wire [7:0] transmitted_data;

transmitter TX (
    .clk(clk),
    .rst(rst),
    .data_in(data_in),
    .tx_data(transmitted_data)
);

receiver RX (
    .clk(clk),
    .rst(rst),
    .rx_data(transmitted_data),
    .original_data(final_output)
);

endmodule
```

## Output:

<img width="1919" height="1016" alt="Screenshot 2026-05-10 192239" src="https://github.com/user-attachments/assets/6c9af57d-13ec-40e2-9310-98dbe293ab46" />
