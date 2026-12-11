# 5.Elaborating the Design (설계 정교화)

> 원본: `Elaborating_the_Design.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

Elaboration(정교화)은 여러 설계 검사와 최적화를 수행하며, 합성(synthesis)으로 진행하기 위한 필수 단계입니다.

![](attachments/537085304/537085312.gif)

## 하위 문서
- [Performing Elaboration](#정교화-수행)
- [Specifying Top-Level Parameters or Generic Values](#탑레벨-파라미터generic-값-지정)
- [Specifying HDL Library Search Paths](#hdl-라이브러리-검색-경로-지정)
- [Elaborating a Specified Module or Entity](#특정-모듈엔티티-정교화)
- [Naming Individual Bits of Array and Record Ports and Registers](#배열record-포트레지스터-비트-명명)
- [Naming Individual Bits of Multi-Bit Wires](#멀티비트-와이어-비트-명명)
- [Naming Parameterized Modules](#파라미터화-모듈-명명)
- [Keeping Track of the RTL Source Code](#rtl-소스-코드-추적)
- [Grouping an Extra Level of Design Hierarchy](#추가-설계-계층-그룹화)

<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 정교화 수행

`elaborate` 명령은 기본적으로 최상위 설계와 그 참조를 자동으로 정교화합니다. 정교화 동안 Genus는 다음을 수행합니다.

- 데이터 구조 생성
- 설계 내 레지스터 추론(infer)
- 상위 수준 HDL 최적화(예: dead code 제거)
- 의미(semantic) 검사

RTL 파일과 함께 게이트 레벨 netlist를 읽은 경우, elaboration 중 기술 라이브러리 참조에 자동으로 링크합니다(별도 link 명령 불필요).

```tcl
elaborate [-parameters param] [-lib_path path]... [-lib_extension ext]... [module]...
```

정교화가 끝나면 미해결 참조(unresolved references)가 표시될 수 있습니다.

```text
Done elaborating 'top_level_module_name>'.
Cannot resolve reference to ref01>
Cannot resolve reference to ref02>
...
```

정교화 후에는 전체 설계에 대한 내부 데이터 구조가 생성되므로 제약 적용 및 후속 작업을 수행할 수 있습니다.

### 파라미터 없이 정교화
1. `read_hdl`로 Verilog 파일 로드
2. 탑레벨 모듈 정교화

```tcl
elaborate toplevel_module
```

### 파라미터를 지정해 정교화
기존 설계 파라미터를 elaboration 시 덮어쓸 수 있습니다.

```verilog
module alu(...);
  parameter width=8;
  ...
