# Overview (개요)

> 원본: `C:\Users\Administrator\Desktop\cadence-doc\GENUS231-doc\doc\genus_user\Overview.html` (및 하위 페이지)
> 문서: Genus User Guide / Product Version 23.1, November 2024

Genus는 까다로운 칩 설계를 위한 빠르고 대용량의 합성(synthesis) 솔루션입니다. 특허 기술인 "global focused synthesis"를 통해 나노미터 스케일의 물리 설계 및 라우팅에 적합한 우수한 로직/인터커넥트 구조를 생성합니다. Genus는 기존 Cadence 솔루션을 보완하며, 나노미터 스케일 설계에 최적화된 배선을 제공합니다.

Genus는 프로세서, 그래픽, 네트워킹 애플리케이션용 설계를 지원합니다. 전역 관점의 합성으로 런타임을 희생하지 않으면서도 빠른 타이밍 클로저를 달성할 수 있으며, 높은 처리 용량으로 제약 정의와 스크립팅을 단순화해 생산성을 높입니다.

## 하위 문서
- [Installing the Genus Software](#installing-the-genus-software-genus-소프트웨어-설치)
- [Licensing](#licensing-라이선싱)
- [Getting Started with Genus](#getting-started-with-genus-genus-시작하기)
- [Working in the Genus Shell](#working-in-the-genus-shell-genus-셸에서-작업하기)
- [Getting Help](#getting-help-도움말-보기)
- [Tips and Shortcuts](#tips-and-shortcuts-팁과-바로가기)

---

## Installing the Genus Software (Genus 소프트웨어 설치)

Genus 설치 방법의 자세한 내용은 Genus 소프트웨어와 함께 제공되는 온라인 *Cadence Installation Guide*를 참조하십시오.

공식 릴리스를 기다리지 않고 특정 이슈를 수정하기 위해 패치로 Genus 소프트웨어를 업데이트하려면 [Updating Scripts through Patching](../cadence-doc/GENUS231-doc/doc/genus_user/Updating_Scripts_through_Patching.html) 문서를 참조하십시오.

## Licensing (라이선싱)

Cadence 라이선스 기능과 정책의 자세한 내용은 온라인 *[Cadence License Manager](https://support.cadence.com/apex/techpubDocViewerPage?path=license/license12.11/licenseTOC.html)* 문서를 참조하십시오. 이 문서에는 요구 사항에 맞게 options file을 사용자 정의하는 방법도 설명되어 있습니다.

Genus에는 추가로 "License Time-out" 기능이 있습니다.

- 1시간 동안 비활성 상태가 되면 Genus가 라이선스 서버에 비활성 상태를 알립니다.
- 라이선스 서버는 추가로 `TIMEOUT` 초(최소 3600초) 동안 대기한 후 세션에서 라이선스를 회수하여 라이선스 풀로 반환합니다.
- 이후 세션으로 돌아오려면 라이선스가 다시 사용 가능해질 때까지 기다려야 할 수 있습니다.
- 단, 이 타임아웃은 options file에 `TIMEOUT` 항목이 추가된 경우에만 발생합니다. `TIMEOUT` 항목이 없으면 비활성 상태에서도 라이선스가 반환되지 않습니다.

## Getting Started with Genus (Genus 시작하기)

### The CDN_SYNTH_ROOT Variable

`CDN_SYNTH_ROOT` 환경 변수는 Genus가 설치된 디렉터리를 가리키며 항상 다음으로 설정됩니다.

```text
installation_directory/tools
```

이 변수를 수동으로 설정할 필요는 없으며, `CDN_SYNTH_ROOT`를 참조하는 다른 설정들도 이 경로를 따릅니다. 수동으로 다른 경로로 변경해도 Genus 로드 시 항상 다시 덮어써지므로 효과가 없습니다.

### Using the Initialization File

`genus.tcl` 초기화 파일에는 Genus 설정 정보가 들어 있습니다. `genus.tcl`의 로드(소싱) 순서는 다음과 같습니다.

1. Genus startup 파일: `$CDN_SYNTH_ROOT/lib/cdn/genus_startup.tcl`
2. 설치 루트 디렉터리: *installation_dir*/`etc/genus/genus.tcl` (보통 사이트 공통 설정)
3. 홈 디렉터리의 `.cadence`: `~/.cadence/genus/genus.tcl` (사용자별 설정, `-n` 옵션으로 실행 시 로드되지 않음)
4. 현재 디렉터리의 `.cadence`: `./.cadence/genus/genus.tcl`
5. 현재 설계 디렉터리: `./genus_startup.tcl`

**그림 1.1:** `genus.tcl` 파일 위치

![](attachments/537085208/537085209.gif)

### Invoking Genus

```text
genus [-abort_on_error] [-batch] [-del_scale 10]
[-disable_user_startup] [-execute command]+ [-files string]+
[-help] [-legacy_ui] [-lic_stack integer] [-lic_startup string]
[-lic_startup_options string]+ [-log prefix] [-no_gui]
[-legacy_gui] [-overwrite] [-version] [-wait integer]
```

다른 옵션과 모호하지 않다면 옵션은 축약해서 사용할 수 있습니다.

#### 주요 옵션/인자

- `-abort_on_error`: 스크립트 오류 발생 시 Genus 종료
- `-batch`: `-files`로 지정한 스크립트 처리 후 종료
- `-del_scale 10`: 5KHz~500Hz 범위의 저주파 클록 설계 지원 활성화
- `-disable_user_startup`: 설치 디렉터리의 master `genus.tcl`만 읽음(홈/현재 디렉터리 초기화 파일 제외)
- `-execute <command>`: `-files`보다 먼저 실행할 명령/Tcl 코드 지정
- `-files <file_list>`: 실행할 스크립트(명령 파일) 지정. 여러 개는 따옴표로 묶음
- `-legacy_gui`: 레거시 GUI로 시작(`gui_show` 시 기존 Genus GUI 호출)
- `-legacy_ui`: 레거시 UI로 시작(대부분의 Legacy Genus 명령/속성 인식)
- `-lic_stack <integer>`: VDI(Virtuoso Digital Implementation)용 라이선스 스택 수 지정(최대 2개, 용량 한도 100K instances까지 확장, 동일 서버 필요)
- `-lic_startup <string>`: 시작 시 사용할 라이선스 지정. 불가하면 시작 실패. 여러 번 지정 시 앞에서부터 사용 가능한 라이선스 탐색
  - 기본 검색 순서: `Genus_Synthesis` → `Virtuoso_Digital_Implem` → `Virtuoso_Digital_Implem_XL`
  - 지정한 라이선스가 모두 없으면 timeout까지 순환 시도
  - 예: `genus -lic_startup Genus_Synthesis -lic_startup Virtuoso_Digital_Implem_XL -wait 2`
- `-lic_startup_options <string>`: 시작 시 옵션 라이선스 체크아웃
  - 예: `Genus_Low_power_Opt`, `Genus_Physical_Opt`, `Vdixl_Capacity_Opt`, `Joules_RTL_Power`
  - DFT 라이선스도 지정 가능(복수 지정 시 quoted string 사용)
- `-log <prefix>`: 로그/명령 파일 이름 또는 접두사 지정
  - 인자 2개(`"a b"`)면 확장자 없이 파일명으로 사용
  - 인자 1개면 접두사로 사용 (`test` → `test.log`, `test.cmd`)
  - 미지정 시 기본값: `genus.log`, `genus.cmd`
  - 기존 `.log`가 있으면 번호가 붙음(`-overwrite`로 덮어쓰기 가능)
  - `/dev/null`로 파일 생성을 막을 수 있음
- `-no_gui`: GUI 비활성화로 시작(해당 세션에서는 `gui_show`로 GUI 실행 불가)
- `-overwrite`: 기본/지정 로그 파일 덮어쓰기 허용
- `-version`: 실행 파일을 띄우지 않고 버전 번호만 반환
- `-wait <integer>`: 라이선스 큐 대기 타임아웃(분). 기본 10분(600초)

| 옵션 | 설명 |
|---|---|
| `-abort_on_error` | 스크립트 오류 발생 시 Genus 종료 |
| `-batch` | `-files`로 지정한 스크립트 처리 후 종료 |
| `-del_scale 10` | 5 kHz ~ 500 kHz 범위의 저주파 클록 설계 지원 활성화 |
| `-disable_user_startup` | | 
|  | 마스터 초기화 파일만 읽도록 지정 | 
|  | 설치 디렉터리에 있는 마스터 genus.tcl 파일만 읽도록 지정 | 
|  | 기본적으로 Genus는 홈 디렉터리와 현재 설계 디렉터리의 초기화 파일도 함께 읽어 들임 |
| `-execute <command>` | -files 옵션으로 지정된 다른 파일들보다 먼저 실행할 명령 또는 Tool Control Language(Tcl) 코드를 따옴표로 묶인 문자열로 지정 |
| `-files <file_list>` | 실행할 스크립트(명령 파일)의 이름을 지정합니다. 여러 파일을 지정하려면 목록을 따옴표로 묶습니다. |
| `-legacy_gui` | 레거시 GUI로 도구를 시작합니다. 이 도구는 gui_show 명령을 사용할 때 이전(Old) Genus GUI를 호출합니다. |
| `-legacy_ui` | 레거시 UI로 도구를 시작합니다. 즉, 이 도구는 대부분의 Legacy Genus 명령과 속성을 인식하게 됩니다. |
| `-lic_stack <integer>` | Virtuoso Digital Implementation(VDI)에 사용할 라이선스 수를 지정합니다. | 
| | VDI 라이선스를 사용하는 경우 라이선스를 두 개까지 스택할 수 있으며, 이 경우 용량 한도가 100 K 인스턴스로 확장됩니다. |
| | 라이선스는 동일한 서버에 있어야 합니다. | 
| `-lic_startup <string>` |  | 
| | 시작 시 사용할 라이선스를 지정합니다. 지정한 라이선스를 사용할 수 없으면 시작이 계속되지 않고 명령이 실패합니다. 이 옵션을 여러 번 지정하면, 지정된 첫 번째 라이선스부터 사용할 수 있는 첫 번째 라이선스를 찾습니다. |
| | 라이선스를 지정하지 않은 경우, Genus는 다음 순서대로 라이선스를 체크아웃합니다: |
| | <br>Genus_Synthesis<br>Virtuoso_Digital_Implem<br>Virtuoso_Digital_Implem_XL<br> | 
| | 시작 라이선스를 하나도 사용할 수 없는 경우, Genus는 timeout까지 지정된 시작 라이선스 목록을 순환하여 시도합니다. 예를 들어 genus -lic_startup Genus_Synthesis -lic_startup Virtuoso_Digital_Implem_XL -wait 2에서 Genus_Synthesis와 Virtuoso_Digital_Implem_XL을 모두 사용할 수 없으면, Genus는 2분(120초) timeout까지 Genus_Synthesis와 Virtuoso_Digital_Implem_XL 간에 체크아웃을 순환하여 시도합니다. | 
| `-lic_startup_options <string>` | 시작 시 옵션 라이선스 체크아웃 | 
| | **예:** `Genus_Low_power_Opt`, `Genus_Physical_Opt`, `Vdixl_Capacity_Opt`, `Joules_RTL_Power`<br>DFT 라이선스도 지정 가능(복수 지정 시 quoted string 사용) |
| `-log <prefix>` | 로그/명령 파일 이름 또는 접두사 지정 | 
| | **인자 2개**(`"a b"`) → 확장자 없이 파일명으로 사용<br>**인자 1개** → 접두사로 사용 (`test` → `test.log`, `test.cmd`)<br>**미지정 시 기본값:** `genus.log`, `genus.cmd`<br>기존 `.log`가 있으면 번호가 붙음 (`-overwrite`로 덮어쓰기 가능)<br>`/dev/null`로 파일 생성을 막을 수 있음 |
| `-no_gui` | GUI 비활성화로 시작 | 
| | 해당 세션에서는 `gui_show`로 GUI 실행 불가 |
| `-overwrite` | 기본/지정 로그 파일 덮어쓰기 허용 |
| `-version` | 실행 파일을 띄우지 않고 버전 번호만 반환 |
| `-wait <integer>` | 라이선스 큐 대기 타임아웃(분) | |
| | 기본 10분(600초) |


### Customizing the Log File and Command File Names

기본적으로 Genus는 `genus.log`, `genus.cmd`를 생성합니다.

- **log 파일**: 현재 세션의 전체 출력 기록 (`information_level` 속성으로 상세 수준 조절)
- **command 파일**: 세션에서 실행된 명령 기록

사용자 정의 방법:

- 실행 시 `-log` 옵션 사용
  ```bash
  unix> genus -f script_file_name -log test
  ```
- 로그 생성 억제(`/dev/null` 사용)
  ```bash
  unix> genus -f script_file_name -log /dev/null my.cmd
  ```
- 세션 중 로그 파일명 변경 (`stdout_log` 속성)
  ```tcl
  genus:root: 1> set_db stdout_log log_file_name
  ```
- 세션 중 명령 파일명 변경 (`command_log` 속성)
  ```tcl
  genus:root: 2> set_db command_log genus_command_list.txt
  ```

기존 파일이 있으면 숫자 접미사가 붙어 증가합니다.

### Setting Information Level and Messages

출력 로그의 정보량을 제어하려면 다음을 사용합니다.

```tcl
genus:root: 6> set_db information_level value
```

- `value`: 0(최소) ~ 9(최대), 권장값 `6`
- 분석/디버깅 시에는 `9` 권장

## Working in the Genus Shell (Genus 셸에서-작업하기)

### Navigation

Genus와의 상호작용은 Genus 셸에서 이루어집니다. UNIX와 유사한 환경이며, 탐색 명령도 비슷합니다.

Genus는 데이터베이스 인터페이스로 **Design Information Hierarchy**를 사용합니다. 이는 UNIX 디렉터리 구조와 유사합니다.

**그림 1.2:** Design Information Hierarchy (Common UI)

![](attachments/537085210/537085211.gif)

Genus 셸에서는 `vcd` 같은 명령이 UNIX 디렉터리가 아니라 Design Information Hierarchy 내 위치를 변경합니다. Genus를 시작하면 root(`/`)에서 시작합니다.

```tcl
genus:root: 12> vls
./                flows/                 libraries/            tech/
 commands         designs/              hdl_libraries/        messages/
 obj_types/

genus:root: 16> vcd designs
genus:root:.designs 27> vpwd
root:.designs
```

자세한 내용은 [Genus Design Information Hierarchy](../cadence-doc/GENUS231-doc/doc/genus_user/Genus_Design_Information_Hierarchy.html) 및 Command Reference의 Navigation 챕터를 참조하십시오.

Genus 내에서 UNIX 접근용 제한된 명령(`lcd`, `lls`, `lpwd` 등)도 제공합니다.

### Objects and Attributes

Genus에서 **object**는 Design Information Hierarchy 내의 항목(설계, 모듈, 라이브러리, 디렉터리, 포트, 핀 등)을 의미합니다.

객체의 성격은 **attribute**로 변경/정의됩니다. 예를 들어 "사과"라는 객체에 "초록색", "매끄러운 질감" 같은 속성을 부여하는 것과 같습니다.

- 속성 설정: `set_db`
- 속성 값 확인: `get_db`
- 전체 속성 목록: *Genus Attribute Reference*

### Output Redirection

Genus 셸의 명령 출력은 기본적으로 표준 출력(`stdout`)으로 나갑니다. UNIX와 같은 방식으로 리다이렉션할 수 있습니다.

- `>` : 파일에 새로 쓰기(덮어쓰기)
- `>>` : 기존 파일에 추가(없으면 생성)

```tcl
genus:root: 20> report_timing > timing.rpt
genus:root: 21> report_area  >> design.rpt
```

또는 `redirect` 명령으로 stdout을 파일/변수로 보낼 수 있습니다.

### Scripting

Genus는 스크립팅을 위해 표준 언어인 TCL(Tool Control Language)을 사용합니다. 대부분의 Genus 스크립트는 대화형에서 쓰는 명령을 파일에 순서대로 나열한 형태입니다.

실행 방법:
- `genus -f <script>`로 실행
- Genus 내부에서 `include` 명령 사용

예시(`design1.g`):

```tcl
set_db library tech.lib
read_hdl design1.v
elaborate
syn_generic
syn_map
report_timing >  design1.rpt
report_area   >> design1.rpt
write_hdl  > design1_net.v
quit
* Run this script from your UNIX command line by typing the following command:
unix:/> genus –f design1.g
* Alternatively, run the script within Genus by typing the following command:
genus:root: 1> include design1.g
```
### SDC 명령 사용
Genus는 Synopsys Design Constraints(SDC)를 지원합니다. 다음两种方式 중 하나로 사용할 수 있습니다.

read_sdc 명령을 사용하여 SDC 제약이 포함된 Tcl 파일을 읽어 들입니다.
Synopsys Design Constraints(SDC) 명령을 대화식으로 실행합니다:

```tcl
genus:root: 11> set_output_delay 1.0 -clock foo [get_ports boo*]
```

다음 명령은 -help 옵션을 사용하여 특정 SDC 명령의 문법을 반환합니다:

```tcl
genus:root: 12>help set_clock_latency
```

## Getting Help (도움말 보기)

Genus는 명령/속성/메시지에 대한 온라인 도움말을 제공합니다. man page도 사용할 수 있습니다.

### 명령/속성 도움말

- `help <command>` : 명령 설명/사용법 확인
  ```tcl
  genus:root: 1> help vcd
  ```
- `<command> -help` : 특정 명령/SDC 명령 구문 확인
  ```tcl
  genus:root: 2> set_clock_latency -help
  ```
- `help <attribute>` 또는 `help .<attribute>` : 속성 도움말
  ```tcl
  genus:root: 12> help .current_design
  ```
- 객체 타입별 속성 도움말
  ```tcl
  genus:root: 22> help pin .place_status
  ```
- 읽기/쓰기 포함 전체 속성 나열
  ```tcl
  genus:root: 24> get_db * *
  ```

### Genus Messages: Errors, Warnings, and Information

세션 중 문제 발생 시 *Error*, *Warning*, *Information* 메시지가 출력됩니다. 기본적으로 메시지가 나와도 프로세스는 계속 진행됩니다.

에러 메시지 발생 시 즉시 중단하려면:

```tcl
genus:root: 11> set_db fail_on_error_mesg true
```

메시지 예:
```text
Warning : Could not find scan-equivalent cell [DFT-510]
```

## Tips and Shortcuts (팁과 바로가기)

### Accessing UNIX Environment Variables from Genus

Genus 세션에서 UNIX 환경 변수는 `$::env()`로 접근합니다.

```bash
unix> setenv LIB_PATH ./library
```

```tcl
genus:root: 1> set_db init_lib_search_path $::env(LIB_PATH)
```

### Working with Tcl in Genus

#### 문자열 비교/매칭
- `string compare`: 문자 단위 비교(패턴 아님)
- `string match`: 첫 번째 인자를 패턴(와일드카드 포함 가능)으로 해석

```tcl
string compare howisyourevening howisyournight
string match howisyour* howisyourevening
```

숫자 비교에는 `==`, 문자열 비교에는 `eq`를 사용하십시오.

```tcl
genus:root: 12> if {"3.0" == "3"} {puts equal}
equal
genus:root: 14> if {"howisyourevening" eq "howisyourevening"} {puts equal}
equal
```

#### 백슬래시(`\`) 줄 이어쓰기
Tcl에서는 줄 끝의 `\`가 다음 줄을 이어붙입니다.

```tcl
genus:root: 19> puts "This will be all\
on one line."
This will be all on one line.
```

### Using Command Abbreviations

모호하지 않다면 명령/옵션을 축약할 수 있습니다.

- `assemble_design` → `as`
- `hdl_set_vlog_file_extension -sv` → `hdl_set -s`
- `report_timing` / `report_test_power`처럼 접두사가 겹치면 `report_ti`, `report_te`처럼 구분될 만큼 입력

### Using Tab Completion

Tab 키로 다음 항목을 자동 완성할 수 있습니다.
- 명령 이름/명령 옵션
- 속성 이름
- 전역 변수/환경 변수
- 객체 경로/파일 시스템 경로

예:
```tcl
genus:root: 1> wri
# write_* 명령 목록 표시

genus:root: 3> read_hdl -l
-language  -library

genus:root: 5> lls $env(REGL<tab>
# $env(REGLIBS)로 완성
```

### Using Wildcards

Genus/Tcl 환경에서 와일드카드(`*` 등)를 사용해 객체/문자열 패턴을 매칭할 수 있습니다. (명령/검색 시 패턴 매칭에 활용)

---
*이 문서는 교육용 한글 Markdown 정리본입니다. 원본 HTML의 세부 예제/표/스크린샷은 일부 요약되었으며, 원본 링크를 함께 참고하십시오.*
