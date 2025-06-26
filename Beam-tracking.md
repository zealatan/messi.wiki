# Transformer 기반 Beam Tracking 설계 개요

## 🎯 목표

- 시간 흐름에 따라 변화하는 **Tx/Rx 빔 조합**과 **측정 metric (RSS/SNR 등)**의 시퀀스를 기반으로
- 미래 또는 현재의 최적 빔 조합을 Transformer를 이용하여 예측 (beam tracking)

---

## ✅ 문제 정의

- 입력: 시간 순서로 수집된 beam sweeping 정보
  - 예: `[(Tx=5°, Rx=20°, RSS=-12dB), (Tx=10°, Rx=25°, RSS=-9dB), ...]`
- 출력: 다음 시점의 최적 빔 조합 또는 전체 beam 조합의 metric 분포

---

## ✅ 입력 및 출력 설계

### 🔹 입력 포맷

**Option 1: Sequence 기반 입력**
- 각 입력: `[Tx_angle_idx, Rx_angle_idx, metric]`
- 각 요소는 embedding vector로 변환

**Option 2: Spectrogram-like 2D beam map**
- 시간 순서대로 Tx-Rx 조합을 2D 이미지로 표현
- 시간 축으로 stack → 3D 텐서 (T x Tx x Rx)

---

### 🔹 출력 포맷

| 목적 | 출력 | Loss |
|------|------|------|
| 최적 빔 조합 | Tx/Rx index (class) | CrossEntropy |
| soft beam map | 2D softmax over Tx x Rx | KL-divergence |
| metric 예측 | RSS/SNR (float) | MSE |

---

## ✅ Transformer 구조 선택

| 구조 | 특성 | 활용 예 |
|------|------|---------|
| Transformer Encoder | 시계열 관계 학습 | 일반 beam tracking |
| Encoder-Decoder | 미래 시점 예측 | autoregressive 방식 |
| Spatio-Temporal Transformer | 시간 + 공간 동시 처리 | 2D beam map 입력 |

**추천 구조:**
- `"BeamFormerFormer"` 스타일 구조
- Embedding + Transformer Encoder + beam map 예측 head

---

## ✅ 예시 PyTorch 구조

```python
class BeamFormerTransformer(nn.Module):
    def __init__(self):
        super().__init__()
        self.angle_embedding = nn.Embedding(num_angles, d_model)
        self.metric_proj = nn.Linear(1, d_model)
        self.transformer = nn.TransformerEncoder(...)
        self.output = nn.Linear(d_model, num_tx_rx)  # flattened 2D beamspace

    def forward(self, tx_idx, rx_idx, metric):
        x = self.angle_embedding(tx_idx) + self.angle_embedding(rx_idx) + self.metric_proj(metric)
        x = self.transformer(x)
        return self.output(x[-1])  # next beam prediction
