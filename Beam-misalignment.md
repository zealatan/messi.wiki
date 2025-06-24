# 📡 Beam Misalignment in 3GPP mmWave NR: 리뷰 및 기술 분석

> **출처**: Noè Bernadas i Busquets et al., "Beam Misalignment in 3GPP mmWave NR", 2025

---

## 🧠 개요: 무엇을 제안했는가?

이 논문은 3GPP NR 기반 mmWave 시스템에서 발생하는 **Beam Misalignment** 현상을 수학적으로 모델링하고, 실제 시스템 파라미터 기반으로 **long-term 성능 영향**을 분석한 논문이다.

- Poisson 기반의 이동성 모델로 UE 및 BS의 misalignment 발생 확률을 계산
- SSB(Synchronization Signal Block) 스위핑 타이밍을 반영한 **beam 관리 시간 모델** 제시
- 전체 시스템의 **beamforming gain 손실, misalignment 시간, 비율**을 폐쇄형 수식으로 분석

---

## 🧩 시스템 모델링 요약

### 🔸 Misalignment 발생 확률
Poisson process 기반으로, UE와 BS의 misalignment 발생 확률:

<p>
  <strong>p<sub>M</sub><sup>(i)</sup> = 1 − e<sup>−β<sup>(i)</sup>·τ</sup>, &nbsp;&nbsp;&nbsp; i ∈ {BS, UE}</strong>
</p>

- β: misalignment 발생 rate
- τ: 관찰 시간 윈도우

### 🔸 Beam sweeping 타이밍
- SSB는 4 OFDM 심볼 길이, SSB 버스트는 주기적으로 전송
- 총 sweeping 시간:
<p><strong>T<sub>sweep</sub> = T<sub>sweep,c</sub> + T<sub>sweep,r</sub></strong></p>
<p><strong>&tau;<sub>sweep</sub> = &lceil;T<sub>sweep</sub> / &tau;<sub>SS</sub>&rceil; &middot; &tau;<sub>SS</sub></strong></p>


### 🔸 Misalignment 지속 시간
<p>
<strong>
E[T<sub>M</sub>] = &tau;<sub>sweep</sub>/2 + (1 - 1/N<sub>sweep</sub>)T<sub>SS</sub> + (1/N<sub>sweep</sub>) T<sub>sweep,r</sub> + T<sub>proc</sub>
</strong>
</p>


### 🔸 Overlapping Misalignment (BS & UE 동시 오류)
<p>
<strong>
E[T<sup>BU</sup><sub>M</sub>] = E[T<sup>BS</sup><sub>M</sub>] + E[(T<sup>UE</sup><sub>M</sub>)<sup>2</sup>] / (2 E[T<sup>BS</sup><sub>M</sub>])
</strong>
</p>
<p>
또는 균일 분포 가정 시: <strong>E[T<sub>overlap</sub>] = (5/3) E[T<sub>M</sub>]</strong>
</p>


### 🔸 Misalignment Time Fraction
<p><strong>&gamma;<sup>(i)</sup> = &beta;<sup>(i)</sup> &middot; E[T<sub>M</sub><sup>(i)</sup>], &nbsp;&nbsp; i &isin; {BS, UE}</strong></p>
<p><strong>&gamma;<sub>total</sub> = &gamma;<sub>BS</sub> + &gamma;<sub>UE</sub> - &gamma;<sub>BS</sub>&middot;&gamma;<sub>UE</sub></strong></p>


---

## 📊 수치 결과 요약

### ▶ Fig. 3 - 평균 misalignment 시간 (Γ)
- BS 빔 수가 많아질수록 sweeping 조합 수 증가 → Misalignment 시간 ↑
- 고 Subcarrier Spacing (SCS = 480, 960kHz) → 빠른 sweep → 시간 ↓

### ▶ Fig. 4 - Misalignment 비율 (γ_total)
- 빠르게 움직이는 UE, 좁은 빔 → γ_total ↑↑
- Inter-site distance (ISD)는 상대적으로 영향 적음

### ▶ Fig. 5 - 평균 Beamforming Gain
\[
E[G] = (1−η_{\text{OH}}) \prod_{i∈\{BS,UE\}} \left((1−γ^{(i)}) G^{(i)}_{\text{main}} + γ^{(i)} G^{(i)}_{\text{side}}\right)
\]

- 빔 수 증가 → Gain ↑ → 어느 순간 이후 misalignment 손실이 우세해 Gain ↓

---

## 📘 논문 리뷰 관점

| 항목 | 평가 |
|------|------|
| **Originality** | 기존 시뮬레이션 기반 연구를 넘어서 정량적 모델 제시 |
| **Modeling** | Poisson 이동성 + 3GPP-compliant SSB 시간 구조 통합 |
| **Limitation** | P2/P3 refinement, dynamic BF, fading/noise 미고려 |
| **유용성** | CNN 기반 sync 블록의 성능을 **beam misalignment 환경**에서 테스트할 수 있는 채널 모델로 활용 가능 |

---

## 🤖 CNN 기반 OFDM 동기화 연구와의 연계

| 항목 | 본 논문 | Messi의 CNN 동기화기 |
|------|----------|------------------|
| 핵심 대상 | Beam 방향 오류 (공간) | 타이밍 오차 (시간) |
| 모델링 | Stochastic Geometry + Timing | Tag + Metric 기반 CNN |
| 공통점 | Misalignment → 성능 저하 | 동기화 실패 → BER 상승 |
| 연계성 | Beam misaligned 환경에서 CNN 성능 측정 가능 | ✅ CNN robustness 평가 가능 |

---

## 📌 적용 아이디어

1. 본 논문의 Poisson misalignment 모델을 기반으로
2. CNN-based 동기화기 시뮬레이터에 **label corruption** 요소로 삽입
3. Misaligned 상태에서의 peak suppression, trigger delay를 학습하거나 평가

---

## 📎 참고 문헌 (선택)

- [7] M. Giordani et al., “A Tutorial on Beam Management for 3GPP NR at mmWave Frequencies,” IEEE Comm. Surveys & Tutorials, 2019.
- [11] S.S. Kalamkar et al., “Beam Management in 5G: A Stochastic Geometry Analysis,” IEEE TWC, 2022.

---

## ✅ 결론

이 논문은 mmWave 시스템에서 beam misalignment의 시간적/공간적 영향을 수학적으로 정량화한 고급 분석 프레임워크를 제공하며, **CNN 기반 Receiver 개발** 시 **실제적인 Beam 오류 환경을 반영한 학습 및 평가**에 활용할 수 있다.

