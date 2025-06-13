# 🔍 주요 XAI 기법 요약 및 Neural FIR 필터 적용 관점에서의 해석

이 문서는 기존 XAI 기법의 핵심 개념을 정리하고, Neural FIR 필터에 적용할 때의 한계와 Messi 연구의 차별점을 명확히 설명합니다.

---

## 🧠 주요 XAI 기법 요약

| 알고리즘 | 핵심 개념 | 작동 방식 | Neural FIR에 적용 시 한계 |
|----------|-----------|-----------|-----------------------------|
| **Saliency Map** | 입력 변화에 대한 민감도 시각화 | 입력에 대한 gradient 계산 | Tap 위치에 대한 정확한 해석 어려움 |
| **Grad-CAM** | convolution feature의 중요도 시각화 | Conv layer의 gradient × activation map | Conv1D에서는 tap 분해력 낮고 시각화 불명확 |
| **LRP** (Layer-wise Relevance Propagation) | 출력 기여도를 레이어별로 역추적 | relevance score를 backward로 분배 | FIR 계수 단위 해석에는 부적합 |
| **SHAP** | Shapley value 기반 input 중요도 | 모든 입력 조합 영향 추정 | 연속값 기반 시계열 처리엔 매우 비효율적 |
| **Integrated Gradients** | baseline 대비 입력 변화량 누적 | 입력을 baseline부터 적분 | FIR과 같은 선형 필터 해석에는 과도하게 복잡함 |

---

## 📉 Neural FIR 관점에서의 XAI 한계

기존 XAI는 대부분 이미지, 텍스트, 분류(classification) 문제에 최적화되어 있어, 다음과 같은 한계를 가집니다:

| 요구 사항 | 기존 XAI 기법의 한계 |
|------------|------------------------|
| **Tap-level 해석** | 대부분 공간 패치/토큰에 초점 → FIR 필터의 tap에 대한 정확한 해석 불가능 |
| **시간 해상도 보장** | Conv1D 구조에서 gradient가 tap 간에 확산됨 → 정확한 시간 위치 분석 어려움 |
| **Kernel weight 해석** | 대부분 입력 중요도만 추적 → 필터 구조나 계수 자체 해석은 불가 |
| **선형 구조 대응** | 비선형 네트워크 전제 하에 동작 → FIR의 선형성 가정과 충돌 |

---

## 🧭 Messi의 XAI 목표와 기존 접근과의 차별점

기존 XAI는 다음 질문을 답하고자 합니다:
> “어떤 입력이 이 분류 결과를 유도했는가?”

Messi의 Neural FIR용 XAI는 다음을 질문합니다:
> **“어떤 tap이 필터 출력을 결정적으로 만들었는가?”**  
> **“왜 특정 조건(SNR, power)에서 필터가 오작동했는가?”**  
> **“어떤 계수를 줄이거나 양자화해도 되는가?”**

### 🎯 Messi 연구의 차별점 요약

| 측면 | 기존 XAI | Messi의 접근 |
|------|----------|---------------|
| 대상 | 이미지/텍스트 분류 | 실시간 통신용 FIR-style CNN |
| 해석 단위 | 입력 픽셀/토큰 | 필터 tap / conv weight |
| 목적 | 예측 해석 | 구조 해석 + 경량화 + 고장 진단 |
| 적용성 | 후처리 시각화 중심 | 학습 중 해석 가능 구조 설계 지향 |

---

## 🧱 결론

기존 XAI는 FIR-style neural filter의 내부 구조나 계수 동작을 해석하기에 적합하지 않습니다.  
Messi의 접근은 XAI를 단순한 시각화 도구가 아닌, 다음을 위한 **설계·진단·경량화 도구로 재정의**합니다:

- 🎯 **실시간 필터의 신뢰성 분석**
- 🔍 **계수의 의미 추론**
- ⚙️ **하드웨어 양자화 설계로의 연결**




# 📘 Neural FIR Filter: Operation and Robustness in Real-World Systems

