High performance access to DRAM
1. data bit width (bus width)
2. Pipeline
    1. Multiple outstanding address
    2. burst length
3. access pattern
    1. random access vs incremental access

Ideal BW = (bytes/cycle)* Frequency
  8bytes * 100MHz = 800 Mbytes/s

# RFSoC DMA 기반 OFDM Transceiver Skeleton 분석

## 📦 구성 모듈 요약

| 모듈 | 설명 |
|------|------|
| `matbi_rdma` | DDR → Stream 방향의 Read DMA (AXI4-Full Master + FIFO interface) |
| `matbi_wdma` | Stream → DDR 방향의 Write DMA (AXI4-Full Master + FIFO interface) |
| `axi4_lite_control` | PS에서 AXI4-Lite를 통해 DMA 동작을 제어하는 레지스터 모듈 |
| `adder` | 단순한 Stream 기반 계산 모듈 (CNN, OFDM Receiver 등으로 대체 가능) |
| `top` | 전체 system을 통합한 상위 모듈 (Clock, Reset, Interconnect 포함) |

## 🧠 전체 Block Diagram (Mermaid)

```mermaid
flowchart TD
  subgraph PS
    PS_CTRL[AXI4-Lite Control]
  end

  subgraph PL
    RF_ADC[RFDC Tile ADC]
    RF_DAC[RFDC Tile DAC]

    RDMA[matbi_rdma\nDDR → AXIS]
    FIFO1[FIFO]
    OFDM_IP[Adder / OFDM Receiver / CNN]
    FIFO2[FIFO]
    WDMA[matbi_wdma\nAXIS → DDR]
  end

  RF_ADC -->|AXI-Stream| RDMA
  PS_CTRL -->|AXI4-Lite| RDMA
  PS_CTRL -->|AXI4-Lite| WDMA

  RDMA --> FIFO1 --> OFDM_IP --> FIFO2 --> WDMA

  WDMA -->|AXI4-Full| DDR[(DDR Memory)]
  RDMA <-->|AXI4-Full| DDR

  OFDM_IP --> RF_DAC
```

## 🔁 데이터 흐름

### ✅ TX 경로
1. PS가 `WDMA`에 설정값 전송 (`ap_start`, base addr, transfer length)
2. `OFDM_IP` 출력 → FIFO2 → `WDMA`
3. `WDMA`가 DDR로 저장

### ✅ RX 경로
1. PS가 `RDMA`에 설정값 전송
2. `RDMA`가 DDR에서 읽어 FIFO1로 전송
3. FIFO1 → `OFDM_IP` → DAC 출력

## 🔍 현재 상태 정리

- `matbi_rdma`와 `matbi_wdma`는 모두 **AXI4-Full Master + AXIS 인터페이스**
- Stream 단에서 **CNN / OFDM Receiver / Filtering** 모듈로 자유롭게 확장 가능
- PS에서의 제어는 **AXI4-Lite**로 이루어지고, register-mapped 방식
- `top` 모듈에서 모든 IP interconnect 및 reset, clock, FIFO routing 명시

## 📈 향후 확장 방향

- `adder` → CNN / OFDM Receiver IP로 대체
- `WDMA`에 저장 전에 Sync Metric 계산 or Channel Estimation 삽입 가능
- RFDC Tile 직접 연결 → Real-Time Beamforming Evaluation 가능
- PS interference 줄이기 위해 Double Buffering 또는 Ping-Pong FIFO 구조 도입 가능




# ✅ Step 1: DMA IP Minimal Round-Trip Verification (DDR → Stream → DDR)

This guide walks through the most important first step in verifying your custom DMA IP: end-to-end loopback from DDR to AXI-Stream and back.

---

## 🎯 Goal

Establish a working loop:
**DDR → RDMA → AXI-Stream → FIFO → AXI-Stream → WDMA → DDR**

This verifies:
- RDMA + WDMA FSM operation
- AXI-Stream correctness
- FIFO data flow
- DDR access
- AXI4-Lite register control

---

## 🧩 Target Architecture

```mermaid
flowchart TD
  A[PS - AXI4-Lite: ap_start] --> B[RDMA - Read from DDR]
  B --> C[AXI4-Stream: out_r_*]
  C --> D[FIFO - Bypass Mode]
  D --> E[AXI4-Stream: in_r_*]
  E --> F[WDMA - Write to DDR]
  F --> G[PS - Read & Verify]
```

---

## 🧪 Step-by-Step

