# 📡 28GHz mmWave 환경을 반영한 CNN 기반 OFDM 동기화 확장 전략

---

## 🎯 배경

기존 논문(*Lightweight 1-D CNN-based Timing Synchronization*)에서는 TDL 기반 채널만을 가정하여 OFDM timing offset (TO) 동기화를 CNN으로 처리함.  
하지만 실제 28GHz mmWave 환경은 다음과 같은 특성이 있어 기존 모델로는 일반화가 어렵다:

- Channel sparsity (few dominant paths)
- Angle dependency (beam alignment critical)
- Short delay spread (few ns)
- PDP variation due to beam misalignment

---

## ✅ 확장 전략 요약

| 확장 항목 | 목적 | 방법 |
|-----------|------|------|
| **1. CDL 기반 CNN 재학습** | mmWave의 현실적 multipath 구조 반영 | 3GPP TR 38.901의 CDL-A/B 채널 사용 |
| **2. 실측 PDP 반영** | 실제 환경 기반 generalization 확보 | Testbed에서 측정한 PDP 기반 TO-label 생성 및 학습 |

---

## 🧪 1. 3GPP CDL 채널 모델 기반 CNN 재학습

### 🔸 CDL 모델 특징

- Cluster Delay Line (CDL): 각 클러스터마다 delay, AoA/AoD 존재
- CDL-A: LOS 환경 (urban micro, mmWave 적용 가능)
- CDL-B: NLOS 환경
- Path 구성: `[delay, power, AoA, AoD]` + Doppler 가능

### 🔧 구현 방법

