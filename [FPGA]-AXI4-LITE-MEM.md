BRAM DATA MOVER

![image](https://github.com/user-attachments/assets/65681755-fc94-4f04-820b-c99c4369c491)
[image](https://github.com/user-attachments/assets/0be5b3ac-5ba7-4849-9397-f1466b1f6703)
![image](https://github.com/user-attachments/assets/a16903bb-7b3c-4519-9217-59cec7fb4de3)
![image](https://github.com/user-attachments/assets/bb536d33-1c13-4475-b4f7-e314492bdc69)
![image](https://github.com/user-attachments/assets/db8dbd04-ccbb-4eb5-93c6-ab551e8789ce)

***

	always @( posedge S_AXI_ACLK )
	begin
	  if ( S_AXI_ARESETN == 1'b0 )
	    begin
	      slv_reg0 <= 0;
	      slv_reg2 <= 0;
	          ...
              slv_rege <= 0;
              slv_regf <= 0;
	    end 
	  else begin
	    if (slv_reg_wren)
	      begin
	        case ( axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB] )
	          4'h0:
	            for ( byte_index = 0; byte_index <= (C_S_AXI_DATA_WIDTH/8)-1; byte_index = byte_index+1 )
	              if ( S_AXI_WSTRB[byte_index] == 1 ) begin	              
	                slv_reg0[(byte_index*8) +: 8] <= S_AXI_WDATA[(byte_index*8) +: 8];
	              end  

	          4'h2:
	            for ( byte_index = 0; byte_index <= (C_S_AXI_DATA_WIDTH/8)-1; byte_index = byte_index+1 )
	              if ( S_AXI_WSTRB[byte_index] == 1 ) begin
	                slv_reg2[(byte_index*8) +: 8] <= S_AXI_WDATA[(byte_index*8) +: 8];
	              end  
	                                  ....
	          4'he:
	            for ( byte_index = 0; byte_index <= (C_S_AXI_DATA_WIDTH/8)-1; byte_index = byte_index+1 )
	              if ( S_AXI_WSTRB[byte_index] == 1 ) begin
	                slv_rege[(byte_index*8) +: 8] <= S_AXI_WDATA[(byte_index*8) +: 8];
	              end
	          4'hf:
	            for ( byte_index = 0; byte_index <= (C_S_AXI_DATA_WIDTH/8)-1; byte_index = byte_index+1 )
	              if ( S_AXI_WSTRB[byte_index] == 1 ) begin3
	                slv_regf[(byte_index*8) +: 8] <= S_AXI_WDATA[(byte_index*8) +: 8];
	              end
	          default : begin
	                      slv_reg0 <= slv_reg0; // slv_reg1 <= slv_reg1; //  Not use Write in 0x04 (STATUS, READ Only)
	                      slv_reg2 <= slv_reg2;
	                               ...
			      slv_rege <= slv_rege;
			      slv_regf <= slv_regf;
	                    end
	        endcase
	      end
	  end
	end    
***
![image](https://github.com/user-attachments/assets/7d51168e-4a93-4817-829a-868f1862a28b)

***
![image](https://github.com/user-attachments/assets/17949279-f7bf-4662-b8de-abc83ca14704)
***
![image](https://github.com/user-attachments/assets/71930d9e-a76c-418e-b320-ef3bb30568e0)



