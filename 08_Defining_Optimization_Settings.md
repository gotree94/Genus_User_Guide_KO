# 7.Defining Optimization Settings (최적화 설정 정의)

> 원본: `Defining_Optimization_Settings.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

이 장에서는 합성 전에 설계에 최적화 설정을 적용하는 방법을 설명합니다.

![](attachments/537085353/537085355.gif)

## 하위 문서
- [Preserving Instances and Modules](#인스턴스모듈-보존)
- [Grouping and Ungrouping Objects](#객체-그룹화ungroup)
- [Setting Boundary Optimization](#경계-최적화-설정)
- [Mapping to Complex Sequential Cells](#복합-순차-셀-매핑)
- [Deleting Unused Sequential Instances](#미사용-순차-인스턴스-삭제)
- [Controlling Merging of Combinational Hierarchical Instances](#조합-계층-인스턴스-병합-제어)
- [Making DRC the Highest Priority](#drc-최우선-설정)
- [Creating Hard Regions](#하드-리전-생성)

<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 인스턴스/모듈 보존

기본적으로 Genus는 설계 내 객체에 대해 논리 변경을 포함한 최적화를 수행할 수 있습니다. 주변 로직의 매핑 최적화는 허용하면서 특정 블록의 논리 변경만 막으려면 `dont_touch`를 사용합니다.

```tcl
# 계층 인스턴스/프리미티브 인스턴스/모듈(서브모듈)
set_db <object> .dont_touch true
```

- 기본값: `false`
- `dont_touch`는 이름/재매핑/크기 변경 등을 제한하지만, 필요 시 일부 동작만 허용할 수 있습니다.

```tcl
# 크기 조정만 허용
set_db [get_db insts *g1] .dont_touch size_ok

# 삭제만 허용
set_db [get_db insts *g1] .dont_touch delete_ok

# 크기 조정/삭제 허용(이름 변경/재매핑 금지)
set_db [get_db insts *g1] .dont_touch size_delete_ok
```

주의: 계층 내부 인스턴스를 보존한다고 해서 해당 계층 자체가 보존되거나, 계층 변경 시 인스턴스 이름이 유지되는 것은 아닙니다. 따라서 제약/활동 파일은 ungroup 전에 읽는 것이 중요합니다.


<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)


## 객체 그룹화/Ungroup

### Grouping
관련 인스턴스들을 하나의 계층으로 묶어 관리/최적화 경계를 만들 수 있습니다(예: `group` 명령/속성 기반). 그룹화는 타이밍/구조 관리에 유용하지만, 이후 P&R/검증 흐름과 이름 변화 영향을 고려해야 합니다.

### Ungrouping
불필요한 계층을 제거해 경계 최적화를 가능하게 할 수 있습니다.
- elaboration 전/후 ungroup은 적용 대상과 시점이 다름 (`hdl_*` 객체 vs design instance)
- low-power flow에서는 CPF/활동 파일(TCF,VCD) 읽기 전에 ungroup 비권장
- 타이밍/디버깅을 위해 핵심 계층은 `dont_touch`/`ungroup_ok`로 보호

(세부 명령/예시는 원본 `Grouping_and_Ungrouping_Objects.html` 참고)



<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 경계 최적화 설정

모듈 경계(boundary)를 넘는 최적화는 성능 향상에 도움이 되지만, 계층 보존 요구와 충돌할 수 있습니다.
- `boundary_opto` 속성으로 서브디자인 경계 최적화 허용 여부 제어
- `dont_touch`/hard region/보존 요구 사항과 함께 검토
- 계층 기반 검증(블록 단위 ECO/DFT/STA 제약) 시 경계 최적화 영향 확인



<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 복합 순차 셀 매핑

Genus는 라이브러리에서 지원하는 복합 순차 셀(예: enable/scan/reset 조합 플롭)로 매핑할 수 있습니다.
- 타깃 라이브러리 셀 가용성과 DRC/타이밍 조건을 만족해야 함
- 특정 셀 사용을 막거나 강제하려면 `avoid`/`dont_use`/`dont_touch`를 함께 사용



<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 미사용 순차 인스턴스 삭제

최적화 과정에서 불필요한 순차 인스턴스(미사용/무효 레지스터 등)가 삭제될 수 있습니다.
- 기능적으로 필요한 상태 유지 요소가 삭제되지 않도록 제약/보존 속성 확인
- DFT/low-power 의도(스캔, retention 등)와 충돌 여부 점검



<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 조합 계층 인스턴스 병합 제어

Genus는 조합 논리 계층 인스턴스를 병합하여 최적화할 수 있습니다. 계층 유지가 필요한 블록은 병합/ungroup 관련 속성을 조정하십시오.
- `dont_touch`, `ungroup_ok`, boundary 관련 속성 확인
- 물리/검증 플로우에서 계층 이름 유지 요구가 있으면 보존 정책 우선



<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## DRC 최우선 설정

타이밍 개선보다 DRC 준수를 우선해야 하는 경우 DRC 우선 관련 설정을 사용합니다.
- max_transition/max_fanout/max_capacitance 위반 해소를 우선
- aggressive optimization과 DRC fix 전략의 균형 확인


<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 하드 리전 생성

Hard region은 특정 영역/블록의 최적화/구조 변경을 강하게 제한하는 데 사용됩니다.

![](attachments/537085367/537085368.gif)

활용 포인트:
- 계층/경계 보존이 중요한 블록 보호
- hard region 경계를 통한 버퍼/인버터 삽입 또는 boundary optimization 동작 제어
- DFT/물리 제약이 민감한 블록에 적용 시 영향 범위 사전 검토

(세부 옵션은 원본 `Creating_Hard_Regions.html` 참고)


<br><br>
---
[TOC](#7Defining-Optimization-Settings-최적화-설정-정의)

## 실습 체크 포인트 (교육용)
- `dont_touch`의 기본/확장 옵션(`size_ok`, `delete_ok`, `size_delete_ok`) 차이 이해
- ungroup 시점(elaboration 전/후)과 객체 타입(`hdl_*` vs design 객체) 구분
- boundary optimization과 계층 보존 요구의 균형 설정
- DRC 우선순위와 타이밍 최적화 우선순위 충돌 여부 점검