## 🔍 Observation

> **"1D Convolution is mathematically equivalent to an FIR filter. However, when trained using deep learning and deployed on a real system (e.g., USRP), even slight variations in signal power level cause the neural filter to fail."**

This highlights a fundamental limitation in replacing traditional FIR filters with learned counterparts.

---

## 🧠 Problem Definition

| Aspect                  | Classical FIR Filter              | 1D Conv (Neural FIR)              |
|-------------------------|----------------------------------|-----------------------------------|
| Linearity               | ✅ Linear                        | ❌ Often nonlinear (ReLU, Tanh)   |
| Power sensitivity       | ✅ Robust to scaling              | ❌ Sensitive to power shifts       |
| Time-invariance         | ✅ Yes                           | ⚠️ Depends on training & structure |
| Explainability          | ✅ Fully interpretable            | ⚠️ Requires post-hoc tools         |
| Real-time robustness    | ✅ Proven in hardware             | ❌ Unstable in deployment          |

---

## 🧪 Root Causes of Power Sensitivity

1. **Input Power Drift**
   - Real-world power levels (e.g., from USRP) often deviate from training data.
   - Lack of normalization causes input magnitude to exceed learned activation ranges.

2. **Activation Nonlinearities**
   - Use of ReLU, Tanh, or SiLU breaks linearity.
   - Output becomes unpredictable under power scaling.

3. **Narrow Training Domain**
   - Neural models are rarely exposed to wide dynamic ranges during training.
   - Generalization to unseen power levels is weak.

---

## 🧱 Research Directions

### A. ✅ Power-Invariant Neural FIR Filter

