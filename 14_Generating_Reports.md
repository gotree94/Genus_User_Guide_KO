# 13. Generating Reports (리포트 생성)

> 원본: `Generating_Reports.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

이 장에서는 `report_*` 명령과 로그 파일을 사용해 합성 결과를 분석하는 방법을 설명합니다.

![](attachments/537085420/537085423.gif)

## 하위 문서
- [Generating Timing Reports](#타이밍-리포트)
- [Generating Area Reports](#면적-리포트)
- [Summarizing Messages](#메시지-요약)
- [Redirecting Reports](#리포트-리다이렉션)
- [Customizing the report_* Commands](#report_-명령-커스터마이즈)
- [Stylus Common UI Metric](#stylus-common-ui-metric)

<br><br>
---
[TOC](#13Generating-Reports-리포트-생성)

## 타이밍 리포트

`report_timing`은 현재 설계의 타이밍을 보고합니다. 기본값은 가장 critical한 path의 상세 보기입니다.

```tcl
genus:design:top 15> report_timing
```

리포트에는 보통 다음 정보가 포함됩니다.
- 셀 타입(flop-flop, or, nor 등)
- fanout 및 타이밍 특성(load, slew, total cell delay)
- critical path 상 각 지점의 arrival time

### 유용한 옵션
- `-lint`: 합성 단계별 타이밍 문제 점검(과제약, 미정의 multicycle/false path 등)
  ```tcl
  report_timing -lint
  ```
- `-from` / `-to`: 두 지점 사이 타이밍 보고
  ```tcl
  report_timing -from [get_db insts *cout_reg_3] -to flag5
  ```
- `-exceptions` / `-group`(`-cost_group`): 예외/비용 그룹 기준 보고
  ```tcl
  report_timing -exceptions <exception_name>
  report_timing -group <cost_group_name>
  ```

타이밍 미충족 시 `Timing Slack`이 음수(-)로 표시되고 `TIMING VIOLATION`이 출력됩니다. Genus는 gate/net 레벨까지 타이밍 정확도를 제공합니다.


<br><br>
---
[TOC](#13Generating-Reports-리포트-생성)

## 면적 리포트

### `report_gates`
라이브러리 셀 사용 현황(인스턴스 수, 면적)을 요약합니다.

```tcl
genus:root: 34> report_gates
```

출력에는 기술 라이브러리, operating condition, wire-load mode, 게이트별 인스턴스/면적, 총합이 포함됩니다. 끝부분에는 sequential/inverter/buffer/logic/timing-model 등의 유형별 집계가 표시됩니다.

> 총 combinational area는 logic + inverter + buffer 면적을 합산해 확인할 수 있습니다.

### `report_area`
계층/블록별 면적을 요약합니다.

```tcl
genus:root: 37> report_area
```

예시 출력에는 모듈별 `Cells`, `Cell Area`, `Net Area`, `Wireload` 등이 표시됩니다.


<br><br>
---
[TOC](#13Generating-Reports-리포트-생성)

## 메시지 요약

`report_messages`는 세션 중 발생한 info/warning/error 메시지를 요약합니다(발생 횟수, 심각도, ID, 메시지 텍스트).

```tcl
genus:root: 12> report_messages
```

- 옵션 없이 실행하면 **마지막 `report_messages` 이후** 발생한 에러 메시지를 출력합니다.
- 중간에 새 메시지가 없으면 출력이 없을 수 있습니다.
- 상세 옵션은 *Genus Command Reference*를 참고하십시오.


<br><br>
---
[TOC](#13Generating-Reports-리포트-생성)

## 리포트 리다이렉션

`report_*` 출력은 기본적으로 `stdout`으로 나갑니다. `redirect` 또는 셸 리다이렉션을 사용할 수 있습니다.

```tcl
# 파일로 저장
report_gates > gates.rep
redirect gates.rep "report_gates"

# 기존 파일에 append
redirect -append gates.rep "report_gates"

# 화면과 파일에 동시 출력
redirect -tee gates.rep "report_gates"
```


<br><br>
---
[TOC](#13Generating-Reports-리포트-생성)

## report_* 명령 커스터마이즈

설치 경로의 `etc/synth/rc/rpt` 디렉터리에는 `rpt*.tcl` 파일들이 있으며, 리포트 헤더 생성/컬럼 정렬 등 커스텀 리포트 작성에 활용할 수 있는 명령이 포함되어 있습니다.

## Stylus Common UI Metric

Unified metrics는 다음 기능을 제공합니다.
- 다양한 명령에서 metric 데이터 수집
- 구조화된 형식으로 metric 저장
- 툴 간 전환을 포함한 metric save/restore
- HTML 리포트 및 교환 포맷 파일 생성
- 여러 실행(run) 간 HTML 리포트 비교

관련 문서:
- *Innovus User Guide*의 "Stylus Common UI Metric"
- *Genus Command Reference 231 CUI*의 Metrics 챕터
- *Genus Attribute Reference 231 (CUI)*의 Unified Metrics 항목


<br><br>
---
[TOC](#13Generating-Reports-리포트-생성)

## 실습 체크 포인트
- `report_timing` 기본/`-lint`/`-from -to`/`-group` 활용
- `report_area`, `report_gates`로 면적·셀 구성 점검
- `report_messages`로 세션 이슈 누적 확인
- `redirect -tee`로 로그/파일 동시 기록
