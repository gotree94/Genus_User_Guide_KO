# 10. Clock Mapping Flow (클록 매핑 플로우)

Genus는 클록 트리 로직 매핑을 위한 새로운 방식을 제공합니다. 기존에는 `remap_to_dedicated_clock_library`를 사용해 post-map netlist에서만 클록 트리 로직을 일부 라이브러리 셀로 다시 매핑할 수 있었지만, 이는 플로우 후반에 수행되어 늦었습니다. 새 방식은 플로우 시작 시 클록 라이브러리 셀 집합을 지정해 두고, `syn_generic`/`syn_map` 단계에서 클록 로직이 그에 맞게 일찍 매핑되도록 합니다.

<br><br>
---
[TOC](#10Clock-Mapping-Flow-클록-매핑-플로우)

## Clock Mapping Flow 개요

클록 트리 로직은 datapath 로직보다 더 엄격한 요구사항(예: multicorner stability)을 만족해야 합니다. 이를 위해 기능 클록/테스트 클록 전환 MUX처럼 클록 트리 구현에 허용되는 라이브러리 셀을 제한하는 경우가 많습니다.

새 플로우에서는 시작 시 클록 라이브러리 셀 집합을 지정하면, `syn_generic`과 `syn_map`이 지정된 대로 클록 로직을 매핑합니다.

### 1) 클록 트리 라이브러리 셀 지정

다음 4개 속성으로 허용할 클록 트리 라이브러리 셀을 지정합니다.

```tcl
set_db cts_buffer_cells {list of base_cells}
set_db cts_inverter_cells {list of base_cells}
set_db cts_clock_gating_cells {list of base_cells}
set_db cts_logic_cells {list of base_cells}
```

- `base_cells` 목록을 지정할 수 있으며 `CLKBUF*` 같은 와일드카드 패턴도 사용 가능합니다.
- 이런 클록 셀들은 일반 datapath 로직에 쓰이지 않도록 `dont_use true`로 표시되는 경우가 많습니다.
- Clock mapping flow는 CTS와 마찬가지로 이 `dont_use` 설정을 무시합니다.

### 2) 클록 트리 매핑 활성화

```tcl
set_db map_clock_tree true
```

- 기본값은 `false`(비활성)입니다.
- 모든 clock mapping 속성은 **`syn_generic` 전에** 지정해야 합니다. 클록 로직 매핑은 `syn_generic` 초기에 수행되기 때문입니다.
- 일부 후처리는 `syn_map` 후반에 수행되므로, 올바른 매핑 확인은 `syn_map` 이후에 하는 것이 좋습니다.

확인 예:
```tcl
report_clock_tree_structure
```

도구는 `all_fanout -clock_tree`로 반환되는 셀들을 클록 로직으로 취급합니다(입력 핀에서 출력 핀으로 클록 phase를 전파하는 셀).

또한 clock tree mapping은 클록 신호를 전파하는 generic mux를 식별해 지정된 clock cell 집합의 MUX 셀로 매핑하려고 시도합니다.
- `dont_touch`가 설정된 인스턴스화 라이브러리 셀(사용자 명시 또는 SDC 제약에 의한 암시)은 변경하지 않습니다.
- `dont_touch`가 아닌 매핑된 셀은 unmap 후 지정된 clock cell로 다시 매핑될 수 있습니다.

<br><br>
---
[TOC](#10Clock-Mapping-Flow-클록-매핑-플로우)

## Flow Example

```tcl
read_mmmc ./scripts/mmmc_config.tcl
read_hdl ./rtl/top.v
elaborate top
init_design

set_db cts_buffer_cells CLKBUF*
set_db cts_inverter_cells CLKINV*
set_db cts_clock_gating_cells CLKLAT*
set_db cts_logic_cells "CLKAND* CLKMUX* CLKXOR*"
set_db map_clock_tree true

syn_generic
syn_map
report_clock_tree_structure
```

<br><br>
---
[TOC](#10Clock-Mapping-Flow-클록-매핑-플로우)

## 실습 체크 포인트
- `map_clock_tree true`와 `cts_*_cells`는 `syn_generic` 전에 설정
- 클록 셀은 보통 `dont_use`여도 clock mapping/CTS 관점에서 사용 가능
- 매핑 검증은 `syn_map` 후 `report_clock_tree_structure`로 확인
