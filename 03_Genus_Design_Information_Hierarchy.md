# 2.Genus Design Information Hierarchy (Genus 설계 정보 계층)

<br><br>
Design Information Hierarchy는 설계 데이터(객체/속성)를 담는 Genus 내부 데이터베이스 구조입니다. <br>
Genus 세션이 시작되면 기본 계층이 메모리에 자동 생성되며, 라이브러리/설계를 로드하고 elaborate하기 전에는 최상위 디렉터리가 비어 있습니다.  <br>
라이브러리 로드 및 설계 로드/정교화(elaboration) 후 계층이 확장됩니다.

<br>

**그림 2.1: Design Information Hierarchy**

![](attachments/537085214/537085215.gif)

<br><br><br>

## 하위 문서
- [Describing the Design Information Hierarchy](#설계-정보-계층-설명)
- [Manipulating Objects in the Design Information Hierarchy](#설계-정보-계층의-객체-조작)
- [Finding Information in the Design Information Hierarchy](#설계-정보-계층에서-정보-찾기)
- [Saving the Design Information Hierarchy](#설계-정보-계층-저장)

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## Setting the Current Design (현재 설계 설정)

모든 Genus 작업은 **현재 설계(current design)** 에 대해서만 수행됩니다.

- 최상위 설계가 1개면 자동으로 current design이 됩니다.
- 최상위 설계가 여러 개면 사용자가 직접 지정해야 합니다.

현재 설계로 이동:

```tcl
genus:root: 1> vcd design:top_level_design
```

원하는 설계 디렉터리로 이동한 뒤 제약 설정/작업을 수행할 수 있습니다. 예: `FSH` 모듈 최적화 방지

```tcl
genus:root: 2> vcd module:SEQ_MULT/FSH/
genus:module:SEQ_MULT/FSH 3> set_db . .dont_touch true
```

디렉터리 이동 없이 `get_db`로 객체를 지정할 수도 있습니다.

```tcl
genus:root: 3> set_db [get_db modules *FSH] .dont_touch true
```

특정 설계 기준으로 모듈을 찾을 때:

```tcl
genus:root: 3> set_db [get_db design:top_level_design .modules *FSH] .dont_touch true
```

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## Specifying Hierarchy Names (계층 이름 지정)

산술/논리/레지스터 파일 등 내부 생성 모듈에 대해 Genus가 암묵적으로 만드는 계층 이름의 접두사를 제어할 수 있습니다.

```tcl
genus:root: 1> set_db gen_module_prefix name_prefix
```

- 지정한 `gen_module_prefix`가 내부 생성 모듈 전체에 사용됩니다.
- 기본값은 접두사 없음.
- root(`/`) 레벨에서만 유효합니다.
- **HDL 파일 로드 전에** 설정해야 합니다.

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## 설계 정보 계층 설명

최상위 디렉터리는 `/`(root)입니다. root 아래에는 `flows/`, `libraries/`, `tech/`, `commands/`, `designs/`, `hdl_libraries/`, `messages/`, `obj_types/` 등이 있습니다.

![](attachments/537085234/537085235.gif)

### Top-Level (root) 디렉터리에서 작업

`/`에는 설계 데이터베이스 전체에 대한 유용한 정보가 들어 있습니다.

```tcl
genus:/ 12> vls -a
...
     Attr Name                 Obj Type                          Attr Type       Value
 ---------------------------- ------------------------------ ------------------- ----------------
                  bus_naming   root                                   string          %s[%d]
               command_log   root                                   string          genus.cmd
         current_design ...  root                                   string          (none)
...
```

주요 root 속성 예:
- `bus_naming`: 버스 비트 명명 규칙(기본 `%s[%d]`, 예: `data[0]`)
- `hdl_track_filename_row_col`: `get_db`로 HDL 소스 위치(file/row/col) 추적 허용 여부
- `current_design`: 현재 설계 이름
- `hdl_language`: `vhdl`/`v1995`/`v2001`/`sv` (기본 `v2001`)

기본 bus naming에서 비트 선택 스타일로 바꾸는 예:

```tcl
genus:/ 24> set_db bus_naming %s<%d>
genus:/ 25> vls -a bus_naming
bus_naming  root  string  %s<%d>
```

### designs 디렉터리에서 작업

`/designs`에는 읽어 들인 설계들이 포함됩니다. 설계는 포트, 인스턴스, 서브디자인(모듈) 등의 객체로 구성됩니다.

![](attachments/537085234/537085236.gif)

예: `flatten.v`를 읽고 elaborate 후 designs 확인

```tcl
genus:root: 3> read_hdl flatten.v
genus:root: 4> elaborate
genus:root: 5> vcd /designs/
genus:/designs> vls
flatten/
```

모듈/인스턴스/핀/포트/넷 탐색 예:

```tcl
genus:/designs> vcd flatten
genus:/designs/flatten> vls modules/
generic_adder/  generic_subtractor/

genus:/designs/flatten> vls instances/
i1/  i2/

genus:/designs/flatten> vls -l pins/clk
Pin: flatten/clk

genus:/designs/flatten> vls -l ports/
... Port: flatten/clk ... direction in
... Port: flatten/a[3] ...
```

`vls -R`로 재귀적으로 하위 객체를 볼 수 있습니다.

**Figure 2.4: Instantiated Primitive**

![](attachments/537085234/537085237.gif)

#### designs/계층 관련 주요 속성
- `dont_touch` (subdesign): true면 해당 계층 최적화 방지
- `boundary_opto` (subdesign): 계층 경계 최적화 허용(기본 true)
- `ungroup_ok` (subdesign): ungroup 허용 여부
- `group_name` (hinst): 인스턴스 그룹 이름
- `preserve` (instance): 인스턴스 보존
- `dont_touch` (instance): 인스턴스 변경 금지
- `dont_use` (libcell): 매핑 시 사용 금지

(원본의 multiplier 합성 예제는 `dont_touch`, `group_name`, `dont_use` 효과를 보여줍니다.)

#### Designs Directory의 오브젝트/속성 매트릭스(요약)
원본 문서는 design/subdesign/instance/hinst/net/hnet/port/pin/hport/hpin 별로 공통 속성(`name`, `base_name`, `escaped_name` 등)과 고유 속성(`is_combinational`, `is_sequential`, `max_fanout`, `dont_touch`, `preserve` 등)을 표로 제공합니다. 세부 목록은 원본 `Describing_the_Design_Information_Hierarchy.html` 표를 참고하십시오.

#### Designs Directory 흐름

**그림 2.5: Design Directory Flow**

![](attachments/537085234/537085238.gif)

### libraries 디렉터리에서 작업

`/libraries`는 `read_libs`로 로드된 타이밍/기술 라이브러리 정보를 담습니다. 같은 `library_domain`의 .lib들은 하나의 library 객체로 병합될 수 있습니다.

![](attachments/537085234/537085239.gif)

```tcl
genus:/> vcd libraries/
genus:/libraries> vls
technology/  mylib/
```

라이브러리 셀 조회/선택 예:

```tcl
get_db [get_db lib_cells *] .base_name
get_db lib_cells *DFF*
set_db [get_db lib_cells */SDFF*] .dont_use true
set_db [get_db lib_cells my_lib/SRDFF*] .avoid true
```

#### Default Libraries / Domains
- `default`: `library_domain`을 지정하지 않은 라이브러리의 기본 도메인
- `physical_default`: LEF 물리 라이브러리용 기본 도메인
- `power_default`: 파워 셀(항상 사용 가능해야 하는 셀)용 도메인

#### 라이브러리 객체 타입
- `library`: .lib/.lib.gz 집합(논리/물리/타이밍 뷰)
- `libcell`: 라이브러리 셀
- `libpin`: 라이브러리 셀 핀
- `libarc`: 타이밍 아크
- `pg_libpin`: 파워/그라운드 라이브러리 핀

라이브러리 객체 간 관계:

![](attachments/537085234/537085240.gif)  ![](attachments/537085234/537085241.gif)

#### 주요 라이브러리 속성(예)
- library: `default_threshold_voltage_group`, `operating_conditions`, `loaded_files` 등
- libcell: `area`, `dont_use`, `avoid`, `is_sequential`, `clock_pin`, `pins` 등
- libpin: `capacitance`, `direction`, `max_capacitance`, `max_transition` 등
- libarc: `timing_type`, `related_pin`, `mode` 등

예:

```tcl
get_db lib:my_lib *
get_db [get_db lib_cells *] .is_black_box
get_db [get_db lib_cells *] .cell_leakage_power
get_db [get_db base_cell:slow/DFFRX1 .lib_pins -if .direction==out] .function
```

#### clocks 디렉터리
design 클록 정보를 포함하며 `create_clock`, `create_generated_clock` 결과가 반영됩니다.

```tcl
get_db clocks:
get_db clocks:*/my_clk *
```

![](attachments/537085234/537085245.gif)

#### cost_groups 디렉터리
`define_cost_group` 등으로 생성된 cost group 확인.

![](attachments/537085234/537085246.gif)

#### SD/DCG (Sequencial Data / Datapath Cost Group)
RTL 단계/DFT 매핑 후 비교를 위한 자동 생성 cost group 관련 예시와 보고서(`report timing -group ...`)가 원본에 포함됩니다.

![](attachments/537085234/537085242.gif)
![](attachments/537085234/537085243.gif)

### hdl_libraries 디렉터리에서 작업

RTL 분석(`read_hdl`) 후 모듈이 저장되는 위치입니다. RTL 컴포넌트를 찾아 속성(예: `ungroup`)을 설정할 때 사용합니다.

```tcl
genus:root: 4> read_hdl inc1.v
genus:root: 5> vcd hdl_libraries/
genus:/hdl_libraries> vls
default/
```

VHDL 라이브러리 지정/분석 예:

```tcl
set_db hdl_vhdl_read_version 1993
read_hdl -library IEEE -vhdl file1.vhd
read_hdl -library MY_LIB -vhdl file2.vhd
```

`hdl_libraries` 구성:

![](attachments/537085248/537085252.gif)

### obj_types 디렉터리에서 작업

객체 타입과 해당 속성 목록을 확인하는 디렉터리입니다(값은 직접 표시되지 않고 `vls -l/-a` 또는 `get_db` 사용).

```tcl
genus:root: 1> vcd obj_types/
genus:/obj_types> vls
...
design  hinst  hnet  hpin  hport  instance  libarc  libcell  library  libpin  net  pin  port  ...
```

특정 객체 타입의 속성 보기:

```tcl
genus:/obj_types> vls -l base_cell/
...
avoid  bool  ...  false
base_name  string  ...
dont_use  bool  ...
is_buffer  bool  ...
is_macro  bool  ...
```

**Figure 2.8: obj_types Directory**

![](attachments/537085234/537085244.gif)

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## 설계 정보 계층의 객체 조작

각 객체 타입에는 정교화 전 설계를 조작할 수 있는 속성이 있습니다(전체 목록은 *Genus Attribute Reference* 참고). low-power flow에서는 CPF/활동 파일(TCF, VCD)을 읽기 전에 ungroup을 수행하지 않는 것이 권장됩니다.

### Ungrouping Modules During and After Elaboration

#### Elaboration 중 Ungroup ( /hdl_libraries )
`/hdl_libraries`에서 elaboration 중 모듈/컴포넌트를 ungroup하여 설계 계층을 제어할 수 있습니다.

관련 객체 타입:
- `hdl_component`: Genus/타 툴 정의 컴포넌트
- `hdl_implementation`: 해당 컴포넌트의 아키텍처(구현)
- `hdl_architecture`: 사용자 정의 모듈
- `hdl_inst`: 사용자 정의 모듈/컴포넌트 인스턴스

기본적으로 Genus는 사용자 정의 모듈, ChipWare/DesignWare/GTECH 컴포넌트를 자동 ungroup하지 않습니다.

예시:

```tcl
# 특정 사용자 모듈의 모든 인스턴스 flatten
set_db hdl_architecture:default/foo .ungroup true

# 특정 인스턴스만 ungroup
set_db inst:default/foo/inst1 .ungroup true

# 툴 정의 컴포넌트/아키텍처/인스턴스 ungroup
set_db [get_db hdl_components $component_name] .ungroup true
set_db [get_db hdl_architectures $module_name] .ungroup true
set_db [get_db hdl_insts $instance_name] .ungroup true

# 산술 ChipWare(CW_add 등) ungroup으로 carry-save 최적화 여지 확대
set_db [get_db hdl_components *CW_add] .ungroup true
```

#### Elaboration 후 Ungroup (인스턴스 대상)
ungroup은 인스턴스에 대해서만 수행합니다.

```tcl
set_db gen_module_prefix CDN_DP_
read_hdl files
elaborate
# constraints 설정
syn_generic
syn_map

set all_subdes [get_db modules CDN_DP*]
foreach sub_des $all_subdes {
  set inst [get_db insts $sub_des]
  ungroup $inst
}
```

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## 설계 정보 계층에서 정보 찾기

주요 탐색 명령:
- `vcd`: 디렉터리 이동
- `vls`: 객체/속성 목록
- `vfind`: 객체 검색(태그 필터 포함)
- `get_db` / `set_db`: 객체/속성 조회 및 설정

### vcd로 계층 탐색

```tcl
vcd <design_object>
vpwd
vcd -                           # 이전 위치로
vcd                             # 최상위(root)로
vcd .. / vcd ../..
```

예:

```tcl
genus:/designs> vcd mult
genus:/designs/mult> vcd ..
```

### vls로 객체/속성 나열

```tcl
vls                 # 현재 디렉터리 객체 나열
vls -l              # 속성 값 포함(긴 형식)
vls -la             # 전체 속성 값 포함
vls -R              # 재귀
vls -a <dir>        # 지정 디렉터리 전체 속성
```

예:

```tcl
genus:/> vls
commands/  designs/  flows/  hdl_libraries/  libraries/  messages/  obj_types/  tech/

genus:/designs/mult> vls -l hinst:datapath_C26
Hinst: mult/datapath_C26
```

### get_db로 정보 검색

`get_db`는 Genus 세션 어디서나 객체를 검색/조회할 수 있는 범용 명령입니다.

기본 형태:

```tcl
get_db [-uniq] object(s) [.<attribute> | <object>]
```

예:

```tcl
# 특정 경로 핀/넷 조회
get_db pins  /designs/dtmf_chip_core/results_conv_i1/*
get_db nets  /designs/dtmf_recvr_core/tdigit_reg_reg[2]/q

# 와일드카드
get_db hinsts *results_conv*
get_db hinsts *results_conv_i1*

# 체인 접근
get_db /designs/dtmf_chip_core/instances_hier/tdigit_reg_reg[2] .pins.name

# 라이브러리 셀/영역
get_db [get_db lib_cells */AN2] .area

# -if / -foreach 필터링
get_db [get_db ports * -if .direction==in] .name
```

`vfind` 예(태그 필터):

```tcl
vfind / -hinst *
vfind . -hinst * -tag cds*
```

계층 탐색 흐름(도식):

![](attachments/537085268/537085269.gif)

### 샘플 네비게이션 요약
1. `read_hdl design.v` → `elaborate`
2. `/designs/<top>/` 아래에서 `instances_hier`, `pins`, `ports`, `nets` 확인
3. `get_db`/`vls -R`로 하위 계층, 비트 분해 핀(`scan_out[1]` 등) 확인
4. 라이브러리 로드 후 `/libraries/<lib>/libcells/`에서 셀/기능(`function`) 확인

예:

```tcl
read_hdl design.v
elaborate
vcd /designs/test2/
vls -R

read_libs /library/typical.lib
vcd /libraries/typical/libcells/
vls -R
get_db lib_pin:typical/ADDFX1/Q .function
# ((A ^ ((B ^ CI))) + ((B * CI) + (A * (CI + B))))
```

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## 설계 정보 계층 저장

백업/문서화 등을 위해 계층 정보를 파일로 저장할 수 있습니다. 아래는 Tcl/Genus 명령으로 계층을 저장하는 예시입니다.

```tcl
proc vdir_save {args} {
  set pov [parse_options [calling_proc] fil $args \
    "-detail bos include detailed info" detail \
    "drs root vdir from which to start saving data" vdir]

  switch -- $pov {
    -2 {return}
    0 {error "Failed on [calling_proc]"}
  }

  foreach x [lsort -dictionary [find $vdir * *]] {
    # simple data
    set data $x
    # detail data
      if {$detail} {
        redirect -variable data "ls -a $x"
      }
    puts $fil $data
  }

  if {![string equal $fil "stdout"]} {
    close $fil
  }
}
```

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## 실습 체크 포인트 (교육용)
- `vcd/vls/vpwd`로 Design Information Hierarchy 탐색
- `get_db`로 pins/nets/hinsts/lib_cells 조회
- `dont_touch`, `dont_use`, `ungroup` 속성의 적용 위치(root/designs/hdl_libraries/libraries) 구분
- `gen_module_prefix`는 `read_hdl` 이전에 설정

*원본의 상세 표/긴 예제는 해당 HTML 파일을 함께 참고하면 좋습니다.*
