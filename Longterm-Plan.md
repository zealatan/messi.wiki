# 🎯 OFDM Synchronizer 중심의 연구 전략 로드맵

> 본 문서는 **OFDM Synchronizer**를 중심으로, 다양한 시스템 환경(THz, NTN, ISAC, MIMO 등)으로의 확장 전략을 기술합니다.  
> 각 확장은 독립된 논문 주제로 활용 가능하며, 딥러닝 기반 동기화 모듈을 재사용 및 최적화하는 방향을 지향합니다.

---

## 🧭 1. 핵심 전략 개요

- 통신 분야는 너무 넓기 때문에, 연구 효율성과 전문성을 위해 **"좁고 깊은" 전략이 유리**
- OFDM Synchronization은 거의 모든 무선 프로토콜의 필수 모듈이며, 다양한 시스템에 동일한 알고리즘 구조를 이식할 수 있음
- 따라서 OFDM Synchronizer를 전문화하고, 이후 이를 **THz, NTN, ISAC, MIMO 등** 환경으로 확장하는 전략이 이상적

---

## 🧱 2. 기반 모듈: OFDM Synchronizer (Baseline)

| 항목 | 설명 |
|------|------|
| 이름 | CNN-based OFDM Synchronizer |
| 입력 | Complex time-domain signal (I/Q) |
| 출력 | 1) Timing offset (peak location)<br>2) CFO (optional)<br>3) Sync metric |
| 학습 타깃 | Schmidl-Cox / Zadoff-Chu 기반 peak, GT timing tag |
| Loss 구성 | Cross entropy or L2 loss for peak, angle loss for CFO 등 |

📌 이 모듈은 다양한 환경에 대해 재사용 가능하도록 설계되어야 함.

---

## 🔁 3. 응용 확장 시나리오

### ✅ 3.1 Synchronizer in THz

| 항목 | 설명 |
|------|------|
| 문제점 | Beam misalignment, low SNR, Doppler spread |
| 전략 | Beam misalignment-aware CNN 구조 (input: distorted signal) |
| 논문 아이디어 | *CNN-based OFDM Synchronizer for Beam Misaligned mmWave Channels* |
| 핵심 기술 | Peak position stabilization + noise suppression CNN pre-filter |

---

### ✅ 3.2 Synchronizer in NTN

| 항목 | 설명 |
|------|------|
| 문제점 | 긴 delay spread, 큰 Doppler shift, high mobility |
| 전략 | Doppler-aware sync CNN + RNN 구조 도입 |
| 논문 아이디어 | *Learning-based Frame Detection under Doppler Spread in NTN Environments* |
| 특이점 | Multipath / motion blur 보정 동시 수행 |

---

### ✅ 3.3 Synchronizer in ISAC

| 항목 | 설명 |
|------|------|
| 문제점 | 통신 + 센싱 겸용 신호로 인해 mutual interference 존재 |
| 전략 | Sync metric과 range/delay estimation을 joint 학습 |
| 논문 아이디어 | *Joint Symbol and Delay Synchronization for ISAC Systems Using Dual-Head CNN* |
| 구조 | Multi-task CNN: (1) 통신용 sync metric, (2) radar-style delay 추정 |

---

### ✅ 3.4 Synchronizer in RIS-Aided Systems

| 항목 | 설명 |
|------|------|
| 문제점 | 다중 반사면 경로로 인한 비선형, delayed multipath |
| 전략 | RIS 구조를 geometry-aware로 모델에 반영 (positional encoding 등) |
| 논문 아이디어 | *RIS-Aware Synchronization Metric Estimation via Geometry-Augmented Deep Learning* |

---

## 🔗 4. Joint Synchronization and Channel Estimation (JSCE)

### ✔️ 개요

| 항목 | 설명 |
|------|------|
| 기존 구조 | Sync → CE 순차 처리로 정보 손실 발생 |
| 개선 구조 | 하나의 CNN에서 Timing, CFO, Channel tap을 **동시 추정** |
| 출력 구성 | 1) Timing offset<br>2) CFO<br>3) Channel tap vector (complex) |

### ✔️ 모델 아키텍처 예시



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

