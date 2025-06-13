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