endmodule
```

```tcl
elaborate alu -parameters 16
```

여러 파라미터가 있으면 코드에 선언된 순서대로 값을 지정해야 합니다(건너뛰기 금지).

```tcl
elaborate design1 -parameters {16 8 32}
```


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 탑레벨 파라미터/Generic 값 지정

자동 정교화는 상위 설계에서 인스턴스화된 경우에 잘 동작하지만, 탑레벨 모듈/엔티티를 다른 파라미터/Generic 값으로 직접 정교화해야 하는 경우가 있습니다.

### 기본 파라미터 값 오버라이드

![](attachments/537085343/537085344.gif)

Named association으로 지정:

```tcl
elaborate -parameters { {name1 value1} {name2 value2} ...} [module...]
```

- 지정한 파라미터가 실제보다 적으면 나머지는 기본값 사용
- 실제보다 많으면 초과분은 무시

예:

```tcl
elaborate ADD -parameters {{L 0} {R 7}}
```

여러 비트폭을 순회하며 정교화:

```tcl
foreach i {0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15} {
  eval elaborate ADD -parameters "{{L 0} {R [expr $i]}}"
}
```


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## HDL 라이브러리 검색 경로 지정

`elaborate` 시 미해결 모듈/엔티티 파일을 찾을 디렉터리 목록을 지정할 수 있습니다.

```tcl
set_db init_hdl_search_path {../location_of_top}
read_hdl top.v
elaborate -lib_path ../mylibs -lib_path /home/verilog/libs -lib_extension ".h" -lib_extension ".v"
```

동일 의미:

```tcl
elaborate -lib_path {../mylibs /home/verilog/libs} -lib_extension { ".h" ".v" }
```

탐색 방식:
- `init_hdl_search_path`에서 top 파일을 찾음
- 파싱 후 미정의 모듈(예: `sub`)을 `-lib_path`에서 탐색
- 지정한 확장자 순서대로 `모듈명+확장자` 파일을 찾음 (`sub.h` → `sub.v`)

## 특정 모듈/엔티티 정교화

특정 Verilog 모듈(및 하위 모듈) 또는 VHDL entity(및 components)에 대해 generic netlist를 생성하려면:

```tcl
elaborate des_top
```


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 배열/Record 포트/레지스터 비트 명명

배열/VHDL record의 개별 비트에 해당하는 순차 요소(FF/latch) 인스턴스 이름 및 bit-blasted 포트 이름 형식을 제어할 수 있습니다.

- `hdl_array_naming_style` (기본 `%s[%d]`)
- `hdl_record_naming_style` (기본 `%s[%s]`)
- `hdl_reg_naming_style` (기본 `%s_reg%s`)

설정 시 Tcl 특수문자(예: 대괄호)는 이스케이프해야 합니다.

```tcl
set_db hdl_array_naming_style %s\[%d\]
```

### 명명 규칙 요약
- `hdl_array_naming_style`: 배열 변수/신호의 개별 요소 이름 형식 (`%s`=변수명, `%d`=비트 번호)
- `hdl_record_naming_style`: record 변수/신호의 개별 요소 이름 형식 (`%s` 2개: 변수명, 필드명)
- `hdl_reg_naming_style`: 신호/변수에서 추론된 FF/latch 인스턴스 이름 형식 (`%s` 2개: 원 변수명, 비트 번호)

### 예시(원본 표 요약)

| 구분 | 입력 Verilog | Netlist Wire | Netlist Instance |
|---|---|---|---|
| scalar | `reg a;` | `wire a;` | `CDN_flop a_reg (...);` |
| bit-vector | `reg [1:0] b;` | `wire [1:0] b;` | `CDN_flop \b_reg[0] (...);` |
| array | `reg [1:0] c[5:4][3:2]` | `wire [1:0] \c[4][2];` | `CDN_flop \c_reg[4][2][0] (...);` |
| record | `typedef struct { [1:0] f1; f2; } rec_type; rec_type d;` | `wire [1:0] \d[f1]; wire \d[f2];` | `CDN_flop \d_reg[f2] (...);` |


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 멀티비트 와이어 비트 명명

버스 와이어의 개별 비트 이름 형식은 `hdl_bus_wire_naming_style`로 지정합니다(정교화 전에 설정).

- 기본값: `%s[%d]` (`%s`: 변수명, `%d`: 비트 인덱스)

예:

```tcl
set_db hdl_bus_wire_naming_style %s__%d
read_hdl test.v
elaborate
```

입력 RTL(요약):
```verilog
module test1(clk,d,q);
  input clk;
  input [0:3] d;
  output [0:3] q;
  reg [0:3] q, tmp;
  always @ (posedge clk) begin
    tmp = d;
  end
  always @ (posedge clk) begin
    q = tmp;
  end
