// RFNoC FFT Block Scaffold (rfnocmodtool)
// This is the basic structure for integrating openwifi_fft_core as an RFNoC block

// File: rfnoc_block_fft.v

`timescale 1ns / 1ps

module rfnoc_block_fft #(
  parameter DATA_WIDTH = 32
)(
  input wire clk,
  input wire rst,

  // RFNoC Shell Interface
  input  wire [DATA_WIDTH-1:0] s_axis_tdata,
  input  wire                  s_axis_tvalid,
  output wire                  s_axis_tready,
  input  wire                  s_axis_tlast,

  output wire [DATA_WIDTH-1:0] m_axis_tdata,
  output wire                  m_axis_tvalid,
  input  wire                  m_axis_tready,
  output wire                  m_axis_tlast
);

  // FFT core instantiation (from OpenWiFi)
  openwifi_fft_core fft_core_inst (
    .clk(clk),
    .rst(rst),

    .in_data(s_axis_tdata),
    .in_valid(s_axis_tvalid),
    .in_ready(s_axis_tready),
    .in_last(s_axis_tlast),

    .out_data(m_axis_tdata),
    .out_valid(m_axis_tvalid),
    .out_ready(m_axis_tready),
    .out_last(m_axis_tlast)
  );

endmodule

/*
Directory structure example:
rfnoc-blocks/
├── rfnoc_block_fft/
│   ├── rfnoc_block_fft.v
│   ├── openwifi_fft_core.v (copied from OpenWiFi)
│   ├── Makefile
│   ├── testbench/
│   │   └── tb_fft.sv
│   ├── xml/
│   │   └── fft.block.xml
│   └── CMakeLists.txt

Use Ettus's rfnocmodtool to initialize:
$ rfnocmodtool new fft
Then replace the generated .v with this wrapper and connect OpenWiFi logic.
*/