- Add input-level normalization:
  ```python
  x_norm = x / sqrt(mean(x**2) + epsilon)
  y = Conv1D(x_norm)


# 🎯 Why FIR Filters are the Ideal Primitive for Explainable Neural Signal Processing

## 🧠 Research Motivation

In classical digital signal processing (DSP), **FIR (Finite Impulse Response) filters** are:

- Linearly time-invariant
- Finite in memory
- Fully explainable through tap coefficients
- Mathematically equivalent to 1D convolutions without bias/activation

---

## 🤖 Neural Network Interpretation

> ✅ **1D Convolution = FIR Filter**, under specific constraints:
>
> - No bias
> - No activation
> - Fixed kernel size = filter length
> - Causal (optional)

This makes 1D CNNs the **simplest neural network primitive** that can represent a classical DSP function.

---

## 🎯 Why Study FIR-as-CNN from XAI Perspective?

| 이유 | 설명 |
|------|------|
| ✅ 구조 단순성 | No hidden states, recursion, or deep stacking |
| ✅ 수학적 해석 가능 | Direct mapping to linear time-domain convolution |
| ✅ 시각화 용이 | Impulse response, frequency response, tap saliency |
| ✅ 물리적 의미 보존 | Filters can represent real-world effects (e.g., multipath, pulse shaping) |
| ✅ 통신 시스템 연동 용이 | Existing OFDM/PHY chains are based on FIR logic |

---

## 🔬 Research Goal

> **Establish the 1D CNN-as-FIR model as the base unit of explainable neural processing in communication systems.**

### Sub-goals:

- 📌 **Design constrained CNN architectures** that preserve FIR semantics  
- 📌 **Analyze robustness** under realistic variations (e.g., power level drift)  
- 📌 **Develop explainability tools** specific to CNN-FIR layers (impulse maps, frequency plots, tap attribution)  
- 📌 **Use FIR-CNN as a probe** to understand deeper models (e.g., CNN stacks, ResNets in time domain)

---

## 🧱 Advantages over Deeper Neural Layers

| Feature | Deep CNNs | FIR-style CNN |
|---------|-----------|----------------|
| Depth | Multi-layer | Single-layer |
| Interpretation | Difficult (entangled representations) | Simple (tap-wise) |
| Robustness | Poor under distribution shift | Analyze-able failure modes |
| Design control | Lower | High (manual coefficient control possible) |

---

## 📄 Potential Paper Titles

- **"FIR as the Fundamental Building Block for Interpretable Neural Receivers"**
- **"1D Convolutional Filters as Explainable Primitives in Deep Signal Processing"**
- **"Neural FIR Filters: The Interface Between Classic DSP and Trustworthy AI"**

---

## 🔜 Next Steps

- [ ] Build a PyTorch FIR-as-CNN wrapper with full frequency/impulse visualizer
- [ ] Conduct power variation robustness study on FIR vs CNN
- [ ] Propose scale-invariant constraint for CNN weights
- [ ] Design a minimal XAI evaluation suite for FIR-CNN modules

---

## 🧭 Long-term Vision

- Use FIR-CNNs as a **standard benchmark for XAI in time-domain neural networks**
- Incorporate FIR-CNNs into **neural receiver architectures** for transparent, trustworthy PHY-layer ML
- Propose standard **XAI diagnostic tools for neural signal processors**, beginning with FIR models


# 🎯 What We Aim to Achieve via Explainable AI (XAI) for Neural FIR Filters

The use of **1D Convolution as FIR filters** in neural receiver design introduces challenges not present in classical signal processing. Therefore, **XAI is not optional — it is essential** to:

---

## 🧠 1. Interpretability for System-Level Understanding

### ✅ Key Questions to Answer:
- **Why does the neural FIR filter fail** under small variations in input signal power?
- **Which parts of the learned filter contribute most** to performance under specific SNR or distortion?
- How does the filter **respond to temporal channel variation** or noise bursts?

### 🔍 Expected XAI Insights:
- Tap-level contribution analysis (temporal saliency)
- Sensitivity to input magnitude scaling
- Instability in weight usage or reliance on specific taps
- Nonlinearity effects in the learned filtering path (e.g., activations, batch norm)

---

## 🔧 2. Insight for Design Correction

XAI should not only **explain the failure**, but guide **how to fix it**:

| Observation via XAI | Design Implication |
|---------------------|--------------------|
| Filter sensitive to input scale | Add input normalization or scale-invariant structure |
| Only few taps are used | Sparsify filter / prune unused weights |
| Frequency response is distorted | Add spectral regularization during training |
| High variance in tap usage | Add temporal dropout or constrain kernel |

---

## 💡 3. Connection to Quantization & Model Compression

Neural FIR filters are ideal candidates for **quantization-aware explainability**, because:

- They are linear, localized, and statically structured
- Tap significance can be directly linked to bitwidth assignment
- Redundant taps can be pruned or quantized aggressively

### XAI for Efficient Implementation:

| XAI Output | Hardware Impact |
|------------|-----------------|
| Tap importance ranking | Use 4-bit for important taps, 2-bit for weak ones |
| Dynamic range analysis | Optimize fixed-point scale factors |
| Activation map sparsity | Apply channel pruning or shift to lookup-table based convolution |
| Frequency domain relevance | Retain only energy-dominant bands (band-limited CNN) |

---

## 🚀 Strategic Outcomes of XAI-Driven FIR Filter Design

1. **Better model reliability** across real-world variation (e.g., power level, SNR drift)
2. **Explainable optimization decisions** for performance tuning
3. **Quantization-friendly model structure** without brute-force search
4. **Hardware-aware design space reduction**: fewer taps, lower precision, less power
5. **Standard XAI benchmarking unit** for time-domain neural networks

---

## 🔜 Future Work Ideas

- [ ] XAI heatmaps for time-domain tap contribution under SNR sweep
- [ ] Quantization-aware training guided by tap importance
- [ ] Visualization of learned frequency response vs. channel conditions
- [ ] FIRConv module exportable to Verilog for real deployment

---

## 📌 Summary

> **Explainability is not just about interpretability — it is about actionable insight.**  
> For neural FIR filters, XAI enables us to:  
> - Understand failure →  
> - Design robust models →  
> - Compress efficiently →  
> - Deploy on edge hardware (e.g., RFSoC, X410)