endmodule
```

정교화 후 netlist 예(일부):
```verilog
wire tmp__0, tmp__1, tmp__2, tmp__3;
CDN_flop \tmp_reg[3] (.clk (clk), .d (d[3]), ... .q (tmp__3));
...
CDN_flop \tmp_reg[0] (.clk (clk), .d (d[0]), ... .q (tmp__0));
```


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 파라미터화 모듈 명명

파라미터화 모듈에서 생성되는 모듈 이름 형식은 `hdl_parameter_naming_style`로 지정합니다.

```tcl
set_db hdl_parameter_naming_style _%s%d
```

`elaborate`는 인스턴스화 시 전달된 파라미터 값을 전파하여 모듈을 생성합니다. 예를 들어 `BOT` 모듈의 `L`, `R` 파라미터가 7,0이면 생성 모듈명은 `BOT_L7_R0` 형태가 됩니다.

### 자동 정교화 예시

![](attachments/537085335/537085336.gif)

### VHDL 예시 기반 suffix 포맷 비교

원본 VHDL 예:

![](attachments/537085335/537085337.gif)

#### `_ %s_%d` 포맷
```tcl
set_db hdl_parameter_naming_style "_%s_%d"
read_hdl -language vhdl test.vhd
elaborate top
write_hdl
```

![](attachments/537085335/537085338.gif)

#### 기본 `_ %s%d` 포맷
```tcl
set_db hdl_parameter_naming_style "_%s%d"
read_hdl -language vhdl test.vhd
elaborate top
write_hdl
```

![](attachments/537085335/537085339.gif)

#### `_ %d` 포맷
```tcl
set_db hdl_parameter_naming_style "_%d"
read_hdl -language vhdl test.vhd
elaborate top
write_hdl
```

![](attachments/537085335/537085340.gif)


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## RTL 소스 코드 추적

RTL 소스 위치(파일명/행/열)를 추적하려면 다음 속성을 사용합니다.

```tcl
set_db hdl_track_filename_row_col { true | false }
```

- 기본값: `false`
- `true`로 설정하면 최적화 전 인스턴스의 filename/line/column 정보를 추적
- 이후 에러/경고 메시지에도 이 정보가 활용됨
- **`elaborate` 전에** 설정해야 함


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 추가 설계 계층 그룹화

일반적으로 RTL에 표현된 설계 계층은 유지됩니다. `elaborate`는 사용자가 정의한 계층을 기본적으로 ungroup하지 않으며, 기본적으로 툴 정의 계층도 추가하지 않습니다. 다만 다음 경우에 추가 계층이 생성될 수 있습니다.

1. datapath component가 있는 경우
2. `hdl_procedure` 또는 `hdl_block` 객체의 `group` 속성이 비어 있지 않은 값으로 설정된 경우

`read_hdl` 이후, `elaborate` 이전에 `set_db`로 `group` 값을 설정합니다.

- `hdl_procedure`: VHDL process 또는 Verilog `always`의 named begin-end 블록
- `hdl_block`: VHDL block
- 같은 non-empty `group` 값을 가진 객체들은 동일 설계 계층(모듈/엔티티 경계 내부)에서 하나의 추가 계층 모듈로 그룹화됩니다.
- 사용자 정의 계층 경계를 넘어 그룹화되지는 않습니다(서로 다른 module/entity면 병합되지 않음).

### Verilog: 여러 named block 그룹화

![](attachments/537085323/537085324.gif)

```tcl
read_hdl test.v
set_db [get_db hdl_procedures *b1] .group xgrp
set_db [get_db hdl_procedures *b3] .group xgrp
elaborate
write_hdl
```

결과(일부):

![](attachments/537085323/537085325.gif)

### VHDL: 여러 labeled process 그룹화

![](attachments/537085323/537085326.gif)

```tcl
read_hdl -language vhdl test.vhd
set_db [get_db hdl_procedures *b1] .group xgrp
set_db [get_db hdl_procedures *b3] .group xgrp
elaborate
write_hdl
```

### VHDL: 여러 labeled block 그룹화

![](attachments/537085323/537085327.gif)

```tcl
read_hdl -language vhdl test.vhd
set_db [get_db hdl_blocks *b1] .group xgrp
set_db [get_db hdl_blocks *b3] .group xgrp
elaborate
write_hdl
```

### 파라미터화 인스턴스 + 그룹화 (Verilog/VHDL)
- 동일 파라미터 값의 다중 인스턴스: uniquify 결과가 공유되며 그룹화된 블록도 하나의 모듈로 나타날 수 있음
- 서로 다른 파라미터 값: uniquify로 부모 모듈이 분리되므로 그룹화된 블록도 분리된 모듈로 생성됨
- 즉, **그룹화는 파라미터 uniquify 이후**에 일어납니다.

예(Verilog parameterized named block):

![](attachments/537085323/537085328.gif)

```tcl
read_hdl test.v
set_db [get_db hdl_procedures *blok] .group xgrp
elaborate
write_hdl
```

예(VHDL parameterized process):

![](attachments/537085323/537085329.gif)

```tcl
read_hdl -language vhdl test.vhd
set_db [get_db hdl_procedures *blok] .group xgrp
elaborate
write_hdl
```

예(VHDL parameterized block):

![](attachments/537085323/537085330.gif)

```tcl
read_hdl -language vhdl test.vhd
set_db [get_db hdl_blocks *blok] .group xgrp
elaborate
write_hdl
```

### generate 루프 내부 블록/프로세스 그룹화
`for generate` 내부 named block/process는 elaboration 전에는 하나의 `hdl_procedure` 객체로 보일 수 있지만, 루프 unroll 후 복제됩니다. 이때 `group` 값은 복제본에 유지되며, 동일 그룹 값이면 하나의 모듈로 그룹화될 수 있습니다. unroll/복제는 elaboration 중간에 일어나므로 복제된 객체에 서로 다른 group 값을 개별 지정할 수는 없습니다.

VHDL generate/process 예:

![](attachments/537085323/537085331.gif)

```tcl
read_hdl -language vhdl test.vhd
set_db [get_db hdl_procedures *blok] .group xgrp
elaborate
write_hdl
```


<br><br>
---
[TOC](#5Elaborating-the-Design-설계-정교화)

## 실습 체크 포인트 (교육용)
- `read_hdl` 후 `elaborate` 수행 순서 확인
- unresolved reference 발생 시 라이브러리/검색 경로/모듈명 점검
- 파라미터 override 시 순서 기반 지정 vs named association 구분
- 명명 스타일 속성(`hdl_*_naming_style`)은 **elaborate 전** 설정
- `hdl_track_filename_row_col`은 디버깅 시 유용(성능/로그 필요에 따라 사용)
- `group` 속성은 `read_hdl` 후 `elaborate` 전 설정
