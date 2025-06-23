
# 📘 RF Tile ↔ Memory Copy IP 연결 가이드 (ZCU216 기준)

이 문서는 ZCU216 RFSoC 보드에서 Verilog 기반 Memory Copy IP를 RF Tile과 연결하는 방법을 설명합니다. 핵심 구성은 RF Tile → CDC FIFO → Memory Copy IP → DRAM, 그리고 역방향으로도 지원됩니다.

---

## 🧱 1. RF Tile 설정 (Vivado IP Integrator)

### RFDC IP 설정
- **Sampling rate**: 2.048 GSPS 또는 원하는 속도
- **Mixer 설정**: RF → BB 변환 (Digital Down Conversion)
- **Output Interface**: AXI4-Stream (Slave)
- **Tiles/Channels 활성화**: 필요한 ADC/DAC 개수 선택

---

## 🔌 2. CDC 설계 (Clock Domain Crossing)

RFDC 클럭과 PL의 `ap_clk`가 다르므로 AXI-Stream CDC 필요

| 방법             | 설명                                              |
|------------------|---------------------------------------------------|
| AXIS Clock Converter | Xilinx 제공 IP, 자동 CDC                      |
| Custom FIFO (`matbi_sync_fifo`) | 직접 설계한 FIFO 활용 가능, `wr_rst_busy` 등 확인 필요 |

---

## 🔄 3. Memory Copy IP 포트 연결

### 주요 포트 요약
- **입력**: `in_r_dout`, `in_r_empty_n`, `in_r_read`
- **출력**: `out_r_din`, `out_r_write`, `out_r_full_n`

### 연결 흐름
```text
RFDC ADC → CDC FIFO → in_r_* of IP
out_r_* of IP → CNN IP or DAC
```

---

## ⚙️ 4. PS 제어를 위한 AXI-Lite 설정

AXI-Lite 인터페이스를 통해 다음과 같은 파라미터 제어 가능:

| 레지스터           | 기능 |
|--------------------|------|
| `rdma_mem_ptr`     | Read 시작 주소 |
| `rdma_transfer_byte` | Read 크기 |
| `wdma_mem_ptr`     | Write 시작 주소 |
| `wdma_transfer_byte` | Write 크기 |
| `ap_start`         | IP 시작 트리거 |

#### Vitis 제어 코드 예시
```c
Xil_Out32(BASE_ADDR + 0x10, 0x80000000); // Read 주소
Xil_Out32(BASE_ADDR + 0x14, 4096);       // Read 크기
Xil_Out32(BASE_ADDR + 0x00, 1);          // 시작
```

---

## 🧪 5. 루프백 및 CNN 삽입 구조

- RFDC ADC → FIFO → IP → DRAM
- DRAM → IP → CNN → DAC

---

## 📈 시스템 연결 구조

```mermaid
flowchart TD
  A[RFDC Tile ADC s_axis] --> B[CDC FIFO]
  B --> C[DMA Wrapper in_r_*]
  C --> D[DDR Write via AXI4]
  D --> E[DDR Read]
  E --> F[DMA Wrapper out_r_*]
  F --> G[CNN or Processing IP]
  G --> H[DDR Write]
  H --> I[RFDC Tile DAC m_axis]
```

---

> 작성자: Messi  
> 용도: ZCU216 RFSoC 기반 Neural Synchronizer 및 Data Path 구성

# 🔌 RF Tile ↔ DMA IP 직접 연결 구조 설계 (ZCU216 기준)

이 문서는 ZCU216 RFSoC의 RF Tile (ADC/DAC)을 Custom DMA IP와 직접 AXI4-Stream으로 연결하는 구조를 설명합니다. 중간에 PS나 PL의 다른 블록 없이 RF 데이터 스트림을 CNN/OFDM IP에 바로 연결하기 위한 설계입니다.

---

## 📡 시스템 개요

```mermaid
flowchart TD
  A[RFDC Tile ADC s_axis] --> B[CDC FIFO or AXIS Clock Converter]
  B --> C[DMA Wrapper AXI4-Stream Slave]
  C --> D[DDR Write via AXI4]
  D --> E[DDR Read]
  E --> F[DMA Wrapper AXI4-Stream Master]
  F --> G[CNN or Processing IP]
  G --> H[DDR Write]
  H --> I[RFDC Tile DAC m_axis]
```

---

## 🎯 구성 요소 설명

| 블록 | 설명 |
|------|------|
| RFDC Tile ADC | 2.048GSPS 샘플링된 I/Q 데이터 제공 |
| CDC FIFO / AXIS Clock Converter | RFDC와 DMA IP 간 클럭 도메인 crossing |
| DMA Wrapper | RDMA/WDMA FSM + AXI4-Lite 제어 + AXI4-MM 연결 |
| DDR Memory | High-speed buffering 및 CNN inference 결과 저장 |
| CNN or Processing IP | OFDM Sync, CNN 등 사용자 정의 블록 |
| RFDC Tile DAC | 최종 파형 출력 |

---

## 🧱 Vivado IP Integrator 구성 순서

1. **RFDC Wizard 설정**
   - 1 or 2 channel ADC/DAC
   - AXI4-Stream output mode
   - Internal Mixer 사용 (RF → IF or BB)
   - DDC/DUC 옵션 설정

2. **CDC (AXI Clock Converter)**
   - RFDC 출력 클럭과 PL 클럭 간 도메인 연결
   - AXIS Clock Converter IP 사용

3. **DMA Wrapper IP**
   - 직접 구현 또는 기존 IP 기반
   - AXI4-Stream + AXI4-MM + AXI4-Lite 구성

4. **DDR 연결**
   - ZCU216 DDR Memory Controller와 직접 연결 (AXI SmartConnect 권장)

5. **CNN IP 또는 PL 가속기**
   - AXI4-Stream 기반 CNN inference 블록 연결

---

## ⚠️ 설계시 주의사항

- RFDC Tile과 DMA Wrapper 간 클럭이 다르면 반드시 CDC 필요
- AXI4-Stream 경로는 TVALID/TREADY handshake가 지연 없이 이어져야 함
- DDR controller의 bandwidth (e.g., HP port) 확인 필수
- DMA IP는 버스트 길이(`AWLEN`/`ARLEN`) 및 alignment 설정 필요

---

## 🧪 테스트 전략

| 테스트 항목 | 방법 |
|-------------|------|
| Data Throughput | ILA로 TDATA 관찰, DDR read/write 속도 측정 |
| Frame Drop 확인 | TLAST 및 TVALID 핸드셰이크 분석 |
| Synchronization Trigger | GPIO or PS에서 `ap_start` 제어 |
| RF Loopback 실험 | ADC 입력을 DAC으로 송출하여 end-to-end 검증 |

---

## 📚 참고 문서

