# 📡 Lightweight 1-D CNN 기반 OFDM 동기화 논문 리뷰 정리

## 📝 논문 정보

- **제목**: Lightweight 1-D CNN-based Timing Synchronization for OFDM Systems with CIR Uncertainty
- **저자**: Chaojin Qing, Shuhai Tang, Xi Cai, Jiafan Wang
- **arXiv 링크**: [arXiv:2209.06451](https://arxiv.org/abs/2209.06451)
- **코드 저장소**: https://github.com/qingchj851/CNNTS

---

## 🧠 핵심 아이디어 요약

1. OFDM 동기화를 **classification 문제**로 재정의
2. CNN이 TO (timing offset)를 예측
3. 기존 auto/cross correlation + ELM 방식의 한계를 극복
4. **Relaxed delay** 개념 도입으로 CIR 불확실성에 대한 generalization 강화
5. Lightweight 구조로 계산량/지연 시간 최소화

---

## 📊 시뮬레이션 설정 요약

### ✅ 공통 파라미터

| 항목             | 값                          |
|------------------|------------------------------|
| FFT 크기 `N`     | 128                          |
| CP 길이 `L_c`    | 32 (`= N/4`)                 |
| OFDM 심볼 길이 `N_u` | 160 (`= N + L_c`)            |
| 입력 길이 `M`    | 288 (`= N + N_u`)            |
| 채널 tap 수 `P`  | 23                           |
| 최대 multipath delay `τ_P` | 22 (`= P - 1`, Ref [19])   |
| Relaxed delay `τ_relax` | 27 (`= τ_P + Δτ`, Δτ = 5) |

---

## 🏗️ 학습용 채널 모델 설정

### 🔸 PDP 유형
- **Exponential decay**
- PDP decay 계수 `η`는 uniform 분포에서 샘플링:
  \[
  η \sim \mathcal{U}(0.01, 0.5)
  \]

### 🔸 채널 impulse response 예시
\[
h(t) = \sum_{p=0}^{P-1} h_p \cdot \delta(t - τ_p), \quad τ_p \in \{0, 1, ..., P-1\}
\]

### 🔸 Relaxed delay 목적
- **TO 위치의 다양성**을 학습 데이터에 포함
- CNN이 다양한 multipath 상황에 대응할 수 있도록 학습

---

## 🧪 테스트용 채널 모델

### 🔸 사용 모델
- **TDL-A**, **TDL-B**, **TDL-C** (3GPP TR 38.901 기준)
- **Exponential PDP (unseen decay profile)**

### 🔸 목적
- CNN이 학습한 범위를 넘어서는 새로운 채널 환경에 대해 **generalization 성능** 확인

---

## 📉 오류 확률 (Error Probability) 정의

### 📌 TO 예측 결과:
\[
\hat{τ}_i = \arg \max_j p_i[j]
\]

### 📌 에러 여부 함수:
\[
θ(\hat{τ}_i, τ̃_i) =
\begin{cases}
0, & 0 \leq τ̃_i - \hat{τ}_i \leq L_c - τ_{\text{relax}} \\
1, & \text{otherwise}
\end{cases}
\]

→ 즉, 예측값이 정답에서 ±5 샘플 이내이면 **정상**, 벗어나면 **오류**

### 📌 전체 평균 오류 확률:
\[
R_{\text{err}} = \frac{1}{N_t} \sum_{i=1}^{N_t} θ(\hat{τ}_i, τ̃_i)
\]

---

## 📚 Reference [19]의 의미

- **논문**: Z. Xiao et al., *GLRT approach for robust burst packet acquisition in wireless communications*, IEEE TWC, 2013.
- **핵심 사용 내용**:
  - Tapped Delay Line (TDL) 채널에서 tap 수가 `P`개일 때,
  - 최대 delay는 **`τ_P = P - 1`** 으로 설정
- 본 논문에서는 이를 근거로 `τ_P = 22`로 사용

---

## 📌 정리 요약

| 항목 | 내용 |
|------|------|
| 학습 채널 모델 | Exponential PDP, 다양한 η |
| 테스트 채널 모델 | TDL-A/B/C, Exponential (Unseen) |
| TO 오차 정의 | 예측과 실제 TO 차이가 5 샘플 이내 → 성공 |
| Error metric | Hard decision 기반 `θ()` → 평균으로 계산 |

---

## 🧠 추가 확장 가능성

- PDP 기반 soft-label 설계
- Beam misalignment 시 adaptive σ 조절
- Soft trigger confidence 출력으로 확장
- GNU Radio + PyTorch 연동 시 실시간 TO 분석 가능





# Adaptive Soft Labeling for CNN Synchronizer in Beam Misaligned mmWave Channels

## 🌪️ Motivation: Why Adaptive Labeling in mmWave?

Beam misalignment in mmWave weakens the line-of-sight (LoS) path and increases the dominance of non-line-of-sight (NLoS) reflections. This leads to:

- **Irregular multipath delay profiles**
- **Expanded and time-varying delay spread**
- **Increased timing uncertainty**

---

## 🧠 Adaptive Soft Labeling: Concept

Instead of fixed one-hot or Gaussian labels, we use **per-frame adaptive soft labels** derived from the instantaneous Power Delay Profile (PDP):

| Step | Description |
|------|-------------|
| 1. Estimate PDP | From autocorrelation of received waveform |
| 2. Compute center & spread | Delay centroid and variance from PDP |
| 3. Generate label | Gaussian with `center=peak`, `sigma=spread` |

This reflects uncertainty and allows the CNN to learn robust timing features.

---

## ✅ Benefits in mmWave Environment

| Problem Situation | Adaptive Labeling Effect |
|-------------------|--------------------------|
| Weak or no LoS due to misalignment | Considers NLoS peaks probabilistically |
| Broad multipath delay | Labels distributed over delay range |
| Unreliable peak location | Label doesn't collapse to a single point |
| Noise/distortion | Smooth loss landscape → better generalization |

---

## 🔧 Pseudocode

```python
def estimate_pdp(signal, delay_range=64):
    autocorr = signal * np.conj(np.roll(signal, delay_range))
    power = np.abs(autocorr)
    return power / np.sum(power)

def soft_label_from_pdp(pdp, threshold=0.1):
    center = np.argmax(pdp)
    spread = np.sum((np.arange(len(pdp)) - center)**2 * pdp)
    sigma = np.sqrt(spread)
    return gaussian_soft_label(center, sigma, len(pdp))
```

---

## 📄 Suggested Use in Research

For your second paper on CNN-based OFDM synchronizer in beam-misaligned mmWave:

> **Section Title:** Adaptive Soft Labeling Guided by Instantaneous PDP under Beam Misalignment

This explicitly differentiates your method from static label-based CNNs in prior work.


# CNN Synchronizer: PDP 기반 Soft Label 설계 및 적용 전략

## 🔍 PDP는 왜 등장했는가?

논문에서는 **multipath 채널 환경에서의 타이밍 정렬의 불확실성**을 고려하기 위해, PDP (Power Delay Profile)를 도입했다.

> “The uncertain range of CIR is estimated from the PDP… This is used to define the search range of the timing offset.”

## ✅ PDP의 활용 목적

| 목적 | 설명 |
|------|------|
| Multipath delay 범위 추정 | PDP를 통해 주요 path들이 어느 delay 구간에 분포하는지 확인 |
| 타이밍 ground truth 불확실성 고려 | 가장 강한 path가 항상 첫 번째는 아님 → 정확한 정답 정의 어려움 |
| Label 범위 설정 | PDP로부터 얻은 delay spread를 기반으로 soft label 또는 relaxed labeling 범위 설정 |
| CNN 학습 안정화 | 지나치게 sharp한 label은 overfitting 유발 → PDP 기반 soft label은 학습 안정화에 기여 |

---

## 🧠 PDP와 Soft Label

- PDP 분석 → 주요 path delay 범위: 예) 10~25
- → CNN label: `one-hot(17)` 대신 `soft-label(center=17, std=3)`
- → Cross-Entropy 기반 학습에서 유리

---

## 📌 PDP는 실시간인가, 사전 정의인가?

| 항목 | 논문에서의 처리 |
|------|------------------|
| 실시간 분석 | ❌ 사용 안 함 |
| 사전 정의 | ✅ 채널 모델 또는 실험 기반으로 delay 범위 정의 |
| 이유 | 실시간 PDP 추정은 noisy하고 계산량 높음 |
| 결과 | 학습용 데이터셋에서 static한 soft-label 범위 사용 |

---

