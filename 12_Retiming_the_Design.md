# 11.Retiming the Design (리타이밍)

> 원본: `Retiming_the_Design.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

Retiming은 조합 로직 경계를 가로질러 레지스터를 이동해 타이밍/면적을 개선하는 최적화 기법입니다. Genus는 automatic(전역) 및 manual(블록 단위) 리타이밍 흐름을 지원합니다.

## 하위 문서
- [Retiming Using the Automatic Top-Down Retiming Flow](#자동-top-down-리타이밍)
- [Manual Retiming (Block-Level Retiming)](#수동-블록-레벨-리타이밍)
- [Incorporating DFT and Low Power Features](#dftlow-power-기능-반영)
- [Localizing Retiming Optimizations to Particular modules](#특정-모듈로-리타이밍-범위-제한)
- [Controlling Retiming Optimization](#리타이밍-최적화-제어)
- [Retiming Registers with Asynchronous Set and Reset Signals](#비동기-setreset-레지스터-리타이밍)
- [Identifying Retimed Logic](#리타이밍된-로직-식별)
- [Retiming Multiple Clock Designs](#다중-클록-설계-리타이밍)

<br><br>
---
[TOC](#11Retiming-the-Design-리타이밍)

## Retiming 목적

### Retiming for Timing
타이밍 경로가 불균형할 때 레지스터를 이동해 임계 경로를 완화합니다.

![](attachments/537085398/537085403.gif)

### Retiming for Area
동등 타이밍 조건에서 레지스터 수를 줄이거나 논리 구조를 단순화해 면적을 줄일 수 있습니다.

![](attachments/537085398/537085404.gif)

## 자동 Top-Down 리타이밍

자동 흐름은 설계 전체를 대상으로 Genus가 리타이밍 가능 영역을 판단해 적용합니다.

![](attachments/537085416/537085417.gif)

일반 흐름:
```tcl
read_libs <libs>
read_hdl <rtl>
elaborate
read_sdc <constraints>
syn_generic
syn_map
# retiming/optimization options 설정
syn_opt
```

권장 사항:
- 정확한 SDC(클록/예외/멀티사이클/false path) 선적용
- DFT/저전력 요구사항이 있으면 관련 제약을 먼저 반영
- 리타이밍 전후 `report_timing`, `report_qor` 비교



<br><br>
---
[TOC](#11Retiming-the-Design-리타이밍)

## 수동 (블록 레벨) 리타이밍

특정 모듈/서브디자인에만 리타이밍을 적용할 때 사용합니다.

예시(개념):
```tcl
# 대상 모듈에 대해 retiming 관련 속성 설정
set_db <module_or_hinst> .retime true
# 필요 시 리타이밍 제어 속성 추가 설정
syn_opt
```

사용 시점:
- 전체 설계 자동 리타이밍이 위험하거나 과도할 때
- 검증/DFT 민감 블록을 제외하고 일부만 개선할 때



<br><br>
---
[TOC](#11Retiming-the-Design-리타이밍)

## DFT/Low Power 기능 반영

리타이밍은 레지스터 이동/복제/병합을 수반하므로 DFT/저전력 구조에 영향을 줄 수 있습니다.

확인 포인트:
- 스캔 체인/테스트 제약과 충돌 여부
- clock gating enable/reset 구조 보존 여부
- isolation/level shifter/retention 경계 근처 레지스터 이동 제한
- 필요한 경우 해당 영역 `dont_touch` 또는 retiming 제외 설정


<br><br>
---
[TOC](#11Retiming-the-Design-리타이밍)

## 특정 모듈로 리타이밍 범위 제한

리타이밍 최적화를 특정 모듈에만 국한하려면 모듈/계층 속성으로 대상 범위를 제한합니다.

```tcl
# 예: 특정 모듈만 허용/제외 (실제 속성명은 설계/버전에 맞게 확인)
set_db module:<name> .retime true
set_db module:<other> .retime false
```

팁:
- 먼저 범위를 좁게 적용 후 QoR 확인
- 계층 경계가 바뀌는 ungroup과 함께 사용할 때는 제약 재확인

## 리타이밍 최적화 제어

리타이밍은 QoR에 유리하지만 검증/구조 안정성 이슈가 있을 수 있으므로 제어 옵션을 함께 사용합니다.

대표 제어 항목(환경/버전에 따라 속성명 확인):
- 리타이밍 허용/금지 범위
- 레지스터 이동 허용 방향/범위
- 비동기 제어 신호 처리 방식
- DFT 안전 모드/제약 준수 옵션

권장:
- `report_timing -max_paths ...`로 전후 비교
- `report_qor` 및 면적/플롭 수 변화 확인
- 형식검증(LEC) 계획 포함


<br><br>
---
[TOC](#11Retiming-the-Design-리타이밍)

## 비동기 Set/Reset 레지스터 리타이밍

비동기 set/reset이 있는 레지스터는 리타이밍 시 제어 신호 의미 보존이 중요합니다.

![](attachments/537085412/537085413.gif)
![](attachments/537085412/537085414.gif)
![](attachments/537085412/537085415.gif)

주의:
- 비동기 제어의 극성/우선순위가 바뀌지 않도록 제약 확인
- reset domain 경계를 넘는 이동은 제한/검토
- DFT reset 구조와 충돌 가능성 점검

## 리타이밍된 로직 식별

리타이밍 후에는 어떤 레지스터가 이동/생성/삭제되었는지 추적해야 합니다.

확인 방법:
- 합성/리포트 로그에서 retiming 관련 메시지 확인
- `report_qor`, `report_timing` 전후 비교
- 객체 이름/계층 변화 추적 (`get_db`, naming rule, RTL tracking)

권장:
- 리타이밍 전 netlist/DB 저장
- 리타이밍 후 LEC 및 주요 타이밍 경로 회귀 확인

## 다중 클록 설계 리타이밍

멀티클록 설계에서는 클록 도메인/clock domain crossing 제약을 먼저 명확히 해야 합니다.

주의 사항:
- 클록 도메인 간 레지스터 이동 금지(또는 엄격 제한)
- 비동기 클록 관계(`set_clock_groups`, false path 등) 정확히 반영
- 생성 클록/분주 클록 관계를 포함한 SDC 정합성 확인


<br><br>
---
[TOC](#11Retiming-the-Design-리타이밍)

## 실습 체크 포인트 (교육용)
- 리타이밍 전 SDC/DFT/저전력 제약 완성도 확인
- 자동(top-down)과 수동(block-level) 적용 범위 구분
- 비동기 set/reset/CDC 경계에서는 보수적으로 적용
- 리타이밍 전후 QoR/타이밍/LEC 비교
