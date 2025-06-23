
# OTFS와 OFDM Synchronizer의 관계

## 🔗 요약

| 항목 | OFDM Synchronizer | OTFS와의 관계 |
|------|--------------------|----------------|
| **기반 변조** | Time-Frequency (TF) 도메인의 OFDM | OTFS는 TF에 매핑 후 Delay-Doppler (DD) 도메인 처리 |
| **Sync 대상** | CFO, STO, Symbol Boundary | OTFS도 여전히 Sync 필요 (특히 Zak transform 이전) |
| **Sync 방식** | Schmidl-Cox, Zadoff-Chu, ML 기반 등 | 일부 재활용 가능, 하지만 최적 위치는 DD 도메인 기준 |
| **CNN 기반 구조** | TF domain에서 peak detection, CFO estimation 등 | 동일 구조를 DD domain으로 확장 가능 |
| **수신기 구조** | FFT, Equalizer, Demod, Decoder | OTFS는 Zak Transform → DD Equalizer → Inverse TF |
| **현재 연구와의 연결점** | CNN-based timing/corr detector | OTFS에서도 sync 문제 존재 → Messi 구조 재사용 가능 |

---

## 🧠 구체적 연결점

### 1. OTFS도 여전히 Synchronization 필요

- OTFS 구조: Delay-Doppler Symbol → ISFFT → TF Symbol → IFFT → DAC
- FFT 기반 구조 포함
- Symbol boundary, CFO, STO, frame detection 문제 여전히 존재

✅ CNN-based synchronizer는 OTFS에도 사용 가능/확장 가능

---

### 2. 도메인 이동에 따른 구조적 대응

| 문제 | OFDM (TF domain) | OTFS (DD domain) |
|------|------------------|------------------|
| STO | Schmidl-Cox, SCNN | Zak transform 직전 위치 추정 필요 |
| CFO | Correlator, ML | TF domain에서 추정하거나 Zak 이후 보정 |
| Frame Detection | preamble 기반 detection | Delay-Doppler preamble 사용 가능 |
| Fine Timing | OFDM peak 또는 soft-label 기반 CNN | DD peak detection (soft labeling 가능) |

---

### 3. 현재 구조의 확장 가능성

- Input: Time-domain → Zak 또는 TF domain
- Target: DD peak or STO
- Output: 2D heatmap or 1D timing offset

---

## 🔭 확장 전략

1. **현재**: OFDM Synchronizer CNN (TF domain)
2. **중기**: Delay-Doppler domain CNN 학습
3. **장기**: OTFS용 CNN-based Synchronizer + CE 통합

논문 아이디어:
- “CNN-based Synchronization for OFDM over Beam-Misaligned Channels”
- “Transferable Synchronization Architecture for OTFS via Domain Adaptation”
- “DD-CNN: Delay-Doppler Neural Synchronizer for Gbps OTFS Modems”

---

## ✅ 결론

> OTFS는 OFDM과 구조는 다르지만 Synchronization 문제는 유사하며,  
> 현재 OFDM Synchronizer 연구는 OTFS로 자연스럽게 확장 가능하다.
