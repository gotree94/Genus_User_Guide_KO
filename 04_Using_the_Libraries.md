# 3.Using the Libraries (라이브러리 사용)

이 장에서는 라이브러리/스크립트/HDL 파일 검색 경로 설정 방법과 타깃 기술 라이브러리 사용 방법을 설명합니다.

![](attachments/537085254/537085256.gif)

> 참고: 물리(physical) 플로우에서는 LEF 라이브러리와 기생(parasitic) 정보도 함께 로드해야 합니다. 자세한 내용은 *Genus Physical Guide*를 참조하십시오.

## 하위 문서
- [Specifying Explicit Search Paths](#명시적-검색-경로-지정)
- [Specifying Implicit Search Paths](#암시적-검색-경로-지정)
- [Specifying Settings that Influence Handling of Library Cells](#라이브러리-셀-처리에-영향을-주는-설정)
- [Setting the Target Technology Library](#타깃-기술-라이브러리-설정)
- [Preventing the Use of Specific Library Cells](#특정-라이브러리-셀-사용-금지)
- [Forcing the Use of Specific Library Cells](#특정-라이브러리-셀-강제-사용)
- [Working with Liberty Format Technology Libraries](#liberty-형식-기술-라이브러리-작업)
- [Using Voltage Scaling](#전압-스케일링-사용)
- [Library Scaling in Multi-Mode Multi-Corner (MMMC) Flow](#mmmc-플로우에서-라이브러리-스케일링)
- [Troubleshooting](#문제-해결)

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 명시적 검색 경로 지정

라이브러리, 스크립트, HDL 파일의 검색 경로를 지정할 수 있습니다. 기본 검색 경로는 Genus를 실행한 디렉터리입니다.

다음 속성으로 검색 경로를 제어합니다.

- `init_lib_search_path`: `set_db library` 실행 시 기술 라이브러리를 찾는 경로
- `script_search_path`: `include` 실행 시 스크립트 파일을 찾는 경로
- `init_hdl_search_path`: `read_hdl` 실행 시 HDL 파일을 찾는 경로

설정 예:

```tcl
set_db init_lib_search_path path
set_db script_search_path path
set_db init_hdl_search_path path
```

- `path`는 라이브러리/스크립트/HDL 파일 위치의 전체 경로입니다.
- 라이브러리를 읽기 전에 설정해야 합니다.
- 여러 경로를 지정하려면 중괄호 `{}`를 사용합니다.

```tcl
set_db init_lib_search_path {. /home/customers/libs}
```

현재 설정 확인:

```tcl
vls -long -attribute /
```

(`/`는 root-level Genus 객체)

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 암시적 검색 경로 지정

`path` 속성으로 암시적 검색(implicit search) 경로를 지정합니다. 암시적 검색은 Design Information Hierarchy를 검색해야 하는 특정 명령에서 자동으로 수행됩니다.

예: 지정 경로를 재귀 검색하여 `clk1`, `clk2` 클록 객체 간 false path 설정

```tcl
set_db path ". / /libraries/* /designs/*"
set_false_path -from clk1 -to clk2
```

`set_false_path`의 기본 객체 검색 순서는 `clocks, ports, instances, pins`입니다. `clk1/clk2` 이름의 클록이 없으면 포트 이름으로 해석될 수 있습니다.

`path` 미지정 시 기본 암시적 검색 경로:

```text
. / /libraries/* /designs/* /designs/*/timing/clock_domains/*
```

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 라이브러리 셀 처리에 영향을 주는 설정

아래 속성들은 매핑/증분 최적화 시 일부 라이브러리 셀 처리에 영향을 줍니다. **라이브러리를 읽기 전에** 설정해야 합니다.

- `exact_match_seq_async_ctrls`
- `exact_match_seq_sync_ctrls`
- `lbr_respect_async_controls_priority`
- `lbr_seq_in_out_phase_opto`
- `map_to_master_slave_lssd`

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 타깃 기술 라이브러리 설정

`init_lib_search_path`를 설정한 후, 합성에 사용할 타깃 기술 라이브러리를 `library` 속성으로 지정합니다.

### 단일 라이브러리 지정

```tcl
genus:root: 1> set_db library lib_name.lib
```

- `.lib`(Liberty) 형식을 지원합니다.
- 반드시 root-level(`/`)에서 지정하십시오.
- 검색 경로에 없으면 전체 경로를 지정합니다.

```tcl
set_db library /usr/local/files/lib_name.lib
```

### gzip 압축 라이브러리 지정

```tcl
set_db library lib_name.lib.gz
```

### 라이브러리 추가(append)

```tcl
set_db library {lib1.lib lib2.lib}
```

`lib1.lib` 로드 후 `lib2.lib`가 append되며, 이름은 `lib1.lib` 기준으로 유지됩니다.

### 복수 라이브러리 지정 시 주의

여러 라이브러리가 필요하면 **동시에** 로드해야 합니다. Genus는 첫 번째 라이브러리의 operating/nominal condition, threshold, unit 등을 사용합니다. 순차적으로 지정하면 마지막에 로드한 라이브러리만 사용됩니다.

잘못된 예(마지막 것만 사용됨):

```tcl
set_db library lib_name.lib
set_db library lib_name2.lib
```

권장 방법:

```tcl
set library {lib_name1.lib lib_name2.lib}
set_db library $library
```

또는:

```tcl
set_db library { lib_name.lib lib_name2.lib }
```

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 특정 라이브러리 셀 사용 금지

합성 중 특정 라이브러리 셀 사용을 막으려면 `avoid` 속성을 사용합니다.

```tcl
set_db cell_name(s) .avoid {true | false}
```

예:

```tcl
# 이름이 snl_mux21_prx로 시작하는 셀 제외
set_db { lib_cell:nlc18_custom/snl_mux21_prx* } .avoid true

# 이름이 nsdel로 끝나는 셀 제외
set_db { lib_cell:nlc18/*nsdel } .avoid true

# CW_ashiftr (arithmetic shift right ChipWare) 제외
set_db hdl_component:CW/CW_ashiftr .avoid true
```

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 특정 라이브러리 셀 강제 사용

벤더가 "don't use" / "don't touch"로 표시한 셀이라도 강제로 사용하게 할 수 있습니다.

```tcl
# 1) dont_touch 해제
set_db libcell_name .dont_touch false

# 2) avoid 해제
set_db libcell_name .avoid false
```

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## Liberty 형식 기술 라이브러리 작업

기술 라이브러리 소스는 `.lib`(Liberty) 형식으로 작성됩니다.

### Liberty 속성 조회

`liberty_attributes` 문자열은 `.lib` 파일에 지정된 속성 이름/값의 연결(concatenation)입니다. Tcl 유틸리티 `get_liberty_attribute`로 조회합니다.

- `liberty_attributes`는 읽기 전용
- 적용 객체 타입: `library`, `lib_cell`, `lib_pin`, `lib_arc`, `wireload`, `operating_condition`

예:

```tcl
get_liberty_attribute "current_unit" [get_db libraries *lib1*]
# 1ma

get_liberty_attribute "area" [get_db lib_cells *nr23d4]
# 4

get_liberty_attribute "cell_footprint" [get_db lib_cells *nr23d4]
# aoi_3_5

get_liberty_attribute "function" [get_db lib_pins *nr23d4/zn]
# (a1'+a2'+a3')

get_liberty_attribute "timing_type" [get_db lib_arcs *invtd1/zn/en_d50]
# three_state_disable
```

### Custom Pad Cell 사용

Genus는 기본적으로 pad pin과 top-level port 사이에 버퍼를 삽입하지 않습니다(설계 규칙/셋업 위반이 있어도). 즉, 해당 연결 net은 기본적으로 `dont_touch` net처럼 취급됩니다(*ideal net 아님*).

Genus는 Liberty 속성으로 pad cell을 식별합니다.
- `lib_pins`의 `is_pad`
- `lib_cells`의 `pad_cell`

따라서 합성 전에 커스텀 pad cell을 생성/인스턴스화했다면, `lib_pin` 설명에 `is_pad`, `lib_cell` 설명에 `pad_cell`을 반드시 포함해야 합니다.

## 전압 스케일링 사용

전압 스케일링은 라이브러리에 특성화된 전압과 다른 전압에서 타이밍/파워를 선형 보간(derating)하여 계산할 수 있게 합니다. `.lib` 내에 스케일링 관련 liberty attribute가 필요합니다.

### 지원 범위
- 지원: NLDM/ECSM 타이밍 체크 아크(setup/hold/recovery/removal) 및 핀 파워
- 미지원: CCS/CCSP/ECSMN 라이브러리, 비선형 딜레이/출력 slew/내부 파워/누설 파워

주요 조건/주의:
- `voltage_map` 속성(라이브러리/레일별 전압 정의)이 있어야 함
- k-factors는 일반적으로 1.0 부근의 실수(실리콘 상관화로 도출)
- hold time은 보통 supply voltage에 반비례할 수 있어 k-factor가 음수일 수 있음
- 비활성 아크(예: VDD 핀의 fall 관련)는 k-factor 0 설정
- `nom_voltage`가 없으면 `voltage_map`의 첫 번째 값 사용
- voltage map은 모든 cell/lib에 일관되게 정의 권장

### 스케일링 활성화
`read_libs`에서 `-voltage` 옵션 사용:

```tcl
read_libs <libname> -voltage <operating_voltage>
```

예(라이브러리 예: Fast=1.1V, Typ=1.0V, Slow=0.9V):

```tcl
read_libs tech_fast.lib -voltage 0.9
read_libs tech_typ.lib  -voltage 0.9
read_libs tech_slow.lib -voltage 0.9
# 또는 혼합
read_libs {tech_fast.lib tech_typ.lib tech_slow.lib} -voltage {0.9 0.8 0.7}
```

### 확인 방법
- `write_lib <lib_name>`로 스케일된 .lib 생성
- `report timing`의 header에서 라이브러리 전압 확인

예:
```text
Library                 : tech_fast at 0.8V, tech_typ at 0.7V, tech_slow at 0.6V
```

### MMMC에서의 전압 스케일링
동일 라이브러리 세트를 서로 다른 전압으로 여러 번 읽을 수 있습니다.

```tcl
read_libs {fast.lib} -voltage {0.88}
read_libs {fast.lib} -voltage {0.99}
```

타이밍 조건 예:

```tcl
create_timing_condition -name fast88 -library_sets {fast_libset88}
create_timing_condition -name fast99 -library_sets {fast_libset99}
```

### 관련 Liberty attribute 예시(개념)
- `default_power_rail`, `voltage_map`
- `rail_voltage` (pin level)
- `k_process_*`, `k_volt_*`, `k_temp_*` (setup/hold/recovery/removal, pin power 등)
- `k_volt_cell_fall/rise`, `k_volt_internal_power`

예시 스니펫:

```text
voltage_map ( CORE_VDD1, 0.9 );
k_volt_setup_rise ( 0.62 );
k_volt_hold_fall ( -0.68 );
```

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## MMMC 플로우에서 라이브러리 스케일링

MMMC에서 서로 다른 전압의 라이브러리를 사용해야 할 때, PVT 세트별로 별도 .lib를 만들지 않고 스케일링할 수 있습니다.

### `scale_lib` 사용

```tcl
scale_lib <lib_cell_name> -new_library <lib_name> -new_cell <new_lib_cell_name> \
  -voltage <voltage_value> -input_library <lib_name>
```

핵심 포인트:
- 스케일 결과는 원본 라이브러리 셀 변경이 아니라 **새 셀/새 라이브러리**로 생성
- `-voltage`는 스케일할 전압 값(예: `-voltage 0.8`)
- `-input_library`로 소스 라이브러리 지정 가능
- 스케일된 라이브러리는 별도 .lib로 write 후 `read_libs`로 재로딩
- `-delay_corner`와 함께 사용해 delay corner의 `library_domain` 속성도 업데이트 가능

예:

```tcl
read_libs { \
  ./LIBS/LIB_WC/lib/max/slow.lib \
  ./LIBS/LIB_BC/lib/min/fast.lib }

scale_lib * -new_library fast_0.935_cond -voltage 0.935 -input_library fast
write_lib -libname fast_0.935_cond fast_0.935_cond.lib

read_libs fast_0.935_cond.lib
```

### Liberty 파서와 스케일링
- Liberty 파서는 NLDM을 ECSM으로 변환(`nldm2ecsm`) 가능
- 이 경우 `.lib`에 `nom_process`, `nom_temperature`, `nom_voltage`, `voltage_map`, `k_volt_*` 등 속성이 정의되어야 함

예시:

```tcl
library (slow) {
  technology (cmos);
  nom_process : 1;
  nom_temperature : 125;
  nom_voltage : 1.08;
  ...
  voltage_map(PVDD1DG, 0.900);
  lu_table_template(delay_template_6x6) {
    variable_1 : input_net_transition;
    variable_2 : total_output_net_capacitance;
    index_1 ("1000.0, 1001.0, 1002.0, 1003.0, 1004.0, 1005.0");
    index_2 ("1000.0, 1001.0, 1002.0, 1003.0, 1004.0, 1005.0");
  }
  k_volt_cell_rise : 0.8;
  k_volt_cell_fall : 0.8;
  k_volt_rise_transition : 0.8;
  k_volt_fall_transition : 0.8;
}
```

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 문제 해결

### Cells Identified as Unusable
합성 후 일부 셀이 unusable로 표시될 수 있습니다. `read_libs` 직후 다음 경고가 보일 수 있습니다.

```text
Warning : Missing an incoming setup timing arc for next_state library pin. [LBR-34]
        : Library pin 'DFFRX1/next_state' has no incoming setup arc.
        : Pin used in a next_state function must have an incoming setup timing arc.
        Otherwise, the library cell will be treated as a timing-model. (You will get
        a message about this when you use this library cell during mapping or
        optimization.)
```

해당 셀은 매핑/최적화에서 timing model로 취급될 수 있습니다.

### Cells Identified as Timing Models
합성 결과 라이브러리 셀 인스턴스가 timing model이 되었는지 확인하려면:

```tcl
get_db [get_db insts *] .is_timemodel
```

또는 특정 셀만:

```tcl
get_db inst:inst1 .is_timemodel
```

다음은 원본에서 설명한 대표 원인과 대응입니다.

#### 1) 내부 상태 핀(next_state)에 setup arc 누락
```text
Warning : Missing an incoming setup timing arc for next_state library pin. [LBR-34]
...
        : Pin 'RDFFNX1/D' has no incoming setup arc.
```
**해결:** next_state function에 사용되는 입력 핀에 setup arc 추가.

```text
timing() {
  related_pin : "D";
  timing_type : setup_rising;
  rise_constraint("setuphold_template_3x3") { ... }
}
```

#### 2) 상태표 조건문이 상호 배타적이지 않음
```text
Warning : State table condition is not mutually exclusive. [LBR-96]
        : In state table 'IQ,IQN', the condition line ' ... "A & B" : "A" ; ... "B & A" : "B" ;'
```
**해결:** 조건을 상호 배타적으로 재작성.

```text
"A & B" : "A";
"!A & B" : "B";
```

#### 3) 멀티 출력 셀의 function 실패
```text
Warning : The function is failed for multi-output library cell. [LBR-525]
        : The cell will be used as a timing model.
```
**해결:** 해당 libcell의 `function`/상태표 정의를 라이브러리 공급업체와 함께 점검.

#### 4) 타이밍 아크 누락
```text
Warning : Libcell has no area attribute. [LBR-9]
Warning : Missing a function attribute in the output pin definition. [LBR-518]
Warning : Library cell has no output pins defined. [LBR-9]
```
**해결:** 출력 핀 function/area/timing arc 정의 보완. (출력 핀이 GND/VDD에 묶인 특수 셀은 타이밍 모델로 취급될 수 있음)

#### 5) 모순된 타이밍 아크(contradictory arcs)
```text
Warning : Found a combinational arc ... and a sequential arc ... between the same pair of pins. [LBR-96]
```
**해결:** 핀 쌍당 sequential/combinational 중 하나만 남기도록 라이브러리 수정.

#### 6) 기능 충돌(conflict in function)
state table/function의 상태 충돌로 비결정적 동작이 발생하면 timing model로 처리될 수 있습니다.
**해결:** 상태표 항목 충돌 제거.

#### 7) 래치/FF에서 타이밍 아크와 function 불일치
```text
Error : Both data_in and preset/clear are active at the same time. [LBR-158]
Warning : Cell will be treated as a timing model. [LBR-158]
```
**해결:** `preset`/`clear` 등 제어 신호의 기능/타이밍 정의를 일관되게 수정.

#### 8) state table 충돌(예: B == C == 1)
```text
Warning : Found conflicting state table entries. [LBR-33]
...
        : Conflicting state values for pin 'Y' are 0 and 1, for the condition "B == 1 and C == 1".
```
**해결:** 우선순위가 의도와 맞도록 조건을 명시적으로 분리(예: `B & !C`, `C & !B`).

#### 9) 마스터-슬레이브 래치 pair 누락
```text
Warning : Could not find a master latch for the slave latch. [LBR-153]
        : The master latch was not found for the slave latch 'IQ'. The cell will be treated as a timing model.
```
**해결:** master/slave pair의 `next_state`/`clocked_on` 등 속성을 점검.

<br><br>
---
[TOC](#3using-the-Libraries-라이브러리-사용)

## 실습 체크 포인트 (교육용)
- `init_lib_search_path` / `library`를 root(`/`) 기준으로 올바르게 설정했는지 확인
- 복수 라이브러리는 **동시에** 로드했는지 확인
- `avoid`/`dont_touch`/`dont_use`의 의미 차이 구분
- Liberty 조회(`get_liberty_attribute`)로 셀/핀/아크 속성 확인
- timing model 경고(LBR 계열) 발생 시 라이브러리 정의(arc/function/state table) 점검
