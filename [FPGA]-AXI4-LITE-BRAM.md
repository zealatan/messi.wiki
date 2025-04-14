AXI4 LITE BRAM R/W
![image](https://github.com/user-attachments/assets/5a31c4d3-562d-4783-a676-80f44c0c1bed)




***
***
* 4 Register Write
> What does this module do?
> > This is a memory-mapped AXI4-Lite slave interface, where: The master can write data into 4 internal registers.
> > Partial writes are supported via the strobe signal.
> > Data is written byte-by-byte into the correct locations.

![image](https://github.com/user-attachments/assets/0fddbaf9-ed01-4a1c-92bc-e4a0082b765b)

* Write Enable Logic
  * (line 1) 
    * This line determines when a write operation should take place. It asserts slv_reg_wren (write enable) when both write data (WVALID, WREADY) and write address (AWVALID, AWREADY) handshakes are complete.

* Address decoding
  * case (axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB])
    * This selects which internal register to write to based on the address (axi_awaddr).Each case (2'h0 to 2'h3) corresponds to one of the four slave registers (slv_reg0 to slv_reg3).

* Byte-wise Writing (using strobe)
  * for (byte_index = 0; byte_index <= (C_S_AXI_DATA_WIDTH/8)-1; byte_index = byte_index+1)
    * This loop allows byte-wise updates based on S_AXI_WSTRB, which indicates which bytes in the word are valid. This supports partial word writes.

***
*  5 Memory hit
> This block manages:  Where in memory to start (via mem0_addr_reg).
> > Whether memory is being written to or read from (*_hit).
> > Incrementing the address counter for continuous access.

![image](https://github.com/user-attachments/assets/7da706e5-0104-458c-96ac-022cb980e81d)

***
* 6 Memory enable

> Time-align read control signals (axi_rvalid, slv_reg_rden).
> > Convert AXI transactions into standard memory control signals.
> > Make your design memory-ready (either for simulation or FPGA BRAM instantiation).

![image](https://github.com/user-attachments/assets/e8a33d16-e687-4eb9-a1cd-31d251d5cce3)

These assign statements generate control signals for a memory module (e.g., a BRAM or inferred RAM in an FPGA design):
> * This is the address to access in memory, taken from the current counter (mem0_addr_cnt).
> * Chip Enable Logic (mem0_cel) — activates the memory during write or read access.
> * Write Enable — high only when writing.
> * Write Data — provides the data to be written into memory.
*** 
* 10 ADDRESS DECODING

![image](https://github.com/user-attachments/assets/09f17239-ee9e-409d-ae26-350ce9d49b85)

***
![image](https://github.com/user-attachments/assets/1f9304cc-6814-4c3d-bf75-5a5437240edd)
![image](https://github.com/user-attachments/assets/2a08ad76-9a6b-4512-971b-d268cb643952)
***
![image](https://github.com/user-attachments/assets/0be5b3ac-5ba7-4849-9397-f1466b1f6703)
![image](https://github.com/user-attachments/assets/a16903bb-7b3c-4519-9217-59cec7fb4de3)
![image](https://github.com/user-attachments/assets/bb536d33-1c13-4475-b4f7-e314492bdc69)
![image](https://github.com/user-attachments/assets/db8dbd04-ccbb-4eb5-93c6-ab551e8789ce)

