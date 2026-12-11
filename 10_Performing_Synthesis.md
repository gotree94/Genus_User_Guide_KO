# 9.Performing Synthesis (합성 수행)

> 원본: `Performing_Synthesis.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

합성(Synthesis)은 HDL 설계를 지정된 제약 조건과 최적화 설정에 따라 게이트 수준 netlist로 변환하는 과정입니다.

![](attachments/537085376/537085378.gif)

Genus의 합성은 크게 4단계로 구성됩니다.
- RTL Optimization
- Global Focus Mapping
- Global Incremental Optimization
- Incremental Optimization (IOPT)

## 하위 문서
- [Synthesizing your Design](#설계-합성-실행)
- [Setting Effort Levels](#effort-level-설정)
- [Generic Gates in a Generic Netlist](#generic-netlist의-generic-gate)

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## RTL Optimization

RTL 최적화 단계에서 Genus는 datapath synthesis, resource sharing, speculation, mux optimization, carry-save arithmetic(CSA) 최적화 등을 수행합니다. 이후 structuring, redundancy removal 같은 로직 최적화를 수행합니다.

Datapath 관련 자세한 내용은 *Genus Datapath Synthesis Guide*를 참조하십시오.

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## Global Focus Mapping

RTL 기술 독립(technology-independent) 최적화 이후(`syn_map` 수행 중) global focus mapping을 수행합니다.

이 단계에서는 restructuring과 mapping을 동시에 수행하며, splitting, pin swapping, buffering, pattern matching, isolation 등의 최적화가 포함됩니다.

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## Global Incremental Optimization

Global focus mapping 이후에는 global incremental optimization을 수행합니다. 주로 면적 최적화와 (활성화된 경우) 전력 최적화를 목표로 하며, global sizing, buffer tree 최적화 등이 포함됩니다.

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## Incremental Optimization (IOPT)

마지막 단계는 incremental optimization(IOPT)입니다. 타이밍/면적 개선 및 DRC 위반 수정이 수행됩니다.

포함되는 최적화 예:
- Multibit cell mapping
- Incremental clock gating
- Incremental retiming
- Tie cell insertion
- Assign removal

기본적으로 타이밍이 최우선이며, DRC를 고치다가 타이밍이 악화되면 DRC를 수정하지 않을 수 있습니다. 이를 바꾸려면 `drc_first`를 `true`로 설정합니다.

IOPT에는 Critical Region Resynthesis(CRR)도 포함됩니다. CRR은 critical path의 작은 window를 반복 최적화하여 slack을 개선합니다. `syn_opt`의 `effort` 수준으로 제어하며 `high`에서 적극적으로 동작합니다.

IOPT 중 `Ctrl-c`로 중단하면 현재 IOPT state 경고를 보고 프롬프트로 돌아옵니다. 이후 동일 조건으로 재실행 시 `stop_at_iopt_state`를 지정해 해당 상태부터 이어갈 수 있습니다.

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## 설계 합성 실행

제약과 최적화 설정 후 합성은 일반적으로 2단계로 수행됩니다.

1. Generic logic 합성 (`syn_generic`) : RTL 최적화 수행
2. 기술 라이브러리 매핑 + 증분 최적화 (`syn_map`)

- `syn_generic`: RTL optimization 수행
- `syn_map`: 타깃 기술 라이브러리 셀로 매핑 + logic optimization 수행
  - Technology-independent Boolean optimization
  - Technology mapping
  - Technology-dependent gate optimization

`syn_map` 이후에는 `report_*`로 분석하고 `write_*`로 netlist를 출력할 수 있습니다.

### `syn_*` 명령 동작 요약

| 지정 명령 | 현재 상태: RTL | 현재 상태: Generic | 현재 상태: Mapped |
|---|---|---|---|
| `syn_generic` | RTL Optimization | (유지) | Unmapping |
| `syn_map` | RTL Optimization → Mapping → Incremental optimizations | Mapping → Incremental optimizations | Unmapping → Mapping → Incremental optimizations |
| `syn_opt -spatial` | RTL Optimization → Mapping → Placement → Post-placement incremental optimizations | Mapping → Placement → Post-placement incremental optimizations | Placement → Post-placement incremental optimizations |

### 서브모듈 합성

디자인 계층의 특정 서브모듈을 합성하려면 `create_derived_design`으로 해당 모듈을 top-level design으로 승격합니다.

```tcl
# 1) top-level elaborate
elaborate module_top

