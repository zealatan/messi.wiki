
# 📦 ZCU102 AXI 및 클럭 설정 가이드 (ZYBO 프로젝트 포팅 기준)

작성일: 2025-06-25

---

## 📘 목적

Zybo Z7-20에서 구성한 AXI 및 클럭 설정을 **ZCU102 (Zynq UltraScale+ MPSoC)** 보드로 **정확히 포팅**하기 위한 설정 매뉴얼입니다. Vivado에서 `Zynq MPSoC` IP 설정, AXI 인터페이스 매핑, PL 클럭 설정 등을 정리합니다.

---

## 🔧 ZCU102에서 Vivado 설정 요약

### 1. ✅ Slave AXI 인터페이스 설정

| 항목 | 설정 |
|------|------|
| **AXI HP0 FPD** | ✔️ 활성화 – PL에서 PS DDR로 고속 데이터 전송용 |
| **M_AXI_GP0** | ✔️ 활성화 – PS에서 PL 제어용 (AXI-lite control) |

이 구성은 Zybo의 `S_AXI_HP0`, `M_AXI_GP0` 설정에 대응됩니다.

---

### 2. ⏱️ PL Fabric Clock 설정

| 항목 | 설정 |
|------|------|
| **PL Clock 0 (pl_clk0)** | ✔️ 활성화 |
| **주파수 설정** | 50 MHz |
| **클럭 소스** | 기본: RPLL 권장 (범용 AXI용) |

Zybo의 `FCLK_CLK0` 50MHz에 해당하며, AXI DMA나 사용자 로직의 `aclk`로 사용됩니다.

---

### 3. 🔁 인터페이스 연결 흐름

```text
PL AXI Master (e.g., AXI DMA)
   → AXI HP0 FPD (Zynq MPSoC PS)
     → PS DDR (via AXI Interconnect or SmartConnect)
```

- `aclk` → `pl_clk0`
- `aresetn` → `pl_resetn0`

---

## 🔄 Zybo ↔ ZCU102 설정 매핑표

| 기능 | Zybo Z7-20 | ZCU102 (Zynq MPSoC) | 비고 |
|------|-------------|----------------------|------|
| 고속 DDR Write | `S_AXI_HP0` | `AXI HP0 FPD` | AXI DMA 연결 |
| PS → PL 제어 | `M_AXI_GP0` | `M_AXI_HPM0_LPD` or `M_AXI_HPM0_FPD` | GP0 우선 사용 |
| PL 클럭 | `FCLK_CLK0` | `PL0` | 50MHz |
| 인터페이스 클럭 | `FCLK_CLK0` → `aclk` | `PL0` → `aclk` | 타이밍 동기화 |
| 인터페이스 리셋 | `FCLK_RESET0_N` | `pl_resetn0` | |

---

## 💡 실무 팁

- ✅ **DDR 컨트롤러 활성화 필수**
- ✅ AXI 인터페이스의 `aclk`는 반드시 `pl_clk0`과 동일 클럭
- ✅ Vivado Address Editor에서 HP 포트를 **DDR 주소 영역**에 매핑해야 실제 DMA 동작 가능
- ✅ Vivado에서 `AXI DMA → AXI HP0` 구조 만들기 위해 `SmartConnect` 또는 `AXI Interconnect` 추천

---

## 🧠 PLL 소스 선택

| PLL | 설명 | 추천 용도 |
|-----|------|-----------|
| RPLL | 범용 Routing PLL | ✅ 기본 선택 (AXI, 로직용) |
| DPLL | DDR 전용 PLL | DDR strict timing 필요 시 |
| IOPLL | I/O 주변장치용 | SPI/UART 등 low-speed IO |

기본적으로 **PL 클럭 소스는 RPLL 사용**을 권장합니다.

---

## 🧪 다음 작업 추천

- [ ] `AXI DMA → AXI HP0 FPD → DDR` 연결 예제 구성
- [ ] Vitis에서 `memcpy()` 기반 DDR 메모리 테스트 코드 작성
- [ ] `XDC` 제약 파일에서 `PL_CLK0` 주파수 명시

---



![image](https://github.com/user-attachments/assets/eb3381fe-4be8-44b6-8b3c-42d14115f0e3)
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

    RDMA[rdma\nDDR → AXIS]
    FIFO1[FIFO]
    OFDM_IP[Adder / OFDM Receiver / CNN]
    FIFO2[FIFO]
    WDMA[wdma\nAXIS → DDR]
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

