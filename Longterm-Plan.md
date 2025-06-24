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
  
[AI-Native SoC for 6G]

- On-chip AI Core (INT4/INT8/FP8 지원)
- <2W 추론 전력, passive cooling 가능
- 10~50 TOPS (지능형 PHY 제어 가능 수준)
- Quantized fine-tuning (LoRA or APT style)
- 통합된 PHY ↔ AI ↔ MAC 인터페이스
- Thermal-aware scheduling 포함
- Compiler: TVM / XLA / TensorRT IR compatible


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔥 6G-Ready AI Accelerator: GPU vs NPU vs 미래형 SoC</h1>
<h2>✨ 개요</h2>
<p>6G 시대에는 단말이 단순한 수신기가 아니라, <strong>지능형 통신 노드</strong>로 진화합니다.<br>
이러한 변화는 AI accelerator의 형태도 완전히 바꾸게 됩니다.</p>
<p>이 문서에서는 다음을 다룹니다:</p>
<ul>
<li>
<p>GPU/NPU의 구조적 차이</p>
</li>
<li>
<p>6G 단말에서 요구하는 AI 기능</p>
</li>
<li>
<p>NVIDIA의 대응 전략</p>
</li>
<li>
<p>차세대 SoC가 갖춰야 할 요건</p>
</li>
<li>
<p>특허 및 스타트업 기회</p>
</li>
</ul>
<hr>
<h2>1. 🎯 6G 시대의 AI Accelerator 요구사항</h2>

항목 | 요구 조건
-- | --
성능 | GPU급 연산 성능 (10~50 TOPS 이상, INT8 기준)
전력 | <5W, 특히 <2W 추론
냉각 | Fanless 스마트폰 수준
지연시간 | <1ms (PHY ↔ AI ↔ PHY 전송 루프 포함)
온칩 학습 | Quantized fine-tuning 혹은 LoRA 수준의 적응 가능
통합도 | SoC 수준에서 PHY / MAC / AI가 tightly integrated 되어야 함


<hr>
<h2>📌 요약</h2>
<blockquote>
<p>6G 시대는 단말 수준에서 <strong>지능형 통신 + AI 연산 + 저지연 반응</strong>을 요구합니다.<br>
이를 위해선 "GPU급 성능"을 "NPU급 전력/면적"에 담아야 하며,<br>
<strong>새로운 형태의 AI-Native SoC</strong>가 필요합니다.</p>
</blockquote>
<hr>
<h2>📚 관련 링크</h2>
<ul>
<li>
<p><a href="https://developer.nvidia.com/embedded-computing">NVIDIA Jetson 공식 사이트</a></p>
</li>
<li>
<p><a href="https://docs.nvidia.com/deeplearning/tensorrt/">TensorRT Documentation</a></p>
</li>
<li>
<p><a href="https://coral.ai/">Google Edge TPU</a></p>
</li>
<li>
<p><a href="https://tvm.apache.org/">TVM Compiler</a></p>
</li>
<li>
<p><a href="https://arxiv.org/abs/2106.09685">LoRA: Low-Rank Adaptation of Large Language Models (paper)</a></p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🔥 6G-Ready AI Accelerator: GPU vs NPU vs 미래형 SoC

## ✨ 개요

6G 시대에는 단말이 단순한 수신기가 아니라, **지능형 통신 노드**로 진화합니다.
이러한 변화는 AI accelerator의 형태도 완전히 바꾸게 됩니다.

이 문서에서는 다음을 다룹니다:

* GPU/NPU의 구조적 차이
* 6G 단말에서 요구하는 AI 기능
* NVIDIA의 대응 전략
* 차세대 SoC가 갖춰야 할 요건
* 특허 및 스타트업 기회

---

## 1. 🎯 6G 시대의 AI Accelerator 요구사항

| 항목    | 요구 조건                                             |
| ----- | ------------------------------------------------- |
| 성능    | GPU급 연산 성능 (10\~50 TOPS 이상, INT8 기준)              |
| 전력    | **<5W**, 특히 **<2W** 추론                            |
| 냉각    | Fanless 스마트폰 수준                                   |
| 지연시간  | **<1ms** (PHY ↔ AI ↔ PHY 전송 루프 포함)                |
| 온칩 학습 | Quantized fine-tuning 혹은 LoRA 수준의 적응 가능           |
| 통합도   | SoC 수준에서 PHY / MAC / AI가 tightly integrated 되어야 함 |

