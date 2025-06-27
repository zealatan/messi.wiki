
# `matbi_dma_ip_tb` Testbench 분석

> ✅ 목적:  
> MATBI DMA IP (`matbi_dma_ip_top`)가 AXI-Lite 제어 및 AXI-MM 인터페이스를 통해  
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

## 2. MATBI DMA IP Register Map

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
matbi_dma_ip_top  inst_dut;
control_matbi_dma_ip_vip  inst_control_matbi_dma_ip_vip;
slv_m00_axi_vip  inst_slv_m00_axi_vip;
```

- `matbi_dma_ip_top`: 실제 DMA IP
- `control_matbi_dma_ip_vip`: AXI-Lite 마스터 (제어용)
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
