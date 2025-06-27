
# matbi_dma_ip_top RTL Module 분석

이 코드는 AXI4 + AXI4-Lite 인터페이스 기반의 DMA IP (`matbi_dma_ip_top`)를 정의하는 상위 RTL 설계이다. 주요 역할은 다음과 같다:

---

## ✅ 1. 모듈 구조 요약

```verilog
module matbi_dma_ip_top #(...)
(
  input ap_clk,
  input ap_rst_n,
  // AXI Master
  // AXI Lite Slave
  ...
);
```

### 주요 서브모듈
- `matbi_dma_ip_control_s_axi`: AXI-Lite 기반 제어 레지스터 인터페이스
- `matbi_dma_wrapper`: 실제 데이터 이동 수행하는 핵심 DMA 모듈
- `matbi_sync_fifo`: RDMA → WDMA 간 파이프라인을 위한 FIFO
- `matbi_axis_adder`: (선택사항) stream 내에서 값 더하기 연산 수행

---

## ✅ 2. 주요 포트 설명

### 🟦 AXI4 인터페이스 (m00_axi)
- `m00_axi_awvalid`, `awaddr`, `awid`, ...: Write Address 채널
- `m00_axi_wvalid`, `wdata`, ...: Write Data 채널
- `m00_axi_bvalid`, ...: Write Response 채널
- `m00_axi_arvalid`, `araddr`, ...: Read Address 채널
- `m00_axi_rvalid`, `rdata`, ...: Read Data 채널

### 🟧 AXI4-Lite 인터페이스 (s_axi_control)
- 제어용 인터페이스 (`ap_start`, `ap_done`, `interrupt` 포함)

### 🟨 스트림 인터페이스
- `out_r_din`, `out_r_write`, `out_r_full_n`: RDMA로부터 받은 스트림
- `in_r_dout`, `in_r_read`, `in_r_empty_n`: WDMA로 보낼 스트림

---

## ✅ 3. 동작 흐름 요약

### 기본 플로우

1. PS가 AXI4-Lite로 `ap_start` 및 `rdma_mem_ptr`, `wdma_mem_ptr` 설정
2. `matbi_dma_wrapper`가 해당 주소로 RDMA/WDMA 동작 시작
3. 중간 데이터는 `matbi_sync_fifo`를 통해 버퍼링
4. Optional하게 `matbi_axis_adder`로 중간 연산 수행 가능
5. 완료 후 `ap_done`, `ap_ready` 등의 시그널이 AXI-Lite로 반환됨

---

## ✅ 4. Conditional Logic

```verilog
`ifdef BYPASS_RDMA_TO_WDMA_DATA
    → FIFO만으로 직접 연결
`else
    → Adder 통과 후 FIFO 연결
```

즉, 기능 테스트 시엔 Adder 없이 bypass 가능. 실제 기능 확장 시엔 중간 처리 삽입 가능.

---

## ✅ 5. 제어 레지스터 맵 (`matbi_dma_ip_control_s_axi`)

- `ap_start`, `ap_done`: 실행 제어
- `rdma_transfer_byte`, `rdma_mem_ptr`: 읽기 설정
- `wdma_transfer_byte`, `wdma_mem_ptr`: 쓰기 설정
- `value_to_add`: Adder 블록용 상수 값

---

## 🧠 정리

| 구성 요소 | 설명 |
|-----------|------|
| `control_s_axi` | AXI-Lite control interface |
| `wrapper` | AXI master 기반 RDMA/WDMA 수행 |
| `adder`, `fifo` | 중간 stream 연산 + buffer |
| ✅ 확장성 | stream 삽입 처리 or FIFO depth 변경으로 유연한 아키텍처 설계 가능 |

이 구조는 RFSoC의 PL 영역에서 직접적인 memory-to-memory DMA를 제어하기 위한 실전형 HDL 템플릿이며, AXI 기반 DNN inference pipeline에도 재사용 가능하다.



# `dma_ip_tb` Testbench 분석

> ✅ 목적:  
> DMA IP (`dma_ip_top`)가 AXI-Lite 제어 및 AXI-MM 인터페이스를 통해  
> 데이터를 정상적으로 복사하고, 연산(addition)을 수행하는지 검증하기 위한 시뮬레이션 환경을 구성.

---

## 1. 기본 파라미터 정의

```verilog
parameter C_S_AXI_CONTROL_ADDR_WIDTH = 12;
parameter C_M00_AXI_ADDR_WIDTH = 32;
parameter C_M00_AXI_DATA_WIDTH = 64;
parameter USER_TRANSFER_LEN = 1024;
parameter USER_RDMA_ADDR = 0;
```

- AXI 제어 및 데이터 버스 폭 설정
- DMA 수행 시 전송할 바이트 수는 1024바이트 (64bit x 128 = 8KB)
- 시작 주소는 `0`

---

## 2.  DMA IP Register Map

