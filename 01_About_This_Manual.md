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
[TOC](#목차)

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
[TOC](#목차)

## 매뉴얼의 문제/오류 보고

Cadence® Doc Assistant 온라인 설명서는 Cadence 제품 설명서를 조회, 검색, 인쇄할 수 있도록 해 줍니다. Cadence 도구 계층(hierarchy)에서 `cda`를 입력하면 Cadence Doc Assistant에 접근할 수 있습니다. Doc Assistant에 대한 자세한 내용은 _Doc Assistant User Guide_ 를 참조하십시오.

다음 항목에 해당하면 Cadence Customer Support에 연락하여 CCR을 제출하십시오.

- 설명서의 오류
- 설명서에 누락된 정보
- Cadence Doc Assistant 문서 시스템을 사용하는 중의 문제

<a id="customer-support"></a>

<br><br>
---
[TOC](#목차)

## 고객 지원

Cadence는 실시간 지원, 온라인 지원, 그리고 고객 교육 및 훈련 프로그램을 제공합니다.

<a id="cadence-online-support"></a>

### Cadence Online Support

Cadence® 온라인 지원 웹 사이트는 가장 흔한 기술 질문에 대한 답변을 제공합니다. 40,000개 이상의 FAQ, 알림, 소프트웨어 업데이트, 그리고 알려진 문제를 해결하기 위한 단계별 지침을 제시하는 기술 해결 문서들을 검색할 수 있습니다. 이 사이트는 제품별 이메일 알림, 소프트웨어 업데이트, 케이스 추적, 최신 릴리스 정보, 전체 사이트 검색 기능, 소프트웨어 업데이트 주문 등을 제공합니다. Cadence 온라인 지원에 대한 자세한 내용은 [http://support.cadence.com](http://support.cadence.com) 에 방문하십시오.

<a id="other-support-offerings"></a>

### 기타 지원 사항

- **지원 센터(Support centers)** — 제품과 플랫폼 관련 여러 질문에 답할 수 있는 Cadence 전문가의 실시간 고객 지원을 제공합니다.
- **소프트웨어 다운로드(Software downloads)** — Cadence 제품의 최신 버전을 제공합니다.
- **대학교 소프트웨어 프로그램 지원(University software program support)** — 기술 질문에 답변할 수 있는 최신 정보를 제공합니다.
- **교육 과정 제공(Training Offerings)** — Cadence는 Genus를 위해 다음의 교육 과정을 제공합니다.
  - Genus Synthesis Solution
  - Basic Static Timing Analysis
  - Fundamentals of IEEE 1801 Low-Power Specification Format
  - Advanced Synthesis with Genus Synthesis Solution
  - Low-Power Synthesis Flow with Genus Synthesis Solution

  위에 나열된 교육 과정은 북미 지역에서 제공됩니다. 해당 지역 제공 교육 과정에 대한 자세한 정보는 Cadence Training 을 방문하거나 `training_enroll@cadence.com` 으로 문의하십시오.

  이 절의 링크는 새로운 브라우저 창에서 열립니다.
- **Digital Badge 시험(Digital Badge Exams)** — Cadence는 고객 및 대학생용 모든 Genus 교육 과정에 대한 **Digital Badge** 시험을 제공합니다. 시험은 Training Courses(cadence.com)에서 응시할 수 있습니다.

  시험에 합격하면 증서를 받게 되며(_https://info.credly.com/_ 에서 검증됨), 이를 LinkedIn 프로필, Facebook, Twitter에 공유할 수 있습니다. 자세한 정보는 'Become Cadence Certified'를 참조하십시오.
- **비디오 라이브러리(Video Library)**

  지원 웹 사이트에서 여러 비디오를 사용할 수 있습니다. Genus: Video Library

지원 사항에 대한 자세한 내용은 [http://www.cadence.com/support](http://www.cadence.com/support) 에 방문하십시오.

<a id="supported-user-interfaces"></a>

<br><br>
---
[TOC](#목차)

## 지원되는 사용자 인터페이스

Genus는 다음의 사용자 인터페이스를 지원합니다.

- **통합 사용자 인터페이스(Unified User Interface)** — Genus, Innovus, Tempus는 완전히 통합된 Tcl 스크립트 언어와 GUI 환경을 제공합니다. 이 통합 사용자 인터페이스(Stylus common UI라고도 함)는 플로우 개발을 간소화하고 다중 도구 사용자의 생산성을 향상시킵니다.

  Genus를 시작하면 기본적으로 Stylus common UI로 시작하게 됩니다. 다음 프롬프트가 표시됩니다.

    ```
    genus@root:>
    ```

- **레거시 사용자 인터페이스(Legacy User Interface)** — Genus는 RTL Compiler 명령/속성 및 스크립트를 지원하는 레거시 모드에서도 작동할 수 있습니다.

  레거시 UI로 Genus를 시작하려면 다음 방법을 사용합니다.

  - 다음처럼 레거시 UI로 도구를 시작합니다.

      ```
      %genus -legacy_ui -files script
      ```

      ```
      ....
      ```

      ```
      legacy_genus:/>
      ```

  - 도구를 기본 Stylus common UI로 시작した場合, 레거시 UI로 전환합니다.

      ```
      %genus
      ```

      ```
      genus@root:1> set_db common_ui false
      ```

      ```
      legacy_genus:/>
      ```

      이 문서는 Stylus common User Interface에 관련된 정보만 제공합니다.

<br><br>
---
[TOC](#목차)

## 메시지

- `report_messages` 명령을 사용하여 현재 Genus 실행에서 출력된 각 메시지에 대한 자세한 정보를 얻을 수 있습니다.

    ```
    genus@root:3> report_messages
    ```

    이 보고서에는 각 메시지가 출력된 횟수도 요약되어 포함됩니다.

- 특정 메시지에 대한 구체적인 정보도 얻을 수 있습니다.

  예를 들어 `TUI-613` 메시지에 대한 자세한 정보를 얻으려면 다음 명령을 입력할 수 있습니다.

    ```
    genus@root:6> vls -a TUI-613
    message:TUI/TUI-613 (message)
        Attributes:
          base_name = TUI-613
          count = 0
          escaped_name = TUI/TUI-613
          help = The user_speed_grade is only applicable to datapath subdesigns.
          id = 613
          name = TUI/TUI-613
          obj_type = message
          print_count = 0
          priority = 1
          screen_print_count = 0
          severity = Warning
          type = The attribute is not applicable to the object.
    ```

  `help` 명령도 사용할 수 있습니다.

    ```
    genus@root:7> help TUI-613
    Message:
      name:                   TUI/TUI-613
      severity:               Warning
      type:                   The attribute is not applicable to the object.
      help:                   The user_speed_grade is only applicable to datapath subdesigns.
    ```

자세한 정보를 얻지 못했거나 메시지를 이해할 수 없는 경우, Cadence Customer Support에 연락하여 CCR을 제출하거나 개선이 필요한 메시지 ID를 `synthesis_pubs@cadence.com` 으로 이메일로 보내십시오.

<br><br>
---
[TOC](#목차)

## Man Pages


Command Reference와 Attribute Reference에 더하여, Genus에서 man 페이지를 사용하여 명령과 속성에 대한 정보에 접근할 수 있습니다.

UNIX shell에서 man 페이지를 사용하려면:

1. 올바른 디렉터리를 볼 수 있도록 환경을 설정합니다.

    ```
    setenv MANPATH $CDN_SYNTH_ROOT/share/synth/man_common
    ```

2. 다음 두 가지 방법 중 하나로 man 페이지에 접근합니다.

    - 원하는 명령 또는 속성의 이름을 입력합니다. 예를 들어:
      - `man check_dft_rules`
      - `man max_output_voltage`
    - `man` 명령에 섹션 번호를 지정하여, 온라인 설명서의 특정 섹션에서 명령 또는 속성 정보를 찾습니다.
      명령은 온라인 설명서의 1 섹션에, 속성은 2 섹션에, 메시지는 3 섹션에 있습니다. 섹션 번호가 지정되지 않은 경우 `man`은 1, 2, 3 섹션(이 순서대로)을 검색하고最初に 일치하는 man 페이지를 표시합니다.

      이는 명령과 속성에 같은 이름이 모두 존재하는 경우에 유용합니다. 예를 들어:
      - `man 1 retime`

        `retime` 명령에 대한 manhelp를 표시합니다.
      - `man 2 retime`

        `retime` 속성에 대한 manhelp를 표시합니다.

      `man` 명령에 대한 자세한 내용은 man을 참조하십시오.

<a id="command-line-help"></a>

<br><br>
---
[TOC](#목차)

## 명령줄 도움말

Genus 명령줄 프롬프트에서 명령과 속성에 대한 빠른 문법 Help를 얻을 수 있습니다. 또한 개선된 검색 기능을 제공하므로 필요한 명령이나 속성을 더 쉽게 찾을 수 있습니다.

이 문서의 명령 문법 표기는 `help` _command_name_ 을 입력했을 때 얻는 정보와 반드시 일치하지 않습니다. 많은 경우 인수의 순서가 다릅니다. 또한 이 문서의 문법에는 모든 의존성이 포함되어 있으나, Help 정보에는 일정 정도로만 포함되어 있습니다.

명령줄 Help 개선에 대한 제안이 있으면 `synthesis_pubs@cadence.com` 으로 이메일로 보내십시오.

### 명령의 문법 얻기

`help` 명령을 입력한后面에 명령 이름을 입력합니다.

예를 들어:

```
genus@root:5> help path_group
```

이 명령은 `path_group` 명령의 문법을 반환합니다.

### 속성 Help 얻기

다음을 입력합니다.

```
genus@root:6> help attribute_name
```

예를 들어:

```
genus@root:7> help max_transition
```

이 명령은 `max_transition` 속성에 대한 Help를 반환하고, 해당 속성을 지정할 수 있는 개체 타입을 보여 줍니다.

### 이름을 모를 때 명령 검색하기

이름의 일부만 알더라도, 한 글자만 알더라도 Help를 사용하여 명령이나 Tcl 프로세스를 찾을 수 있습니다. 한 글자 또는 여러 글자를 입력하고 `Tab`을 누르면, 해당 글자(들)로 시작하는 모든 명령과 사용자 정의 Tcl 프로세스의 목록을 얻을 수 있습니다. 예를 들어:

```
@genus:root: number> ad <Tab>
```

이렇게 하면 다음 명령들이 반환됩니다.

```
add_assign_buffer_options        add_clock_gates_obs
add_clock_gates_test_connection  add_opcg_hold_mux
...
```

<a id="documentation-conventions"></a>

<br><br>
---
[TOC](#목차)

## 문서 표기 규칙

읽는 사람의 이해를 돕기 위해 이 설명서 전체에 일관된 서식 스타일을 사용하였습니다.

- UNIX 명령은 `unix>` 문자열 뒤에 표시됩니다.
- Genus 명령은 `genus@root:>` 문자열 뒤에 표시됩니다.

### 텍스트 명령 문법

다음 목록은 Genus 텍스트 인터페이스 명령에 사용된 문법 규칙을 정의합니다.

| 표기 | 의미 |
| --- | --- |
| `literal` | 이탤릭체가 아닌 단어는 문자 그대로 입력해야 하는 키워드를 나타냅니다. 이러한 키워드는 명령 이름 또는 옵션 이름에 해당합니다. |
| _arguments and options_ | 이탤릭체로 된 단어는 사용자 정의 인수 또는 사용자가 이름이나 값으로 대체해야 하는 정보를 나타냅니다. |
| \| (OR-bar) | 세로 막대(OR-bar)는 하나의 인수에 대한 가능한 선택지를 구분합니다. |
| [ ] | 대괄호는 선택적 인수를 나타냅니다. OR-bar와 함께 사용할 경우, 그중 하나를 선택할 수 있는 목록을 묶습니다. |
| { } | 중괄호는 OR-bar로 구분된 인수 목록 중에서 선택이 필요함을 나타냅니다. 목록 중 하나를 선택하십시오. `{ argument1 \| argument2 \| argument3 }` |
| `{ }` | Tcl 명령에서 사용되는 중괄호는 중괄호를 문자 그대로 입력해야 함을 나타냅니다. |
| ... | 세 개의 마침표(...)는 이전 인수를 반복할 수 있음을 나타냅니다. 세 개의 마침표를 대괄호와 함께 사용하는 경우(`[argument]`...`)는 인수를 0개 이상 지정할 수 있습니다. 세 개의 마침표를 대괄호 없이 사용하는 경우(`argument`...)는 인수를 최소 1개 지정해야 합니다. |
| `#` | 파운드 기호는 명령 파일에서 주석 앞에 붙습니다. |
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