| Step | Description |
|------|-------------|
| 1 | Integrate `matbi_dma_ip_top` into Vivado project |
| 2 | Map control registers: `ap_start`, `rdma_ptr`, `wdma_ptr`, `transfer_byte` |
| 3 | Initialize DDR buffer with pattern from PS or testbench |
| 4 | Use ILA to monitor `out_r_din`, `in_r_dout`, FSM |
| 5 | Trigger DMA via AXI4-Lite register write |
| 6 | Wait for `ap_done`, then read back DDR content |
| 7 | Check data match (0x55, 0xAA pattern recommended) |

---

## ⚙️ Configuration

- Define: `#define BYPASS_RDMA_TO_WDMA_DATA`
- Transfer size: start with 64 ~ 256 bytes
- Clock: AXI4-Stream and AXI-MM should share `ap_clk`

---

## ✅ Success Criteria

- No FIFO overflow/underflow
- `ap_done` correctly asserted
- DDR output matches input pattern

---

## 🔄 Next Step

After verification:
- Insert CNN, FFT, or custom processing between RDMA & WDMA
- Connect RFDC → Stream path → DDR



# 🚀 OFDM Transceiver 확장 가이드 (ZCU216 + Custom DMA IP 기반)

이 문서는 RF Tile ↔ Custom Memory Copy IP ↔ DDR 구조를 기반으로 OFDM Transceiver로 확장하는 방법을 설명합니다. 현재 구조는 CNN inference를 위한 DMA IP지만, AXI-Stream 기반이므로 OFDM 통신 시스템 전체로 확장 가능합니다.

---

## ✅ 구성 요소별 확장 가능성

| 구성 요소 | 확장 가능 여부 | 설명 |
|-----------|----------------|------|
| **RF Tile (ADC/DAC)** | ✅ | 이미 AXI-Stream 기반 → OFDM baseband I/O에 적합 |
| **Memory Copy IP** | ✅ | RDMA: OFDM Rx input / WDMA: Tx output 저장 |
| **AXI4-Stream Path** | ✅ | OFDM 모듈 삽입 가능 (FFT, Equalizer, Demod 등) |
| **AXI4-Lite 제어** | ✅ | PS로부터 FFT 크기, pilot 위치, 동기화 트리거 설정 가능 |

---

## 📐 OFDM Transceiver 구조 다이어그램

```mermaid
flowchart TD
  RFDC_ADC[RF Tile ADC] -->|AXI-Stream| RDMA[RDMA from DDR]
  RDMA -->|AXI-Stream| SYNC[Sync & CFO Compensator]
  SYNC --> FFT[FFT Block]
  FFT --> EQ[Channel Equalizer]
  EQ --> DEMOD[Demodulator]
  DEMOD -->|AXI-Stream| WDMA[WDMA to DDR]
  WDMA -->|AXI-MM| DDR[(DDR Memory)]

  subgraph PS Control
    CTRL[AXI4-Lite: FFT size, pilot map, start pulse]
  end
```



# 📡 RFDC → DMA → CNN 구조 확장 로드맵 (현실 기반)

이 문서는 ZCU216 RFSoC 환경에서 실제 RF 신호 기반 CNN 또는 OFDM 처리 구조로 확장하기 위한 실질적 시스템 설계 순서를 기술합니다.

---

## 🔁 시스템 확장 단계 (현실 순서 기준)

### 1️⃣ RF Tile ↔ DMA 연동 (실 신호 입력)

- **RFDC Tile**로부터 ADC 데이터 수신 (2560 MSPS 등)
- **CDC FIFO / Clock Converter**로 clock domain crossing
- **DMA IP (RDMA)**를 통해 신호를 DDR로 저장하거나 CNN 등 처리 블록으로 전송
- DAC 출력까지 연결하면 full RF loop 구성 가능

> ✅ 실 RF 신호를 기반으로 실험 수행  
> ✅ CNN 또는 OFDM 동기화 구조에서 의미 있는 입력 확보

---

### 2️⃣ CNN / OFDM Processing Core 연동

- 기존 `Adder → CNN`, `Adder → FFT/Equalizer` 등으로 교체
- RDMA → CNN → WDMA 구조 확장
- CNN은 PyTorch 기반 학습 모델을 HLS 또는 RTL로 변환하여 삽입

> ✅ 실제 데이터 기반 CNN 성능 측정 가능  
> ✅ FPGA에서의 latency, resource usage, 정확도 분석 가능

---

