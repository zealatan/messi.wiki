# 📡 커리어 로드맵: 모뎀 IP 설계자에서 System Architect로 성장하기

Messi와 같은 통신+하드웨어 통합형 연구자가 **모뎀 IP 설계자**에서 **System Architect**로 성장하기 위해 공부해야 할 핵심 영역들을 정리합니다.

---

## 🎯 커리어 목표

> **“OFDM 모뎀 IP 수준 설계를 넘어서, System-Level 모뎀 구조와 LSI 관점까지 통합적으로 설계할 수 있는 역량 확보”**

---

## 📚 핵심 학습 영역 (총 6가지)

### 1. 통신 시스템 구조 (System Architect 시야)

- OFDM Tx/Rx 전체 흐름 구조 (Sync → FFT → CE → EQ → Demod → Decoder)
- MIMO, TDD, Beamforming, Channel Reciprocity 구조 이해
- LTE/NR과 같은 실전 Frame structure, HARQ, ACK/Timing 구조

**추천 자료:**
- *Digital Communications* - J. Proakis
- *Wireless Communications* - A. Goldsmith
- 3GPP 36.211 Section 5 (Physical Layer)

---

### 2. HW-SW Partitioning 및 System Integration

- 어떤 block을 HW로 구현할지, SW로 할지 결정하는 기준
- DMA, DRAM, AXI4 구조 이해
- Control plane vs Data plane 분리

**추천 자료:**
- ARM AMBA spec
- Xilinx Zynq SoC Design Guide
- DAC '15 Hardware/Software Partitioning 논문

---

### 3. ASIC/LSI 설계 흐름 (RTL → GDSII)

- RTL 설계 → Synthesis → Floorplan → CTS → PnR → GDSII 흐름 이해
- Power, Area, Timing (PAT) trade-off 고려
- SRAM 구조와 placement, clock tree 기본 개념

**추천 자료:**
- *Digital Integrated Circuits* - Jan Rabaey
- *CMOS VLSI Design* - Weste & Harris
- Synopsys / Cadence 설계 플로우 문서

---

### 4. 인터페이스 및 버스 프로토콜

- AXI4 / AXI-Stream / AXI-Lite 구조 및 시퀀싱
- DMA Controller 동작 방식
- 인터페이스 기반 block 연결 구조 설계

**추천 자료:**
- ARM AXI Protocol Spec
- *SystemVerilog for Verification* - Chris Spear
- Xilinx AXI DMA UG

---

### 5. Verilog / SystemVerilog 기반 RTL 최적화

- FSM 구조 설계, Pipeline 최적화
- Timing 분석, Resource sharing
- HLS 구조 vs RTL 구조 차이 비교

**추천 자료:**
- *Digital Design and Computer Architecture* - Harris & Harris
- HDLBits.com 실습
- Vivado HLS → RTL 매핑 문서

---

### 6. System Architecture 문서화 및 커뮤니케이션 능력

- block diagram, timing diagram, throughput table 작성 능력
- 각 block의 input/output spec, latency/buffer size 정의
- SoC-level 연결 구조 문서화

**추천 자료:**
- Apple / Qualcomm Wireless Architect job spec
- ARM Cortex-R SoC architecture whitepaper
- Intel Wireless PHY 구조 문서

---

## 🧠 실전 커리어 성장 전략

| 시점 | 실천 항목 |
|------|------------|
| 단기 (1년 내) | CNN-based Sync 구조를 RTL로 구현 / throughput 분석 |
| 중기 (2~3년) | OFDM Rx Chain 전체 설계 및 subsystem owner 역할 수행 |
| 장기 (3~5년) | System-level PHY/MAC 구조 설계자로 포지셔닝 |

---

## 🛠 실전 학습 로드맵 (8주 기준)

| 주차 | 학습 내용 | 실습 아이디어 |
|------|-----------|----------------|
| 1~2주 | PHY Tx/Rx 구조 + AXI 인터페이스 | FFT + EQ block AXI 연결 실습 |
| 3~4주 | DMA + DRAM 연동 구조 학습 | CNN-based Sync 결과를 DMA로 저장 |
| 5~6주 | HLS vs RTL 구조 비교 | CNN block Verilog로 직접 작성 |
| 7~8주 | 전체 모뎀 구조 시각화 | System Architecture 문서 작성 및 공유 |

---

## 💬 다음 단계

CNN-Sync, FFT, Equalizer 등 현재 구현 중인 블록을 기반으로 아래 항목을 생성해 보세요:

- [ ] 전체 block diagram (.drawio or .svg)
- [ ] 각 block의 latency, throughput, BRAM usage table
- [ ] 모뎀 System Architecture spec 초안 (Markdown or LaTeX)
- [ ] CNN Sync 구조의 RTL mapping 전략

필요시 문서/템플릿/예시 제공 가능합니다.