## 💡 향후 확장 가능성: Adaptive PDP Labeling

GNU Radio 기반 실시간 시스템에서는 **adaptive soft label 설계**도 가능하다.

- 실시간 PDP 추정 → delay spread 계산
- delay spread 넓음 → label std ↑
- delay spread 좁음 → label std ↓
- → CNN이 상황에 따라 "uncertainty-aware"하게 학습 가능

---

## 📝 요약

- 논문은 PDP를 **soft labeling의 기준**으로 사용
- 실시간 PDP 기반 adaptive 학습은 아직 미적용
- GNU Radio + CNN 시스템에서는 **확장 가능한 연구 아이디어**




논문 계획
1. 리터리처 리뷰
2. 채널환경
-AWGN
-Multipath and doppler effect
-Beam misalignment mmwave channel
3. 알고리즘(학습 ground truth for cnn training)
- one hot decoding
- soft label
- schmidle cox/ zadoff chu seqence peak it self
- denoise filter added 
4. 시뮬레이션 결과
- timing offset error
- BER vs SNR 

# CNN Synchronizer: MSE vs. Cross-Entropy Loss

## 1. CNN Synchronizer에서 "Waveform 복원"이란?

### ✅ 개념
- CNN의 출력이 **autocorrelation waveform** (즉, Schmidl-Cox 방식의 metric)을 따라가도록 학습
- 예: 
  - Re: \( \Re[r[n] \cdot r^*[n-N/2]] \)
  - Im: \( \Im[r[n] \cdot r^*[n-N/2]] \)
  - Metric: \( \frac{|\text{autocorr}|^2}{\text{power}^2} \)

### 🎯 학습 목표
- CNN이 **correlation-based metric의 모양을 그대로 흉내 내도록 학습**

### 🧨 문제점
- waveform 자체는 SNR, multipath, CFO 등 환경에 따라 **모양이 심하게 변형됨**
- 정확한 타이밍 위치에 peak이 있는 보장이 없음
- 위치가 1~2샘플만 흔들려도 **MSE loss는 큰 penalty 발생**
- ⇒ **Loss landscape가 sharp**, gradient가 폭주하거나 매우 불안정하게 변함

### 📌 예시
- 입력: noisy OFDM signal \( r[n] \)
- Ground truth: autocorrelation waveform

| Sample Index | Ground Truth Metric | CNN Output (MSE Loss) |
|--------------|---------------------|------------------------|
| 100 | 1.0 (peak) | 0.95 |
| 101 | 0.2 | 0.5 |
| → Loss 증가 | → (0.2 - 0.5)² = 0.09 |

---

## 2. CNN Synchronizer에서 "타이밍 위치를 분류"란?

### ✅ 개념
- CNN의 출력이 **time axis에 대한 softmax 확률 분포**
- 모델은 "가장 적절한 타이밍 위치"를 **클래스처럼 예측**

### 🎯 학습 목표
- CNN이 \( r[n] \)을 보고 "**타이밍 peak은 index 103입니다**"라고 분류하도록 학습

### 🧠 Label은 어떻게 구성?
- GT가 peak index라면, 그 위치에 `1`, 나머지 `0`
```python
target = torch.zeros(N)
target[peak_index] = 1.0  # One-hot
```
- 또는 soft label: 주변도 약간 높게 주는 형태

### ✅ 장점
- 위치가 살짝 밀려도 cross-entropy loss는 큰 벌을 주지 않음
- **Loss landscape가 smooth하고 stable**
- 특히 multipath 채널에서 **더 robust**

### 📌 예시
- True peak index = 100
- CNN 출력 (softmax): `[... 0.01, 0.1, 0.82, 0.06, 0.01, ...]`  
  (Index 98~102)

⇒ 예측이 peak 주변에 몰려있기 때문에 **Cross-Entropy Loss는 낮음**

---

## 🔍 비교 요약표

| 항목 | Waveform 복원 (MSE) | 위치 분류 (Cross-Entropy) |
|------|---------------------|-----------------------------|
| 출력 | Re/Im, Metric waveform | Time-domain softmax |
| Ground Truth | autocorr waveform | one-hot / soft label |
| Loss 함수 | MSE | Cross Entropy |
| 민감도 | 위치 shift에 매우 민감 | 주변 위치는 penalty 작음 |
| 학습 안정성 | 불안정할 수 있음 | 안정적이고 수렴 빠름 |
| Low SNR 성능 | 매우 취약 | 상대적으로 강인 |
| Multipath 환경 | waveform 왜곡 → 문제 | peak 위치만 찾으면 OK |

---

## 🎓 결론

✔ MSE는 "모양 복원"에 좋지만, **타이밍 정밀도 확보에는 약함**  
✔ Cross-Entropy는 "정확한 위치 예측"에 최적화되어 **sync 문제에 더 적합**

CNN synchronizer가 진짜 하고 싶은 일은:
> **"지금이 sync 타이밍이다!"** 라고 짚어주는 것이지  
> **"correlation waveform의 형태를 복원"**하는 건 아닙니다.

따라서 다음 단계에서 Cross-Entropy 기반 classification 모델로 전환하면  
성능, 안정성, 해석 가능성 모두 향상될 수 있습니다.



# 🔍 Analytical Comparison: Beam Misalignment vs. Low SNR in Synchronization

This section provides mathematical modeling to understand how **beam misalignment** and **low SNR** affect the synchronization behavior of OFDM systems differently.

---

## 4.1 Array Gain Loss from Beam Misalignment

Consider a ULA with N antennas and steering vector:

    a(θ) = (1/sqrt(N)) * [1, e^{jπsin(θ)}, ..., e^{jπ(N-1)sin(θ)}]^T

Effective array gain under beam misalignment Δθ:

    G(Δθ) = |a^H(θ) * a(θ + Δθ)|^2

Approximate as squared sinc:

    G(Δθ) ≈ | sin(NπΔψ/2) / (N sin(πΔψ/2)) |^2
    where Δψ = sin(θ + Δθ) - sin(θ)

---

## 4.2 CIR Deformation due to Misalignment

mmWave CIR model:

    h[n] = Σ_{l=1}^{L} α_l * g(Δθ_l) * δ(n - τ_l)

Beam misalignment reduces main tap energy and flattens CIR.

---

## 4.3 Auto-Correlation Metric Under Misalignment

Schmidl-Cox timing metric:

    P[d] = Σ r[n+d] * r*[n + d + N/2]

Received signal under misalignment:

    r[n] = s[n] * g(Δθ) + w[n]

Then:

    P[d] ≈ g(Δθ)^2 * Σ|s[n]|^2 + (destructive cross-terms)

→ Peak flattens or disappears due to phase mismatch.

---

## 4.4 Cross-Correlation (Zadoff-Chu) Behavior

With ZC preamble z[n]:

    R[d] = Σ r[n + d] * z*[n]

Beam misalignment causes phase mismatch → spread peak

    Var(R[d]) ∝ Σ Var(r[n + d])

→ Correlation peak becomes broader and less reliable.

---

## 4.5 SNR Degradation vs. Beam Misalignment

- Low SNR case:

      r[n] = s[n] + w[n],  where w[n] ∼ CN(0, σ^2)

- Beam misalignment case:

      r[n] = g(Δθ) * s[n] + w[n]

Effective SNR:

      SNR_eff = G(Δθ) × SNR

Key distinction:

- Low SNR: Peak shape is intact but noisy
- Misalignment: Peak structure is distorted

---

## ✅ Summary of Differences

| Factor             | Low SNR                | Beam Misalignment                  |
|--------------------|------------------------|------------------------------------|
| CIR shape          | Preserved + noise      | Flattened, tap-spread              |
| Auto-corr peak     | Noisy but centered     | Flattened, may shift or vanish     |
| Cross-corr peak    | Sharp, reduced amp     | Spread, reduced amplitude          |
| Peak jitter        | Gaussian               | Biased or multi-modal              |
| Sync failure cause | Noise dominates        | Structural mismatch (non-coherent) |


---

These equations and models form the mathematical backbone of why beam misalignment affects synchronization more destructively than low SNR, despite similar effective SNR reduction.




# 📘 CNN-Based Synchronization under Beam Misalignment

This document outlines the shift in training objectives and architectural strategies for CNN-based synchronizers when transitioning from **low-SNR** scenarios to **beam misalignment** environments, specifically in mmWave/THz systems.

---

## 📌 Overview