#### ▸ Python
- [Sionna (NVIDIA)](https://nvlabs.github.io/sionna/): TensorFlow 기반 CDL 시뮬레이터
- PyTorch에서도 delay/angle 기반 CDL 모델 수동 구성 가능

#### ▸ MATLAB
- `nrCDLChannel` 함수 사용 (5G Toolbox)
- `NRChannelModel = nrCDLChannel('CDL-A')`

---

## 📂 2. 실측 PDP 기반 시뮬레이션 및 학습

### 📌 절차

1. **28GHz Testbed에서 PDP 측정**
   - UPA 기반 beamforming 후 각 beam에 대해 PDP 추출
   - 저장 형태 예시:  
     ```text
     delay(ns)    power(dB)
     0            -3.2
     12.5         -10.1
     22.3         -15.0
     ```

2. **PDP → Impulse Response 변환**
   - \( h(\tau) = \sum h_p \cdot \delta(t - \tau_p) \)
   - Linear scale로 변환: \( h_p = \sqrt{10^{P_dB/10}} \cdot e^{j\phi} \) (랜덤 위상)

3. **TO Ground Truth 생성**
   - `TO = τ_{strongest path}` 또는 PDP 기반 soft label 생성

4. **CNN 학습용 입력 생성**

```python
# Pseudo-code
def generate_training_data(pdp_file, zc):
    h = load_impulse_response(pdp_file)
    r = np.convolve(zc, h, mode='full')
    TO = find_max_energy_delay(h)
    label = make_soft_label(TO)
    return r, label


# 📡 Beam Misalignment을 고려한 CNN 기반 OFDM 동기화 확장

---

## 🔍 배경: 기존 논문 구조

- 논문: *Lightweight 1-D CNN-based Timing Synchronization for OFDM Systems with CIR Uncertainty*
- 목표: multipath-induced TO 추정 문제를 CNN classification 문제로 모델링
- 사용 채널: Exponential PDP, TDL-A/B/C (3GPP 38.901)
- 고려 요소:
  - Multipath delay spread
  - CIR uncertainty
  - CFO (Carrier Frequency Offset)
- **미포함 요소**:
  - Doppler spread
  - Beam misalignment

---

## ⚠️ Beam Misalignment를 도입하면 발생하는 문제

| 요소 | 영향 |
|------|------|
| 📡 Tx/Rx Beam misalignment | Path gain과 첫 도착 경로 지연이 왜곡됨 |
| ⏱ TO 위치 결정 | 첫 경로의 강도 약화 또는 상실 → detection 실패 |
| 🌀 Doppler shift | Beam angle과 velocity가 복합적으로 Doppler 분포를 결정 |
| 🧠 CNN 학습 난이도 | 동일 입력에서 TO가 다르게 나타남 → generalization 악화 |

---

## 🚨 문제 복잡도 증가 요약

| 추가 조건 | 증가하는 변수 (DoF) |
|------------|----------------------|
| Beam misalignment | Tx/Rx 각도 (`θ_tx`, `θ_rx`), beamwidth, array gain |
| Doppler effect | 각 경로별 `f_D`, 이동속도, 방향 |
| Channel uncertainty | PDP profile (η), path 수, delay spread |
| ⇒ Total DoF | ≥ 6개 이상, joint distribution 학습 필요 |

---

## 🧠 CNN Sync 확장을 위한 전략

### ✅ 1. Curriculum Learning
- Stage-wise 학습: aligned → misaligned → fast-fading 순차 학습
- → CNN이 안정적으로 feature extraction을 유지하도록 유도

### ✅ 2. Input에 Beam Angle 정보 추가
- Input = `[signal, θ_tx, θ_rx]`
- → CNN이 입력 채널의 angular condition을 인식하고 판단

### ✅ 3. Validity-aware Output 구조
- Output: `p(TO)`, `p(validity)`
  - TO: softmax 또는 soft-regression
  - Validity: "이번 프레임에서 유효한 TO가 존재하는가?"

### ✅ 4. Label 구조 확장
- 기존 one-hot/soft-label → `soft label + confidence mask`
- 예시:
  ```python
  t_i = gaussian_soft_label(center=TO, sigma=delay_spread)
  v_i = 1 if SNR > threshold and beam aligned else 0

# 📱 Beam Misalignment in 3GPP mmWave NR: 리뷰 및 기술 분석

> **출처**: Noè Bernadas i Busquets et al., "Beam Misalignment in 3GPP mmWave NR", 2025

---

## 🧐 개요: 무엇을 제안했는가?

이 노무를 3GPP NR 기반 mmWave 시스템에서 발생하는 **Beam Misalignment** 현상을 수학적으로 모델링하고, 실제 시스템 파라미터 기반으로 **long-term 성능 영향**을 분석한 노무다.

- Poisson 기반의 이동성 모델로 UE 및 BS의 misalignment 발생 확률을 계산
- SSB(Synchronization Signal Block) 스윙피드 타임링을 반영한 **beam 관리 시간 모델** 제시
- 전체 시스템의 **beamforming gain 손실, misalignment 시간, 비율**을 포함한 포함 수습 시스템 품질 분석

---

## 🤩 시스템 모델링 요약

### 🔸 Misalignment 발생 확률
Poisson process 기반으로, UE와 BS의 misalignment 발생 확률:

<p><strong>p<sub>M</sub><sup>(i)</sup> = 1 − e<sup>−β<sup>(i)</sup>·τ</sup>, &nbsp;&nbsp;&nbsp; i ∈ {BS, UE}</strong></p>

- β: misalignment 발생 rate
- τ: 관찰 시간 윈두

### 🔸 Beam sweeping 타임링
- SSB는 4 OFDM 심볼 길이, SSB 버시트는 주기적으로 전송<br>
- 총 sweeping 시간:
<p><strong>T<sub>sweep</sub> = T<sub>sweep,c</sub> + T<sub>sweep,r</sub></strong></p>
<p><strong>&tau;<sub>sweep</sub> = &lceil;T<sub>sweep</sub> / &tau;<sub>SS</sub>&rceil; &middot; &tau;<sub>SS</sub></strong></p>

### 🔸 Misalignment 지속 시간
<p><strong>
E[T<sub>M</sub>] = &tau;<sub>sweep</sub>/2 + (1 - 1/N<sub>sweep</sub>)T<sub>SS</sub> + (1/N<sub>sweep</sub>) T<sub>sweep,r</sub> + T<sub>proc</sub>
</strong></p>

### 🔸 Overlapping Misalignment (BS & UE 동시 오류)
<p><strong>
E[T<sup>BU</sup><sub>M</sub>] = E[T<sup>BS</sup><sub>M</sub>] + E[(T<sup>UE</sup><sub>M</sub>)<sup>2</sup>] / (2 E[T<sup>BS</sup><sub>M</sub>])
</strong></p>
<p>또는 규일 분포 가정 시: <strong>E[T<sub>overlap</sub>] = (5/3) E[T<sub>M</sub>]</strong></p>

### 🔸 Misalignment Time Fraction
<p><strong>&gamma;<sup>(i)</sup> = &beta;<sup>(i)</sup> &middot; E[T<sub>M</sub><sup>(i)</sup>], &nbsp;&nbsp; i &isin; {BS, UE}</strong></p>
<p><strong>&gamma;<sub>total</sub> = &gamma;<sub>BS</sub> + &gamma;<sub>UE</sub> - &gamma;<sub>BS</sub>&middot;&gamma;<sub>UE</sub></strong></p>

---

## 📊 성능 평가 요약

### ▶ Fig. 3: 평균 Misalignment 지속 시간 (Γ) vs. BS 빔 수
- BS 빔 수 증가 → sweeping 시간 증가 → 평균 misalignment 시간 Γ 선형 증가
- SCS가 높을수록 sweep duration 감소 → Γ 감소
- SSB 자원 제한 → step-wise 증가 현상 발생

📌 **설계 인사이트**:
- beam 수 증가 시 sweeping overhead 증가에 주의 필요
- 높은 SCS 및 짧은 sweep 주기 설계가 효과적

### ▶ Fig. 4: Misalignment Fraction (γ_total) vs. BS 빔 수, UE 속도
- UE 속도 ↑ or 빔 수 ↑ → γ_total 급격히 증가
- 예: v = 8 m/s, N_BS > 80 → γ_total ≈ 1 (거의 항상 misaligned)
- ISD의 영향은 비교적 작음

📌 **설계 인사이트**:
- 빠른 UE에는 짧은 sweeping 주기 또는 dynamic tracking 필요

### ▶ Fig. 5: 평균 Beamforming Gain vs. BS 빔 수
- 빔 수 증가 시 gain ↑ → 일정 임계점 이후 misalignment에 의한 손실 우세 → gain 감소
- turning point는 UE 속도가 빠를수록 더 빨리 나타남

📌 **설계 인사이트**:
- mobility-aware 빔 수 설정 필요
- 최적의 빔 수 존재 (속도에 따라 달라짐)

---

## ✅ 결론 요약

- 본 논문은 Poisson 이동성 + 3GPP SSB 타이밍 구조를 통합한 정량적 beam misalignment 분석 프레임워크를 제시함
- 시스템 파라미터 (beam 수, UE 속도, SSB 주기 등)의 변화가 성능에 미치는 영향을 정량적으로 분석 가능
- mobility-aware 설계를 위한 실용적인 설계 지표 제공

📌 **활용 가능성**:
- mmWave/THz 시스템에서 beamforming 구조 설계 시 SSB sweeping, beam width, tracking 주기 설정에 실용적으로 활용 가능

# 📱 Beam Misalignment in 3GPP mmWave NR: 리뷰 및 기술 분석

> **출처**: Noè Bernadas i Busquets et al., "Beam Misalignment in 3GPP mmWave NR", 2025

---

## 🧐 개요: 무엇을 제안했는가?

이 노무를 3GPP NR 기반 mmWave 시스템에서 발생하는 **Beam Misalignment** 현상을 수학적으로 모델링하고, 실제 시스템 파라미터 기반으로 **long-term 성능 영향**을 분석한 노무다.

- Poisson 기반의 이동성 모델로 UE 및 BS의 misalignment 발생 확률을 계산
- SSB(Synchronization Signal Block) 스윙피드 타임링을 반영한 **beam 관리 시간 모델** 제시
- 전체 시스템의 **beamforming gain 손실, misalignment 시간, 비율**을 포함한 포함 수습 시스템 품질 분석

---

## 🤩 시스템 모델링 요약

### 🔸 Misalignment 발생 확률
Poisson process 기반으로, UE와 BS의 misalignment 발생 확률:

<p><strong>p<sub>M</sub><sup>(i)</sup> = 1 − e<sup>−β<sup>(i)</sup>·τ</sup>, &nbsp;&nbsp;&nbsp; i ∈ {BS, UE}</strong></p>

- β: misalignment 발생 rate
- τ: 관찰 시간 윈두

### 🔸 Beam sweeping 타임링
- SSB는 4 OFDM 심볼 길이, SSB 버시트는 주기적으로 전송<br>
- 총 sweeping 시간:
<p><strong>T<sub>sweep</sub> = T<sub>sweep,c</sub> + T<sub>sweep,r</sub></strong></p>
<p><strong>&tau;<sub>sweep</sub> = &lceil;T<sub>sweep</sub> / &tau;<sub>SS</sub>&rceil; &middot; &tau;<sub>SS</sub></strong></p>

### 🔸 Misalignment 지속 시간
<p><strong>
E[T<sub>M</sub>] = &tau;<sub>sweep</sub>/2 + (1 - 1/N<sub>sweep</sub>)T<sub>SS</sub> + (1/N<sub>sweep</sub>) T<sub>sweep,r</sub> + T<sub>proc</sub>
</strong></p>

### 🔸 Overlapping Misalignment (BS & UE 동시 오류)
<p><strong>
E[T<sup>BU</sup><sub>M</sub>] = E[T<sup>BS</sup><sub>M</sub>] + E[(T<sup>UE</sup><sub>M</sub>)<sup>2</sup>] / (2 E[T<sup>BS</sup><sub>M</sub>])
</strong></p>
<p>또는 규일 분포 가정 시: <strong>E[T<sub>overlap</sub>] = (5/3) E[T<sub>M</sub>]</strong></p>

### 🔸 Misalignment Time Fraction
<p><strong>&gamma;<sup>(i)</sup> = &beta;<sup>(i)</sup> &middot; E[T<sub>M</sub><sup>(i)</sup>], &nbsp;&nbsp; i &isin; {BS, UE}</strong></p>
<p><strong>&gamma;<sub>total</sub> = &gamma;<sub>BS</sub> + &gamma;<sub>UE</sub> - &gamma;<sub>BS</sub>&middot;&gamma;<sub>UE</sub></strong></p>

---

## 📊 성능 평가 요약

### ▶ Fig. 3: 평균 Misalignment 지속 시간 (Γ) vs. BS 빔 수
- BS 빔 수 증가 → sweeping 시간 증가 → 평균 misalignment 시간 Γ 선형 증가
- SCS가 높을수록 sweep duration 감소 → Γ 감소
- SSB 자원 제한 → step-wise 증가 현상 발생

📌 **설계 인사이트**:
- beam 수 증가 시 sweeping overhead 증가에 주의 필요
- 높은 SCS 및 짧은 sweep 주기 설계가 효과적

### ▶ Fig. 4: Misalignment Fraction (γ_total) vs. BS 빔 수, UE 속도
- UE 속도 ↑ or 빔 수 ↑ → γ_total 급격히 증가
- 예: v = 8 m/s, N_BS > 80 → γ_total ≈ 1 (거의 항상 misaligned)
- ISD의 영향은 비교적 작음

📌 **설계 인사이트**:
- 빠른 UE에는 짧은 sweeping 주기 또는 dynamic tracking 필요

### ▶ Fig. 5: 평균 Beamforming Gain vs. BS 빔 수
- 빔 수 증가 시 gain ↑ → 일정 임계점 이후 misalignment에 의한 손실 우세 → gain 감소
- turning point는 UE 속도가 빠를수록 더 빨리 나타남

📌 **설계 인사이트**:
- mobility-aware 빔 수 설정 필요
- 최적의 빔 수 존재 (속도에 따라 달라짐)

---

## ✅ 결론 요약

- 본 논문은 Poisson 이동성 + 3GPP SSB 타이밍 구조를 통합한 정량적 beam misalignment 분석 프레임워크를 제시함
- 시스템 파라미터 (beam 수, UE 속도, SSB 주기 등)의 변화가 성능에 미치는 영향을 정량적으로 분석 가능
- mobility-aware 설계를 위한 실용적인 설계 지표 제공

📌 **활용 가능성**:
- mmWave/THz 시스템에서 beamforming 구조 설계 시 SSB sweeping, beam width, tracking 주기 설정에 실용적으로 활용 가능