- [UG1390 ZCU216 User Guide](https://docs.xilinx.com/)
- [PG269 RFDC Wizard](https://docs.xilinx.com/)
- [PG085 AXI4-Stream Interconnect](https://docs.xilinx.com/)
- [PG153 AXI DMA](https://docs.xilinx.com/)

---

> 작성자: Messi  
> 목적: CNN 기반 OFDM Synchronization 구조 설계 실현




# ✅ DDR 입출력 정합성 테스트 (DDR I/O Consistency Test)

이 문서는 RFSoC 기반 시스템에서 AXI4 Master 인터페이스를 통한 DRAM Write/Read 정합성을 검증하는 실험 절차를 설명합니다.

## 🎯 테스트 목적

- DDR로 Write한 데이터가 정확히 Read되는지 확인
- RDMA (Read DMA), WDMA (Write DMA) 경로의 정합성 확인
- CNN 삽입 전 DMA IP 및 DRAM 통신 루틴 점검

---

## 🧪 테스트 시나리오

```mermaid
flowchart TD
  A[PS AXI4-Lite Control Start] --> B[DMA IP Start]
  B --> C[Pattern Generator or BRAM]
  C --> D[Write to DDR AXI4]
  D --> E[Read Back from DDR]
  E --> F[PS Software Verify]
```

---

## 🛠️ 테스트 구성

| 항목 | 설명 |
|------|------|
| Write Source | 내부 Pattern Generator, BRAM, 또는 PS에서 직접 |
| DDR 주소 | `wdma_mem_ptr`, `rdma_mem_ptr` 동일하게 설정 |
| 데이터 길이 | `rdma_transfer_byte` = `wdma_transfer_byte` |
| 비교 방식 | PS에서 두 영역의 메모리 비교 (`memcmp` 또는 직접 확인) |

---

## 🔧 설정 예시 (AXI4-Lite Register)

| 레지스터 | 값 |
|----------|----|
| `wdma_mem_ptr` | 0x8000_0000 |
| `rdma_mem_ptr` | 0x8000_0000 |
| `wdma_transfer_byte` | 1024 |
| `rdma_transfer_byte` | 1024 |
| `ap_start` | 1 |

---

## 🔍 PS 측 검증 코드 예 (C or Python via mmap)

```c
// Pseudo-C Code
uint32_t* ddr_base = mmap(DDR_ADDR);
uint32_t pass = 1;
for (int i = 0; i < 256; i++) {
  if (ddr_base[i] != expected_data[i]) {
    printf("Mismatch at %d: got %08x, expected %08x\n", i, ddr_base[i], expected_data[i]);
    pass = 0;
  }
}
if (pass) printf("DDR Read/Write Match OK!\n");
```

---

## ✅ 체크리스트

- [ ] FIFO underflow / overflow 없음
- [ ] `ap_done` 신호 수신됨
- [ ] Read/Write address 충돌 없음
- [ ] PS에서 `memcmp` 또는 직접 값 비교 OK
- [ ] ILA 상에서 AXI burst 정상 동작 확인

---

## 📎 참고

- [PG080] AXI DMA Product Guide  
- [UG1390] ZCU216 User Guide  
- [Xilinx AXI Verification IP] DDR 테스트용 AXI-MM simulation 가능

---

> 작성자: Messi  
> 목적: RFSoC CNN IP 통합 전 데이터 경로 점검



# 🔌 ZCU216 RF Tile ↔ Custom IP 직접 연결 예시

이 문서는 Xilinx ZCU216 보드에서 RFSoC RF Tile (ADC/DAC)을 AXI4-Stream 기반 사용자 정의 IP에 직접 연결하는 방법을 설명합니다.

---

## 🧱 기본 구성 요소

| 블록 | 설명 |
|------|------|
| **RF Data Converter (RFDC)** | Tile0~Tile3에 ADC/DAC 포함, Mixer/DDC/DUC 기능 |
| **AXI4-Stream 인터페이스** | `s_axis_data`, `m_axis_data` → 직접 연결 가능 |
| **사용자 IP (예: CNN 동기화 IP)** | AXI-Stream Slave 또는 Master 역할 수행 |

---

## 🧩 연결 구성 예시

```mermaid
flowchart TD
  A[RF Tile ADC Channel] -->|s_axis| B[CDC FIFO or Clock Converter]
  B --> C[User IP CNN or DMA Wrapper]
  C -->|m_axis| D[RF Tile DAC Channel]
```

---

## 🛠️ Vivado 설계 단계

### 1️⃣ RFDC IP 설정
- **Sampling rate**: 2.048 GSPS
- **Mixer type**: Complex
- **DDC/DUC**: Enable (IF to BB)
- **Output Data Width**: 128 bits
- **Interface Type**: AXI4-Stream

### 2️⃣ Clock Domain 고려
- RF Tile 클럭: `adc_clk` 또는 `dac_clk` → 일반적으로 >1GHz
- 사용자 IP: 보통 `250 MHz` PL 클럭 사용
- **CDC FIFO 또는 AXIS Clock Converter** 필요

### 3️⃣ HDL 연결 예시

```verilog
// RFDC AXI-Stream → CNN Block (Slave)
.assign cnn_in_tvalid = rfdc_out_tvalid;
.assign rfdc_out_tready = cnn_in_tready;
.assign cnn_in_tdata  = rfdc_out_tdata;

// CNN Block → DAC RFDC (Master)
.assign dac_in_tvalid = cnn_out_tvalid;
.assign cnn_out_tready = dac_in_tready;
.assign dac_in_tdata  = cnn_out_tdata;
```

---

## ⚠️ 주의 사항

- RF Tile output은 **전용 클럭 도메인** → Clock crossing 반드시 필요
- `TREADY`를 항상 확인하고, back-pressure flow 지원해야 함
- `TLAST`는 DUC/DDC에서 자동 생성되지 않음 → optional
- ADC 채널당 128bit 데이터이므로 **데이터 unpack 구조 주의**

---

## 📚 참고 문서

- UG1390: ZCU216 User Guide
- PG269: RFDC v2.5 Product Guide
- PG085: AXI4-Stream Interconnect
- PG080: AXI DMA

---

> 작성자: Messi  
> 목적: RFDC ↔ 사용자 IP 간 직접 연결 기반 CNN/OFDM 구조 설계


# 🧩 RFDC ↔ AXI-Stream CDC 설계 가이드

## 📡 목적
ZCU216 RFSoC에서 RFDC Tile(ADC/DAC)의 출력은 일반적으로 RF 샘플링 도메인 (sysref 기반)에서 동작합니다. 반면 PL 로직은 AXI4-Stream 클럭 도메인 (예: 250MHz)에서 동작하므로, 두 클럭 도메인 간의 안전한 데이터 전송을 위한 CDC(Clock Domain Crossing)가 필요합니다.

---

## ⛓️ 기본 연결 구조

```text
RFDC Tile (sysref domain)
   ↓
[CDC FIFO / Clock Crossing Adapter]
   ↓
AXI4-Stream Slave (PL domain)
```

---

## 🔧 구현 방식

| 방법 | 장점 | 주의점 |
|------|------|--------|
| **Xilinx AXIS Clock Converter IP** | IP 레벨 구현, 빠른 연결 | 설정 시 FIFO depth 고려 |
| **Xilinx CDC FIFO IP** | 쓰기/읽기 클럭 분리 가능 | AXI handshaking은 직접 구현 |
| **수동 FSM 기반 CDC** | 완전 커스터마이즈 가능 | 검증/디버깅 복잡 |

> 대부분의 경우 **AXIS Clock Converter** 사용을 추천하며, Vivado에서 Drag & Drop 가능

---

## 🛠️ 필요한 신호 (AXI4-Stream 기준)

| 신호 | 설명 | CDC 필요 여부 |
|------|------|----------------|
| `TVALID` | 전송 데이터 유효 | ✅ |
| `TREADY` | 수신 가능 상태 | ✅ |
| `TDATA`  | 전송 데이터 | ✅ |
| `TLAST`  | Packet 끝 | ✅ (선택 사항) |

---

## ⚠️ 설계 시 고려사항

- Clock Crossing 시 반드시 metastability 방지 → 2-stage synchronizer or FIFO 사용
- AXI4-Stream은 handshake 기반이므로 `TVALID`/`TREADY` 처리 주의
- FIFO 기반 CDC 시, **overflow** 및 **underflow** 방지 필수
- `ap_rst_n`은 두 도메인에 개별 적용되며 async reset 고려

---

## 🧪 Debug & Verification Tips

- Vivado ILA 삽입 후 `TVALID`, `TREADY`, FIFO 상태 관찰
- FIFO의 `full`, `empty`, `overflow`, `underflow` 플래그 확인
- Reset 타이밍이 양 클럭 도메인에서 일관되게 적용되었는지 확인
- CDC 이후 데이터 정렬이 유지되는지 확인 (샘플 슬라이싱 체크)

---

## 📦 통합 시나리오 예시

```mermaid
flowchart TD
  A[RFDC Tile Output - 2560 MHz] --> B[CDC FIFO or AXIS Clock Converter]
  B --> C[matbi_dma_ip_top - AXI4-Stream Slave]
  C --> D[Stream CNN Core]
  D --> E[DRAM Write - AXI-MM]
```

---

## 📚 참고 문서

- UG1390: ZCU216 User Guide (RFDC 구성)
- PG153: RF Data Converter v2.5 Product Guide
- PG085: AXI4-Stream Interconnect
- PG080: AXI DMA v7.1

---

> 작성자: Messi  
> 목적: RFSoC에서 RFDC ↔ PL 간 CDC 안정적 설계를 위한 실용 가이드


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Customized DMA IP for RFSoC Synchronization</h1>
<p>이 문서는 ZCU216 RFSoC 보드 기반의 OFDM Synchronizer를 설계하기 위한 customized DMA IP 분석 및 시스템 통합 문서입니다. 주어진 IP는 AXI4-Stream과 DRAM 간 데이터 전송을 지원하며, 선택적으로 AXI Stream 경로에 연산 코어를 삽입할 수 있습니다.</p>
<hr>
<h2>🧱 Top-Level 모듈 구조</h2>
<h3><code inline="">matbi_dma_ip_top</code></h3>
<ul>
<li>
<p>시스템 Clock 및 Reset</p>
</li>
<li>
<p>AXI4 Master (m00_axi) → DRAM 연산 지원</p>
</li>
<li>
<p>AXI4-Lite Slave → 제어용 레지스터</p>
</li>
<li>
<p>AXI4-Stream → CNN 입력/출력 연계 가능</p>
</li>
</ul>
<pre><code class="language-text">Top
├── AXI4-Lite Slave Interface (Control)
├── AXI4 Master Interface (DRAM Read/Write)
├── AXI4-Stream Interface
└── matbi_dma_wrapper
     ├── RDMA FSM
     ├── WDMA FSM
     └── Optional Stream Adder or FIFO
</code></pre>
<hr>
<h2>🔌 인터페이스 요약</h2>
<h3>AXI4 Master (<code inline="">m00_axi_*</code>)</h3>
<ul>
<li>
<p>DRAM Read/Write를 위한 Full AXI-MM</p>
</li>
<li>
<p>Burst 지원, QoS, Region, ID/USER 설정 포함</p>
</li>
</ul>
<h3>AXI4-Lite Slave (<code inline="">s_axi_control_*</code>)</h3>
<ul>
<li>
<p>Software에서 제어 가능한 레지스터</p>
</li>
<li>
<p>예: <code inline="">ap_start</code>, <code inline="">ap_done</code>, <code inline="">rdma_mem_ptr</code>, <code inline="">wdma_transfer_byte</code>, <code inline="">value_to_add</code></p>
</li>
</ul>
<h3>AXI4-Stream</h3>
<ul>
<li>
<p><code inline="">in_r_*</code>: CNN 결과 등을 DRAM에 저장 (WDMA)</p>
</li>
<li>
<p><code inline="">out_r_*</code>: DRAM에서 CNN 입력으로 로딩 (RDMA)</p>
</li>
</ul>
<hr>
<h2>📂 주요 레지스터</h2>

레지스터명 | 비트폭 | 기능
-- | -- | --
ap_start | 1 | DMA 시작 트리거
ap_done | 1 | 작업 완료 신호
rdma_mem_ptr | 32 | DRAM Read 시작 주소
rdma_transfer_byte | 32 | Read 크기 설정 (Byte 단위)
wdma_mem_ptr | 32 | DRAM Write 시작 주소
wdma_transfer_byte | 32 | Write 크기 설정 (Byte 단위)
axi00_ptr0 | 32 | 사용자 지정 주소 포인터
value_to_add | 32 | Stream 경로 내 Add 연산 상수


<hr>
<h2>📚 참고</h2>
<ul>
<li>
<p><a href="https://docs.xilinx.com/">UG1390 ZCU216 RFSoC User Guide</a></p>
</li>
<li>
<p><a href="https://developer.arm.com/">AXI4 Spec - ARM AMBA 4</a></p>
</li>
<li>
<p><a href="https://docs.xilinx.com/">Xilinx AXI DMA Guide</a></p>
</li>
</ul>
<hr>
<blockquote>
<p>작성자: Messi<br>
목적: RFSoC 기반 CNN 동기화 구조 설계 및 실험 구현</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>

<html>
<body># 📘 Customized DMA IP for RFSoC Synchronization

이 문서는 ZCU216 RFSoC 보드 기반의 OFDM Synchronizer를 설계하기 위한 customized DMA IP 분석 및 시스템 통합 문서입니다. 주어진 IP는 AXI4-Stream과 DRAM 간 데이터 전송을 지원하며, 선택적으로 AXI Stream 경로에 연산 코어를 삽입할 수 있습니다.

---

## 🧱 Top-Level 모듈 구조

### `matbi_dma_ip_top`

* 시스템 Clock 및 Reset
* AXI4 Master (m00\_axi) → DRAM 연산 지원
* AXI4-Lite Slave → 제어용 레지스터
* AXI4-Stream → CNN 입력/출력 연계 가능

```text
Top
├── AXI4-Lite Slave Interface (Control)
├── AXI4 Master Interface (DRAM Read/Write)
├── AXI4-Stream Interface
└── matbi_dma_wrapper
     ├── RDMA FSM
     ├── WDMA FSM
     └── Optional Stream Adder or FIFO
```

---

## 🔌 인터페이스 요약

### AXI4 Master (`m00_axi_*`)

* DRAM Read/Write를 위한 Full AXI-MM
* Burst 지원, QoS, Region, ID/USER 설정 포함

### AXI4-Lite Slave (`s_axi_control_*`)

* Software에서 제어 가능한 레지스터
* 예: `ap_start`, `ap_done`, `rdma_mem_ptr`, `wdma_transfer_byte`, `value_to_add`

### AXI4-Stream

* `in_r_*`: CNN 결과 등을 DRAM에 저장 (WDMA)
* `out_r_*`: DRAM에서 CNN 입력으로 로딩 (RDMA)

---

## 📂 주요 레지스터

| 레지스터명                | 비트폭 | 기능                    |
| -------------------- | --- | --------------------- |
| `ap_start`           | 1   | DMA 시작 트리거            |
| `ap_done`            | 1   | 작업 완료 신호              |
| `rdma_mem_ptr`       | 32  | DRAM Read 시작 주소       |
| `rdma_transfer_byte` | 32  | Read 크기 설정 (Byte 단위)  |
| `wdma_mem_ptr`       | 32  | DRAM Write 시작 주소      |
| `wdma_transfer_byte` | 32  | Write 크기 설정 (Byte 단위) |
| `axi00_ptr0`         | 32  | 사용자 지정 주소 포인터         |
| `value_to_add`       | 32  | Stream 경로 내 Add 연산 상수 |

---

## 🔁 내부 흐름도

```mermaid
flowchart TD
  A[AXI4-Lite Regs] -->|ap_start| B[DMA Wrapper]
  B -->|RDMA| C1[AXI-MM Read from DRAM]
  C1 -->|Data| D1[Sync FIFO or Adder Core]
  D1 --> E1[out_r_*: AXI Stream]

  B -->|WDMA| F1[in_r_*: AXI Stream]
  F1 -->|Data| G1[AXI-MM Write to DRAM]
```

---

## ⚙️ `#define BYPASS_RDMA_TO_WDMA_DATA`

* **정의됨 (`ifdef`)**: RDMA → FIFO → WDMA
* **정의되지 않음 (`else`)**: RDMA → Adder → FIFO → WDMA

---

## 🎯 사용 예제 시나리오

| 시나리오            | RDMA | 가산기 | FIFO | WDMA |
| --------------- | ---- | --- | ---- | ---- |
| CNN 입력 로딩       | O    | X   | O    | X    |
| CNN 출력 저장       | X    | X   | O    | O    |
| Stream 처리 + 가산기 | O    | O   | O    | O    |

---

## 🧩 확장 포인트

1. **Adder Core 커스터마이징**

   * CNN Threshold 비교, Gain Scaling 등 연산 삽입 가능

2. **Stream FIFO 버퍼 조정**

   * FIFO depth 변경으로 latency 제어 가능

3. **AXI4 Burst 튜닝**

   * `awlen`, `arlen`, `awburst`, `arburst` 조정

4. **AXI4 Stream 연동**

   * RF Tile과 직접 Stream 연결 가능 (Xilinx RFDC 블록)

---

## 🧠 통합 예: RFSoC OFDM Synchronizer

```mermaid
graph TD
  RFDC_ADC -->|AXI4-Stream| matbi_dma_ip_top
  matbi_dma_ip_top -->|DRAM 저장| PS_DDR
  PS_DDR -->|LD| matbi_dma_ip_top
  matbi_dma_ip_top --> CNN
  CNN --> matbi_dma_ip_top -->|DRAM 저장| PS_DDR
```

---

## 📚 참고

* [UG1390 ZCU216 RFSoC User Guide](https://docs.xilinx.com/)
* [AXI4 Spec - ARM AMBA 4](https://developer.arm.com)
* [Xilinx AXI DMA Guide](https://docs.xilinx.com/)

---

> 작성자: Messi
> 목적: RFSoC 기반 CNN 동기화 구조 설계 및 실험 구현

<!--StartFragment--><html><head></head><body><h1>📘 Customized DMA IP for RFSoC Synchronization</h1>
<p>이 문서는 ZCU216 RFSoC 보드 기반의 OFDM Synchronizer를 설계하기 위한 customized DMA IP 분석 및 시스템 통합 문서입니다. 주어진 IP는 AXI4-Stream과 DRAM 간 데이터 전송을 지원하며, 선택적으로 AXI Stream 경로에 연산 코어를 삽입할 수 있습니다.</p>
<hr>
<h2>🧱 Top-Level 모듈 구조</h2>
<h3><code inline="">matbi_dma_ip_top</code></h3>
<ul>
<li>
<p>시스템 Clock 및 Reset</p>
</li>
<li>
<p>AXI4 Master (m00_axi) → DRAM 연산 지원</p>
</li>
<li>
<p>AXI4-Lite Slave → 제어용 레지스터</p>
</li>
<li>
<p>AXI4-Stream → CNN 입력/출력 연계 가능</p>
</li>
</ul>
<pre><code class="language-text">Top
├── AXI4-Lite Slave Interface (Control)
├── AXI4 Master Interface (DRAM Read/Write)
├── AXI4-Stream Interface
└── matbi_dma_wrapper
     ├── RDMA FSM
     ├── WDMA FSM
     └── Optional Stream Adder or FIFO
</code></pre>
<hr>
<h2>🔌 인터페이스 요약</h2>
<h3>AXI4 Master (<code inline="">m00_axi_*</code>)</h3>
<ul>
<li>
<p>DRAM Read/Write를 위한 Full AXI-MM</p>
</li>
<li>
<p>Burst 지원, QoS, Region, ID/USER 설정 포함</p>
</li>
</ul>
<h3>AXI4-Lite Slave (<code inline="">s_axi_control_*</code>)</h3>
<ul>
<li>
<p>Software에서 제어 가능한 레지스터</p>
</li>
<li>
<p>예: <code inline="">ap_start</code>, <code inline="">ap_done</code>, <code inline="">rdma_mem_ptr</code>, <code inline="">wdma_transfer_byte</code>, <code inline="">value_to_add</code></p>
</li>
</ul>
<h3>AXI4-Stream</h3>
<ul>
<li>
<p><code inline="">in_r_*</code>: CNN 결과 등을 DRAM에 저장 (WDMA)</p>
</li>
<li>
<p><code inline="">out_r_*</code>: DRAM에서 CNN 입력으로 로딩 (RDMA)</p>
</li>
</ul>
<hr>
<h2>📂 주요 레지스터</h2>

레지스터명 | 비트폭 | 기능
-- | -- | --
ap_start | 1 | DMA 시작 트리거
ap_done | 1 | 작업 완료 신호
rdma_mem_ptr | 32 | DRAM Read 시작 주소
rdma_transfer_byte | 32 | Read 크기 설정 (Byte 단위)
wdma_mem_ptr | 32 | DRAM Write 시작 주소
wdma_transfer_byte | 32 | Write 크기 설정 (Byte 단위)
axi00_ptr0 | 32 | 사용자 지정 주소 포인터
value_to_add | 32 | Stream 경로 내 Add 연산 상수


<hr>
<h2>🧩 확장 포인트</h2>
<ol>
<li>
<p><strong>Adder Core 커스터마이징</strong></p>
<ul>
<li>
<p>CNN Threshold 비교, Gain Scaling 등 연산 삽입 가능</p>
</li>
</ul>
</li>
<li>
<p><strong>Stream FIFO 버퍼 조정</strong></p>
<ul>
<li>
<p>FIFO depth 변경으로 latency 제어 가능</p>
</li>
</ul>
</li>
<li>
<p><strong>AXI4 Burst 튜닝</strong></p>
<ul>
<li>
<p><code inline="">awlen</code>, <code inline="">arlen</code>, <code inline="">awburst</code>, <code inline="">arburst</code> 조정</p>
</li>
</ul>
</li>
<li>
<p><strong>AXI4 Stream 연동</strong></p>
<ul>
<li>
<p>RF Tile과 직접 Stream 연결 가능 (Xilinx RFDC 블록)</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>🧠 통합 예: RFSoC OFDM Synchronizer</h2>
<pre><code class="language-mermaid">graph TD
  RFDC_ADC --&gt;|AXI4-Stream| matbi_dma_ip_top
  matbi_dma_ip_top --&gt;|DRAM 저장| PS_DDR
  PS_DDR --&gt;|LD| matbi_dma_ip_top
  matbi_dma_ip_top --&gt; CNN
  CNN --&gt; matbi_dma_ip_top --&gt;|DRAM 저장| PS_DDR
</code></pre>
<hr>
<h2>📚 참고</h2>
<ul>
<li>
<p><a href="https://docs.xilinx.com/">UG1390 ZCU216 RFSoC User Guide</a></p>
</li>
<li>
<p><a href="https://developer.arm.com/">AXI4 Spec - ARM AMBA 4</a></p>
</li>
<li>
<p><a href="https://docs.xilinx.com/">Xilinx AXI DMA Guide</a></p>
</li>
</ul>
<hr>
<blockquote>
<p>작성자: Messi<br>
목적: RFSoC 기반 CNN 동기화 구조 설계 및 실험 구현</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>


# RFSoC Memory Copy IP 구조 분석 및 RF 통신 동기화 응용 설계

## 🔧 1. 모듈 구조 요약

이 모듈은 Zynq/Versal 기반 시스템에서 `AXI4 Master`, `AXI4-Lite Slave`, `AXI-Stream`, 그리고 `FIFO` 기반의 **DMA-Free Memory Transfer IP**입니다.

### 주요 특징
| 기능 | 설명 |
|------|------|
| AXI4 Master (M00_AXI) | DRAM과의 WDMA/RDMA 전송 |
| AXI4-Lite Slave | Host에서 제어 레지스터 접근 |
| AXI4-Stream | 입력/출력 스트리밍 인터페이스 |
| FIFO 기반 처리 | BYPASS 또는 AXIS ADDER 경로 선택 가능 |
| RTL 구조 | matbi_dma_wrapper, matbi_sync_fifo, matbi_axis_adder |

---

## 📦 2. 블록 다이어그램

```text
[AXI-Stream In] → [FIFO] or [AXIS ADDER] → [FIFO] → [AXI-MM WDMA]
                                  ↑
                    [AXI-MM RDMA] ← DRAM
```

---

## 🔁 3. 제어 레지스터

| 레지스터 | 설명 |
|----------|------|
| `ap_start` | 전송 시작 트리거 |
| `rdma_mem_ptr`, `rdma_transfer_byte` | Read 시작 주소 및 길이 |
| `wdma_mem_ptr`, `wdma_transfer_byte` | Write 시작 주소 및 길이 |
| `axi00_ptr0`, `value_to_add` | Adder 혹은 주소 매핑 목적 |
| `ap_done`, `ap_idle`, `ap_ready` | 상태 플래그 |

---

## 📋 4. 동작 흐름 예시

### Step 1. Host → DMA 제어
```c
// AXI4-Lite 레지스터 접근
wr(S_AXI_BASE + 0x10, rdma_mem_ptr);
wr(S_AXI_BASE + 0x14, rdma_transfer_byte);
wr(S_AXI_BASE + 0x18, wdma_mem_ptr);
wr(S_AXI_BASE + 0x1C, wdma_transfer_byte);
wr(S_AXI_BASE + 0x00, 1);  // ap_start
```

### Step 2. FPGA 내부 동작
- Stream 입력이 FIFO를 통해 버퍼링
- `matbi_axis_adder` 경유 시 `value_to_add` 적용 가능
- AXI-MM을 통해 DRAM으로 Write 또는 DRAM에서 Read

---

## 📡 5. RFSoC + CNN Synchronizer 구조 통합 구상

```text
[ RF-ADC ] → [ FFT or Raw Time ] → [ CNN Inference (custom IP) ]
                                             ↓
                                   [ Memory Copy IP ]
                                             ↓
                                          [ DRAM ]
```

- CNN 블록과 연결할 경우 AXI-Stream으로 직접 연결
- DRAM ↔ PL 사이 데이터 교환은 본 IP로 수행
- `AXI-Lite` 레지스터로 CNN 입력/출력 주소 자동 설정

---

## 🧠 6. 확장 전략

- CNN 처리 이후 **inference 결과를 바로 DRAM 저장**
- CNN 전후로 Memory Copy IP를 **pre/post processing**용으로 사용
- RF Tile (DDC 출력)와 AXI-Stream 직접 연결 후 실시간 처리 가능
- `BYPASS_RDMA_TO_WDMA_DATA`를 정의하면 FIFO 직접 경로 사용

---

## 📘 참고 사항

- `C_M00_AXI_DATA_WIDTH`, `FIFO_DEPTH`, `C_ADDER_BIT_WIDTH`는 Vivado에서 재정의 가능
- `matbi_sync_fifo` 와 `matbi_axis_adder`는 모두 parameterized module
- ZCU216에서 `HP 포트` 또는 `PL-DDR` 인터페이스로 AXI MM 연결 권장

---






# RFSoC OFDM Synchronizer System Integration Blueprint

본 문서는 RFSoC ZCU216 플랫폼에서 CNN 기반 또는 Classical 방식의 OFDM 동기화 구조를 구현하기 위한 통합 설계 방안입니다. 핵심은 사용자 정의 Memory Copy IP를 활용하여 AXI-Stream 데이터 흐름을 메모리와 연결하는 것입니다.

---

## 1. 시스템 개요

| 구성요소 | 설명 |
|----------|------|
| **RFDC Tile (ADC/DAC)** | 샘플링 속도 2.048 GSPS, DDC 및 Mixer 활성화 |
| **FFT / Synchronizer** | CNN 기반 또는 Schmidl-Cox/Zadoff-Chu 방식 |
| **Memory Copy IP** | AXI4-Stream/Lite, RDMA/WDMA 지원 |
| **External DDR Memory** | Sample 저장 및 PS ↔ PL 공유 |
| **PS (ARM Core)** | IP 제어, 주소/길이 설정, 결과 수집 |

---

## 2. 데이터 흐름 시나리오

### 2.1 수신 동기화 파이프라인 (WDMA)
```text
[RFDC Tile] 
    ↓
[FFT] 
    ↓
[Synchronizer (CNN or Classical)] 
    ↓
[Memory Copy IP (WDMA)] 
    ↓
[External DRAM]
```

### 2.2 입력 데이터 송신 (RDMA)
```text
[External DRAM] 
    ↓
[Memory Copy IP (RDMA)] 
    ↓
[Synchronizer] 
    ↓
[Offset/Metric 추정]
```

---

## 3. Memory Copy IP 구조

### 인터페이스 요약

| 인터페이스 | 기능 |
|------------|------|
| AXI4-Stream | 동기화 블록과의 데이터 송수신 |
| AXI4-Lite   | PS에서 제어 (length, address, start 등) |
| AXI4-MM     | DRAM과 버스트 데이터 전송 지원 |

### 제어 순서 (PS 측)

1. AXI4-Lite를 통해 전송 길이 및 주소 설정  
2. `start` 레지스터 설정하여 DMA 동작 시작  
3. `done` 레지스터 확인 또는 인터럽트 수신  
4. DRAM 또는 Stream 결과 활용

---

## 4. CNN 기반 동기화 적용 방안

- Conv1D 기반 CNN을 HLS 또는 RTL로 구현  
- 입력은 RDMA로 전달된 baseband symbol  
- 출력은 Sync Metric 또는 타이밍 오프셋  
- WDMA로 DRAM에 결과 저장 가능

---

## 5. Classical 방식 적용 방안

- Schmidl-Cox 또는 Zadoff-Chu 방식 구현  
- `tlast` 기반 프레임 경계 처리  
- Sync Metric 계산 결과를 DRAM에 저장  
- CNN 방식과 성능 비교 실험 가능

---

## 6. 분석 포인트

| 항목 | 분석 내용 |
|------|-----------|
| `tlast` 지원 여부 | frame 단위 정합 가능 여부 |
| Full AXI4-Stream handshake | `tvalid`, `tready`, `tlast` 모두 사용 가능한지 |
| PS ↔ PL latency | CNN 결과 도달 시간 측정 |
| Memory Throughput | 실시간 1 Gbps 지원 가능 여부 확인 |

---

## 7. 실험 시나리오

| 실험 항목 | 목적 |
|-----------|------|
| CNN vs SC/ZC | 정확도/latency 비교 |
| Beam Misalignment 채널 | 동기화 강인성 비교 |
| Memory Copy IP Throughput | 실제 데이터 처리 속도 확인 |
| GNU Radio ↔ FPGA 연동 | 실시간 결과 시각화 데모 |

---

## 8. 향후 작업 항목

- [ ] Memory Copy IP 레지스터 맵 문서화  
- [ ] AXI4-Stream 신호 목록 정의 (`tvalid`, `tready`, `tlast`)  
- [ ] CNN Block → RTL/HLS 설계  
- [ ] PS 제어 코드 (Vitis) 예제 추가  
- [ ] Beam misalignment 채널 모델 구축 및 적용

---

## 9. 참고 문서

- [UG1390] ZCU216 RFSoC User Guide  
- [PG021] AXI DMA Product Guide  
- CNN-based Synchronizer 논문 초안  
- Schmidl-Cox, Zadoff-Chu Timing Metric 이론  

---

## 10. 요약

Messi의 Memory Copy IP는 일반 DMA를 대체할 수 있는 유연한 전송 구조를 제공하며, CNN 또는 Classical OFDM 동기화 블록과 효과적으로 결합 가능하다.  
본 설계는 실시간 1 Gbps 처리, Beam Misalignment 환경, CNN 추론 실험을 모두 아우르는 **미래형 Neural Receiver 연구 기반**을 제공한다.

# RFSoC OFDM Synchronizer System Integration Blueprint

본 문서는 RFSoC ZCU216 플랫폼에서 CNN 기반 또는 Classical 방식의 OFDM 동기화 구조를 구현하기 위한 통합 설계 방안입니다. 핵심은 사용자 정의 Memory Copy IP를 활용하여 AXI-Stream 데이터 흐름을 메모리와 연결하는 것입니다.

---

## 1. 시스템 개요

| 구성요소 | 설명 |
|----------|------|
| **RFDC Tile (ADC/DAC)** | 샘플링 속도 2.048 GSPS, DDC 및 Mixer 활성화 |
| **FFT / Synchronizer** | CNN 기반 또는 Schmidl-Cox/Zadoff-Chu 방식 |
| **Memory Copy IP** | AXI4-Stream/Lite, RDMA/WDMA 지원 |
| **External DDR Memory** | Sample 저장 및 PS ↔ PL 공유 |
| **PS (ARM Core)** | IP 제어, 주소/길이 설정, 결과 수집 |

---

## 2. 데이터 흐름 시나리오

### 2.1 수신 동기화 파이프라인 (WDMA)
```text
[RFDC Tile] 
    ↓
[FFT] 
    ↓
[Synchronizer (CNN or Classical)] 
    ↓
[Memory Copy IP (WDMA)] 
    ↓
[External DRAM]
```

### 2.2 입력 데이터 송신 (RDMA)
```text
[External DRAM] 
    ↓
[Memory Copy IP (RDMA)] 
    ↓
[Synchronizer] 
    ↓
[Offset/Metric 추정]
```

---

## 3. Memory Copy IP 구조

### 인터페이스 요약

| 인터페이스 | 기능 |
|------------|------|
| AXI4-Stream | 동기화 블록과의 데이터 송수신 |
| AXI4-Lite   | PS에서 제어 (length, address, start 등) |
| AXI4-MM     | DRAM과 버스트 데이터 전송 지원 |

### 제어 순서 (PS 측)

1. AXI4-Lite를 통해 전송 길이 및 주소 설정  
2. `start` 레지스터 설정하여 DMA 동작 시작  
3. `done` 레지스터 확인 또는 인터럽트 수신  
4. DRAM 또는 Stream 결과 활용

---

## 4. CNN 기반 동기화 적용 방안

- Conv1D 기반 CNN을 HLS 또는 RTL로 구현  
- 입력은 RDMA로 전달된 baseband symbol  
- 출력은 Sync Metric 또는 타이밍 오프셋  
- WDMA로 DRAM에 결과 저장 가능

---

## 5. Classical 방식 적용 방안

- Schmidl-Cox 또는 Zadoff-Chu 방식 구현  
- `tlast` 기반 프레임 경계 처리  
- Sync Metric 계산 결과를 DRAM에 저장  
- CNN 방식과 성능 비교 실험 가능

---

## 6. 분석 포인트

| 항목 | 분석 내용 |
|------|-----------|
| `tlast` 지원 여부 | frame 단위 정합 가능 여부 |
| Full AXI4-Stream handshake | `tvalid`, `tready`, `tlast` 모두 사용 가능한지 |
| PS ↔ PL latency | CNN 결과 도달 시간 측정 |
| Memory Throughput | 실시간 1 Gbps 지원 가능 여부 확인 |

---

## 7. 실험 시나리오

| 실험 항목 | 목적 |
|-----------|------|
| CNN vs SC/ZC | 정확도/latency 비교 |
| Beam Misalignment 채널 | 동기화 강인성 비교 |
| Memory Copy IP Throughput | 실제 데이터 처리 속도 확인 |
| GNU Radio ↔ FPGA 연동 | 실시간 결과 시각화 데모 |

---

## 8. 향후 작업 항목

- [ ] Memory Copy IP 레지스터 맵 문서화  
- [ ] AXI4-Stream 신호 목록 정의 (`tvalid`, `tready`, `tlast`)  
- [ ] CNN Block → RTL/HLS 설계  
- [ ] PS 제어 코드 (Vitis) 예제 추가  
- [ ] Beam misalignment 채널 모델 구축 및 적용

---

## 9. 참고 문서

- [UG1390] ZCU216 RFSoC User Guide  
- [PG021] AXI DMA Product Guide  
- CNN-based Synchronizer 논문 초안  
- Schmidl-Cox, Zadoff-Chu Timing Metric 이론  

---

## 10. 요약

Messi의 Memory Copy IP는 일반 DMA를 대체할 수 있는 유연한 전송 구조를 제공하며, CNN 또는 Classical OFDM 동기화 블록과 효과적으로 결합 가능하다.  
본 설계는 실시간 1 Gbps 처리, Beam Misalignment 환경, CNN 추론 실험을 모두 아우르는 **미래형 Neural Receiver 연구 기반**을 제공한다.

---

## ✅ 단계별 구현 절차

### 1단계: RF Tile 설정
# 🧩 Step 1: RF Tile 설정 (ZCU216 + Vivado RFDC Wizard)

## 🎯 목적

ZCU216 보드의 **RF-ADC Tile**을 설정하여, mmWave/OFDM 수신에 적합한 **baseband complex stream**을 생성합니다.

- **Sampling rate**: 2.048 GSPS  
- **Mixer**: IF → BB 변환  
- **DDC**: Decimation을 통해 baseband 처리 적합한 속도  
- **Interface**: AXI4-Stream으로 PL 영역으로 전달

---

## ⚙️ 설정 요약

| 항목 | 설정값 |
|------|--------|
| Platform | ZCU216 (RFSoC Gen3) |
| Tool | Vivado + RFSoC RFDC Wizard |
| ADC Tile | Tile 0, Block 0 (예시) |
| Sampling Rate | 2048 MSPS (2.048 GSPS) |
| Mixer | Downconvert (e.g., -1000 MHz for IF to BB) |
| DDC | Enabled, Decimation = 4 (→ 512 MSPS) |
| Output | AXI4-Stream (16-bit I/Q) |

---

## 🛠️ RFDC Wizard 설정 절차

### ① Block Design에 RFDC IP 추가

1. Vivado → Block Design
2. `RFSoC RF Data Converter (rfdc)` IP 추가
3. IP 선택 후 “Customize IP” 클릭

---

### ② ADC Tile 설정

- `Enable ADC`: Yes  
- `Tile`: 0, `Block`: 0  
- `Sampling Rate`: `2048 MSPS`  
- `Mixer Type`: Coarse Mixer  
- `Mixer Mode`: `Downconvert`  
- `Mixer Frequency`: `-1000 MHz` (IF → BB 변환 예시)

---

### ③ DDC 설정

- `Enable DDC`: Yes  
- `Decimation Factor`: `4`  
- `Output Width`: 16 bits per I/Q  
- `Complex Output`: Enabled

---

### ④ AXI4-Stream Interface

- `Enable AXI4-Stream Interface`: Yes  
- `TREADY`: Enabled (Backpressure 대응)
- `Number of Output Channels`: 1  
- 출력 포트 예시:  
  - `m00_axis_tdata`  
  - `m00_axis_tvalid`  
  - `m00_axis_tready`  
  - `m00_axis_tlast` (선택)

---

### ⑤ Clocking

- `Clocking Mode`: `Tile PLL`  
- `SYSREF`: Internal / External (설정에 따라 다름)
- `AXI4-Stream Clock`: PL 영역에서 `250 MHz` 등으로 설정 필요 (시스템 전반 clock domain에 맞추기)

---

## 🧪 예시 시나리오



---

### 2단계: 스트림 경로 구성

- RF Tile → Synchronizer RTL → AXI DMA
- 입력은 복소수 AXI-Stream (예: 16-bit I/Q)
- 출력은 동기화 메트릭 (실수 또는 복소수), DMA를 통해 저장

---

### 3단계: AXI DMA 구성

- Vivado에서 AXI DMA 블록을 추가하고 **S2MM(Simple Mode)** 구성
- PS에서 버퍼 주소 할당 (baremetal 또는 mmap 방식)

---

### 4단계: RTL 동기화 블록 구현

#### ▪ Schmidl-Cox 방식 (Auto-correlation)

```verilog
// Pseudo-code
for (n = 0; n < N; n++) {
    metric += x[n] * conj(x[n + N]);
}


# RFSoC ZCU216에서 OFDM Synchronization 구현 가이드

## 📌 개요

이 문서는 **Xilinx ZCU216 RFSoC 보드**에서 **OFDM Synchronization**을 구현하기 위한 로드맵을 제공합니다. 하드웨어 구조 이해부터 Vivado/Vitis 설정, 테스트 방법까지 포괄적으로 다룹니다.

---

## ✅ 1. DMA 필요성

### ✔ 필요 여부

| 데이터 경로                           | DMA 필요 여부 |
|--------------------------------------|---------------|
| RF-ADC → PL → DMA → PS               | ✅ 필요       |
| PS → DMA → PL → RF-DAC               | ✅ 필요       |
| RF-ADC → PL → RF-DAC (loopback 처리) | ❌ 불필요     |

> ⚠ DMA는 **AXI-Stream ↔ DRAM ↔ PS** 사이의 데이터 전송을 위해 **반드시 필요**합니다.

---

## ✅ 2. RF Tile (ADC/DAC), DDC 설정 방법

### 🔸 구성 요소

- **RF-ADC Tile (0~3)**: 최대 16채널까지 지원
- **RF-DAC Tile (0~3)**: 최대 16채널까지 지원
- **DDC/DUC**: Digital Down/Up Conversion
- **NCO**: Mixer 역할, IF → Baseband 변환

### 🔸 설정 절차

1. **Vivado에서 Zynq RFDC IP 설정**
    - 활성화할 Tile 선택
    - DDC/DUC 사용 설정
    - Complex 모드 or Real 모드 선택
    - Decimation/Interpolation 비율 설정
    - NCO 주파수 설정 (중심 주파수와 일치하게)

2. **Clocking**
    - External Clock source or PLL 설정
    - Tile 간 Clock Sync 활성화 (SYSREF 사용)

3. **Multi-Tile Synchronization (MTS)**
    - 타일 간 샘플 정렬 필수
    - `rfdc_mts_example.c` 예제 활용 가능

---

## ✅ 3. 구현 로드맵

### 📦 (A) PL (FPGA) 디자인

- `Zynq RFDC IP` 설정
- `AXI4-Stream` 기반으로 OFDM Synchronizer 모듈 연결
- CNN 기반 또는 Schmidl-Cox, Zadoff-Chu 기반 동기화 블록 구성
- RFNoC, HLS, RTL 등으로 구현 가능

### 💻 (B) PS (PetaLinux / Vitis)

- DMA 초기화 및 데이터 수집/전송 제어
- 결과 로그 저장 및 분석
- Python or C 기반 테스트 스크립트 구성

### 🧪 (C) 테스트 시나리오

| 시나리오                          | 설명 |
|----------------------------------|------|
| RF-ADC → Synchronizer → RF-DAC  | loopback 테스트 |
| RF-ADC → DMA → PS 분석           | CPU 분석 기반 |
| External RF → RF-ADC 입력       | 실제 신호 입력 테스트 |
| CNN Sync → Tag 위치 검출         | ML 기반 동기화 검증 |

---

## ✅ 4. 테스트 명령 예시 (PetaLinux)

```bash
# DMA로 RF-ADC 데이터 수신
./dma_rx_app -l 8192 -f adc_data.bin

# CNN 동기화 수행
python cnn_sync.py adc_data.bin

# 결과 시각화
gnuplot -e "plot 'adc_data.bin' binary format='%float' using 1 with lines"
```

---

## ⚠️ 주의사항

- DDC는 baseband 처리를 위해 **거의 필수**
- Clock Domain Crossing(CDC) 이슈 발생 가능 → FIFO 또는 CDC-safe 모듈 필요
- MTS (Multi-Tile Sync) 적용 안하면 Subcarrier Misalignment 발생 가능
- PS ↔ PL 간 DMA Throughput 제한 확인 필요

---

## 🔧 구성 요약

| 구성 요소        | 설명                             | 구현 방식 |
|------------------|----------------------------------|------------|
| DMA              | PS-PL 데이터 송수신              | AXI DMA    |
| RF Tile          | 고속 ADC/DAC 변환                | RFDC IP    |
| DDC / DUC        | IF ↔ BB 변환                     | RFDC 설정 |
| OFDM Synchronizer| CNN/SC/ZC 등 동기화 기법 구현   | FPGA or PS |
| 테스트 제어      | 데이터 수집, 로깅, 분석           | Vitis / Python |

---

## 🔚 결론

ZCU216 보드는 CNN 기반 OFDM 동기화 구조를 FPGA 상에서 검증하고, 하드웨어 데모 및 논문 결과로 확장하기에 매우 적합합니다.  
추가로 RFNoC 구조, Vitis HLS, AXI DMA 코드를 통합하면 매우 강력한 실시간 동작이 가능합니다.

---

## 📁 참고 링크

- [Xilinx Zynq UltraScale+ RFSoC ZCU216](https://www.xilinx.com/products/boards-and-kits/zcu216.html)
- [Xilinx RFDC Example Design Guide](https://docs.xilinx.com/)
- [OFDM CNN Synchronizer 논문 템플릿 예시](https://ieeexplore.ieee.org/)

# RFSoC FPGA 기반 OFDM Synchronizer 구현 플로우

---

## ✅ 개요

이 문서는 **Xilinx ZCU216 RFSoC 보드**에서 **OFDM Synchronizer**를 구현하는 전체적인 순서를 다음과 같이 제안합니다:

```
1) RFSoC 설정 (RFDC, DDC, Clocking)
2) DMA 설계 (AXI4-Stream 연결)
3) Memory Copy 구조 (Host 또는 PS ↔ PL)
4) Synchronizer 구현 (CNN or SC/ZC)
```

---

## 1️⃣ RFSoC 설정 (RFDC + Clocking + DDC)

### 🎯 목표
- RF-ADC/DAC 및 DDC 블록 활성화
- Sampling clock, Tile sync 등 RF 기능 정렬

### 📋 작업 구성

- Vivado에서 `Zynq UltraScale+ RFDC` IP 추가
  - 사용할 Tile/Channel 지정
  - DDC: Decimation, Mixer(NCO), Complex 모드
- `Clocking Wizard` 구성: RF Tile 및 PL 클럭 제공
- `SYSREF`, `Multi-Tile Sync` 설정: 타일 간 동기화 필수
- DDC 테스트: loopback 방식으로 I/Q 추출 확인

---

## 2️⃣ DMA 설계 (AXI4-Stream 기반 데이터 연동)

### 🎯 목표
- PL과 PS 또는 Host 간의 고속 데이터 송수신

### 📋 작업 구성

- Vivado에서 `AXI DMA` IP 설정
  - MM2S/S2MM 채널 모두 활성화
  - Scatter-Gather 비활성화 (Simple Mode)
- `AXI Interconnect` 또는 `SmartConnect`로 연결
- `AXI GPIO` 또는 `AXI Lite` 통해 PS 제어 연결
- CNN block 또는 buffer와 직접 연결

---

## 3️⃣ Memory Copy 구조 (Host ↔ PL)

### 🎯 목표
- CNN input/output 데이터를 실시간으로 주고받기

### 📋 구성 방식

| 경로 | 설명 |
|------|------|
| PL → Host | AXI DMA → PCIe (XDMA) → Host 메모리 저장 |
| Host → PL | Host → PCIe → FPGA BRAM or CNN 입력 버퍼 |
| CNN 내부 | input buffer → CNN block → output buffer |

> ✅ **Host 중심 처리 구조가 성능/개발 속도에서 유리**

### 💡 참고

- PS 대신 Host 사용 시 PyTorch, 시각화, 데이터 로깅 수월
- AXI-Stream → FIFO → CNN 구조에서 CDC 주의
- CNN 결과: `sync_metric`, `peak_pos`, `valid_flag` 등 저장

---

## 4️⃣ Synchronizer 구현 (CNN / Schmidl-Cox / Zadoff-Chu)

### 🎯 목표
- 실시간 동기화 처리를 FPGA 내부에서 수행

### 📋 구현 방식 선택

#### ✅ A. CNN 기반 (HLS or RTL)
- 입력: 복소수 OFDM 샘플 (`[Re, Im]`)
- 출력: `sync_metric`, `peak`, `offset`
- 구조: 1D Convolution → Activation → Output
- Quantization 필요 (ex. Q1.15)

#### ✅ B. Classic 방식 (SC, ZC)
- Auto-correlation or Cross-correlation
- FIR 기반 슬라이딩 윈도우 구조
- Peak detector 포함

#### ✅ C. Host 기반 CNN
- CNN inference는 PyTorch에서
- FPGA는 단순 Preprocessing (Autocorr, FFT 등)

---

## 📐 최종 시스템 구조 예시

```
[ RF-ADC + DDC ]
       ↓
[ CNN / SC / ZC (FPGA) ]
       ↓
[ DMA → Host or PS ]
```

---

## 📊 비교 요약

| 항목 | FPGA(PL) | PS (ARM) | Host (x86) |
|------|----------|----------|-------------|
| CNN Inference | ✅ 가능 (HLS/RTL) | ❌ 비효율 | ✅ 강력 |
| 실시간성 | ✅ 우수 | ❌ 제한 | ⭕ 상황에 따라 |
| 디버깅, 시각화 | ❌ 제한 | ⭕ UART/LED | ✅ 매우 우수 |
| Throughput | ✅ Gbps급 | ❌ DMA 의존 | ✅ PCIe 기반 |

---

## 🔚 결론

> 🎯 OFDM 동기화 구조는 다음 순서로 구현하는 것이 이상적입니다:

```
1. RFDC 설정: ADC, Clock, DDC 등 설정
2. DMA 연결: CNN 전/후단 AXI 연결
3. Memory Copy: Host ↔ FPGA 구조 완비
4. Synchronizer: CNN or SC/ZC 구조 구현
```

CNN이 복잡하거나 실시간성보다 정확도가 중요할 경우, **CNN inference는 Host에서**,  
CNN을 경량화하거나 실시간 처리가 핵심일 경우 **PL 내 구현(HLS, RTL)** 이 권장됩니다.

---

## 📎 참고 자료

- [Xilinx ZCU216 RFSoC 보드 소개](https://www.xilinx.com/products/boards-and-kits/zcu216.html)
- [Xilinx RFDC Example Designs](https://docs.xilinx.com/)
- [AXI DMA + CNN 구조 예제](https://github.com/Xilinx/Vitis-Tutorials)



# 1단계: RFSoC 설정 – RFDC, Clocking, DDC 구성

---

## 🎯 목표

ZCU216 RFSoC 보드에서 **OFDM baseband 신호**를 안정적으로 수신하기 위한 ADC 설정, DDC 구성, 클럭 동기화 등을 완료하는 단계입니다.

---

## ✅ 구성 요소 요약

| 구성 요소 | 설명 |
|-----------|------|
| RFDC IP   | RF-ADC 및 RF-DAC 컨트롤 |
| DDC       | Intermediate Frequency (IF) → Baseband 변환 |
| Clocking  | Tile 간 동기화 및 샘플 정확도 확보 |
| SYSREF    | Multi-Tile Synchronization 신호 |

---

## 📋 Step-by-Step: Vivado 설정

### 1.1 RFDC IP 설정 (Zynq UltraScale+ RFSoC RF Data Converter)

- Vivado Block Design에 `Zynq RFSoC RF Data Converter` IP 추가
- `ADC Tile` 탭에서 다음과 같이 설정:
  - Tile 0 활성화 (예: ADC0, ADC1 사용)
  - **Sampling Rate**: 2~4 GSPS
  - Enable `DDC`: ✔️
  - Complex Output: ✔️
  - Mixer Mode: `Coarse + Fine` (NCO 사용)
  - NCO Frequency: 설정하려는 IF (예: 1.25 GHz)
  - Decimation Factor: `4` (→ 1GSPS → 250 MSPS)

- DAC 필요 시 동일 방식으로 설정

### 1.2 DDC 설정 요약

| 항목 | 설정 예 |
|------|---------|
| Input Rate | 1000 MSPS |
| Decimation | 4 |
| Output Rate | 250 MSPS |
| Mixer 설정 | NCO 주파수 = Carrier IF |
| Output 모드 | Complex (I/Q) |

> ✅ DDC를 설정하면 OFDM baseband 신호를 복소수로 바로 출력할 수 있습니다.

---

## ⏱️ 1.3 Clocking & MTS (Multi-Tile Synchronization)

### Clock Wizard 설정

- `PL Fabric Clock`: 예) 250 MHz or 125 MHz
- `ADC/DAC Tile Clock`: External Clock or PLL 사용
- SYSREF Enable: ✔️
- Tile Sync: ✔️

> 모든 Tile이 동일 클럭 및 SYSREF 하에 동기화되어야 **Subcarrier Misalignment** 문제를 방지할 수 있습니다.

### Multi-Tile Sync 시나리오

- `rfdc_mts_example.c` (Xilinx SDK 예제 코드) 사용
- 각 Tile의 latency 및 offset 측정
- `MTS Calibration` 수행 후 결과 저장

---

## 🧪 테스트 방법

| 테스트 항목 | 방법 |
|-------------|------|
| ADC Enable 확인 | RFDC GUI → `enable_adc()` |
| Sampling 확인 | ILA 또는 JTAG Debug로 샘플 캡처 |
| DDC Output 검증 | 정현파 입력 후 Complex output 확인 |
| Tile Sync 확인 | Multiple ADC tile → 동일 phase 출력 확인 |

---

## 🧠 팁: 실수 방지 체크리스트

- [ ] Mixer/NCO 주파수가 입력 Carrier와 정확히 일치하는가?
- [ ] SYSREF 연결 및 Enable 되어 있는가?
- [ ] Decimation 값에 따라 FIFO/DMA 클럭도 조정했는가?
- [ ] Complex 모드에서 I/Q 순서 확인했는가?
- [ ] 여러 타일을 사용하는 경우 MTS 적용했는가?

---

## 📌 정리

| 작업 항목 | 요약 |
|-----------|------|
| RFDC IP 설정 | ADC tile 활성화, DDC + Complex + NCO 설정 |
| Clock Wizard | PL 및 Tile 클럭, SYSREF 설정 |
| MTS 적용 | 여러 타일 사용 시 필수 |
| 출력 확인 | ILA 또는 Memory capture로 확인 가능 |

---

## 📎 참고 자료

- [Xilinx PG269 RFDC Product Guide](https://docs.xilinx.com/r/en-US/pg269-rf-data-converter)
- [RFSoC RFDC MTS Application Note](https://docs.xilinx.com/r/en-US/xapp1305-mts-rfdc)
- [RFDC Vivado Example Designs (GitHub)](https://github.com/Xilinx/rfdc-examples)


## 1.1 RFDC IP 설정 (Zynq UltraScale+ RFSoC RF Data Converter)

---

### 🎯 목표

ZCU216 보드의 **RF-ADC를 활성화하고, DDC를 통해 복소수 baseband 신호**를 출력할 수 있도록 RFDC IP를 설정합니다. 이 작업은 모든 데이터 수신 체인의 기반입니다.

---

### ✅ 기본 사양 개요 (ZCU216 기준)

| 항목 | 내용 |
|------|------|
| 보드 | ZCU216 (RFSoC Gen3, XCZU49DR) |
| 지원 ADC 채널 수 | 16 (4개 타일 × 4 채널) |
| 최대 ADC 속도 | 4.096 GSPS |
| Mixer (NCO) | Coarse + Fine 지원 |
| DDC Decimation | 2, 4, 8, 16 (2단계 가능) |
| Output 모드 | Real or Complex (I/Q) |

---

### 🛠️ Vivado 설정 절차

#### 🔹 1. RFDC IP 블록 추가
1. Vivado Block Design에서 "RFSoC RF Data Converter" IP 추가
2. RFDC IP를 더블클릭하여 설정 창으로 진입

#### 🔹 2. ADC Tile 활성화
- "Converter Type" → `ADC` 선택
- `Tile 0` → `Enable Tile`: ✔️
  - 채널 선택: `ADC0`, `ADC1` (OFDM 수신용)
  - Resolution: `14-bit`
  - Sampling Rate: `4096 MSPS`

#### 🔹 3. DDC 설정 (각 ADC 채널 별)
- `Enable Mixer/Decoder (DDC)`: ✔️
- `Mixer Type`: Coarse + Fine (둘 다 활성화)
- `Mixer Output Data Type`: **Complex** (I/Q)
- `Mixer Mode`: Real to Complex (R2C)
- `NCO Frequency`: 원하는 IF (예: `1250 MHz`)
- `Decimation`: 4 또는 8 (→ 최종 1024 or 512 MSPS)

> ⚠ **Decimation 값과 CNN 입력 대역폭 매칭 고려 필요**

---

### 📌 예시: OFDM 대역폭에 맞는 DDC 설정

| OFDM Bandwidth | Sampling Rate (ADC) | Decimation | CNN Input Rate |
|----------------|----------------------|------------|----------------|
| 100 MHz        | 4096 MSPS            | 8          | 512 MSPS       |
| 20 MHz         | 2048 MSPS            | 16         | 128 MSPS       |

> ✅ CNN은 일반적으로 수백 MSPS에서 학습된 모델로 적용되므로 **Decimation은 반드시 적용해야 함**

---

### 🔄 인터페이스 설정 (Output Port 구성)

- `Enable AXI-Stream Interface`: ✔️
- `Enable TREADY`: ✔️
- `Include AXI4-Lite Control`: ✔️ (PS 제어용)
- `Fabric Clock`: `AXI4-Stream clock`과 일치하게 설정
- ADC마다 `m00_axis`, `m01_axis`로 출력됨

---

### 🧪 시뮬레이션 및 디버깅 팁

| 점검 항목 | 방법 |
|-----------|------|
| DDC 작동 확인 | Sine 입력 → Complex I/Q 출력 확인 |
| Mixer 주파수 적용 | NCO 설정값에 따른 주파수 이동 확인 |
| Complex 모드 확인 | I, Q 성분이 존재하는지 |
| Clock 동기화 | PL Clk / RF Tile Clk / SYSREF 일치 여부 |

---

### ⚠️ 주의사항

- 복수의 Tile을 사용할 경우 **MTS(Multi-Tile Sync)** 필수
- DDC 설정에서 NCO 주파수와 입력 신호의 IF가 정확히 일치해야 함
- Complex output 모드에서는 CNN 구조도 I/Q 분리 전제하에 설계 필요
- Decimation이 클수록 latency 증가, DMA clock도 조정 필요

---

### 📎 참고 자료

- [PG269: RF Data Converter v2.5 (Xilinx)](https://docs.xilinx.com/r/en-US/pg269-rf-data-converter)
- [ZCU216 Board User Guide](https://docs.xilinx.com/r/en-US/ug1411-zcu216-eval-board)

---

### ✅ 최종 체크리스트

- [ ] Tile 및 채널 활성화 완료
- [ ] Mixer/NCO 주파수 설정 완료
- [ ] Complex I/Q 출력 설정됨
- [ ] Decimation 적절하게 설정
- [ ] AXI-Stream 인터페이스 활성화
- [ ] PL Clock 및 SYSREF 동기화


# 📘 Customized DMA IP for RFSoC Synchronization

이 문서는 ZCU216 RFSoC 보드 기반의 OFDM Synchronizer를 설계하기 위한 customized DMA IP 분석 및 시스템 통합 문서입니다. 주어진 IP는 AXI4-Stream과 DRAM 간 데이터 전송을 지원하며, 선택적으로 AXI Stream 경로에 연산 코어를 삽입할 수 있습니다.

---

## 🧱 Top-Level 모듈 구조

### `matbi_dma_ip_top`

* 시스템 Clock 및 Reset
* AXI4 Master (m00\_axi) → DRAM 연산 지원
* AXI4-Lite Slave → 제어용 레지스터
* AXI4-Stream → CNN 입력/출력 연계 가능

```text
Top
├── AXI4-Lite Slave Interface (Control)
├── AXI4 Master Interface (DRAM Read/Write)
├── AXI4-Stream Interface
└── matbi_dma_wrapper
     ├── RDMA FSM
     ├── WDMA FSM
     └── Optional Stream Adder or FIFO
```

---

## 🔌 인터페이스 요약

### AXI4 Master (`m00_axi_*`)

* DRAM Read/Write를 위한 Full AXI-MM
* Burst 지원, QoS, Region, ID/USER 설정 포함

### AXI4-Lite Slave (`s_axi_control_*`)

* Software에서 제어 가능한 레지스터
* 예: `ap_start`, `ap_done`, `rdma_mem_ptr`, `wdma_transfer_byte`, `value_to_add`

### AXI4-Stream

* `in_r_*`: CNN 결과 등을 DRAM에 저장 (WDMA)
* `out_r_*`: DRAM에서 CNN 입력으로 로딩 (RDMA)

---

## 📂 주요 레지스터

| 레지스터명                | 비트폭 | 기능                    |
| -------------------- | --- | --------------------- |
| `ap_start`           | 1   | DMA 시작 트리거            |
| `ap_done`            | 1   | 작업 완료 신호              |
| `rdma_mem_ptr`       | 32  | DRAM Read 시작 주소       |
| `rdma_transfer_byte` | 32  | Read 크기 설정 (Byte 단위)  |
| `wdma_mem_ptr`       | 32  | DRAM Write 시작 주소      |
| `wdma_transfer_byte` | 32  | Write 크기 설정 (Byte 단위) |
| `axi00_ptr0`         | 32  | 사용자 지정 주소 포인터         |
| `value_to_add`       | 32  | Stream 경로 내 Add 연산 상수 |

---

## 🔁 내부 흐름도

```mermaid
flowchart TD
  A[AXI4-Lite Regs] -->|ap_start| B[DMA Wrapper]
  B -->|RDMA| C1[AXI-MM Read from DRAM]
  C1 -->|Data| D1[Sync FIFO or Adder Core]
  D1 --> E1[out_r_*: AXI Stream]

  B -->|WDMA| F1[in_r_*: AXI Stream]
  F1 -->|Data| G1[AXI-MM Write to DRAM]
```

---

## ⚙️ `#define BYPASS_RDMA_TO_WDMA_DATA`

* **정의됨 (`ifdef`)**: RDMA → FIFO → WDMA
* **정의되지 않음 (`else`)**: RDMA → Adder → FIFO → WDMA

---

## 🎯 사용 예제 시나리오

| 시나리오            | RDMA | 가산기 | FIFO | WDMA |
| --------------- | ---- | --- | ---- | ---- |
| CNN 입력 로딩       | O    | X   | O    | X    |
| CNN 출력 저장       | X    | X   | O    | O    |
| Stream 처리 + 가산기 | O    | O   | O    | O    |

---

## 🧩 확장 포인트

1. **Adder Core 커스터마이징**

   * CNN Threshold 비교, Gain Scaling 등 연산 삽입 가능

2. **Stream FIFO 버퍼 조정**

   * FIFO depth 변경으로 latency 제어 가능

3. **AXI4 Burst 튜닝**

   * `awlen`, `arlen`, `awburst`, `arburst` 조정

4. **AXI4 Stream 연동**

   * RF Tile과 직접 Stream 연결 가능 (Xilinx RFDC 블록)

---

## 🧠 통합 예: RFSoC OFDM Synchronizer

```mermaid
graph TD
  RFDC_ADC -->|AXI4-Stream| matbi_dma_ip_top
  matbi_dma_ip_top -->|DRAM 저장| PS_DDR
  PS_DDR -->|LD| matbi_dma_ip_top
  matbi_dma_ip_top --> CNN
  CNN --> matbi_dma_ip_top -->|DRAM 저장| PS_DDR
```

---

## 📚 참고

* [[UG1390 ZCU216 RFSoC User Guide](https://docs.xilinx.com/)](https://docs.xilinx.com/)
* [[AXI4 Spec - ARM AMBA 4](https://developer.arm.com/)](https://developer.arm.com)
* [[Xilinx AXI DMA Guide](https://docs.xilinx.com/)](https://docs.xilinx.com/)

---

> 작성자: Messi
> 목적: RFSoC 기반 CNN 동기화 구조 설계 및 실험 구현# 📘 Customized DMA IP for RFSoC Synchronization

이 문서는 ZCU216 RFSoC 보드 기반의 OFDM Synchronizer를 설계하기 위한 customized DMA IP 분석 및 시스템 통합 문서입니다. 주어진 IP는 AXI4-Stream과 DRAM 간 데이터 전송을 지원하며, 선택적으로 AXI Stream 경로에 연산 코어를 삽입할 수 있습니다.

---

## 🧱 Top-Level 모듈 구조

### `matbi_dma_ip_top`

* 시스템 Clock 및 Reset
* AXI4 Master (m00\_axi) → DRAM 연산 지원
* AXI4-Lite Slave → 제어용 레지스터
* AXI4-Stream → CNN 입력/출력 연계 가능

```text
Top
├── AXI4-Lite Slave Interface (Control)
├── AXI4 Master Interface (DRAM Read/Write)
├── AXI4-Stream Interface
└── matbi_dma_wrapper
     ├── RDMA FSM
     ├── WDMA FSM
     └── Optional Stream Adder or FIFO
```

---

## 🔌 인터페이스 요약

### AXI4 Master (`m00_axi_*`)

* DRAM Read/Write를 위한 Full AXI-MM
* Burst 지원, QoS, Region, ID/USER 설정 포함

### AXI4-Lite Slave (`s_axi_control_*`)

* Software에서 제어 가능한 레지스터
* 예: `ap_start`, `ap_done`, `rdma_mem_ptr`, `wdma_transfer_byte`, `value_to_add`

### AXI4-Stream

* `in_r_*`: CNN 결과 등을 DRAM에 저장 (WDMA)
* `out_r_*`: DRAM에서 CNN 입력으로 로딩 (RDMA)

---

## 📂 주요 레지스터

| 레지스터명                | 비트폭 | 기능                    |
| -------------------- | --- | --------------------- |
| `ap_start`           | 1   | DMA 시작 트리거            |
| `ap_done`            | 1   | 작업 완료 신호              |
| `rdma_mem_ptr`       | 32  | DRAM Read 시작 주소       |
| `rdma_transfer_byte` | 32  | Read 크기 설정 (Byte 단위)  |
| `wdma_mem_ptr`       | 32  | DRAM Write 시작 주소      |
| `wdma_transfer_byte` | 32  | Write 크기 설정 (Byte 단위) |
| `axi00_ptr0`         | 32  | 사용자 지정 주소 포인터         |
| `value_to_add`       | 32  | Stream 경로 내 Add 연산 상수 |

---

## 🔁 내부 흐름도

```mermaid
flowchart TD
  A[AXI4-Lite Regs] -->|ap_start| B[DMA Wrapper]
  B -->|RDMA| C1[AXI-MM Read from DRAM]
  C1 -->|Data| D1[Sync FIFO or Adder Core]
  D1 --> E1[out_r_*: AXI Stream]

  B -->|WDMA| F1[in_r_*: AXI Stream]
  F1 -->|Data| G1[AXI-MM Write to DRAM]
```

---

## ⚙️ `#define BYPASS_RDMA_TO_WDMA_DATA`

* **정의됨 (`ifdef`)**: RDMA → FIFO → WDMA
* **정의되지 않음 (`else`)**: RDMA → Adder → FIFO → WDMA

---

## 🎯 사용 예제 시나리오

| 시나리오            | RDMA | 가산기 | FIFO | WDMA |
| --------------- | ---- | --- | ---- | ---- |
| CNN 입력 로딩       | O    | X   | O    | X    |
| CNN 출력 저장       | X    | X   | O    | O    |
| Stream 처리 + 가산기 | O    | O   | O    | O    |

---

## 🧩 확장 포인트

1. **Adder Core 커스터마이징**

   * CNN Threshold 비교, Gain Scaling 등 연산 삽입 가능

2. **Stream FIFO 버퍼 조정**

   * FIFO depth 변경으로 latency 제어 가능

3. **AXI4 Burst 튜닝**

   * `awlen`, `arlen`, `awburst`, `arburst` 조정

4. **AXI4 Stream 연동**

   * RF Tile과 직접 Stream 연결 가능 (Xilinx RFDC 블록)

---

## 🧠 통합 예: RFSoC OFDM Synchronizer

```mermaid
graph TD
  RFDC_ADC -->|AXI4-Stream| matbi_dma_ip_top
  matbi_dma_ip_top -->|DRAM 저장| PS_DDR
  PS_DDR -->|LD| matbi_dma_ip_top
  matbi_dma_ip_top --> CNN
  CNN --> matbi_dma_ip_top -->|DRAM 저장| PS_DDR
```

---

## 🚀 아키텍처 평가: 이 IP가 좋은 시작점인 이유

### ✅ 구조적 강점

* AXI MM + Stream + Lite 인터페이스 완비 → CNN/OFDM 실험에 최적화
* AXI Stream 경로에 연산 삽입 유연성 확보 (Adder/FIFO → CNN 교체 가능)
* PS에서 파라미터/주소 제어 가능 → 실험 자동화, 디버깅 용이

### ✅ 확장 가능성

* CNN 연산 래핑만 하면 바로 inference core로 사용 가능
* DMA → CNN → DMA 경로로 실험 loop 구성 쉬움
* DDR ↔ CNN ↔ RF ↔ DDR → over-the-air 실험도 가능

### ✅ 논문/제품 양면 대응

* FPGA 실험 기반 논문 작성 가능
* Stream + DRAM 구조는 실용적인 IP화 가능성 보유

### 📌 보완 포인트

| 항목            | 설명                                      |
| ------------- | --------------------------------------- |
| CNN 연산 삽입     | 현재는 Adder → CNN inference Core로 치환 필요   |
| Trigger 기반 동작 | ap\_start → GPIO / RFDC valid 등으로 개선 가능 |
| 인터럽트 기능       | CNN inference 완료 시 PS 인터럽트 전송 구조 추가     |

---

## 📚 참고

* [[UG1390 ZCU216 RFSoC User Guide](https://docs.xilinx.com/)](https://docs.xilinx.com/)
* [[AXI4 Spec - ARM AMBA 4](https://developer.arm.com/)](https://developer.arm.com)
* [[Xilinx AXI DMA Guide](https://docs.xilinx.com/)](https://docs.xilinx.com/)

---

> 작성자: Messi
> 목적: RFSoC 기반 CNN 동기화 구조 설계 및 실험 구현