---

## 2. ⚙️ 기존 GPU 구조의 한계

| 항목     | 한계 설명                                     |
| ------ | ----------------------------------------- |
| 전력 소비  | RTX 3050 모바일도 40\~60W 이상 소비               |
| 냉각 필요  | 히트싱크/팬 없이 동작 불가                           |
| 메모리    | 외장 GDDR 메모리 필요 → SoC화 어려움                 |
| 폼팩터    | 스마트폰 내장 불가                                |
| 에너지 효율 | high throughput 대비 energy per inference ↑ |

---

## 3. ✅ NVIDIA의 Edge AI 전략

### Jetson 시리즈 (Nano, Orin, AGX)

| 모델              | TOPS        | Power   | 대상               |
| --------------- | ----------- | ------- | ---------------- |
| Jetson Nano     | 0.5\~1 TOPS | 5\~10W  | 초소형 IoT          |
| Jetson Orin NX  | 70 TOPS     | 10\~25W | 산업용 Edge         |
| Jetson AGX Orin | 275 TOPS    | 15\~60W | 자율주행, edge cloud |

### 최적화 툴체인

* **TensorRT**: INT8/FP16 최적화, layer fusion, memory reuse
* **DeepStream**: Video/RTSP/ML pipeline 통합
* **CUDA, cuDNN, cuBLAS**: PyTorch/TensorFlow 생태계 지원

---

## 4. 📌 AI Accelerator의 구조적 대안

| 분류                       | 설명                                 |
| ------------------------ | ---------------------------------- |
| ✅ NPU (Edge TPU, Hailo)  | 초저전력 추론에 적합, 하지만 학습 불가             |
| ✅ Hybrid GPU+NPU         | Jetson Orin 등에서 볼 수 있는 구조          |
| ✅ RISC-V + NPU Core      | 유연한 SoC 통합, 점점 대세로 이동 중            |
| ✅ Neuromorphic (Loihi 등) | Ultra-low-power 가능, 아직 학습 및 정확도 제한 |

---

## 5. 🧠 차세대 AI-Native SoC의 요건

```
[AI-Native SoC for 6G]

- On-chip AI Core (INT4/INT8/FP8 지원)
- <2W 추론 전력, passive cooling 가능
- 10~50 TOPS (지능형 PHY 제어 가능 수준)
- Quantized fine-tuning (LoRA or APT style)
- 통합된 PHY ↔ AI ↔ MAC 인터페이스
- Thermal-aware scheduling 포함
- Compiler: TVM / XLA / TensorRT IR compatible
```

---

## 6. 📊 기술 비교: GPU vs Jetson vs NPU vs 미래형 SoC

| 항목              | GPU (RTX) | Jetson Orin | NPU (TPU/Hailo) | 미래형 SoC            |
| --------------- | --------- | ----------- | --------------- | ------------------ |
| 연산 성능           | ★★★★★     | ★★★★☆       | ★★☆☆☆           | ★★★★☆              |
| 전력 소비           | ★☆☆☆☆     | ★★★☆☆       | ★★★★★           | ★★★★★              |
| 냉각 요구           | 팬 필수      | 히트싱크        | 무팬 가능           | 무팬 가능              |
| 학습 가능성          | 가능        | 제한적         | 거의 불가           | 부분 학습 (예: LoRA)    |
| SoC 통합          | 불가        | 부분 가능       | 가능              | 완전 가능              |
| AI compiler 유연성 | 매우 높음     | 높음          | 낮음              | 높음 (TVM/XLA 호환 전제) |

---

## 7. 💼 스타트업/특허 전략 기회

| 기술 기회                                   | 설명                             |
| --------------------------------------- | ------------------------------ |
| ✅ INT4 기반 LoRA fine-tuning on-device    | 스마트폰에서 lightweight 학습 가능 IP    |
| ✅ Thermal-aware inference scheduling IP | 폰 온도 관리 기반 스케줄러 특허             |
| ✅ Memory-aware compiler                 | SRAM local에 최적화된 graph slicing |
| ✅ AI-Native PHY + AI 컨트롤 구조             | 6G 표준에 연계 가능, 논문/특허 병행         |

---

## 📌 요약

