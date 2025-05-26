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