# 2) 제약 적용

# 3) low effort로 대략 합성(제약 추출 정확도 향상 목적)
set_db syn_generic_effort low
syn_generic
set_db syn_map_effort low
syn_map

# 4) 서브모듈 승격
create_derived_design -name <new_top> <new_top_instance_name>

# 5) 제약 저장
write_script new_top > new_top.con

# 6) (권장) 정리 후 다시 읽어 최적 합성
delete_obj new_top
read_hdl
elaborate <new_top>
include new_top.con
syn_generic
syn_map
```

`create_derived_design` 후 승격된 모듈은 자체 환경(상위에서 유도된 제약)을 가지며 `/designs`의 top-level로 보입니다.

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## Effort Level 설정

다음 속성으로 단계별 effort를 설정할 수 있습니다.
- `syn_generic_effort`
- `syn_map_effort`
- `syn_opt_effort`

공통으로 한 번에 설정하려면 `syn_global_effort`를 사용합니다.

가능한 값:
- `low`: 매핑은 수행하지만 RTL 최적화/증분 정리/DRC 수정/중복 제거를 거의 수행하지 않음 (일반적으로 비권장)
- `medium` (기본): 더 나은 timing-driven structuring, incremental synthesis, redundancy identification/removal 수행
- `high`: 더 큰 로직 범위에 대해 timing-driven structuring 수행, 증분 정리와 중복 제거를 더 적극적으로 수행

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## Generic Netlist의 Generic Gate

Genus는 generic netlist를 write/read 하면서 일부 generic gate를 인식하고 복원할 수 있습니다.

지원 generic gate:
- Generic Flop: `CDN_flop`
- Generic Latch: `CDN_latch`
- Generic Mux: `CDN_mux2`, `CDN_mux3`, `CDN_mux4`, `CDN_mux5`, ...
- Generic Dont-Care: `CDN_dc`

Genus는 이 게이트들의 인터페이스/기능/구현 정보를 내장하고 있습니다.

### Generic Flop (`CDN_flop`)
![](attachments/537085388/537085389.gif)

### Generic Latch (`CDN_latch`)
![](attachments/537085388/537085390.gif)

### Generic Mux (`CDN_mux*`)
`CDN_mux2` 예:  
![](attachments/537085388/537085391.gif)

`CDN_mux3` 예:  
![](attachments/537085388/537085392.gif)

`CDN_mux5` 예:  
![](attachments/537085388/537085393.gif)

### Generic Dont-Care (`CDN_dc`)

```verilog
module CDN_dc (cf, dcf, z);
    input cf, dcf;
    output z;
    wire z;
    assign z = dcf ? 1'bx : cf;
endmodule
```

- `cf`: care function 입력
- `dcf`: active-high dont-care 제어 입력
- `dcf==1`이면 `z`는 don't-care(`1'bx`)
- `dcf==0`이면 `cf`를 `z`로 전달(feed-through)

### Generic Netlist 작성 시 주의 (`SYNTHESIS` 매크로)

`write_hdl -generic`은 generic gate 정의를 `ifdef/endif`로 감싸서 출력할 수 있습니다.

```verilog
`ifdef SYNTHESIS
`else
module CDN_latch (ena, d, aclr, apre, q);
....
endmodule
`endif
```

- if-branch는 비어 있을 수 있습니다.
- Verilog-1995 호환을 위해 `` `ifndef ``를 사용하지 않습니다.
- `write_hdl -generic` 결과는 Verilog primitive와 Genus generic gate가 혼합될 수 있습니다.

<br><br>
---
[TOC](#9Performing-Synthesis-합성-수행)

## 실습 체크 포인트 (교육용)
- `syn_generic`(RTL/generic) → `syn_map`(map+opt) 순서 이해
- effort는 `low/medium/high` 의미와 품질-런타임 trade-off 확인
- `drc_first`와 timing 우선순위 관계 확인
- 서브모듈 합성 시 `create_derived_design` + 제약 재적용 흐름 확인
- generic netlist 재사용 시 `CDN_*` 게이트와 `SYNTHESIS` 매크로 확인
