# 6.Applying Constraints (제약 조건 적용)

이 장에서는 Genus에서 기본 제약 조건(타이밍/DRC/물리 정보/이상적 객체 등)을 적용하는 방법을 설명합니다.

![](attachments/537085345/537085347.gif)

## 하위 문서
- [Importing and Exporting SDC](#sdc-가져오기내보내기)
- [Applying Timing Constraints](#타이밍-제약-적용)
- [Importing Physical Information](#물리-정보-가져오기)
- [Applying Design Rule Constraints](#설계-규칙-제약drc-적용)
- [Creating Ideal Objects](#이상적ideal-객체-생성)


<br><br>
---
[TOC](#6Applying-Constraints-제약-조건-적용)

## SDC 가져오기/내보내기

Genus는 SDC 제약을 읽고 쓸 수 있습니다.

### SDC 가져오기
```tcl
read_sdc filename
```

### SDC 내보내기
```tcl
write_sdc > filename
```

<br><br>
---
[TOC](#6Applying-Constraints-제약-조건-적용)

## 타이밍 제약 적용

Genus에서 클록 파형은 주기당 상승 에지 1개, 하강 에지 1개를 갖는 주기 신호입니다. 클록 파형은 입력 포트, 순차 셀의 클록 핀, 외부 클록(virtual clock), 매핑된 셀, 계층 경계 핀 등에 적용할 수 있습니다.

### 클록 정의
`create_clock`(SDC) 명령을 사용합니다.

```tcl
create_clock -domain domain1 -name clk1 -period 720 [get_db ports *SYSCLK]
create_clock -domain domain2 -name clk2 -period 720 [get_db ports *CLK]
```

주의/참고:
- Genus는 시간 단위로 **picoseconds**, 커패시턴스 단위로 **femtofarads**를 사용합니다(ns/pF 아님).
- 서로 동기인 클록은 같은 clock domain으로 묶어 도메인 간 타이밍 분석이 가능하게 할 수 있습니다.
- clock domain을 지정하지 않으면 기본적으로 모든 클록이 같은 도메인으로 가정됩니다.
- 기본 도메인은 `domain_1`이며, `-domain`으로 사용자 지정 이름을 줄 수 있습니다.

### 클록 제거
`delete_obj`를 사용합니다.

```tcl
# 객체 변수로 저장한 경우
delete_obj $clock1

# 이름으로 조회해 제거
delete_obj [get_db clocks clock_name]
```

클록 객체를 제거하면 해당 클록을 참조하는 external delay가 제거되고, 해당 클록 없이는 만족할 수 없는 timing exception도 제거됩니다.

<br><br>
---
[TOC](#6Applying-Constraints-제약-조건-적용)

## 물리 정보 가져오기

합성을 물리 정보 기반으로 유도하려면 Genus에 물리 정보를 제공할 수 있습니다. 제공해야 하는 정보의 종류는 사용하는 물리 플로우에 따라 다릅니다.

자세한 내용은 *Genus Physical Guide*를 참조하십시오.

<br><br>
---
[TOC](#6Applying-Constraints-제약-조건-적용)

## 설계 규칙 제약(DRC) 적용

최적화 중 Genus는 모든 design rule constraint(DRC)를 만족하려고 시도합니다. DRC 예:
- 최대 transition
- 최대 fanout
- 최대 capacitance
- operating condition
- wire-load model

이 제약은 모듈/포트의 속성 또는 기술 라이브러리에서 지정할 수 있습니다. 사용자가 지정하지 않아도 라이브러리에서 규칙이 추론될 수 있습니다.

### max_transition
```tcl
set_db [design|port] .max_transition value
```

### max_fanout
```tcl
set_db [design|port] .max_fanout value
```

### max_capacitance
```tcl
set_db [design|port] .max_capacitance value
```

### wireload model 지정
```tcl
# top 설계에 1x1 wireload model 적용
set_db top .force_wireload 1x1
```

<br><br>
---
[TOC](#6Applying-Constraints-제약-조건-적용)

## 이상적(Ideal) 객체 생성

Ideal object는 DRC 제약이 없는 객체를 의미합니다. 예를 들어 ideal network에는 max transition/fanout/capacitance 제약이 적용되지 않습니다.

### 특정 네트워크 ideal화
해당 네트워크의 driving pin에 `ideal_network` 속성을 설정합니다.

```tcl
set_db pin:moniquea/inst2/foo .ideal_network true
```

### ideal 여부 확인
```tcl
get_db net:moniquea/ck .is_ideal
```

### Genus가 기본적으로 ideal 처리하는 객체
- Clock nets
- Asynchronous set/reset nets
- Test signals (`shift_enable`, `test_mode`) - DFT 명령에서 `-ideal` 옵션으로 정의된 경우
- Isolation/combinational cell의 enable driver (data pin driver는 ideal화하지 않음)
- CPF(Common Power Format) 파일의 driver
- no propagate 옵션이 설정되지 않은 경우, always driver pin에 `ideal_driver=true` 설정
- `state_retention` control signals

<br><br>
---
[TOC](#6Applying-Constraints-제약-조건-적용)

## 실습 체크 포인트 (교육용)
- SDC는 `read_sdc`/`write_sdc`로 관리
- 클록 단위(ps/ff)와 clock domain 개념 확인
- DRC는 설계/포트 속성 또는 라이브러리에서 유래될 수 있음
- ideal network는 driving pin 기준으로 설정