| Scenario         | Goal of CNN                    | Target Signal Issue                  | What CNN Learns                     |
|------------------|--------------------------------|--------------------------------------|-------------------------------------|
| **Low SNR**       | Denoise + Peak Sharpening      | Preamble is buried in noise          | Clean peak shape                    |
| **Beam Misalignment** | Spatial Correction + Robust Peak Detection | Preamble is directionally distorted | Correct sync offset despite peak deformation |

---

## 🎯 1. Problem in Conventional CNN (Low SNR Trained)

- Assumes **preamble shape is fixed** (e.g., Schmidl-Cox peak).
- Trained to **denoise the correlation output**.
- Fails when correlation peak is structurally deformed (as in misalignment).

> ❌ CNN trained on low-SNR cannot generalize to misaligned beams because the peak is not merely noisy — it's wrong.

---

## 🧠 2. Why Beam Misalignment is Different

| Aspect         | Low SNR              | Beam Misalignment             |
|----------------|----------------------|-------------------------------|
| SNR loss cause | High noise floor     | Reduced signal projection     |
| Signal shape   | Preserved            | Spatially distorted           |
| Peak visibility| Noisy but recoverable| Shifted, flattened, or split  |
| CNN strategy   | Denoising            | Spatial interpretation        |

---

## 🔁 3. Updated Training Strategy for Misalignment

### ✅ A. Change of Target
- From: correlation waveform
- To: **sync offset index**
  - One-hot classification (`CrossEntropy`)
  - Soft-argmax regression (`MSE`)

```python
target = np.zeros(signal_len)
target[sync_index] = 1.0



# 📡 Baseline Synchronization Schemes for mmWave OFDM Systems

This page documents the baseline synchronization methods used for comparison with the proposed learning-based synchronizer under mmWave channels, especially with beam misalignment and low-SNR challenges.

---

## ⚙️ Common System Configuration

| Parameter           | Value                          |
|--------------------|---------------------------------|
| Modulation         | OFDM (QPSK)                     |
| FFT Size           | 64                              |
| Cyclic Prefix      | 16 samples                      |
| Channel Model      | Frequency-selective, 3~5 paths, beam misalignment up to 20° |
| SNR Range          | 0 to 20 dB                      |
| Evaluation Metrics | Timing Offset MSE, Miss Detection Rate, Detection Latency |

---

## 🧱 Baseline Schemes

### 🔹 B1. Schmidl-Cox (SC)

**Reference**: Schmidl & Cox, *IEEE Trans. Commun.*, 1997

- **Input**: Raw baseband samples (complex)
- **Preamble**: Two identical halves (PN or BPSK)
- **Correlation**:
  ```math
  P[d] = \sum_{n=0}^{N/2-1} r[n] \cdot r^*[n + d]


# 📡 Neural Correlator Synchronization Wiki

## 🧭 목적

이 문서는 OFDM 시스템의 타이밍 동기화 구조 중 Schmidl-Cox 방식(SC)을 기반으로,
이를 신경망(CNN, ELM) 기반으로 대체하거나 확장하는 방법을 설명한다.
특히, FIR 필터와 Neural Denoising 구조의 관계를 중점적으로 분석한다.

---

## 1. 🧠 전통적 Schmidl-Cox (SC) 동기화 구조

### 1.1 구성 요소

1. **Auto-correlation**:
   $$
   P[d] = \left| \sum_{n=0}^{N/2 - 1} r[n + d] \cdot r^*[n + d + N/2] \right|^2
   $$

2. **Energy Normalization**:
   $$
   R[d] = \sum_{n=0}^{N/2 - 1} |r[n + d + N/2]|^2
   $$

3. **Timing Metric**:
   $$
   M[d] = \frac{P[d]}{(R[d])^2}
   $$

4. **Offset Estimation**:
   $$
   \hat{\tau} = \arg\max_d M[d]
   $$

---

## 2. 🔧 FIR Filter 후처리

### 목적
- $P[d]$는 노이즈에 민감하여 peak 검출이 불안정
- FIR 필터로 smoothing 처리하여 안정성 확보

### FIR 예시
- Moving Average Filter:
  $$
  \tilde{M}[d] = M[d] * h_{\text{FIR}}, \quad h = \frac{1}{N}[1, 1, \dots, 1]
  $$

---

## 3. 🤖 ELM-Based Synchronizer (WCL 2020)

### 구조

1. Cross-correlation metric 계산:
   $$
   \Gamma_t = \left| \mathbf{s}^H \cdot \mathbf{y}_{t:t+N_s-1} \right|^2
   $$

2. Metric 벡터:
   $$
   g = [\Gamma_0, \Gamma_1, \dots, \Gamma_{M-N_s-1}]^T
   $$

3. 정규화:
   $$
   \bar{g} = \frac{g}{\|g\|_2}
   $$

4. ELM 네트워크:
   - 입력: $\bar{g}$
   - 은닉층: $\sigma(W \bar{g} + b)$
   - 출력 weight: $\Upsilon = T H^\dagger$
   - 출력: $\hat{\tau} = \arg\max |\Upsilon \cdot \sigma(W \bar{g} + b)|$

---

## 4. 🧠 CNN-Based Synchronizer

### 구조

- Input: raw I/Q time-domain signal
- Conv1D layers: correlation-like feature 추출
- Deep layers: FIR-like smoothing
- Output: sync metric 또는 $\hat{\tau}$ 직접 추정

### 구조 대응

| SC 구성 | CNN 대응 |
|--------|----------|
| Auto-corr | Conv1D kernel |
| FIR filter | Conv + ReLU + Norm |
| Timing metric | CNN output |
| argmax | classifier or post-process |

---

## 5. 🧽 Neural Denoising Filter

### 제안 구조

> FIR filter를 고정 계수가 아닌 CNN으로 대체하여 denoise + peak enhancement 수행

```text
Input: SC metric g(t)
→ [Conv1D(kernel=5), ReLU, Norm]
→ [Conv1D(kernel=5), ReLU]
→ Output: denoised metric

<html>
<body>
<!--StartFragment--><html><head></head><body>
항목 | SC + FIR | ELM | CNN | CNN Denoiser
-- | -- | -- | -- | --
입력 | Raw IQ → Auto-corr | Precomputed corr | Raw I/Q | SC metric
필터 | Fixed FIR | 1-layer learned | Fully learned | Selective denoising
일반화 | 낮음 | 보통 | 높음 | 높음
학습 | 불필요 | 빠름 | 깊음 | 얕거나 깊음
적용성 | 높음 | 높음 | 중간 | 높음

</body></html><!--EndFragment-->
</body>
</html>

--------------------------------------------------------------------------------------------
논문 유형 | 제목 예시 | 설명
-- | -- | --
XAI-focused | “Explainable Synchronization: Interpreting Neural Timing Estimators for mmWave OFDM” | CNN 타이밍 추정기 해석
Hybrid | “CNN-based Synchronizer with Interpretable FIR Decomposition” | FIR/CNN hybrid 구조 분석
System-level | “Real-time Deployment of Explainable Neural Synchronizer on RFSoC” | 실제 시스템에서 해석 가능한 Sync 구조 구현


--------------------------------------------------------------------
4.2 모델 구조
CNN은 다음과 같은 mapping을 학습합니다:

𝑓
𝜃
:
𝑅
2
×
𝑁
→
𝑅
f 
θ
​
 :R 
2×N
 →R
$\boldsymbol{\theta}$: CNN의 학습 파라미터

4.3 슬라이딩 윈도우 적용
입력 스트림을 $N$ 길이로 슬라이딩하면서 각 위치 $d$에서의 출력을 계산합니다:

𝑑
^
=
arg
⁡
max
⁡
𝑑
𝑓
𝜃
(
𝑥
𝑑
)
d
^
 =arg 
d
max
​
 f 
θ
​
 (x 
d
​
 )
4.4 손실 함수 정의
✅ MSE (timing offset regression):
𝐿
timing
=
(
𝑓
𝜃
(
𝑥
)
−
𝑑
true
)
2
L 
timing
​
 =(f 
θ
​
 (x)−d 
true
​
 ) 
2
 
✅ Metric 모사 (correlation 기반):
𝐿
metric
=
(
𝑓
𝜃
(
𝑥
)
−
𝑀
ref
[
𝑑
]
)
2
L 
metric
​
 =(f 
θ
​
 (x)−M 
ref
​
 [d]) 
2
 
✅ Classification (softmax over positions):
𝐿
cls
=
−
∑
𝑑
𝑦
[
𝑑
]
⋅
log
⁡
(
softmax
(
𝑓
𝜃
(
𝑥
𝑑
)
)
)
L 
cls
​
 =− 
d
∑
​
 y[d]⋅log(softmax(f 
θ
​
 (x 
d
​
 )))
$y[d]$: GT 위치에만 1인 one-hot 벡터


## 4. 🧠 CNN 기반 Synchronizer

### 4.1 입력 구성

CNN 입력은 복소 신호의 실수/허수 성분으로 구성된 2채널 벡터입니다:

```math
\mathbf{x} = \begin{bmatrix} \Re\{r[n]\} \\ \Im\{r[n]\} \end{bmatrix} \in \mathbb{R}^{2 \times N}