![image](https://github.com/user-attachments/assets/0a7b4cdf-4843-4384-b617-bc74912312d5)
  * Data Mover using AXI4 LITE (1 month)
    * FSM

![image](https://github.com/user-attachments/assets/c84caf17-a7ef-4b9e-9c24-79820b8ebd2a)

    * Counter
    * BRAM

  * DMA using AXI4 STREAM (3 months)
    * DRAM
***********************************************************************
---
## 3. Paper

* Beam pattern(codebook) optimization for Beam Space in NOMA 

* Interference Cancellation using Power control in mmWave(Sidelobe suppression)

* SDR mmWave TDD implementation using GPP and Acceleration - Mini PC/Multi core
  * Task parallelism
  * Data parallelism
  * Distributed computation

***********************************************************************
---
## 4. Idea

* calibration + precoding
* Edge DNN optimization of FPGA (Pruning or Quantization)
![image](https://github.com/user-attachments/assets/813ab0ff-171f-4458-a33c-0309334a3268)

* Acceleration of SDR by reducing bottleneck blocks
* Heterogenous system 
* RSMA in mmWave


![image](https://github.com/user-attachments/assets/e8a37b1d-073a-42a3-9390-b319477bb263)
![image](https://github.com/user-attachments/assets/8abc8b6c-f7d0-4edd-8415-3dd10dca5cce)
![image](https://github.com/user-attachments/assets/0130553c-4f68-4cab-b86a-d0a74358442c)
![image](https://github.com/user-attachments/assets/662cbd9c-2a8a-4eed-9d1c-24a16ee883ca)
![image](https://github.com/user-attachments/assets/3f7778d5-3faa-40b2-9fc2-3781b43993c7)
![image](https://github.com/user-attachments/assets/e6e2524d-f6b8-4a44-9564-ce3450d154a2)
![image](https://github.com/user-attachments/assets/6070d12f-bb7b-4492-8a87-0406562d5187)
![image](https://github.com/user-attachments/assets/a883012c-99f9-4535-b5c4-d55cd3c6480a)
# 🎯 미국 고연봉 취업 전략 (FPGA + AI + 6G 중심)

## 👤 나의 기술 요약

- 박사과정 중 (독일, 6G 전공, 2년차)
- AI + Signal Processing 융합: FIR-DNN, Synchronizer, Beam tracking with DQN
- GNU Radio 블록화 구현 경험
- FPGA (ZCU102, RFSoC) 기반 Verilog/Vivado 직접 구현 가능
- GNU Radio ↔ FPGA 연동 중
- Explainable AI (SHAP 등) / Edge AI / 경량화 고려 중

---

## 🧭 포지셔닝 전략 요약

| 트랙 | 설명 | 나의 적용성 |
|------|------|--------------|
| AI-enhanced PHY | AI + 통신 알고리즘 (equalizer, synchronizer 등) | FIR-DNN, Beam tracking |
| FPGA 가속화 | DNN/신호처리 알고리즘의 RTL 최적화 | ZCU102 + Verilog 직접 구현 |
| Edge AI + HW 구현 | RF/PHY 계층의 ML inference 경량화 | TinyML, latency-aware 설계 가능 |

---

## 💼 목표 직무

1. AI-Accelerated Wireless Engineer @ NVIDIA / Qualcomm / AMD
2. FPGA-based 6G Prototyping Engineer @ Samsung Research / InterDigital
3. Wireless DSP + ML 구현 전문가 @ Apple Wireless Team / Meta Connectivity

---

## 🗽 박사 졸업 전/후 전략

| 시점 | 전략 |
|------|------|
| 졸업 전 | 포트폴리오 구축 + 논문 + 시연 영상 확보 |
| 졸업 직후 | 미국 기업 면접 → H1B / O1 진입 시도 |

**→ 졸업 없이도 가능하나, 졸업 후 입사 전략이 비자/연봉 모두에서 유리**

---

## 📦 준비 사항

- [x] 이력서 (미국식 bullet 정리)
- [x] DNN-FIR 구현 포트폴리오
- [ ] GNU Radio ↔ FPGA 연동 시연 영상
- [ ] 논문 + 구현 기반 GitHub 공개 (지표 포함)
- [ ] LinkedIn 최적화 (타깃 포지션 키워드 삽입)

---

## 🔗 관련 문서

- [FIR-DNN 구현 설명]()
- [FPGA (ZCU102) 프로젝트]()
- [논문 리스트]()
- [시연 영상 (YouTube)]()

---

## 📬 타깃 기업 리스트 (초안)

| 회사 | 포지션 키워드 |
|------|---------------|
| NVIDIA | HW-aware AI, Wireless DSP |
| Apple | Wireless ML Engineer |
| Qualcomm | AI PHY Designer, 5G/6G ML |
| Meta | Connectivity Lab (AI-6G) |
| Samsung Research | 6G FPGA Prototype |
# 🧠 DNN-based Synchronizer for THz/mmWave Systems

Welcome to the technical roadmap and project documentation for my PhD research project focused on designing a deep learning-based synchronizer optimized for THz/mmWave systems. The final objective is to integrate the model into both FPGA (ZCU102, RFSoC) and GNU Radio platforms.

---

## 📌 Project Goal

- Design a **low-latency, high-accuracy synchronizer** robust to THz/mmWave multipath channels.
- Train a **1-D CNN-based model** for detecting timing offset.
- Deploy the trained model into **FPGA (Verilog)** and **GNU Radio block**.
- Evaluate and benchmark against classic (e.g. Schmidl-Cox) and ELM/CS-based synchronizers.

---

## 🛠 Project Components

| Module | Status | Description |
|--------|--------|-------------|
| Signal Dataset Generator | ⏳ In Progress | Generates THz/mmWave OFDM samples under CIR uncertainty |
| 1D CNN Model (PyTorch) | ⏳ In Progress | Lightweight CNN for timing classification (output: TO) |
| GNU Radio Inference Block | ⏳ Planned | Embedded Python block to predict and tag `ofdm_start` |
| FPGA Verilog/HLS Inference | ⏳ Planned | RTL-level implementation using fixed-point CNN |
| System Benchmark | ⏳ Planned | Accuracy, latency, complexity comparison across methods |

---

## 🧭 Project Milestones

| Period | Milestone |
|--------|-----------|
| 2025 Q3 | Dataset generation tool complete + baseline model training |
| 2025 Q4 | Integration with GNU Radio + initial simulation test |
| 2026 Q1 | CNN model quantization and Verilog inference prototype |
| 2026 Q2 | Full system-level evaluation (DNN vs Traditional) |
| 2026 Q3 | Paper submission + Open-source GitHub release |
| 2026 Q4+ | HW demonstration on RFSoC + international conference demo |

---

## 🧩 Key Techniques

- **Deep Learning (1D CNN)**: Low-complexity model for robust feature extraction under CIR uncertainty.
- **Relaxed Delay Labeling**: For better generalization across THz channel profiles.
- **FPGA Optimization**: Targeting ZCU102 and RFSoC using Verilog and HLS-based flow.
- **GNU Radio Integration**: Real-time preamble tagging + throughput analysis.

---

## 🔗 Resources

- 📎 Paper Reference: *Lightweight 1-D CNN-based TS*, Qing et al. (2022)  
- 📁 Dataset Scripts: [link_to_dataset_gen.py]
- 🧠 Model Code: [link_to_cnn_model.py]
- 💡 GNU Radio Block: [link_to_gr_block]
- 💻 FPGA Verilog: [link_to_hdl_dir]

---

## 📬 Contact

Maintained by: Messi (PhD, 6G Systems, Germany)  
GitHub: [github.com/MessiID]  
Email: messi@university.edu

---

> This Wiki is a living document and will be updated continuously as the project progresses.


논문 쓸 때 필요한 것
-시뮬레이터 
  GNURADIO SISO/MIMO


DNN 사용
- Calibration (MIMO)
    LS: 
    DNN: CaliNet
- 빔 포밍/빔트래킹 
   -DQN: 

- 디노이징 필터
- Synchronizer
- MIMO Neural Receiver
- FIR filter XAI

- CNN 설계
  FC frame에 cnn 붙여넣
  

