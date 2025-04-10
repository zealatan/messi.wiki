# **Edge AI solutions for 6G**

2025
* 4  AXI4 Lite
* 5  DL study
* 6  
* 7  AXI4 Stream
* 8  AXI4 Stream 
* 9  AXI4 Stream
* 10
* 11
* 12

2026
* 1
* 2
* 3
* 4
* 5
* 6
* 7
* 8

***********************************************************************
## 0. Literature Review
- Sementec (Transformer learning- 문제 너무 Heavy하다. ) -> JCSS
- Deep Learning for Massive MIMO/CSI Feedback
-Digital Signal Processing FPGA
 Optimization of the block.

***********************************************************************
## 1. Deep Leaning (6 개월)
* Simplest DNN
***********************************************************************
## 2. FPGA (Period 4 months)
* RFNOC
  * RFNOCMOD - Gain Control
  * FFT Integration
* IP Unit test Environment Setup
![image](https://github.com/user-attachments/assets/65681755-fc94-4f04-820b-c99c4369c491)

  * Data Mover using AXI4 LITE (1 month)
    * FSM
![image](https://github.com/user-attachments/assets/0a7b4cdf-4843-4384-b617-bc74912312d5)
![image](https://github.com/user-attachments/assets/c84caf17-a7ef-4b9e-9c24-79820b8ebd2a)

    * Counter
    * BRAM
![image](https://github.com/user-attachments/assets/bae9672e-2fbd-4674-9cb0-cf193e475f2f)
![image](https://github.com/user-attachments/assets/9c3cd155-c93f-4dc2-8530-1b53902e5860)
![image](https://github.com/user-attachments/assets/62b0c30f-df5f-42e4-9b15-ca1f957db689)
![image](https://github.com/user-attachments/assets/5121971b-af98-4fd5-aa4d-f9664a0e693f)
![image](https://github.com/user-attachments/assets/386d5d82-4107-4adb-8434-4f60ec5246e0)
![image](https://github.com/user-attachments/assets/0c3627aa-dbb9-4951-8d23-0b448848d6af)

       
  * DMA using AXI4 STREAM (3 months)
    * DRAM
***********************************************************************
---
## 3. Paper

* Beam pattern(codebook) optimization for Beam Space in NOMA 
* Interference Cancellation using Power control in mmWave(Sidelobe suppression)
* SDR mmWavr TDD implementation using GPP and Acceleration - Mini PC/Multi core

***********************************************************************
---
## 4. Idea

* Edge DNN optimization of FPGA (Pruning or Quantization)
![image](https://github.com/user-attachments/assets/813ab0ff-171f-4458-a33c-0309334a3268)

* Acceleration of SDR by reducing bottleneck blocks
* Heterogenous system 
* RSMA in mmWave