실험 | 목적
-- | --
* SNR sweep (20 → -5 dB) | CNN timing offset error 곡선 생성
* CNN confidence vector 저장 | softmax peak 분석 가능
* beam misalignment sweep | timing error vs angle 곡선
* plateau detector threshold 변화 | false detection 탐지 가능성 확인


<hr>
<h2>🔟 Low SNR 환경에서의 Timing Synchronization의 의미</h2>
<h3>🎯 핵심 질문</h3>
<blockquote>
<p><strong>“SNR 5 dB 이하에서 동기화(timing sync)를 정밀하게 맞추는 것이 의미가 있을까?”</strong></p>
</blockquote>
<hr>
<h2>1. 📉 SNR 5 dB 이하에서의 채널 추정 한계</h2>

요소 | 영향
-- | --
파일럿 SNR 저하 | 추정 오차 (MSE) 증가 → 채널 추정이 신뢰 불가
Noise contamination | 파일럿이 아닌 subcarrier들이 더 강해보이는 왜곡 발생
Timing offset 존재 시 | FFT 오정렬 → inter-carrier interference (ICI) 유발 → 추정값 왜곡
CE → EQ → Decoding 실패 연속 | 하위 레이어까지 도미노처럼 성능 저하 발생


<hr>
<p>📌 이 섹션은 논문이나 위키에서 다음 장과 연결됩니다:</p>
<blockquote>
<p>▶️ <strong>11. CNN 동기화기 Confidence 기반 패킷 discard 구조</strong><br>
또는<br>
▶️ <strong>11. CNN 기반 Frame Reliability Predictor 구조</strong></p>
</blockquote>
<hr>
<p>필요하시면 바로 문서에 이 내용을 Section 10으로 삽입해드릴 수 있습니다. 원하시나요?</p></body></html>


