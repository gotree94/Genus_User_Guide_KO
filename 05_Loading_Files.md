# 4.Loading Files (파일 로드)

이 장에서는 HDL/스크립트/플로어플랜 등 파일을 Genus로 로드하는 방법을 설명합니다.

![](attachments/537085268/537085271.gif)

## 하위 문서
- [Updating Scripts through Patching](#패치를-통한-스크립트-업데이트)
- [Running Scripts](#스크립트-실행)
- [Reading HDL Files](#hdl-파일-읽기)
- [Reading Verilog Files](#verilog-파일-읽기)
- [Reading VHDL Files](#vhdl-파일-읽기)
- [Reading Designs with Mixed Verilog and VHDL Files](#verilogvhdl-혼합-설계-읽기)
- [Reading and Elaborating a Structural Netlist Design](#구조적-netlist-설계-읽기--정교화)
- [Reading a Partially Structural Design](#부분-구조적-설계-읽기)
- [Keeping Track of Loaded HDL Files](#로드된-hdl-파일-추적)
- [Importing the Floorplan](#플로어플랜-가져오기)

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## 패치를 통한 스크립트 업데이트

Genus 패치 메커니즘은 다음 공식 릴리스를 기다리지 않고 Tcl 기반 수정으로 문제를 우회/해결할 수 있게 합니다. 테이프아웃 막바지에는 전체 새 릴리스 기능을 흡수하지 않고 필요한 이슈만 적용하는 데 유용합니다.

- 패치는 특정 버전/버전 범위에 연결되며, 해당 버전에만 적용됩니다.
- 초기화 시 자동으로 소스되므로 사용자 스크립트를 직접 수정할 필요가 줄어듭니다.

패치 적용 방법(둘 중 하나):
1. 패치를 아래 디렉터리에 복사
   ```text
   $CDN_SYNTH_ROOT/lib/cdn/patches
   ```
   (디렉터리가 없으면 생성)
2. 임의 디렉터리에 패치를 두고 환경 변수 `CDN_SYNTH_PATCH_DIR`를 해당 디렉터리로 지정

패치가 성공적으로 로드되면 Genus 배너 버전에 패치 ID가 표시됩니다(예: 15.20에 patch 1,3 적용 시 `15.20.p.1.3`). `program_version` 속성 자체는 변경되지 않으며, 패치 ID 순서는 로드 순서를 따릅니다.

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## 스크립트 실행

Genus는 Tcl 기반이므로 명령을 일일이 입력하지 않고 스크립트로 실행할 수 있습니다.

- UNIX 명령줄에서 `-f`로 실행:
  ```bash
  unix> genus -f script_file1 -f script_file2 ...
  ```
  여러 스크립트는 `-f`를 반복 지정하며, 입력 순서대로 실행됩니다.

- Genus 실행 후 스크립트 포함/실행:
  ```bash
  unix> genus  include script_file1 script_file2 ...
  ```
  또는 Genus 셸에서:
  ```tcl
  genus:root: 2> source script_file1 script_file2 ...
  ```

샘플은 [Synthesis Template](../cadence-doc/GENUS231-doc/doc/genus_user/Synthesis_Template.html) 참고. GUI 상호작용 스크립팅은 *Genus GUI Guide*를 참고하십시오.

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## HDL 파일 읽기

Genus는 Verilog/SystemVerilog/VHDL RTL을 읽어 합성할 수 있습니다. (구조적 netlist도 읽기 가능)

### 읽기 전 확인 사항
- 타깃 기술 라이브러리 로드: `init_lib_search_path`, `library` 설정
- HDL 검색 경로 설정: `init_hdl_search_path` (`read_hdl` 탐색 경로)
- 필요 시 스크립트 검색 경로: `script_search_path`

### 기본 명령
- `read_hdl`: HDL 파일 읽기(분석)
- `elaborate`: 정교화(설계 구성/링크)

예:
```tcl
set_db init_hdl_search_path {./rtl ./ip}
read_hdl -sv top.sv pkg.sv
elaborate
```

> 참고: `read_hdl`은 파일을 분석해 내부 표현으로 저장하며, 실제 설계 계층/연결 구성은 `elaborate`에서 이루어집니다.

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## Verilog 파일 읽기

Verilog/SystemVerilog 파일은 `read_hdl`로 읽습니다.

```tcl
read_hdl design.v
read_hdl -sv design.sv
```

혼합 파일/여러 파일:
```tcl
read_hdl file1.v file2.v top.v
read_hdl -define {SYNTHESIS=1 WIDTH=32} rtl/*.v
```

권장 사항:
- 파일 순서/패키지 의존성 확인(SystemVerilog 패키지 먼저)
- `define` 매크로는 `-define`로 전달
- include 경로는 `init_hdl_search_path` 또는 관련 옵션으로 관리
- 문법/언어 버전 이슈가 있으면 로그의 HDL 경고/에러를 먼저 해결

원본 Verilog 관련 그림(참고):
![](attachments/537085289/537085290.gif)
![](attachments/537085289/537085291.gif)
![](attachments/537085289/537085292.gif)
![](attachments/537085289/537085293.gif)
![](attachments/537085289/537085294.gif)
![](attachments/537085289/537085295.gif)
![](attachments/537085289/537085296.gif)
![](attachments/537085289/537085297.gif)
![](attachments/537085289/537085298.gif)
![](attachments/537085289/537085299.gif)
![](attachments/537085289/537085300.gif)

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## VHDL 파일 읽기

VHDL 파일도 `read_hdl -vhdl`로 읽습니다. 필요 시 언어 버전/라이브러리 옵션을 지정합니다.

```tcl
read_hdl -vhdl top.vhd pkg.vhd
read_hdl -library IEEE -vhdl file1.vhd
read_hdl -library MY_LIB -vhdl file2.vhd
```

권장 사항:
- VHDL 라이브러리 이름(`-library`)과 분석 순서 확인
- 동일 라이브러리 유닛 의존성 순서(패키지 → 아키텍처 등) 유지
- 필요 시 `set_db hdl_vhdl_read_version 1993|2008` 등 환경/버전 설정 확인


<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## Verilog/VHDL 혼합 설계 읽기

Genus는 Verilog와 VHDL이 섞인 설계를 읽을 수 있습니다.

```tcl
read_hdl -vhdl pkg.vhd rtl.vhd
read_hdl -sv top.sv
elaborate
```

주의:
- 각 파일에 맞는 언어 옵션(`-vhdl`, `-sv`)을 사용
- 모듈/엔티티 이름 충돌 및 바인딩 규칙 확인
- 혼합 언어 경계에서 포트 타입/범위가 일치해야 함

## 구조적 Netlist 설계 읽기 / 정교화

게이트 레벨/구조적 netlist도 `read_hdl`로 읽고 `elaborate`할 수 있습니다.

```tcl
set_db init_lib_search_path ./libs
set_db library {slow.lib}
read_hdl -netlist netlist.v
elaborate top
```

주의:
- netlist가 참조하는 라이브러리 셀을 먼저 로드해야 함
- 블랙박스/누락 셀 경고 확인
- 필요 시 DEF/floorplan은 별도 단계에서 가져오기

## 부분 구조적 설계 읽기

RTL과 구조적 모듈이 혼합된 경우에도 읽기 가능합니다. 구조적 모듈이 참조하는 셀 라이브러리는 미리 로드해야 합니다.

예시 흐름:
```tcl
## Commands for reading a technology library, and so on.
set_db library {target.lib}

## Commands for reading RTL and structural input.
read_hdl rtl_top.v
read_hdl -netlist block_netlist.v

## Command for getting/setting attributes on hdl_architecture objects
## (including the structural modules read in) under hdl_libraries vdir.
# set_db hdl_architecture:... .ungroup true

## Commands for elaboration
elaborate top

## Commands for optimization and so on.
syn_generic
syn_map
```

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## 로드된 HDL 파일 추적

로드한 HDL/설정 상태를 확인하려면 Genus의 정보 조회 명령과 로그를 활용합니다.

- `get_db`로 현재 설계/라이브러리/hdl_libraries 상태 확인
- 로그 파일(`genus.log`)에서 read/elaborate 경고 확인
- 세션 재현을 위해 실행 스크립트(`.tcl`)와 명령 로그(`.cmd`)를 함께 관리

예:
```tcl
get_db designs *
get_db hdl_libraries *
```

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## 플로어플랜 가져오기

물리 정보(DEF/플로어플랜)를 가져와 합성/최적화에 반영할 수 있습니다(플로우/설정에 따라 명령이 달라질 수 있음).

일반적인 흐름:
```tcl
# 라이브러리/RTL 읽기 및 elaborate 후
read_def floorplan.def
# 또는 플로우에 맞는 물리 데이터 읽기 명령 사용
```

확인 포인트:
- LEF/라이브러리와 DEF의 셀/레이어 이름 일치
- 스캔체인/배치 제약 등 물리 제약이 의도대로 반영되었는지 확인
- 자세한 물리 플로우는 *Genus Physical Guide* 참조

<br><br>
---
[TOC](#4Loading-Files-파일-로드)

## 실습 체크 포인트 (교육용)
- `init_lib_search_path` / `library` / `init_hdl_search_path`를 읽기 전에 설정
- `read_hdl`(분석)과 `elaborate`(구성)의 역할 구분
- Verilog/VHDL 혼합 시 언어 옵션과 파일 순서 점검
- 구조적 netlist 읽기 전 참조 라이브러리 선로드
- 패치 적용 시 배너 버전(`.p.x`)과 로그 확인