| 이름 | 주소 오프셋 | 설명 |
|------|-------------|------|
| `ADDR_AP_CTRL` | 0x00 | DMA 시작/완료 상태 비트 |
| `ADDR_RDMA_TRANSFER_BYTE_DATA_0` | 0x10 | 읽기 전송 바이트 수 |
| `ADDR_RDMA_MEM_PTR_DATA_0` | 0x14 | 읽기 시작 주소 |
| `ADDR_WDMA_TRANSFER_BYTE_DATA_0` | 0x18 | 쓰기 전송 바이트 수 |
| `ADDR_WDMA_MEM_PTR_DATA_0` | 0x1C | 쓰기 시작 주소 |
| `ADDR_VALUE_TO_ADD` | 0x24 | 추가할 값 (default = 1) |

---

## 3. DUT 및 VIP 인스턴스

```verilog
dma_ip_top  inst_dut;
control_dma_ip_vip  inst_control_dma_ip_vip;
slv_m00_axi_vip  inst_slv_m00_axi_vip;
```

- `dma_ip_top`: 실제 DMA IP
- `control_dma_ip_vip`: AXI-Lite 마스터 (제어용)
- `slv_m00_axi_vip`: AXI-MM 슬레이브 + 메모리 모델

---

## 4. 클럭 및 리셋 생성

```verilog
parameter LP_CLK_PERIOD_PS = 10000; // 100MHz
ap_rst_n_sequence(50);             // 50 클럭 후 리셋 해제
```

- 클럭 생성: 10ns (100MHz)
- `ap_rst_n`은 초기 50 클럭 동안 low → 이후 high로 변경

---

## 5. 주요 Task 분석

### (1) `blocking_write_register()`
AXI-Lite를 통해 레지스터 write

```verilog
blocking_write_register(ADDR_RDMA_MEM_PTR_DATA_0, USER_RDMA_ADDR);
```

### (2) `read_register()`
AXI-Lite로 레지스터 read (DMA 동작 상태 확인)

---

### (3) `backdoor_memory_write_byte()`  
VIP 메모리 모델을 이용한 백도어 write (초기 메모리 설정)

```verilog
for (slot = 0; slot < 1024; slot++)
  backdoor_memory_write_byte(USER_RDMA_ADDR + slot, slot);
```

### (4) `backdoor_memory_read_byte()`  
DMA 수행 이후 WDMA 결과 메모리 read → 정답과 비교

---

### (5) `start_vips()`
- AXI VIP 인스턴스를 초기화하고 시작
- `ctrl.start_master()`로 AXI-Lite Master 동작 시작
- `m00_axi.start_slave()`로 AXI-MM 메모리 슬레이브 시작  
  - **랜덤 딜레이 모드 (`XIL_AXI_MEMORY_DELAY_RANDOM`)**
  - **이상적 무딜레이 모드 (`XIL_AXI_READY_GEN_NO_BACKPRESSURE`)** 선택 가능

---

## 6. 시뮬레이션 시퀀스 흐름

```text
    [1] 백도어로 RDMA 영역에 0~1023 데이터 초기화
    [2] DMA 설정:
        - RDMA: 시작주소 + 전송길이
        - WDMA: 시작주소 + 전송길이
        - ADD 값 (1)
    [3] 상태 확인 (IDLE 상태 진입 대기)
    [4] Start 비트 set → DMA 시작
    [5] 완료 비트(DONE) polling
    [6] 결과 메모리 백도어 read → 검증
```

---

## 7. 검증 조건

```verilog
expected_value = slot + adding_value;
```

- DMA가 RDMA 영역의 데이터를 읽고, `adding_value`를 더한 후 WDMA에 올바르게 저장되었는지 검증
- 실패 시 `$error()` 출력 + 오류 카운트 증가

---

## 8. 시뮬레이션 출력 예시

```verilog
ADDR_AP_CTRL check idle (hex) : 0x04
ADDR_AP_CTRL wait done (hex) : 0x02
Memory Mismatch: m00_axi : @0x00000400 : Expected 0x02 -> Got 0x01
...
==============Finish Simulation!!===============
```

---

## ✅ 요약

| 항목 | 설명 |
|------|------|
| **검증 범위** | DMA 읽기 → 값 추가 → 쓰기 |
| **인터페이스** | AXI-Lite (Control), AXI-MM (DMA Data) |
| **VIP 활용** | AXI-Lite Master + AXI-MM Slave + Memory |
| **검증 방식** | 백도어로 메모리 초기화/비교 |
| **성공 조건** | 기대값 = 기존값 + adding_value |
| **실패 시** | Mismatch 주소, 기대값, 결과값 출력 |

---

## ✍️ Reviewer Note

- **장점**:
  - AXI 인터페이스별 역할이 명확히 구분되어 있음
  - 백도어 기반 메모리 검증으로 오버헤드 없이 신속한 검증 가능
- **개선점**:
  - coverage assertion 또는 UVM 방식으로 확장 고려
  - stress/random test case 추가 시 유용



# AXI VIP 기반 Master/Slave 구성 완전 정리

## 1. 전체 구성 개요

현재 AXI 기반 DMA 시스템은 다음과 같이 VIP 및 DUT가 연결되어 구성된다:

### 구성 요소
- **DUT (matbi_dma_ip_top)**
  - Master AXI Memory Interface: `m00_axi_*`
  - AXI-Lite Slave Control Interface: `s_axi_control_*`
- **Master VIP (control_matbi_dma_ip_vip)**
  - AXI-Lite Master 역할: `m_axi_*`
- **Slave VIP (slv_m00_axi_vip)**
  - Full AXI Slave 역할: `s_axi_*`
- **AXI Memory Model**
  - `slv_m00_axi_vip_slv_mem_t m00_axi` 인스턴스에서 연결

## 2. 왜 Control은 Master고 Memory는 Slave인가?

### AXI-Lite Control (Master VIP -> DUT)
- VIP가 **Master** 역할
- DUT의 레지스터 맵에 **write/read 명령을 issue**
- `blocking_write_register`, `read_register` task로 제어

### AXI Memory Stream (DUT -> Slave VIP)
- DUT의 `m00_axi_*` 인터페이스가 **Master**
- Slave VIP는 Full AXI 프로토콜 지원
- VIP 메모리 모델은 DUT로부터의 burst request를 수신하고 응답함

정리:
- **AXI-Lite**는 컨트롤 → 제어명령을 주기 때문에 VIP가 Master
- **AXI Full**은 메모리 interface → DUT가 데이터를 push/pull하므로 DUT가 Master

---

## 3. VIP 코드 구조 요약

### (1) Control Write (blocking)
```systemverilog
task automatic blocking_write_register (input bit [31:0] addr_in, input bit [31:0] data);
  axi_transaction   wr_xfer;
  wr_xfer = ctrl.wr_driver.create_transaction("wr_xfer");
  wr_xfer.set_driver_return_item_policy(XIL_AXI_PAYLOAD_RETURN);
  assert(wr_xfer.randomize() with {addr == addr_in;});
  wr_xfer.set_data_beat(0, data);
  ctrl.wr_driver.send(wr_xfer);
  ctrl.wr_driver.wait_rsp(wr_rsp);
endtask
```

### (2) Control Read (blocking)
```systemverilog
task automatic read_register (input bit [31:0] addr, output bit [31:0] rddata);
  axi_transaction   rd_xfer;
  rd_xfer = ctrl.rd_driver.create_transaction("rd_xfer");
  rd_xfer.set_addr(addr);
  rd_xfer.set_driver_return_item_policy(XIL_AXI_PAYLOAD_RETURN);
  ctrl.rd_driver.send(rd_xfer);
  ctrl.rd_driver.wait_rsp(rd_rsp);
  rddata = rd_rsp.get_data_beat(0);
endtask
```

### (3) Backdoor Memory Write
```systemverilog
task backdoor_memory_write_byte (input int unsigned addr, input byte unsigned data);
  int unsigned aligned_offset;
  bit [DATA_WIDTH-1:0] bus_data;
  bit [STRB_WIDTH-1:0] bus_strb;
  aligned_offset = addr[LOG2(DATA_WIDTH_BYTES)-1:0];
  bus_data = data << (8 * aligned_offset);
  bus_strb = 1'b1 << aligned_offset;
  m00_axi.mem_model.backdoor_memory_write(base_addr, bus_data, bus_strb);
endtask
```

### (4) Backdoor Memory Read
```systemverilog
task backdoor_memory_read_byte (input int unsigned addr, output byte unsigned data);
  int unsigned aligned_offset;
  bit [DATA_WIDTH-1:0] bus_data;
  aligned_offset = addr[LOG2(DATA_WIDTH_BYTES)-1:0];
  bus_data = m00_axi.mem_model.backdoor_memory_read(base_addr);
  data = bus_data[(8 * aligned_offset) +: 8];
endtask
```

---

## 4. 주요 신호 연결도 정리

- `inst_dut` 내부에서는 `m00_axi_*` → `VIP Slave`로 연결
- `s_axi_control_*`는 `VIP Master`에서 drive됨

---

## 5. 실제 실험/테스트 시 유의점

- **모델 스케일링**: Simulation에서 학습된 모델의 스케일이 실제 USRP signal scale과 맞지 않으면 동작하지 않음 → sim-to-real gap
- **VIP Transaction Debug**: `rd_rsp.get_data_beat()`, `wr_xfer.set_data_beat()` 등 사용시 디버깅 주의
- **AXI FSM 분석**: DUT에서 `AWREADY`, `WREADY`, `BVALID` 타이밍 등 실제 파형 분석이 중요

---

## 6. 다음 확장 아이디어

- FSM 상태 추적해서 AXI Master DUT 상태 도식화
- USRP에서 수신된 scale normalization 기법 적용
- AXI Burst vs Lite 성능비교
- 실제 CNN inference 접목 시점에서의 `stream interface` 처리 전략

---

이 문서는 VIP 기반 AXI 구성 및 DUT 연동의 전체 맥락을 이해하고 디버깅할 수 있도록 작성되었습니다. 실시간 디버깅이나 Trace 분석이 필요하면 Vivado ILA, Simulation Waveform 활용을 고려하세요.

