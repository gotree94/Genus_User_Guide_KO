# About This Manual (이 매뉴얼에 대하여)

이 매뉴얼은 공통 사용자 인터페이스(Common UI, Stylus UI)를 사용하여 Genus를 사용하는 방법을 설명합니다.

## 목차
- [추가 참고 자료](#추가-참고-자료)
- [매뉴얼의 문제/오류 보고](#매뉴얼의-문제오류-보고)
- [고객 지원](#고객-지원)
  - [Cadence Online Support](#cadence-online-support)
  - [기타 지원 옵션](#기타-지원-옵션)
- [지원되는 사용자 인터페이스](#지원되는-사용자-인터페이스)
- [메시지](#메시지)
- [Man Pages](#man-pages)
- [명령줄 도움말](#명령줄-도움말)
  - [명령 구문 확인](#명령-구문-확인)
  - [속성(Attribute) 도움말 확인](#속성attribute-도움말-확인)
  - [명령 이름이 정확하지 않을 때 검색](#명령-이름이-정확하지-않을-때-검색)
- [문서 표기 규칙](#문서-표기-규칙)
  - [텍스트 명령 구문](#텍스트-명령-구문)

<br><br>
---
[TOC](#하위-문서)

## 추가 참고 자료

다음 자료는 유용한 참고 자료이지만, 제품 문서에는 포함되어 있지 않습니다.

- TclTutor (Tcl 언어 학습용 컴퓨터 보조 학습 패키지): https://www.msen.com/~clif/TclTutor.html
- TCL Reference, *Tcl and the Tk Toolkit*, John K. Ousterhout, Addison-Wesley Publishing Company
- *Practical Programming in Tcl and Tk*, Brent Welch and Ken Jones
- IEEE Standard Hardware Description Language Based on the Verilog Hardware Description Language (IEEE Std.1364-1995)
- IEEE Standard Hardware Description Language Based on the Verilog Hardware Description Language (IEEE Std. 1364-2005)
- IEEE Standard for SystemVerilog--Unified Hardware Design, Specification, and Verification Language (IEEE STD 1800-2009)
- IEEE Standard VHDL Language Reference Manual (IEEE Std. 1076-1987)
- IEEE Standard VHDL Language Reference Manual (IEEE Std. 1076-1993)
- IEEE Standard VHDL Language Reference Manual (IEEE Std. 1076-2008)

> 참고: IEEE 사양 구매 정보는 http://shop.ieee.org/store/ 에서 *Publications & Standards*를 확인하십시오.

<br><br>
---
[TOC](#하위-문서)

## 매뉴얼의 문제/오류 보고

문서에 오류가 있거나, 문서 내용에 대해 질문 또는 제안이 있는 경우 다음 주소로 이메일을 보내십시오: `cdsdoc_feedback@cadence.com`

이 주소는 문서에 대한 피드백만을 위한 것입니다. 이메일에는 다음 정보를 포함해 주십시오.

- 문서의 제목과 버전 번호
- 제품의 이름과 버전 번호
- 질문, 오류, 제안이 있는 페이지 번호
- 질문 또는 문제에 대한 설명
- (선택) 제안하는 수정 내용

<br><br>
---
[TOC](#하위-문서)

## 고객 지원

Cadence 고객 지원은 다음과 같은 서비스를 제공합니다.

- Cadence 소프트웨어, 하드웨어, 문서에 대한 질문 응답
- 소프트웨어 버그 보고 절차 지원
- 현재 릴리스/설치 관련 정보 제공
- 라이선스 파일, 키코드, 암호 받기
- 미디어, 매뉴얼, 인쇄물 주문

### Cadence Online Support

Cadence Online Support는 연중무휴 24시간 이용 가능한 웹 기반 기술 지원 시스템입니다. 지원 담당자가 이메일, 전화, 웹을 통해 신속하고 정확하게 대응할 수 있도록 돕습니다. 다음과 같은 기능을 제공합니다.

- 기술 문서, 자주 묻는 질문(FAQ), 애플리케이션 노트, 설치/환경 정보, 알려진 문제/해결 방법 데이터베이스
- 문제 보고 및 추적
- 소프트웨어 업데이트 다운로드
- 온라인 문서 접근
- 소프트웨어/하드웨어 관련 문서 및 교육 과정 정보 검색

**접속 방법**

1. `https://support.cadence.com` 으로 이동합니다.
2. 사용자 이름과 비밀번호로 로그인합니다. 계정이 없으면 *Register Now*를 선택하고 화면 안내에 따라 등록합니다.

### 기타 지원 옵션

- 이메일: `support@cadence.com`
- 북미 지역: 877.CDNS.491 (877.236.7491)
- 북미 외 지역: http://www.cadence.com/support/pages/contactus.aspx 에서 지역별 전화번호 확인
- 라이선스 관련 문의: `lic_affairs@cadence.com`

<br><br>
---
[TOC](#하위-문서)

## 지원되는 사용자 인터페이스

Genus는 다음 두 가지 사용자 인터페이스를 지원합니다.

- **Common UI (CUI)**: 새로운 공통 사용자 인터페이스
- **Legacy UI (LUI)**: 기존(레거시) 사용자 인터페이스

`CDN_SYNTH_ROOT` 변수는 Genus가 설치된 위치를 가리킵니다. 레거시 Genus 명령에 대한 도움말은 다음 디렉터리의 매뉴얼 페이지를 참조하십시오.

- `$CDN_SYNTH_ROOT/doc/rc_command/rc_command/`
- `$CDN_SYNTH_ROOT/doc/rc_attribute/rc_attribute/`

`/bin/gunzip`이 설치되어 있지 않은 경우, 모든 매뉴얼 페이지를 수동으로 압축 해제해야 `man` 명령이 동작합니다. 예: `gunzip $CDN_SYNTH_ROOT/doc/rc_command/rc_command/*.1.gz`

<br><br>
---
[TOC](#하위-문서)

## 메시지

Genus 메시지에는 메시지 코드가 포함되며, 메시지 설명은 다음 디렉터리의 `<message_code>.msg` 파일에 있습니다.

- `$CDN_SYNTH_ROOT/share/synth/messages/`
- `$CDN_SYNTH_ROOT/share/cdsdoc/synth/messages/` (또는 대응되는 설치 디렉터리)

<br><br>
---
[TOC](#하위-문서)

## Man Pages

Genus의 모든 명령과 속성에는 대응되는 man page가 있습니다. 셸 프롬프트에서 다음과 같이 확인할 수 있습니다.

```bash
man -M $CDN_SYNTH_ROOT/doc genus_help
man -M $CDN_SYNTH_ROOT/doc genus
```

<br><br>
---
[TOC](#하위-문서)

## 명령줄 도움말

### 명령 구문 확인

Genus 셸 프롬프트에서 명령 이름 뒤에 `-help`를 붙여 사용법을 확인할 수 있습니다.

```tcl
genus:> read_hdl -help
```

### 속성(Attribute) 도움말 확인

속성 도움말은 `get_db -help`로 확인합니다.

```tcl
genus:> get_db -help clocks
```

카테고리별 속성 목록도 확인할 수 있습니다.

```tcl
genus:> get_db -category
  ...
  Please enter one of the following: 'design' 'lib' 'librule' 'subdesign' 'port' 'port_bus' 'inst' 'hinst' 'hport' 'hport_bus' 'hnet' 'net' 'net_bus' 'pin' 'hpin' 'clock' 'cost_group' 'group' 'boundary_opto' 'message' 'pg_pin' 'sg' 'isolation' 'level_shifter' 'power_domain' 'power_intent_command' 'power_scope' 'state_retention' 'base_cell' 'base_cell_set' 'base_pin' 'current_instance' 'current_design' 'dft' 'dp' 'flow' 'program' 'help' 'libcell' 'libpin' 'library_domain' 'opcode' 'root' 'object_type' 'test' 'scan_chain' 'scan_segment' 'timing_condition' 'analysis_view' 'delay_corner' 'library_set' 'opcg' 'timing' 'unique'
```

예: design 카테고리의 속성 목록

```tcl
genus:> get_db -category design
  Please enter one of the following:
...
```

### 명령 이름이 정확하지 않을 때 검색

정확한 명령 이름을 모를 때는 `help *<키워드>*` 형태로 관련 명령을 검색할 수 있습니다.

```tcl
genus:> help *power*
  Commands:
    connect_global_net:             Connect global PG nets
    commit_power_intent:            Commit the power intent
    ...
    write_power_intent:             Write the power intent
```

더 구체적인 패턴도 사용할 수 있습니다.

```tcl
genus:> help write*
  Commands:
    write:                          Creates a file which contains commands that can be sourced
    write_db:                       Writes out a .gdb file to disk.
    ...
```

명령 사용 예시(example)만 보려면:

```tcl
genus:> help -examples
```

특정 명령의 예시만 보려면:

```tcl
genus:> read_hdl -examples
```

<br><br>
---
[TOC](#하위-문서)

## 문서 표기 규칙

이 문서에서는 다음 표기 규칙을 사용합니다.

| 표기 | 의미 | 예시 |
|---|---|---|
| `monospace` | 구문, 명령어, 파일명, 메시지, 입력/출력 텍스트 | `report timing > myfile` |
| *italic* | 변수, 매뉴얼 제목(강조) | `set_db input_file variable` |
| **bold** | 명령, 버튼, 메뉴, 폼 항목 이름 | **File > Open** |
| `|` (vertical bar) | OR 조건(택1) | `set_db [get_db lib_cells * \| lib_pins *]` |
| `[ ]` (brackets) | 선택적 인자 | `set_db lp_clock_gating_prefix [<string>]` |
| `< >` (angle brackets) | 사용자가 지정해야 하는 값 | `gui_show -window <window_name or window_id>` |

### 텍스트 명령 구문

명령 구문은 다음 규칙을 따릅니다. (자세한 내용은 `help` 명령 참고)

- `[-option]`: 인자가 필요 없는 선택 옵션
- `[-option <value>]`: 필수 인자가 있는 옵션
- `[-option <value>]*`: 반복 가능한 옵션(0회 이상)
- `<value>`: 필수 인자
- `<value>*`: 1개 이상의 필수 인자
- `[<value>]`: 선택적 인자

예시:

```tcl
path_adjust [ -from <from_list> ] [ -to <to_list> ] ... { -delay <delay_value> } ...
```

- `{ }`는 여러 옵션 중 하나를 반드시 선택해야 함을 의미합니다.
- `...`는 동일한 형태의 인자를 여러 번 지정할 수 있음을 의미합니다.

---
*이 문서는 교육용으로 번역/정리한 Markdown 버전입니다. 원본 HTML/PDF의 레이아웃 및 일부 서식은 단순화되었습니다.*