<html><head></head><body><h1>CNN-Based Synchronization for mmWave with Beam Misalignment</h1>
<h2>📌 목표</h2>
<ul>
<li>
<p>Beam misalignment에 강인한 <strong>CNN 기반 OFDM 동기화기</strong> 설계</p>
</li>
<li>
<p>전통 방식(Schmidl-Cox, Zadoff-Chu) 대비 성능 향상</p>
</li>
<li>
<p>CDL 기반 mmWave 채널 + 실용적 beam misalignment 모델 사용</p>
</li>
</ul>
<hr>
<h2>1. 📡 기존 방식 개요</h2>
<h3>1.1 Schmidl-Cox 방식</h3>
<ul>
<li>
<p><strong>전송 시퀀스</strong>: 두 개의 동일한 half-symbol로 구성</p>
</li>
<li>
<p><strong>Timing metric</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>M</mi><mo stretchy="false">[</mo><mi>d</mi><mo stretchy="false">]</mo><mo>=</mo><mfrac><mrow><mi mathvariant="normal">∣</mi><mi>P</mi><mo stretchy="false">[</mo><mi>d</mi><mo stretchy="false">]</mo><msup><mi mathvariant="normal">∣</mi><mn>2</mn></msup></mrow><mrow><mi>R</mi><mo stretchy="false">[</mo><mi>d</mi><msup><mo stretchy="false">]</mo><mn>2</mn></msup></mrow></mfrac></mrow><annotation encoding="application/x-tex">M[d] = \frac{|P[d]|^2}{R[d]^2}
</annotation></semantics></math></span>
<p>with</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">[</mo><mi>d</mi><mo stretchy="false">]</mo><mo>=</mo><mo>∑</mo><mi>r</mi><mo stretchy="false">[</mo><mi>n</mi><mo>+</mo><mi>d</mi><mo stretchy="false">]</mo><msup><mi>r</mi><mo>∗</mo></msup><mo stretchy="false">[</mo><mi>n</mi><mo>+</mo><mi>d</mi><mo>+</mo><mi>N</mi><mi mathvariant="normal">/</mi><mn>2</mn><mo stretchy="false">]</mo><mo separator="true">,</mo><mspace width="1em"></mspace><mi>R</mi><mo stretchy="false">[</mo><mi>d</mi><mo stretchy="false">]</mo><mo>=</mo><mo>∑</mo><mi mathvariant="normal">∣</mi><mi>r</mi><mo stretchy="false">[</mo><mi>n</mi><mo>+</mo><mi>d</mi><mo>+</mo><mi>N</mi><mi mathvariant="normal">/</mi><mn>2</mn><mo stretchy="false">]</mo><msup><mi mathvariant="normal">∣</mi><mn>2</mn></msup></mrow><annotation encoding="application/x-tex">P[d] = \sum r[n+d] r^*[n+d+N/2], \quad R[d] = \sum |r[n+d+N/2]|^2
</annotation></semantics></math></span>
</li>
</ul>
<h3>1.2 Zadoff-Chu 방식</h3>
<ul>
<li>
<p><strong>ZC 시퀀스</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>z</mi><mo stretchy="false">[</mo><mi>n</mi><mo stretchy="false">]</mo><mo>=</mo><mi>exp</mi><mo>⁡</mo><mrow><mo fence="true">(</mo><mo>−</mo><mi>j</mi><mfrac><mrow><mi>π</mi><mi>u</mi><mi>n</mi><mo stretchy="false">(</mo><mi>n</mi><mo>+</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><mi>N</mi></mfrac><mo fence="true">)</mo></mrow></mrow><annotation encoding="application/x-tex">z[n] = \exp\left(-j \frac{\pi u n(n+1)}{N} \right)
</annotation></semantics></math></span>
</li>
<li>
<p><strong>Correlation</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>C</mi><mo stretchy="false">[</mo><mi>d</mi><mo stretchy="false">]</mo><mo>=</mo><mo>∑</mo><mi>r</mi><mo stretchy="false">[</mo><mi>n</mi><mo>+</mo><mi>d</mi><mo stretchy="false">]</mo><mo>⋅</mo><msup><mi>z</mi><mo>∗</mo></msup><mo stretchy="false">[</mo><mi>n</mi><mo stretchy="false">]</mo></mrow><annotation encoding="application/x-tex">C[d] = \sum r[n+d] \cdot z^*[n]
</annotation></semantics></math></span>
</li>
</ul>
<hr>
<h2>2. 📶 CDL 기반 mmWave 채널 모델</h2>
<h3>2.1 수식 정의</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="bold">H</mi><mo stretchy="false">(</mo><mi>t</mi><mo separator="true">,</mo><mi>τ</mi><mo stretchy="false">)</mo><mo>=</mo><munderover><mo>∑</mo><mrow><mi>n</mi><mo>=</mo><mn>1</mn></mrow><msub><mi>N</mi><mtext>path</mtext></msub></munderover><munderover><mo>∑</mo><mrow><mi>m</mi><mo>=</mo><mn>1</mn></mrow><mi>M</mi></munderover><msub><mi>α</mi><mrow><mi>n</mi><mo separator="true">,</mo><mi>m</mi></mrow></msub><mo>⋅</mo><msub><mi mathvariant="bold">a</mi><mtext>rx</mtext></msub><msubsup><mi mathvariant="bold">a</mi><mtext>tx</mtext><mi>H</mi></msubsup><mo>⋅</mo><msup><mi>e</mi><mrow><mi>j</mi><mn>2</mn><mi>π</mi><msub><mi>f</mi><mrow><mi>n</mi><mo separator="true">,</mo><mi>m</mi></mrow></msub><mi>t</mi></mrow></msup><mo>⋅</mo><mi>δ</mi><mo stretchy="false">(</mo><mi>τ</mi><mo>−</mo><msub><mi>τ</mi><mi>n</mi></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\mathbf{H}(t, \tau) = \sum_{n=1}^{N_{\text{path}}} \sum_{m=1}^{M} \alpha_{n,m} \cdot \mathbf{a}_{\text{rx}} \mathbf{a}_{\text{tx}}^H \cdot e^{j2\pi f_{n,m}t} \cdot \delta(\tau - \tau_n)
</annotation></semantics></math></span>
<h3>2.2 구성 요소</h3>
<ul>
<li>
<p>클러스터 수 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>N</mi><mtext>path</mtext></msub></mrow><annotation encoding="application/x-tex">N_{\text{path}}</annotation></semantics></math></span>, 클러스터 내 subpath 수 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>M</mi></mrow><annotation encoding="application/x-tex">M</annotation></semantics></math></span></p>
</li>
<li>
<p>AoA/AoD spread</p>
</li>
<li>
<p>Doppler shift <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>f</mi><mrow><mi>n</mi><mo separator="true">,</mo><mi>m</mi></mrow></msub></mrow><annotation encoding="application/x-tex">f_{n,m}</annotation></semantics></math></span>, delay <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>τ</mi><mi>n</mi></msub></mrow><annotation encoding="application/x-tex">\tau_n</annotation></semantics></math></span></p>
</li>
<li>
<p>Beamforming gain:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msubsup><mi>G</mi><mtext>eff</mtext><mrow><mo stretchy="false">(</mo><mi>n</mi><mo separator="true">,</mo><mi>m</mi><mo stretchy="false">)</mo></mrow></msubsup><mo>=</mo><msubsup><mi mathvariant="bold">w</mi><mtext>rx</mtext><mi>H</mi></msubsup><mo>⋅</mo><msub><mi mathvariant="bold">a</mi><mtext>rx</mtext></msub><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">G_{\text{eff}}^{(n,m)} = \mathbf{w}_{\text{rx}}^H \cdot \mathbf{a}_{\text{rx}}(\theta)
</annotation></semantics></math></span>
</li>
</ul>
<hr>
<h2>3. 🚫 Beam Misalignment 문제</h2>
<h3>현상</h3>
<ul>
<li>
<p>Rx beam이 main path에 align되지 않으면 SNR 급감</p>
</li>
<li>
<p>Schmidl-Cox/ZC metric도 sidelobe에 peak 발생 가능</p>
</li>
</ul>
<h3>필요성</h3>
<ul>
<li>
<p><strong>동기화 실패는 데이터 복조 이전의 가장 큰 장애</strong></p>
</li>
<li>
<p>CNN이 환경 적응형 feature를 학습하여 해결 가능</p>
</li>
</ul>
<hr>
<h2>4. 🧠 CNN 기반 Synchronizer</h2>
<h3>4.1 입력 구성</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="bold">x</mi><mo>=</mo><mrow><mo fence="true">[</mo><mtable rowspacing="0.16em" columnalign="center" columnspacing="1em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="false"><mrow><mi mathvariant="normal">ℜ</mi><mo stretchy="false">{</mo><mi>r</mi><mo stretchy="false">[</mo><mi>n</mi><mo stretchy="false">]</mo><mo stretchy="false">}</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="false"><mrow><mi mathvariant="normal">ℑ</mi><mo stretchy="false">{</mo><mi>r</mi><mo stretchy="false">[</mo><mi>n</mi><mo stretchy="false">]</mo><mo stretchy="false">}</mo></mrow></mstyle></mtd></mtr></mtable><mo fence="true">]</mo></mrow><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mn>2</mn><mo>×</mo><mi>N</mi></mrow></msup></mrow><annotation encoding="application/x-tex">\mathbf{x} = \begin{bmatrix} \Re\{r[n]\} \\ \Im\{r[n]\} \end{bmatrix} \in \mathbb{R}^{2 \times N}
</annotation></semantics></math></span>
<h3>4.2 모델 구조</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>f</mi><mi mathvariant="bold-italic">θ</mi></msub><mo>:</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mn>2</mn><mo>×</mo><mi>N</mi></mrow></msup><mo>→</mo><mi mathvariant="double-struck">R</mi></mrow><annotation encoding="application/x-tex">f_{\boldsymbol{\theta}}: \mathbb{R}^{2 \times N} \rightarrow \mathbb{R}
</annotation></semantics></math></span>
<h3>4.3 슬라이딩 윈도우 적용</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>d</mi><mo>^</mo></mover><mo>=</mo><mi>arg</mi><mo>⁡</mo><munder><mrow><mi>max</mi><mo>⁡</mo></mrow><mi>d</mi></munder><msub><mi>f</mi><mi mathvariant="bold-italic">θ</mi></msub><mo stretchy="false">(</mo><msub><mi mathvariant="bold">x</mi><mi>d</mi></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\hat{d} = \arg\max_d f_{\boldsymbol{\theta}}(\mathbf{x}_d)
</annotation></semantics></math></span>
<h3>4.4 손실 함수</h3>
<ul>
<li>
<p><strong>MSE</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="script">L</mi><mo>=</mo><mo stretchy="false">(</mo><msub><mi>f</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi mathvariant="bold">x</mi><mo stretchy="false">)</mo><mo>−</mo><msub><mi>d</mi><mtext>true</mtext></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow><annotation encoding="application/x-tex">\mathcal{L} = (f_{\theta}(\mathbf{x}) - d_{\text{true}})^2
</annotation></semantics></math></span>
</li>
<li>
<p><strong>Metric 모사</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="script">L</mi><mo>=</mo><mo stretchy="false">(</mo><msub><mi>f</mi><mi>θ</mi></msub><mo>−</mo><msub><mi>M</mi><mtext>ref</mtext></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow><annotation encoding="application/x-tex">\mathcal{L} = (f_{\theta} - M_{\text{ref}})^2
</annotation></semantics></math></span>
</li>
<li>
<p><strong>Classification</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="script">L</mi><mo>=</mo><mo>−</mo><munder><mo>∑</mo><mi>d</mi></munder><mi>y</mi><mo stretchy="false">[</mo><mi>d</mi><mo stretchy="false">]</mo><mo>⋅</mo><mi>log</mi><mo>⁡</mo><mo stretchy="false">(</mo><mtext>softmax</mtext><mo stretchy="false">(</mo><msub><mi>f</mi><mi mathvariant="bold-italic">θ</mi></msub><mo stretchy="false">(</mo><msub><mi mathvariant="bold">x</mi><mi>d</mi></msub><mo stretchy="false">)</mo><mo stretchy="false">)</mo><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\mathcal{L} = -\sum_{d} y[d] \cdot \log(\text{softmax}(f_{\boldsymbol{\theta}}(\mathbf{x}_d)))
</annotation></semantics></math></span>
</li>
</ul>
<hr>
<h2>5. 🧪 Simulation 구성</h2>

항목 | 구성
-- | --
채널 | 3GPP CDL-A, CDL-B 등
Path 수 | 3개 이상, Angular spread 포함
Beam misalignment | ±0–30° sweep
SNR | -5 ~ 20 dB
CNN input | complex → [Re, Im], 길이 64 또는 128
Baseline | Schmidl-Cox, Zadoff-Chu


<hr>
<p>이 Wiki는 이후 다음으로 확장할 수 있습니다:</p>
<ul>
<li>
<p>✅ 실험</p>
</li>
</ul></body></html>

📌 현재 단계 제안
* 시뮬레이션 result  schmidle cox vs CNN 
* *  BER curve
* *  Timing error measurement

📌 다음 단계 제안 (선택지)
Tag 기반 Ground Truth로 전환
* → GNU Radio의 ofdm_start, frame_len 등을 기반으로 정확한 정렬 위치를 GT로 학습
* → 현재 metric 기반보다 더욱 robust한 구조


Low SNR 대응 학습 강화
* → soft labeling (Gaussian 분포), noise augmentation, beam misalignment 반영 등


Zadoff-Chu 등 NR 동기 방식 타겟으로 변경
* → LTE/NR에서 사용하는 정밀 동기화 구조까지 확장 가능




## GNU Radio Dual Target DNN Block 개발 코드 (라인별 해석)

---

### ▶ 1. 이미터 설정 & DNN 모델

```python
import numpy as np
import torch
import torch.nn as nn
import torch.optim as optim
from gnuradio import gr
import pmt
```

* PyTorch 및 GNU Radio 프로퍼런스 기능 포함.
* `pmt`: GNU Radio 태그 (통신 문자열) 처리에 필요.

---

### ▶ 2. DNN 구조: `DNNComplexAndMetric`

```python
class DNNComplexAndMetric(nn.Module):
```

* 배열이 3개인 CNN으로 \[Re, Im, Metric] 구성.

```python
    def __init__(self):
        super().__init__()
        self.net = nn.Sequential(
            nn.Conv1d(2, 128, kernel_size=5, padding=2),
            nn.ReLU(),
            nn.Conv1d(128, 3, kernel_size=5, padding=2)
        )
```

* 입력: 2개 차\uub7c (Real + Imag), 출력: 3개 차\uub7c (Real, Imag, Metric)

```python
    def forward(self, x):
        return self.net(x)  # [1, 3, N]
```

* 만약 N 개 시간 열과인 경우, 출력 형태는 \[3, N]

---

### ▶ 3. GNU Radio Block 설정

```python
class blk(gr.sync_block):
```

* 입력과 출력이 같은 크기로 바로 처리되는 sync block.

```python
    def __init__(self, learning_rate=0.001):
```

* CNN 무료화, Adam 가소, MSE loss, 호출 횟수 구성

```python
        self.taps1 = np.full(32, -1, dtype=np.float32)
        self.taps2 = np.full(64, 0.5, dtype=np.float32)
```

* autocorrelation 과 energy path에 대한 FIR filter 탭.

---

### ▶ 4. 입력 프리텍션 & 전처리

```python
        x_real = torch.from_numpy(in0.real).view(1, 1, -1).float()
        x_imag = torch.from_numpy(in0.imag).view(1, 1, -1).float()
        x = torch.cat([x_real, x_imag], dim=1)
```

* complex input 을 \[1, 2, N] tensor로 만들어 CNN에 대입

```python
        y_pred = self.model(x).squeeze(0)  # [3, N]
```

* CNN 출력: \[real, imag, metric]

---

### ▶ 5. 가속 공유 sync metric 계산

```python
        delayed = np.roll(in0, 32)
        delayed[:32] = 0
        autocorr = in0 * np.conj(delayed)
        autocorr_filtered = np.convolve(autocorr, self.taps1, mode='full')[:N]
```

* autocorrelation 시간 복사 + 일정 탭 필터링

```python
        signal_power = np.abs(in0)**2
        power_filtered = np.convolve(signal_power, self.taps2, mode='full')[:N]
        power_multiplied = power_filtered ** 2
```

* 손수가운 값을 power^2 형태로 만드는 energy path

```python
        sync_metric = np.abs(autocorr_filtered)**2 / (power_multiplied + epsilon)
```

* Schmidl-Cox-style sync metric

---

### ▶ 6. 타겟 (Target) 조건 생성

```python
        gt_index = np.argmax(np.abs(autocorr_filtered))
        target_metric = np.zeros(N, dtype=np.float32)
        target_metric[gt_index] = 1.0
```

* peak position 을 one-hot label 로 표시

```python
        target_re = torch.tensor(np.real(autocorr_filtered), dtype=torch.float32)
        target_im = torch.tensor(np.imag(autocorr_filtered), dtype=torch.float32)
        target_metric3 = torch.tensor(sync_metric, dtype=torch.float32)
```

* 시계적 FIR output과 metric 복사적 target

---

### ▶ 7. GNU Radio 태그 기능을 이용한 GT 검사

```python
        tags = self.get_tags_in_range(...)
```

* 가속 frame tag ("frame\_len") 값을 검사 해석

```python
        if gt_index2 is not None and 0 <= gt_index2+77 < N:
            autocorr_filtered2[gt_index2+77] = 1.0
```

* GNU Radio offset 값을 고려한 sync 위치와 전처리

---

### ▶ 8. Loss 계산 & 훈련

```python
        loss_re = self.criterion(pred_re, target_re)
        loss_im = self.criterion(pred_im, target_im)
        loss_metric = self.criterion(pred_metric, target_metric3)
        total_loss = loss_re + loss_im + loss_metric
```

* Real, Imag, Metric 단위로 MSE loss 계산

```python
        self.optimizer.zero_grad()
        total_loss.backward()
        self.optimizer.step()
```

* PyTorch 각종 가소 최적화 훈련

---

### ▶ 9. 모델 저장 & 출력

```python
        if self.iteration % 10 == 0:
            torch.save(self.model.state_dict(), ...)
```

* 10번 횟수만에 하나 모델 저장

```python
        out0[:] = (pred_re.detach().numpy() + 1j * pred_im.detach().numpy()).astype(np.complex64)
        out1[:] = pred_metric.detach().numpy().astype(np.float32)
```

* 반환: complex 및 real-valued metric

---

### 후주 조절

* Tag 기반 Ground Truth(를 목표로) 활용하면 simulation-메시 연계로 조정 가능
* Loss weight 조정들을 통해 metric만 훈련가도 가능


# 📊 Synchronization Comparison: FFT-64 Baseline → NR-Compatible Extension

This document outlines our strategy to evaluate and compare synchronization performance using different schemes (Schmidl-Cox, Zadoff-Chu, CNN) under a unified simulation framework, beginning with a simplified FFT size of 64 and extending to NR-scale FFTs.

---

## 🎯 Goal

Demonstrate that CNN-based synchronizers outperform traditional methods under low-SNR conditions — especially in mmWave scenarios where beam misalignment causes significant SNR degradation.

---

## 🧭 Step-by-Step Roadmap

### ✅ Step 1: FFT Size 64 – Baseline Scenario

- **Purpose**: Use a lightweight FFT-64 configuration to ensure compatibility with existing Schmidl-Cox and CNN implementations.
- **Target**: Validate CNN performance in a fair baseline setting against classical synchronizers.

**Implementation:**
- Reuse existing:
  - GNU Radio OFDM Simulator for Schmidl-Cox
  - CNN synchronizer implementation
- Add:
  - Zadoff-Chu based synchronizer (Python or Embedded Block)

---

### ⚙️ Parameters for Step 1 Simulation (FFT = 64)

| Parameter             | Value                      |
|-----------------------|----------------------------|
| FFT Size              | 64                         |
| CP Length             | 16                         |
| Subcarrier Spacing    | 15 kHz                     |
| Modulation            | QPSK                       |
| Channel               | 3-tap Rayleigh / mmWave    |
| Beam Offset Angles    | 0°, ±5°, ±10°, ±15°        |
| SNR Range             | -5 dB to +20 dB            |
| CFO                   | ±5 kHz (fixed)             |
| Ground Truth          | Known frame start (from sim) |

---

### 🔁 Synchronization Schemes

| Scheme         | Description                          | Status       |
|----------------|--------------------------------------|--------------|
| Schmidl-Cox    | CP correlation (classical)           | ✅ Implemented (GNU Radio) |
| Zadoff-Chu     | LTE/NR-style PSS correlation         | 🔧 To be implemented |
| CNN (proposed) | Raw signal to timing output via Conv1D | ✅ Implemented (Python) |

---

## 🔬 Evaluation Metrics

| Metric                   | Description |
|--------------------------|-------------|
| Detection Success Rate   | % of frames where detected timing is within ±2 samples of GT |
| Timing Error             | Mean ± std of timing offset |
| BER (Post-sync)          | End-to-end demodulation error rate |
| Detection Latency        | Frames required until sync triggers |

---

### 📈 Expected Plots

- **Success Rate vs. SNR (per beam angle)**
- **Timing Error vs. SNR**
- **BER vs. SNR**
- **Detection Success vs. Beam Offset (at fixed SNR)**
- **Timing Error Histogram (CNN vs SC vs ZC)**

---

### 🥈 Step 2: Extend to NR-Compatible FFT Sizes

| Target FFT | Application     | Notes                                   |
|------------|------------------|-----------------------------------------|
| 128        | NB-IoT, LTE-Lite | ZC length = 63, mapped to middle subcarriers |
| 256        | LTE (small cell) | Partial resource usage with PSS/SSS     |
| 1024       | LTE              | Near-full band                          |
| 2048       | NR               | Full-scale NR frame, 20–100 MHz         |

**Extension Plan:**
- Parameterize OFDM modulator/demodulator
- Use real ZC sequences (e.g., r=25 for LTE)
- Maintain CNN input flexibility via interpolation/padding

---

## 🧩 Research Questions (Framing)

> **Can CNN-based synchronizers generalize across different FFT sizes, maintaining robustness under SNR degradation and beam misalignment?**

> **Can the learned model trained on FFT=64 generalize to NR-scale systems?**

---

## 📌 Immediate Next Step

- [ ] Implement Zadoff-Chu synchronizer at FFT=64
- [ ] Integrate with existing simulation framework
- [ ] Run baseline comparisons at FFT=64
- [ ] Gradually scale up FFT sizes and validate generalization

---

## 🧠 Notes

- Zadoff-Chu correlation peak detection must consider:
  - Frequency offset sensitivity
  - Multipath distortion (flattened peak)
  - Detection threshold optimization

- CNN can be tested on same signals by feeding time-domain waveform as input

---

## 🗂️ File Structure (Suggested)




# 🧪 Simulation and Evaluation: CNN vs. Classical Synchronizers

This document outlines the simulation setup, baseline methods, and evaluation metrics for comparing CNN-based OFDM synchronization against classical methods (Schmidl-Cox, Zadoff-Chu).

---

## 🎯 Objective

Evaluate synchronization performance in low-SNR and beam-misalignment scenarios, comparing:

- ✅ Proposed: CNN-based synchronizer
- ⚫ Baseline 1: Schmidl-Cox (CP correlation method)
- ⚫ Baseline 2: Zadoff-Chu sequence (NR/LTE-style sync)

---

## 📡 Scenario Motivation

mmWave systems suffer from:

- Narrow beamwidth → small misalignment → large SNR drop
- Beam training phases without exact alignment
- Sparse multipath and high Doppler spread

➡️ Need robust synchronization under low-SNR conditions, where classical methods often fail.

---

## ⚙️ Simulation Parameters

| Parameter             | Value                             |
|-----------------------|-----------------------------------|
| FFT Size              | 64                                |
| CP Length             | 16                                |
| Subcarrier Spacing    | 15 kHz                            |
| Modulation            | QPSK                              |
| Frame Types           | Short CP + training (SC), ZC, CNN |
| Channel Model         | 3-tap multipath / mmWave impulse  |
| Beam Offset           | 0°, ±5°, ±10°, ±15°               |
| SNR Range             | -5 dB to +20 dB                   |
| CFO Range             | ±5 kHz, ±10 kHz                   |
| Sampling Rate         | 1 Msps                            |

---

## 📐 Evaluation Metrics

| Metric                    | Description |
|---------------------------|-------------|
| 🔍 Detection Success Rate | % of frames where sync is within ±2 samples of ground truth |
| ⏱️ Timing Error (Mean)    | Average timing offset from true frame start |
| 🕐 Detection Latency      | Time to achieve successful sync |
| 📉 BER (Post-Sync)        | End-to-end bit error rate after sync and equalization |

---

## 📊 Result Plots

- **Detection Success vs. SNR**  
  → Compare all 3 methods at varying SNR and beam offsets

- **Timing Error vs. SNR**  
  → CNN shows more stable timing across low SNRs

- **BER vs. SNR (End-to-End)**  
  → CNN leads to better demod performance due to better sync

- **Detection Success vs. Beam Offset**  
  → Key metric for mmWave use case

- **Timing Error Histogram**  
  → Visualize stability and precision of each method

---

## 📝 Experimental Notes

- Ground truth frame start is known from simulation setup.
- A detection is considered "successful" if it falls within ±2 sample indices.
- The CNN is trained with SNR-augmented and beam-shifted synthetic data.

---

## ✅ Summary

This evaluation will demonstrate:

- CNN’s robustness under beam misalignment and ultra-low SNR
- NR/LTE-style synchronizers fail below 5 dB or with >5° beam offset
- CNN enables early detection, faster convergence, and better overall demodulation performance

---



# 🧠 Why Use CNN for OFDM Synchronization Instead of LTE/NR Methods?

This document explains the core rationale behind using a CNN-based synchronization scheme for OFDM, in contrast to standard LTE/NR methods such as PSS/SSS correlation and CP matching.

---

## ❌ Limitations of LTE/NR Synchronization Methods

| Aspect | LTE/NR (PSS/SSS/CP) Limitations |
|--------|--------------------------------|
| Sequence Dependency | Requires predefined Zadoff-Chu and m-sequences |
| Multipath Sensitivity | ZC sequences degrade in non-LoS, delay spread environments |
| STO/CFO Estimation | Performed sequentially (not jointly optimized) |
| Thresholds | Need SNR-dependent tuning and heuristic detection rules |
| Flexibility | Fixed to 3GPP frame structure; not adaptable to non-standard waveforms |
| Hardware Impairments | Sensitive to AGC errors, IQ imbalance, nonlinearities |

---

## ✅ Advantages of CNN-Based Synchronization

| Feature | Benefit |
|--------|---------|
| 🧠 **End-to-End Learning** | Joint timing and frequency offset estimation from raw signal |
| 🔁 **Multipath Robustness** | Learns patterns in presence of NLoS and delay spread |
| 📡 **Waveform Flexibility** | Not tied to any predefined sequence or frame |
| 🎯 **Threshold-Free Detection** | Avoids heuristic thresholds by using data-driven learning |
| ⚙️ **Efficient Inference** | Conv1D = FIR → Easy to quantize and deploy on FPGA |
| 🔍 **Explainability Ready** | Filter weights interpretable via XAI (tap contribution) |

---

## 🧪 Comparison Table: NR Baseline vs CNN Synchronizer

| Category | LTE/NR Sync | CNN-Based Sync |
|----------|-------------|----------------|
| Input | Zadoff-Chu, CP | Raw time-domain signal |
| Estimation Flow | STO → CFO (sequential) | Joint STO + CFO (end-to-end) |
| Thresholds | Required (SNR-dependent) | None |
| Multipath Robustness | Medium | Strong |
| Generalization | Only 3GPP structure | Flexible, waveform-agnostic |
| Hardware Feasibility | ZC matching logic | Conv1D → FIR, easily quantized |
| XAI Support | ❌ Not possible | ✅ Tap-wise explainability |

---

## 🧩 When is CNN Synchronization Better?

| Scenario | NR Method | CNN |
|----------|-----------|-----|
| Standard LTE/NR link | ✅ | ✅ (comparable) |
| mmWave/THz channel with NLoS | ⚠️ prone to error | ✅ CNN generalizes well |
| Custom waveform (non-ZC) | ❌ not supported | ✅ can adapt if retrained |
| Low SNR (0–5 dB) | ❌ threshold problem | ✅ robustness via training |
| Joint optimization of STO+CFO | ❌ separate stages | ✅ simultaneous estimation |

---

## 📝 Suggested Paper Wording

> While LTE/NR synchronization pipelines are effective under standardized conditions, they suffer from sensitivity to multipath, fixed structure dependencies, and sequential estimation constraints. Our proposed CNN synchronizer addresses these issues by directly learning timing and frequency offset estimation from raw baseband input in an end-to-end manner, achieving better robustness, flexibility, and hardware deployability.

---

## 🎨 Architecture Diagram




# 📡 Baseline Synchronization Methods for OFDM: LTE/NR vs Deep Learning

This document explains why LTE/NR synchronization methods are chosen as the baseline in our study, instead of classical schemes like Schmidl-Cox. It also compares them with the proposed CNN-based synchronizer.

---

## ❌ Why Schmidl-Cox is Not Sufficient

Although widely known in academia, the Schmidl-Cox (SC) method is:

- 📆 Outdated — proposed in 1997 for IEEE 802.11a
- 🧪 Weak in multipath environments (plateau effect)
- 🎚️ Requires manual threshold tuning
- ❌ Not used in practical LTE or 5G systems

Using SC as a baseline weakens the realism and industrial relevance of the evaluation.

---

## ✅ Why Use LTE/NR Synchronization as Baseline

Modern cellular systems (LTE, 5G NR) use robust synchronization sequences and standardized receiver pipelines:

| Signal | Method | Description |
|--------|--------|-------------|
| **PSS** | Zadoff-Chu correlation | Strong autocorrelation peak for coarse timing sync |
| **SSS** | m-sequence | Cell ID recovery, frame-level sync |
| **CP correlation** | Cyclic prefix match | Fine timing & fractional CFO refinement |

These techniques are designed to be:

- Robust to low SNR and mobility
- Efficient to implement in hardware
- Frame-accurate and standard-compliant

---

## 🧠 Baseline Synchronizer Architecture (LTE/NR-style)

```text
Rx signal 
   ↓
[PSS Correlator] 
   ↓
[Peak Detector]
   ↓
[SSS Decoding + CP Correlation]
   ↓
Timing Estimate + CFO Estimate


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


# THz/mmWave 통신 환경에서의 동기화 도전과제 및 필요성

## 📡 THz/mmWave 시스템의 특성

THz 및 mmWave 대역(30 GHz~300 GHz 이상)은 차세대 통신 (6G 등)에서 핵심이 될 기술입니다. 하지만 기존의 저주파수 통신 시스템과는 전혀 다른 물리적 특성으로 인해 **정밀한 동기화(Synchronization)** 가 매우 어려워집니다.

### 1. 고주파수로 인한 높은 경로 손실 (Severe Path Loss)
- **Friis 전파 손실 공식**에 따르면, 경로 손실은 주파수의 제곱에 비례
- 수 미터 거리에서도 **신호 감쇠가 수십 dB**에 달함
- 수신 SNR이 낮아지며, correlation 기반 탐지 알고리즘 성능이 크게 저하됨

### 2. 짧은 심볼 주기 (Short Symbol Duration)
- 대역폭이 수 GHz → 심볼 시간은 수 ns (예: 2 GHz → 0.5 ns)
- 매우 정밀한 timing offset 추정 필요
- 기존 알고리즘은 **정수 샘플 단위 정밀도**에 제한됨 → 성능 저하

### 3. 주파수 선택적 채널 (Frequency Selective Channel)
- multipath delay spread가 심볼 시간보다 길면 **ISI 발생**
- correlation peak가 흐려지고, 동기화 실패 확률 증가
- 특히 실내 환경에서도 5~50 ns delay spread가 존재함

### 4. 시간 변화성 (Time-Variant Channel, Doppler Effect)
- 고주파일수록 Doppler spread도 커짐 → 채널 coherence time 감소
- 이동성 환경에서는 **신속한 재동기화 필요**
- 기존의 고정 패턴 기반 알고리즘은 환경 변화에 비적응적임

### 5. 빔포밍 기반 링크 구조 (Beamformed Link Dependence)
- 빔 폭이 매우 좁기 때문에 **beam alignment의 정밀도**와 **timing 동기화 정확도**가 밀접히 연관됨
- beam sweeping 시점과 동기화 타이밍이 어긋나면 링크 설정 실패

---

## ❗ 기존 동기화 알고리즘의 한계

| 알고리즘 | 장점 | 한계 |
|----------|------|------|
| **Park’s Algorithm** | 구현 간단, OFDM 구조에 적합 | 낮은 SNR, multipath에 취약 |
| **Zadoff-Chu** | 이상적인 상관 특성, 주파수 옵셋 강건 | 멀티패스 환경에선 peak 분산 |
| **Golay-based (11ad)** | 높은 peak sharpness, multipath 강건 | 긴 시퀀스, 구현 복잡 |
| **MCPM (CP 기반)** | 프리앰블 없이 동기화 가능 | CP 의존, 정밀도 낮음 |
| **기존 ML 기법들** | offline 학습 기반 | time-variant channel 적응력 부족 |

---

## 🌟 딥러닝 기반 접근의 차별성

| 도전 과제 | DL 기반 구조의 이점 |
|------------|-------------------|
| 낮은 SNR | 비선형 feature 학습으로 잡음에 강건 |
| 짧은 심볼 시간 | 연속 도메인(sub-sample) 예측 가능 |
| multipath 환경 | time-domain filtering 구조 자동 학습 |
| 채널 변화 | sliding window 기반 online adaptation |
| 빔포밍 연동 | CSI 및 beam 정보를 통합한 joint feature 확장 가능 |

---

## ✅ 결론

THz/mmWave 통신 환경에서는 전통적인 동기화 알고리즘으로는 고정밀도 및 고신뢰도 요구사항을 충족하기 어렵습니다.  
딥러닝 기반 접근은 복잡하고 변화무쌍한 채널 특성에 대해 높은 적응력과 정밀도를 제공할 수 있는 유망한 대안이며,  
특히 FPGA 기반 추론 구조와 결합 시 실시간성 또한 확보할 수 있습니다.

> 본 프로젝트에서는 딥러닝을 이용한 복소수 동기화 신호 및 메트릭 예측 구조를 제안하며, GNU Radio 기반 시뮬레이션과 28GHz mmWave 테스트베드, FPGA 기반 RFSoC 추론 시스템을 통해 성능을 검증합니다.


# 📊 실험 설계: 딥러닝 기반 동기화 평가 계획

본 프로젝트에서는 THz/mmWave 통신 환경에서 기존 동기화 알고리즘(Park, Golay, Zadoff-Chu 등)의 한계를 극복하는 딥러닝 기반 구조를 제안하고, 다음과 같은 실험을 통해 그 효과를 검증합니다.

---

## 🎯 실험 목표

- 기존 기법이 **성능 저하 또는 실패**하는 상황에서 딥러닝 기반 동기화의 **정밀도와 강건성** 입증
- **실시간 처리 가능성** (PyTorch 및 FPGA 기반 RFSoC) 확인
- 실제 테스트베드와 연계 가능한 **실용적 구조 검증**

---

## ✅ [A] 정확도 평가: 다양한 채널 조건에서의 탐지 성능

| 실험 조건 | 설명 |
|-----------|------|
| Timing Offset 정확도 | GT 기준 sample-level offset과의 MSE |
| Multipath 채널 | multipath delay spread가 큰 환경에서 peak 탐지 |
| 저 SNR | 0~10dB 영역에서 탐지 성공률 비교 |
| 주파수 오프셋 존재 | Doppler shift (예: 1 kHz) 환경에서의 robustness |

**지표**:
- Detection Accuracy (%)
- Normalized Mean Square Error (NMSE)
- Offset Histogram

---

## ✅ [B] 기존 알고리즘과의 비교 실험

| 비교 대상 |
|-----------|
| Park's Algorithm |
| Golay-based sync (802.11ad 기준) |
| Zadoff-Chu 기반 LTE PSS 탐지 |
| MCPM (CP 기반 메트릭) |

**비교 내용**:
- 동일한 preamble 사용
- 동일한 SNR, multipath, CFO 환경
- Detection 성공률, 정밀도, latency 비교

**그래프**:
- SNR vs Accuracy / NMSE
- 채널별 성공률 bar plot

---

## ✅ [C] 시간 변화 채널 (Time-Variant Channel) 테스트

| 조건 | 설명 |
|------|------|
| Fast-fading 채널 | UE 속도 증가 (e.g., 30km/h → 150km/h) |
| Beam misalignment | Beamforming 방향이 정확히 일치하지 않는 상황 |
| Sliding window 학습 | DNN이 환경 적응을 어떻게 수행하는지 평가 |

---

## ✅ [D] 실시간성 (Real-time Capability) 평가

| 플랫폼 | 항목 |
|--------|------|
| PyTorch (CPU/GPU) | 평균 inference latency (ms) |
| Xilinx RFSoC (X410) | FPGA inference time (µs), throughput (samples/sec) |
| 비교 대상 | Park's algorithm 처리 시간과 비교 |

**지표**:
- Inference Time (µs)
- Processing Latency (from input to sync decision)
- Resource 사용률 (FPGA LUT, BRAM 등)

---

## ✅ [E] 전체 시스템 적용 가능성

- 딥러닝 기반 동기화 → 채널 추정 → Equalization → 심볼 복원
- BER / FER (Frame Error Rate) 성능 비교

---

## 📌 핵심 어필 포인트 요약

| 실험 포인트 | 기대 효과 |
|-------------|------------|
| Multipath + low SNR | 기존 방식 성능 저하 ↔ DNN은 정밀하게 peak 탐지 |
| Time-variant channel | 기존 방식 불안정 ↔ DNN은 sliding window로 적응 |
| Real-time inference | FPGA에서 < 10µs 처리 가능성 입증 |
| Full receiver chain 연동 | 실제 시스템 적용 가능성 시연 |

---

## 🧪 구현 환경

- **시뮬레이션**: GNU Radio + PyTorch
- **실제 환경**: 28GHz mmWave 테스트베드 (4x4 UPA, TDD, 10 MHz BW)
- **Inference 플랫폼**: Xilinx X410 + RFNoC 기반 DNN IP

---

> 이 실험들은 딥러닝 기반 동기화 구조가 기존 기법 대비 우수한 정확도, 환경 적응성, 실시간성을 모두 달성할 수 있음을 실증하는 데 목적이 있습니다.

<html>
<body>
<!--StartFragment--><html><head></head><body>
논문 유형 | 제목 예시 | 설명
-- | -- | --
XAI-focused | “Explainable Synchronization: Interpreting Neural Timing Estimators for mmWave OFDM” | CNN 타이밍 추정기 해석
Hybrid | “CNN-based Synchronizer with Interpretable FIR Decomposition” | FIR/CNN hybrid 구조 분석
System-level | “Real-time Deployment of Explainable Neural Synchronizer on RFSoC” | 실제 시스템에서 해석 가능한 Sync 구조 구현

</body></html><!--EndFragment-->
</body>
</html>