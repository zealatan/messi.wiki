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