> 6G 시대는 단말 수준에서 **지능형 통신 + AI 연산 + 저지연 반응**을 요구합니다.
> 이를 위해선 "GPU급 성능"을 "NPU급 전력/면적"에 담아야 하며,
> **새로운 형태의 AI-Native SoC**가 필요합니다.

---

## 📚 관련 링크

* [[NVIDIA Jetson 공식 사이트](https://developer.nvidia.com/embedded-computing)](https://developer.nvidia.com/embedded-computing)
* [[TensorRT Documentation](https://docs.nvidia.com/deeplearning/tensorrt/)](https://docs.nvidia.com/deeplearning/tensorrt/)
* [[Google Edge TPU](https://coral.ai/)](https://coral.ai/)
* [[TVM Compiler](https://tvm.apache.org/)](https://tvm.apache.org/)
* [[LoRA: Low-Rank Adaptation of Large Language Models (paper)](https://arxiv.org/abs/2106.09685)](https://arxiv.org/abs/2106.09685)

-------------------------------
L


ChatGPT 4o
나의 말:
사업 아이디어 
NPU와 ofdm을 fpga에 접목시켜서 수익창출하는 법
ChatGPT의 말:
NPU(Neural Processing Unit)와 OFDM(Orthogonal Frequency Division Multiplexing)을 FPGA(Field-Programmable Gate Array)에 접목시켜 수익을 창출하는 사업 아이디어는 고성능 통신 및 인공지능 기술이 융합되는 영역에서 가능성이 큽니다. 다음은 이를 바탕으로 한 구체적인 사업화 전략입니다:

1. 타겟 시장 선정
a. 5G/6G 통신 장비 업체
OFDM은 5G에서 핵심적인 변조 기술.

NPU는 신호 최적화, 채널 예측, 오류 수정 등에 활용 가능.

FPGA는 유연성과 고속처리를 동시에 제공.

b. IoT 게이트웨이 및 엣지 컴퓨팅 장비
저전력 고성능 처리에 적합.

스마트시티, 자율주행, 공장 자동화 등 다양한 산업에 수요.

c. 군사/항공우주 통신 시스템
커스터마이징이 쉬운 FPGA 기반 AI + 통신 시스템 수요 존재.

2. 수익 창출 모델
a. IP Core 라이선싱
NPU와 OFDM이 통합된 FPGA용 IP 코어를 개발해 라이선싱.

Xilinx, Intel 등 FPGA 업체 또는 B2B 기업 대상 판매.

b. 통합 모듈 판매
FPGA 보드에 NPU + OFDM 통신 스택을 통합해 하드웨어 모듈 판매.

산업용 통신 장비, IoT 게이트웨이 업체 대상.

c. 커스터마이징 서비스
고객 요구에 맞게 FPGA 설계를 최적화해주는 컨설팅 및 개발 서비스.

초기 고수익 + 장기 유지보수 계약 유도 가능.

d. AI 기반 통신 솔루션
예: 실시간 OFDM 채널 상황에 따라 파라미터를 조정하는 AI 알고리즘 내장.

SaaS 형태로도 제공 가능 (FPGA 원격 업데이트 포함).

3. 기술 차별화 포인트
OFDM 신호처리에 특화된 NPU 구조 설계.

FPGA에서 동작 가능한 경량 AI 모델 개발.

초저지연 처리: AI 기반 채널 예측 및 보정.

FPGA 리소스 최적화 (DSP 블록, BRAM 활용 극대화).

4. MVP(최소기능제품) 예시
Zynq Ultrascale+ 기반 보드에서:

AI 기반 채널 예측 → OFDM 파라미터 자동 조정.

리얼타임 통신 성능 모니터링 및 최적화.

데모: 기존 OFDM 대비 적응적 전송률 향상.


UNFOLDING

1. Introduction
   - Edge AI 필요성 + OFDM의 실제성 + quantization 어려움

2. Related Work
   - Deep unfolding, QAT, OFDM equalizers, KAQ 소개

3. System Model
   - OFDM 기반 MIMO 시스템 수식 + 프레임 구조

4. Methodology
   - PGD-Net / ADMM-Net 구조 + KAQ 통합 방식
   - SNR 기반 adaptive quantization 설계

5. Simulation Setup
   - 서브캐리어 수, 채널 모델 (EPA, EVA), QAM 모드, FFT/IFFT 등

6. Results
   - BER vs SNR
   - 추론 속도 vs 정확도 비교 (FP32, FP16, INT8)
   - Ablation (MMD 유무, Step-size 업데이트 유무 등)

7. Conclusion
   - 실시간 OFDM 수신기의 양자화 가능한 학습형 설계 가능성 강조


3GPP Release 19 기준: 관련 기술 코드
TR 38.843: Study on AI/ML for NR air interface
→ AI-based waveform shaping, detection, and filtering 포함

TR 38.847: Study on RAN Intelligence for PHY
→ AI/ML-enhanced transmitter signal processing 명시



<html>
<body>
<!--StartFragment--><h2 data-start="136" data-end="150">🧠 요약 개념 먼저</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
용어 | 의미
-- | --
RF 지문 인증 (Radio Fingerprinting) | 송신기의 아날로그 하드웨어 특성을 디지털 신호에서 식별하여 기기를 인증하는 기술
Waveform Fingerprinting | 송신 신호의 모양(waveform) 자체에서 특징을 추출하여 송신자나 의도 여부를 판단하는 기술

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="1467" data-end="1470">
<h2 data-start="1472" data-end="1495">🧠 당신의 FIR 아이디어와의 연결</h2>
<h3 data-start="1497" data-end="1512">✅ 딱 맞는 포인트:</h3>
<blockquote data-start="1514" data-end="1599">
<p data-start="1516" data-end="1599">당신이 제안한 "<strong data-start="1525" data-end="1548">송신부 FIR 변형 + 수신부 제거</strong>" 구조는<br data-start="1553" data-end="1556">
<strong data-start="1558" data-end="1586">일종의 인위적인 RF 지문 생성기 + 복원기</strong>로 동작할 수 있습니다.</p>
</blockquote>
<ul data-start="1601" data-end="1704">
<li data-start="1601" data-end="1632">
<p data-start="1603" data-end="1632">FIR을 통해 <strong data-start="1611" data-end="1628">고유한 신호 패턴을 생성</strong>하고</p>
</li>
<li data-start="1633" data-end="1662">
<p data-start="1635" data-end="1662">수신부는 <strong data-start="1640" data-end="1658">그에 맞춰서만 복호화 가능</strong>하게 함</p>
</li>
<li data-start="1663" data-end="1704">
<p data-start="1665" data-end="1704">제3자가 이 FIR 구조를 모르면 CNN도 실패 → <strong data-start="1694" data-end="1704">보안성 확보</strong></p>
</li>
</ul>
<p data-start="1706" data-end="1754">이건 사실상 <strong data-start="1713" data-end="1743">waveform-based private key</strong>라고 볼 수 있어요.</p>
<hr data-start="1756" data-end="1759">
<h2 data-start="1761" data-end="1772">📌 결론 요약</h2>
<blockquote data-start="1774" data-end="1968">
<p data-start="1776" data-end="1968">RF 및 waveform fingerprinting은 <strong data-start="1806" data-end="1833">PHY-layer 인증과 보안의 핵심 기법</strong>이며,<br data-start="1836" data-end="1839">
당신의 FIR 설계 구조는 이를 <strong data-start="1859" data-end="1873">학습 기반으로 강화</strong>하는 데 매우 적합합니다.<br data-start="1887" data-end="1890">
특히 Deep Learning FIR은 <strong data-start="1914" data-end="1953">하드웨어에 의존하지 않고, 소프트웨어적으로도 유연하게 구현 가능</strong>하다는 큰 장점이 있습니다.</p></blockquote><!--EndFragment-->
</body>
</html>



 주요 내용 요약 (한 문장씩 설명)
AI/ML은 무선 통신 분야의 중요한 기술로 자리잡고 있다.

최근 3GPP (5G 표준화 기구)에서도 물리계층에서의 AI/ML 적용을 연구 항목으로 채택함.

즉, AI/ML이 단순히 응용 계층이 아니라 실제 전송 신호에도 들어오고 있음.

기존 연구는 송신 쪽을 바꾸는 ‘혁신적’ 접근을 취했지만, 우리는 수신기 쪽에 집중한다.

5G NR 시스템과 완전히 호환되는 신경망 기반 수신기를 제안함.

신경망 수신기는 다양한 새로운 기술의 기반이 될 수 있다.


![image](https://github.com/user-attachments/assets/94084229-2705-4ffc-a10b-11cd9db48308)

