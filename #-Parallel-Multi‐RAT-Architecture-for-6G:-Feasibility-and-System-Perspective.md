## 1. Background and Motivation

- 현재의 Multi-RAT 구조는 LTE + 5G 수준의 "공존" 문제 해결에 머무르고 있음.
- 그러나 6G 시대에는 THz, mmWave, Sub-6GHz, Wi-Fi, V2X 등 복수의 무선 접속 기술을 **병렬로 동시에 운용**할 필요성이 증가함.
- 특히 자율주행 차량, 드론, 산업용 로봇은 서로 다른 QoS 요구사항을 만족하는 독립적 RAT stack이 필요함.
- 기존처럼 리소스를 공유하는 구조는 latency interference, resource conflict 등의 문제 발생.

## 2. 핵심 Insight

- 단말의 모든 RAT을 하나의 HW로 억지 통합하는 것보다, **병렬 baseband + RF 구조로 분리 운용하는 것이 효율적**.
- Sub-6GHz와 mmWave/THz는 waveform, numerology, antenna, beamforming 방식이 전혀 다름 → 공통 모듈화 어려움.
- Safety traffic (V2X)와 bulk data (map update)는 **QoS isolation이 핵심**.

## 3. Target Use Cases

| Use Case | RAT 1 | RAT 2 | 이유 |
|----------|-------|-------|------|
| 자율주행 차량 | 5G NR-V2X | 6G THz | 저지연 안전 채널 + 고속 맵 다운로드 |
| 드론 | Sub-6GHz | THz | 제어 채널 + 영상 스트리밍 |
| 산업용 로봇 | WiFi | 6G | local 제어 + 클라우드 offload |

## 4. Architecture Proposal

- **Multi-RAT 병렬 구조**
  - 각 RAT별 독립 baseband pipeline 구성
  - 별도 RF path 및 beamforming 유닛 배치
  - MAC scheduler 또한 독립 운용, 혹은 cross-coordination logic 배치

- **Advantages**
  - Latency isolation
  - Scheduling independence
  - High throughput 유지

- **Challenges**
  - HW resource 증가
  - Thermal, power constraint

## 5. 논문 구성안 (Skeleton)

- **Title**: On the Hardware Feasibility of Parallel Multi-RAT Architectures for 6G Vehicular and Aerial Terminals
- **Sections**:
  - Introduction
  - Related Work
  - Use Case Analysis
  - Architecture Proposal
  - Simulation Results
  - FPGA Resource Estimation (optional)
  - Conclusion

## 6. 향후 계획 및 발전 방향

- 논문 1: 병렬 구조의 feasibility 논증
- 논문 2: FPGA 기반 reference 구현
- 특허 1: cross-RAT scheduling interface 및 isolation 방법
- 스타트업: Multi-RAT edge 단말 reference architecture

## 7. 결론

> 단일 Multi-RAT 통합 아키텍처는 6G의 복잡한 요구사항에 대응하기 어려움.  
> 병렬 RAT 아키텍처는 차세대 고신뢰 단말에서 핵심적인 구조가 될 것.
