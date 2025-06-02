# 📡 THz/mmWave용 DNN 기반 Synchronizer 개발

## 🎯 프로젝트 개요
- 고속 THz/mmWave 통신 환경에서 기존 correlator 기반 타이밍 검출기의 한계 극복
- AI 기반 로버스트 타이밍 동기화 방식 설계 및 구현

## 🧠 모델 설계
- 입력: Complex preamble (I/Q) 또는 magnitude
- 출력: preamble 위치 (offset), classification or regression
- 구조: 1D CNN + Positional Encoding + Dense Head

## ⚙️ 시스템 통합
- GNU Radio: TorchScript 기반 inference block 구현
- FPGA: PyTorch 모델을 HLS/Verilog로 최적화하여 RFSoC에 탑재
- 비교 대상: Schmidl-Cox, Energy detection 등

## ✅ 기대 성과
- THz 통신 채널에서의 robust timing recovery
- 실시간 시스템 기반 데모 (ZCU102 + GNU Radio 시연 영상)


https://wirelesspi.com/timing-synchronization-in-ofdm-systems/


![image](https://github.com/user-attachments/assets/1722fb08-fe2f-4abf-b277-60c40716e31d)
![image](https://github.com/user-attachments/assets/2f4c151c-d665-43b6-98c4-8620fb6cca64)
![image](https://github.com/user-attachments/assets/ae8a5f07-1741-4cb2-b63d-ec6eae7ab568)
![image](https://github.com/user-attachments/assets/4c2b7650-6820-48f0-9006-c4096ab18657)
![image](https://github.com/user-attachments/assets/3224707a-5d5d-46b0-945a-cc5b03227d42)
![image](https://github.com/user-attachments/assets/bc448b41-6832-4b52-bb0f-74db9c816587)
![image](https://github.com/user-attachments/assets/31383b3b-c6c3-44ed-b6bc-317ac09344db)
![image](https://github.com/user-attachments/assets/5c7e0729-f527-4d22-b3a0-b5ebe99ddd79)


***
 Lightweight 1-D CNN-based Timing  Synchronization for OFDM Systems  with CIR Uncertainty
* Context: OFDM (Orthogonal Frequency Division Multiplexing) is widely used in modern communication systems like IEEE 802.11a/n, IoT, and 5G due to its high spectral efficiency and robustness against frequency-selective fading. However, one of its critical challenges is timing synchronization (TS), which is essential for accurate channel estimation and symbol detection.

* Problems with Traditional Methods:
  * Classic TS methods (e.g., auto-correlation, cross-correlation) struggle in environments with nonlinear effects like multipath interference, reducing their accuracy.
  * ELM-based (Extreme Learning Machine) TS methods improved performance under nonlinear conditions but have key limitations:
Limited learning capacity due to shallow network structure.
High processing delay and complexity due to required signal preprocessing.
Vulnerability to channel impulse response (CIR) uncertainty, since the first arriving signal path isn’t always the strongest.

* Motivation:
Compressed Sensing (CS)-based methods tried to address CIR uncertainty but are too computationally intensive.
  * There's a need for a method that offers:
High accuracy under CIR uncertainty,
Low complexity and processing time,
Better learning capabilities than ELM or classic methods.

* Proposed Solution:
A lightweight 1-D CNN-based timing synchronization method is introduced.
Transforms TS into a deep learning classification problem.
Incorporates a relaxed restriction on propagation delay to improve generalization under CIR uncertainty.
Optimized for both accuracy and efficiency.

* Main Contributions:
Novel CNN-based TS method for better feature extraction and accuracy.
Lightweight network design to reduce complexity and delay.
Improved training strategy using relaxed propagation delay to enhance robustness to CIR variations.

![image](https://github.com/user-attachments/assets/9520aeb6-80ed-465b-803a-29159775a75d)
![image](https://github.com/user-attachments/assets/908d66a5-01c7-4b2a-9609-501156dd4cd1)
![image](https://github.com/user-attachments/assets/74c68e8e-0198-4450-acd3-9398267b780f)

***
![image](https://github.com/user-attachments/assets/4c6902ab-6e15-4c54-9fd6-2da2009e3cd9)
![image](https://github.com/user-attachments/assets/1517e80c-e802-4b84-b9f1-9e80739a0d20)
***
![image](https://github.com/user-attachments/assets/fa4c1070-a6d0-4447-96b8-9ba2059d59a7)
![image](https://github.com/user-attachments/assets/87cdc4e3-4c76-411c-aaf0-3c751487fb5d)

***
![image](https://github.com/user-attachments/assets/bf3d3ec9-6fa7-4239-acd2-32f1bb7baf0b)
![image](https://github.com/user-attachments/assets/718ee6da-b086-4bce-aa05-464d63c4fbe5)
![image](https://github.com/user-attachments/assets/5fdc7c86-8140-4e59-979d-c800cdd49f3b)
![image](https://github.com/user-attachments/assets/b27cfd49-6900-4332-8bfb-192c4ec6d279)


***
![image](https://github.com/user-attachments/assets/0697c6dc-199f-44a1-b973-517221e1a83e)

![image](https://github.com/user-attachments/assets/83610e34-54d7-4efa-b308-3001c163f4fc)
![image](https://github.com/user-attachments/assets/8bfff9f6-17c1-4225-a625-5a6bfe5ca741)
![image](https://github.com/user-attachments/assets/b5310223-8bc5-4605-afce-ce2bc6eb6f9c)
![image](https://github.com/user-attachments/assets/e4324540-f7b9-44af-ada5-b4bb24c1decd)

***
![image](https://github.com/user-attachments/assets/1ca20d64-7c60-49bb-bf1c-4a74a07439b4)
![image](https://github.com/user-attachments/assets/7c335175-bf10-4943-b9e5-1cf1f39a3427)
![image](https://github.com/user-attachments/assets/93416c52-9ac0-4546-8612-c50890c55498)
