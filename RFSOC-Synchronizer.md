# RFSoC ZCU216에서 OFDM Synchronization 구현 가이드

## 📌 개요

이 문서는 **Xilinx ZCU216 RFSoC 보드**에서 **OFDM Synchronization**을 구현하기 위한 로드맵을 제공합니다. 하드웨어 구조 이해부터 Vivado/Vitis 설정, 테스트 방법까지 포괄적으로 다룹니다.

---

## ✅ 1. DMA 필요성

### ✔ 필요 여부

| 데이터 경로                           | DMA 필요 여부 |
|--------------------------------------|---------------|
| RF-ADC → PL → DMA → PS               | ✅ 필요       |
| PS → DMA → PL → RF-DAC               | ✅ 필요       |
| RF-ADC → PL → RF-DAC (loopback 처리) | ❌ 불필요     |

> ⚠ DMA는 **AXI-Stream ↔ DRAM ↔ PS** 사이의 데이터 전송을 위해 **반드시 필요**합니다.

---

## ✅ 2. RF Tile (ADC/DAC), DDC 설정 방법

### 🔸 구성 요소

- **RF-ADC Tile (0~3)**: 최대 16채널까지 지원
- **RF-DAC Tile (0~3)**: 최대 16채널까지 지원
- **DDC/DUC**: Digital Down/Up Conversion
- **NCO**: Mixer 역할, IF → Baseband 변환

### 🔸 설정 절차

1. **Vivado에서 Zynq RFDC IP 설정**
    - 활성화할 Tile 선택
    - DDC/DUC 사용 설정
    - Complex 모드 or Real 모드 선택
    - Decimation/Interpolation 비율 설정
    - NCO 주파수 설정 (중심 주파수와 일치하게)

2. **Clocking**
    - External Clock source or PLL 설정
    - Tile 간 Clock Sync 활성화 (SYSREF 사용)

3. **Multi-Tile Synchronization (MTS)**
    - 타일 간 샘플 정렬 필수
    - `rfdc_mts_example.c` 예제 활용 가능

---

## ✅ 3. 구현 로드맵

### 📦 (A) PL (FPGA) 디자인

- `Zynq RFDC IP` 설정
- `AXI4-Stream` 기반으로 OFDM Synchronizer 모듈 연결
- CNN 기반 또는 Schmidl-Cox, Zadoff-Chu 기반 동기화 블록 구성
- RFNoC, HLS, RTL 등으로 구현 가능

### 💻 (B) PS (PetaLinux / Vitis)

- DMA 초기화 및 데이터 수집/전송 제어
- 결과 로그 저장 및 분석
- Python or C 기반 테스트 스크립트 구성

### 🧪 (C) 테스트 시나리오

| 시나리오                          | 설명 |
|----------------------------------|------|
| RF-ADC → Synchronizer → RF-DAC  | loopback 테스트 |
| RF-ADC → DMA → PS 분석           | CPU 분석 기반 |
| External RF → RF-ADC 입력       | 실제 신호 입력 테스트 |
| CNN Sync → Tag 위치 검출         | ML 기반 동기화 검증 |

---

## ✅ 4. 테스트 명령 예시 (PetaLinux)

```bash
# DMA로 RF-ADC 데이터 수신
./dma_rx_app -l 8192 -f adc_data.bin

# CNN 동기화 수행
python cnn_sync.py adc_data.bin

# 결과 시각화
gnuplot -e "plot 'adc_data.bin' binary format='%float' using 1 with lines"
```

---

## ⚠️ 주의사항

- DDC는 baseband 처리를 위해 **거의 필수**
- Clock Domain Crossing(CDC) 이슈 발생 가능 → FIFO 또는 CDC-safe 모듈 필요
- MTS (Multi-Tile Sync) 적용 안하면 Subcarrier Misalignment 발생 가능
- PS ↔ PL 간 DMA Throughput 제한 확인 필요

---

## 🔧 구성 요약

| 구성 요소        | 설명                             | 구현 방식 |
|------------------|----------------------------------|------------|
| DMA              | PS-PL 데이터 송수신              | AXI DMA    |
| RF Tile          | 고속 ADC/DAC 변환                | RFDC IP    |
| DDC / DUC        | IF ↔ BB 변환                     | RFDC 설정 |
| OFDM Synchronizer| CNN/SC/ZC 등 동기화 기법 구현   | FPGA or PS |
| 테스트 제어      | 데이터 수집, 로깅, 분석           | Vitis / Python |

---

## 🔚 결론

ZCU216 보드는 CNN 기반 OFDM 동기화 구조를 FPGA 상에서 검증하고, 하드웨어 데모 및 논문 결과로 확장하기에 매우 적합합니다.  
추가로 RFNoC 구조, Vitis HLS, AXI DMA 코드를 통합하면 매우 강력한 실시간 동작이 가능합니다.

---

## 📁 참고 링크

- [Xilinx Zynq UltraScale+ RFSoC ZCU216](https://www.xilinx.com/products/boards-and-kits/zcu216.html)
- [Xilinx RFDC Example Design Guide](https://docs.xilinx.com/)
- [OFDM CNN Synchronizer 논문 템플릿 예시](https://ieeexplore.ieee.org/)