## 🔁 시스템 흐름도

```mermaid
flowchart TD
  A[RFDC Tile ADC (s_axis)] --> B[CDC FIFO / Clock Converter]
  B --> C[DMA Wrapper IP (AXI4-Stream Slave)]
  C --> D[CNN / FFT Core]
  D --> E[DMA Wrapper IP (AXI4-Stream Master)]
  E --> F[DDR Write or RFDC Tile DAC (m_axis)]
```

---

## ✅ 핵심 정리

| 단계 | 목적 | 이유 |
|------|------|------|
| 1️⃣ RFDC 연동 | 실 신호 기반 실험 확보 | "데이터 없는 CNN"은 의미 없음 |
| 2️⃣ CNN / OFDM 연동 | 처리 구조 성능 비교 | 기존 vs 딥러닝 처리 효과 검증 |

---

> 작성자: Messi  
> 목적: RF 기반 CNN/OFDM 처리를 위한 구조 설계 및 검증 우선순위 정의




---

## 🔧 핵심 설계 포인트

1. **AXI-Stream 기반 OFDM 모듈화**
   - 각 블록은 AXI4-Stream을 입출력으로 가지도록 설계 (Xilinx HLS 또는 RTL)

2. **RFDC Clocking 고려**
   - RFDC Tile의 Sampling Clock과 PL domain clock 간 CDC 필요

3. **DMA IP 주변 인터페이스 확장**
   - CNN 대신 FFT/EQ/DEMOD로 모듈 교체
   - 각 블록의 latency 고려하여 FIFO 혹은 backpressure 대응 필요

4. **PS 제어 기능 유지**
   - FFT size, sync threshold, WDMA 주소 등은 PS에서 설정 가능해야 실험/튜닝에 유리

---

## 💡 고도화 아이디어

| 확장 방향 | 설명 |
|-----------|------|
| CNN-based Equalizer | 기존 CNN Core를 Equalization 단계로 재활용 가능 |
| Real-Time 모드 | WDMA 없이 DAC로 직접 전송 (burst모드 TDD 포함) |
| Channel Estimation 블록 삽입 | Pilot 기반 LS/MMSE 등 |
| Frequency Hopping 대응 | PS에서 FFT shift 제어 추가 |

---

## 🧠 결론

Messi가 가진 Memory Copy IP와 RF Tile 구성은 단순 CNN Inference를 넘어서 **완전한 OFDM Transceiver**로 확장 가능한 유연한 구조입니다. 핵심은 각 baseband block을 AXI-Stream 인터페이스로 작성하고, 데이터 흐름을 정확히 통제하는 것입니다. 이 구조는 논문 실험뿐 아니라 제품 수준 IP로 발전시키기에도 이상적인 출발점입니다.



https://github.com/open-sdr/openwifi/blob/master/doc/README.md#Understand-the-timestamp-of-WiFi-packet


![image](https://github.com/user-attachments/assets/95ed1a69-a605-4405-b90e-109a268749cc)
![image](https://github.com/user-attachments/assets/2cc19c6e-bc38-48d8-a94b-a79f41dee86f)
![image](https://github.com/user-attachments/assets/21d77afb-9e2f-4532-9215-987adc9e4904)



*DNN training
1. DNN 모델을 어떻게 생성할 것인가? input(raw data) and output(timing offset, frequency offset) 
2. Data 수집
3. Training and inference
4. Integration. 

***
중요: window sliding
![image](https://github.com/user-attachments/assets/7182b283-0032-4a79-9d81-529614f5583c)
![image](https://github.com/user-attachments/assets/297e4ebf-de9a-4365-8f22-c753b613155e)
![image](https://github.com/user-attachments/assets/254ab7da-1f5f-4c04-9931-a3edfe4ff970)
![image](https://github.com/user-attachments/assets/c85b1f63-91eb-4531-a012-6ff4c0ddc571)
![image](https://github.com/user-attachments/assets/04ba3998-da61-4d0b-a411-6236f432ae3e)
![image](https://github.com/user-attachments/assets/1eaa4982-a8c0-48ab-b879-efa95ef7e286)
***
![image](https://github.com/user-attachments/assets/6b60af88-6345-42f8-9f46-420a4c784b3b)
![image](https://github.com/user-attachments/assets/820cbc67-df5f-4949-9a28-15cb6f63f31c)
![image](https://github.com/user-attachments/assets/6fc12e2a-d997-49a9-a802-60fcdd38d97f)

