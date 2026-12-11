# Overview (개요)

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
| --- | --- |
| `-abort_on_error` | 스크립트 오류가 발견되면 Genus가 반드시 종료하도록 지정합니다. |
| `-batch` | `-files` 옵션으로 지정된 스크립트를 처리한 후 종료합니다. |
| `-del_scale 10` | 클록 주파수가 5 kHz ~ 500 Hz 범위인 설계를 지원하도록 활성화합니다. |
| `-disable_user_startup` |  |
|  | 마스터 초기화 파일만 읽도록 지정합니다. |
|  | 설치 디렉터리에 있는 마스터 `genus.tcl` 파일만 읽도록 지정합니다. |
|  | 기본적으로 Genus는 홈 디렉터리와 현재 설계 디렉터리의 초기화 파일도 함께 읽어 들입니다. |
| `-execute` _command_ | `-files` 옵션으로 지정된 다른 파일들보다 먼저 실행할 명령 또는 Tool Control Language(Tcl) 코드를 따옴표로 묶인 문자열로 지정합니다. |
| `-files` _file_list_ | 실행할 스크립트(명령 파일)의 이름을 지정합니다. 여러 파일을 지정하려면 목록을 따옴표로 묶습니다. |
| `-legacy_gui` | 레거시 GUI로 도구를 시작합니다. 이 도구는 `gui_show` 명령을 사용할 때 이전(Old) Genus GUI를 호출합니다. |
| `-legacy_ui` | 레거시 UI로 도구를 시작합니다. 즉, 이 도구는 대부분의 Legacy Genus 명령과 속성을 인식하게 됩니다. |
| `-lic_stack` _integer_ | Virtuoso Digital Implementation(VDI)에 사용할 라이선스 수를 지정합니다. |
|  | VDI 라이선스를 사용하는 경우 라이선스를 두 개까지 스택할 수 있으며, 이 경우 용량 한도가 100 K 인스턴스로 확장됩니다. |
|  | 라이선스는 동일한 서버에 있어야 합니다. |
| `-lic_startup` _string_ |  |
|  | 시작 시 사용할 라이선스를 지정합니다. 지정한 라이선스를 사용할 수 없으면 시작이 계속되지 않고 명령이 실패합니다. 이 옵션을 여러 번 지정하면, 지정된 첫 번째 라이선스부터 사용할 수 있는 첫 번째 라이선스를 찾습니다. |
|  | 라이선스를 지정하지 않은 경우, Genus는 다음 순서대로 라이선스를 체크아웃합니다:<br>`Genus_Synthesis`<br>`Virtuoso_Digital_Implem`<br>`Virtuoso_Digital_Implem_XL` |
|  | 시작 라이선스를 하나도 사용할 수 없는 경우, Genus는 timeout까지 지정된 시작 라이선스 목록을 순환하여 시도합니다. 예를 들어 `genus -lic_startup Genus_Synthesis -lic_startup Virtuoso_Digital_Implem_XL -wait 2`에서 `Genus_Synthesis`와 `Virtuoso_Digital_Implem_XL`을 모두 사용할 수 없으면, Genus는 2분(120초) timeout까지 `Genus_Synthesis`와 `Virtuoso_Digital_Implem_XL` 간에 체크아웃을 순환하여 시도합니다. |
| `-lic_startup_options` _string_ |  |
|  | 시작 시 옵션 라이선스를 체크아웃합니다:<br>`Genus_Low_power_Opt`<br>`Genus_Physical_Opt`<br>`Vdixl_Capacity_Opt`<br>`Joules_RTL_Power` |
|  | 예를 들어 `genus -lic_startup Virtuoso_Digital_Implem_XL -lic_startup_options Vdixl_Capacity_Opt`와 같이 사용할 수 있습니다. |
|  | 이 옵션을 사용하여 DFT 라이선스를 체크아웃할 수도 있습니다. 여러 개의 DFT 라이선스를 체크아웃하려면 따옴표로 묶인 문자열을 사용하십시오.<br>`Encounter_Test_Architect` `Encounter_True_Time` `Enc_Test_Adv_MBIST_option` `ET_Hierarchical_Option` |
| `-log` _prefix_ | `.log` 및 `.cmd` 파일의 전체 파일 이름 또는 접두사를 지정합니다. `.log` 파일에는 일반적인 로깅 출력이, `.cmd` 파일에는 실행된 TCL 명령이 기록됩니다. |
|  | • 두 개의 인자를 지정하는 경우(예: `-log "a b"`), Genus는 이 이름들을 확장자를 붙이지 않은 파일 이름으로 사용합니다. `-log "mylog mycmd"`를 지정하면 Genus는 `mylog`와 `mycmd` 파일을 생성합니다.<br>• 한 개의 인자만 지정하는 경우, Genus는 이를 로그 파일과 명령 파일의 접두사로 사용합니다. `-log test`를 지정하면 Genus는 `test.log`와 `test.cmd` 파일을 생성합니다.<br>&nbsp;&nbsp;&nbsp;&nbsp;참고: 접두사에 마침표가 포함되어 있으면, 마지막 확장자가 `.cmd` 용도에서 제거됩니다. 예를 들어 `-log out.log`를 지정하면 `out.log`와 `out.cmd`가 생성되고, `-log out.a.log`를 지정하면 `out.a.log`와 `out.a.cmd`가 생성됩니다.<br>• `-log` 옵션을 지정하지 않은 경우, Genus는 기본적으로 `genus.log`와 `genus.cmd` 파일을 생성합니다. |
|  | UNIX 디렉터리에 (지정한 이름의) 로그 파일이 이미 존재하는 경우, 새로운 로그 파일 이름에는 "`1`"이 붙거나 기존 "`1`"이 증가된 번호가 붙게 됩니다. |
|  | `-overwrite` 옵션을 지정하면 이 동작을 비활성화할 수 있으며, 기존 `.log` 파일의 덮어쓰기를 허용합니다. |
|  | `.log` 파일의 존재 여부만 확인하며, `.cmd` 파일의 존재 여부는 확인하지 않습니다. |
|  | `/dev/null`을 사용하여 파일 생성을 막을 수 있습니다. 예를 들어 `-log "my.log /dev/null"`는 `my.log`만 생성합니다. |
|  | _기본값_: `genus` |
| `-no_gui` | Graphical User Interface(GUI)를 비활성화한 상태로 Genus를 시작합니다. |
|  | GUI 명령은 GUI 버전의 Genus에서만 사용할 수 있습니다. GUI 명령에 대한 자세한 내용은 _Genus Command Reference_ 의 GUI Text 항목을 참조하십시오. |
|  | 이 옵션으로 도구를 시작하면, 이 세션中에는 `gui_show` 명령을 지정하더라도 GUI를 실행할 수 없습니다. |
| `-overwrite` | 기본 로그 파일과 지정한 로그 파일의 덮어쓰기를 허용합니다. |
| `-version` | 실행 파일을 띄우지 않고 버전 번호만 반환합니다. |
| `-wait` _integer_ | 큐 대기 timeout(분 단위)을 지정합니다.<br>기본값: 10분 또는 600초 |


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

## # Help 받기 (Getting Help)

Genus 명령, 속성, 메시지를 설명하는 온라인 Help를 사용할 수 있습니다. man 페이지를 통해서도 정보에 접근할 수 있습니다(자세한 내용은 **Man Pages** 항목 참조).

이 절에서는 도구 내부에서 Help를 얻는 방법을 설명합니다.

## 명령 또는 속성에 대한 Help 받기

명령과 그 문법에 대한 Help를 얻는 방법은 다음과 같습니다.

- `help` 명령을 사용합니다.

    ```
    genus:root: 1> help vcd
    Commands:
      vcd: sets position in object hierarchy

    Usage: vcd [<object>]

        [<object>]:
            dos target directory
    ```

- 다음 명령은 `-help` 옵션을 사용하여 특정 SDC 명령의 문법을 반환합니다.

    ```
    genus:root: 2> set_clock_latency -help
    ```

- 다음 명령은 `analyzed` 속성에 대한 Help를 얻습니다.

    ```
    genus:root: 3> help analyzed
    ```

    ```
    Attribute: analyzed (on obj_type: actual_scan_chain)
      Description:            Whether this is an analyzed chain.
      category:               dft
      default_value:          false
      is_computed:            false
      is_settable:            false
      skip_in_db:             false
      type:                   bool { 1 0 true false }
    ```

## 속성에 대한 Help 받기

속성에 대한 Help를 얻으려면 `help` 명령을 사용합니다.

다음 명령은 `current_design` 속성에 대한 Help를 얻습니다.

```
genus:root: 12> help .current_design
Attribute: current_design (on obj_type: root)
  Description:            The current top design.
  category:               netlist
  default_value:          no_value
  is_computed:            false
  is_settable:            false
  skip_in_db:             false
  type:                   object
```

어떤 속성이 두 개 이상의 개체 타입에 적용되는 경우, Help는 다음 정보를 표시합니다.

```
genus:root: 16> help .place_status
Attributes:
  place_status(inst):   # enum { unplaced placed fixed cover soft_fixed }, read
only, default=unplaced, indices={}
                        # Placement status of instance.
  place_status(port):   # enum { unplaced placed fixed cover soft_fixed }, read
only, default=unplaced, indices={}
                        # Placement status of pin.
  place_status(pin):    # enum { unplaced placed fixed cover soft_fixed }, read
only, default=unplaced, indices={}
                        # Placement status of pin (cover, fixed, placed, or unplaced).
  place_status(hpin):   # enum { unplaced placed fixed cover soft_fixed }, read
only, default=unplaced, indices={}
                        # Placement status of pin (cover, fixed, placed, or unplaced).
  place_status(pg_pin): # enum { unplaced placed fixed cover soft_fixed }, read
only, default=unplaced, indices={}
                        # Placement status of pin (cover, fixed, placed, or unplaced).
  place_status(bump):   # enum { unplaced placed fixed cover soft_fixed }, read
only, default=unplaced, indices={}
                        # Placement status of bump.
```

특정 개체 타입에 대한 특정 속성의 전체 Help를 얻으려면, Help 명령에 개체 타입을 다음과 같이 지정해야 합니다.

```
genus:root: 22> help pin .place_status
Attribute: place_status (on obj_type: pin)
   Description:           Placement status of pin (cover, fixed, placed, or unplaced).
  category:               phys
  default_value:          unplaced
  is_computed:            false
  is_settable:            false
  skip_in_db:             false
  type:                   enum { unplaced placed fixed cover soft_fixed }
```

읽기 전용 속성과 쓰기 가능한 속성의 전체 목록과 기본값을 반환하려면 다음 명령을 입력합니다.

```
genus:root: 24> get_db * *
```

## Genus 메시지: 오류, 경고, 정보

Genus 세션 중 문제가 발생하면 _오류(Errors)_, _경고(Warnings)_, _정보(Information)_ 로 분류된 메시지가 출력됩니다. 모든 메시지는 프로세스가 계속되도록 허용합니다. 오류 메시지가 출력될 때 Genus가 실패하고 중단되도록하려면 `fail_on_error_mesg` root 속성을 `true`로 설정합니다.

```
genus:root: 11> set_db fail_on_error_mesg true
```

다음은 경고 메시지 및 정보 메시지의 예입니다.

```
Warning : Could not find scan-equivalent cell [DFT-510]
```

```
Info    : Unused module input port [ELABUTL-131]
```

`help` 명령을 사용하여 특정 메시지에 대한 정보를 얻을 수 있습니다. 예를 들어, 다음 명령은 합성 메시지 `TIM-11`에 대한 정보를 반환합니다.

```
genus:root: 12> help TIM-11
```

```
Message:
  name:                TIM/TIM-11
  severity:            Warning
  type:                   Possible timing problems have been detected in this design.
  help:                Use 'report timing -lint' for more information.
```

모든 메시지는 Genus 내부의 `/messages` 디렉터리에 위치합니다.

또한 특정 메시지의 심각도(severity)를 상향(upgrade)할 수 있습니다(단, 하향(downgrade)은 불가능합니다). 다음 예에서는 `DFM-200` 메시지의 심각도를 `Warning`에서 `Error`로 상향합니다.

```
genus:message_group:DFM 13> get_db [get_db message:DFM-200] .severity
```

```
Warning
```

```
genus:message_group:DFM 14> set_db [get_db message:DFM-200] .severity Error
```

```
  Setting attribute of message 'DFM-200': 'severity' = Error
```

또한 `report_messages` 명령을 사용하여, 마지막 보고 이후 현재 실행에서 출력된 모든 메시지의 요약을 얻을 수 있습니다.

```
report_messages

  =================
   Message Summary
  =================

Num  Sev    Id                      Message Text
--------------------------------------------------------------------
  1 Error TUI-61 A required object parameter could not be found.
                 Check to make sure that the object exists and is
                 of the correct type.  The 'what_is' command can
                 be used to determine the type of an object.
```

## 팁 및 단축키 (Tips and Shortcuts)

**Genus User Guide**
Product Version 23.1, November 2024

---

다음은 유용한 팁과 단축키 몇 가지입니다.

### Genus에서 UNIX 환경 변수에 접근하기

Genus 세션 상태에서 다음 변수를 사용하여 UNIX 환경 변수에 접근할 수 있습니다.

```
$env()
```

현재 디렉터리 아래의 `library` 디렉터리를 가리키는 UNIX 변수가 있다고 가정하면, 다음 단계에 따라 사용합니다.

1. UNIX에서 `library` 디렉터리의 경로를 변수에 저장합니다. 여기서는 `LIB_PATH`를 사용합니다.

    ```
    unix> setenv LIB_PATH ./library
    ```

2. Genus에서 `$env` 변수를 `init_lib_search_path` 속성과 함께 사용합니다.

    ```
    genus:root: 1> set_db init_lib_search_path $::env(LIB_PATH)
    ```

### Genus에서 Tcl 다루기

### Tcl에서 문자열 비교와 패턴 일치하기

문자열을 비교하거나 문자열 패턴과 일치시키기 위한 별도의 Tcl 명령이 있습니다.

`string compare` 명령은 첫 번째 문자열 인자의 각 문자를 두 번째 인자의 각 문자와 비교합니다. 다음 예에서는 첫 번째와 두 번째 인자의 차이를 나타내기 위해 `-1`을 반환합니다.

```
string compare howisyourevening howisyournight
```

`string match` Tcl 명령은 첫 번째 인자를 패턴(와일드카드를 포함할 수 있음)으로 취급하고, 두 번째 인자를 문자열로 취급합니다. 즉, `string match`는 지정된 _문자열(string)_이 지정된 _패턴(pattern)_과 일치하는지 질의합니다. 다음 예에서는 `1`을 반환합니다.

```
string match howisyour* howisyourevening
```

패턴 일치를 수행하려는 목적이 아니라면 `string match`를 사용하지 마십시오. 일치시키려는 문자열 중 하나에 `*` 문자가 포함되어 있으면 잘못 일치(false positive match)할 수 있습니다.

마찬가지로 `==` 연산자는 숫자 비교에만 사용해야 합니다. 예를 들어 다음 예는 Tcl에서 동일하다고 처리됩니다.

```
genus:root: 12> if {"3.0" == "3"} {puts equal}
equal
```

문자열 비교에 `==` 대신 `eq`(equal) 연산자를 사용하십시오. 예를 들어:

```
genus:root: 14> if {"howisyourevening" eq "howisyourevening"} {puts equal}
equal
```

다음 예에서는 `eq` 연산자를 사용할 때 두 값이 같지 않습니다.

```
genus:root: 18> if {"3.0" eq "3"} {puts equal}
```

### Tcl에서의 백슬래시

Tcl에서 백슬래시(`\`)를 줄의 끝에 사용하면, 바로 앞 줄의 내용이 백슬래시로 끝나는 줄에 인라인으로 합쳐집니다. 예를 들어:

```
genus:root: 19> puts "This will be all\
x==>on one line."
```

```
This will be all on one line.
```

이는 Genus의 특성이 아니라 Tcl 고유의 특수 동작입니다.

## 명령 약어 사용

입력을 줄이기 위해, 모호함이 발생하지 않는 한 명령을 약어로 사용할 수 있습니다. 예를 들어:

| **완성 명령** | **약어 명령** |
| --- | --- |
| `assemble_design` | `as` |
| `hdl_set_vlog_file_extension -sv` | `hdl_set -s` |

이 약어가 가능한 이유는 "`hd`"로 시작하는 명령이 `hdl_set_vlog_file_extension` 하나뿐이고, "-`s`"로 시작하는 보고(reporting) 옵션도 -`sv` 하나뿐이기 때문입니다.

여러 명령이 같은 문자열로 시작하여 모호함이 발생하는 경우에는, 모호함을 해소할 수 있는 만큼의 문자만 supplied하면 됩니다. 예를 들어 `report_timing`과 `report_test_power` 명령은 모두 "report_t`"`로 시작합니다. 이 두 명령의 헬프를 출력하려면 다음과 같이 약어화해야 합니다.

| **완성 명령** | **약어 명령** |
| --- | --- |
| `report_timing` | `report_ti` |
| `report_test_power` | `report_te` |

## Tab 완성 사용

몇 글자 입력한 후 Tab 키를 사용하여 다음 항목을 완성할 수 있습니다.

- 명령 이름 또는 명령 옵션
- 속성 이름
- 전역 변수 또는 환경 변수
- 개체 경로 또는 파일 시스템 경로

해당 문자열로 시작하는 항목이 여러 개 있는 경우, Tab 키를 누르면 그 문자열로 시작하는 가능한 모든 항목이 목록으로 표시됩니다.

### 예시

- `wri`를 입력한 후 Tab 키를 누르면, 도구가 `write_`까지 완성해 주고 `write_`로 시작하는 모든 명령을 목록으로 표시합니다.

    ```
    genus:root: 1> wri
    write_clp_script            write_congestion_map               write_db
    write_def                      write_design              write_dft_abstract_model
    write_dft_atpg                 write_dft_atpg_other_vendor_files  write_dft_bsdl
    write_dft_compression_macro  write_dft_compression_test_points  write_dft_constraints
    ```

    ```
    genus:root: 2> write_
    ```

- 명령 옵션의 앞 글자만 입력한 후 Tab 키를 누르면 가능한 명령 옵션이 표시됩니다.

    ```
    genus:root: 3> read_hdl -l
    -language  -library

    genus:root: 4> read_hdl -v
    ```

- 다음 명령은 변수 완성(variable completion)을 보여줍니다.

    ```
    genus:root: 5> lls $env(REGL<tab>
    ```

    이렇게 완성됩니다.

    ```
    genus:root: 6>lls $env(REGLIBS)
    ```

- 현재 파일 시스템 디렉터리에 `my_`로 시작하는 디렉터리가 두 개 있다면, tab 완성이 파일 시스템상의 두 디렉터리를 모두 표시합니다.

    ```
    genus:root: 9> lls my_
    my_design        my_floorplan
    ```

### 와일드카드 사용

Genus는 `*`와 `?` 와일드카드 문자를 지원합니다.

- 설계에서 유일한(unique) 이름을 지정할 때 사용할 수 있습니다.
  예를 들어 다음 두 명령은 동일합니다.

    ```
    genus:root: 1> vcd /designs/example1/constants/
    ```

    ```
    genus:root: 2> vcd /d*/example1/co*/
    ```

    > Genus는 경로를 개체(object)로 변환하므로, 자동 완성용 Tab은 사용하지 마십시오.

- 여러 설계 요소를 지정할 때 사용할 수 있습니다.
  예를 들어 다음 명령은 `out`으로 끝나는 모든 디렉터리의 내용을 목록으로 표시합니다.

    ```
    genus:root: 3> vls *out
    ```

- 문자가 4개인 설계를 찾을 때:

    ```
    genus:root: 4> vfind . -design ????
    ```

    ```
    또는
    ```

    ```
    genus:root: 4> get_db . .designs ????
    ```

- "i"로 끝나는 3문자의 설계를 찾을 때:

    ```
    genus:root: 5> vfind . -design ??i
    ```

    ```
    또는
    ```

    <!-- 원본 결함: 아래 명령은 3문자 조건(??i)과 맞지 않게 ????로 표기되어 있음 -->

    ```
    genus:root: 5> get_db . .designs ????
    ```

`*`와 `?` 와일드카드 문자는 함께 사용할 수도 있습니다.

### 명령줄 편집기 사용

Genus는 여러 줄 편집 인터페이스를 제공합니다. 실행하기 전에 커서를 아무 위치로 이동하여 여러 줄 명령의 임의 문자를 편집할 수 있습니다.

```
genus:root: 21> set_db \
==> gui_sv_update manual <Enter>
  Setting attribute of root '/': 'gui_sv_update' = manual
```

여러 줄로 입력한 명령은 명령 기록(command history)에 하나의 명령으로 저장됩니다.

Genus는 명령줄 편집을 위한 여러 키보드 단축키를 지원합니다. 이 단축키들을 사용하면 실행하기 전에 명령의 줄 내부 및 줄 간에 커서를 빠르게 이동할 수 있습니다. 단축키에는 독립 키, 제어 문자(control character), 이스케이프 시퀀스(escape sequence)가 사용됩니다.

제어 문자는 해당 문자를 입력하면서 Control(Ctrl) 키를 누르고 있는 방식으로 입력합니다. 이스케이프 시퀀스는 해당 시퀀스의 다른 키를 누르기 전에 Escape(Esc) 키를 누르는 방식으로 사용합니다. 다음 표에 지원되는 키보드 단축키를 정리했습니다.

**표 1.1** 독립 키를 사용하는 키보드 단축키

| **독립 키** | **동작** |
| --- | --- |
| `up arrow` | 기록에서 이전 명령을 표시합니다. 여러 줄 명령인 경우 이전 줄로 이동합니다. |
| `down arrow` | 기록에서 다음 명령을 표시합니다. 여러 줄 명령인 경우 다음 줄로 이동합니다. |
| `Home` | 현재 줄의 시작으로 이동합니다. 이미 시작 위치에 있다면 이전 줄의 시작으로 이동합니다. |
| `End` | 현재 줄의 끝으로 이동합니다. 이미 끝에 있다면 다음 줄의 끝으로 이동합니다. |
| `Tab` | 명령(옵션, 속성, 변수, 경로)을 완성하거나, 현재 문자열로 시작하는 가능한 모든 명령을 표시합니다. |

**표 1.2** 제어 문자를 사용하는 키보드 단축키

| **제어 문자** | **동작** |
| --- | --- |
| `Ctrl-a` | 줄의 beginning(시작)으로 이동합니다. |
| `Ctrl-b` | 커서를 왼쪽으로 한 문자 이동합니다. |
| `Ctrl-d` | 커서 위치의 문자 한 개를 삭제하거나, 디렉터리를 목록으로 표시합니다. |
| `Ctrl-e` | 현재 줄의 끝으로 이동합니다. |
| `Ctrl-f` | 커서를 오른쪽으로 한 문자 이동합니다. |
| `Ctrl-g` | 아무 동작을 하지 않습니다. |
| `Ctrl-h` | 커서 앞의 문자 한 개를 삭제합니다. |
| `Ctrl-i` | 명령을 완성하거나, 현재 문자열로 시작하는 가능한 모든 명령을 표시합니다. |
| `Ctrl-j` | Enter와 동일하게 줄을 제출합니다. |
| `Ctrl-k` | 커서 위치부터 줄 끝까지의 모든 텍스트를 삭제하고, 그 내용을 yank 버퍼에 복사합니다. |
| `Ctrl-l` | 화면을 지우고 마지막 줄을 다시 표시합니다. |
| `Ctrl-m` | Ctrl-j와 동일합니다. |
| `Ctrl-n` | 기록에서 다음 명령으로 이동합니다. |
| `Ctrl-o` | 줄을 확정하고, 기록 포인터를 다음 위치로 이동합니다. |
| `Ctrl-p` | 기록에서 이전 명령으로 이동합니다. |
| `Ctrl-q` | 아무 동작을 하지 않습니다. |
| `Ctrl-r` | 기록에서 검색합니다. |
| `Ctrl-s` | 아무 동작을 하지 않습니다. |
| `Ctrl-t` | 커서 앞의 문자와 커서 위치의 문자를 서로 교환한 후, 커서를 오른쪽으로 한 문자 이동합니다. |
| `Ctrl-u` | 줄을 삭제합니다. 삭제된 내용은 yank 버퍼에 복사됩니다. |
| `Ctrl-v` | 아무 동작을 하지 않습니다. |
| `Ctrl-w` | 커서와 Esc-space로 표시된 위치 사이의 문자를 삭제합니다. 삭제된 내용은 yank 버퍼에 복사됩니다. |
| `Ctrl-x` | 커서를 Esc-space로 표시된 위치로 이동합니다. |
| `Ctrl-y` | yank 버퍼의 내용을 커서 위치에 복사합니다. |
| `Ctrl-z` | 세션을 일시 중단(suspend)하고 제어권을 운영체계에 반환합니다. Genus 세션으로 돌아가려면 `fg`를 입력합니다. |
| `Ctrl-[` | 아무 동작을 하지 않습니다. |
| `Ctrl-]` | 커서 아래 문자와 동일한 다음 문자로 이동합니다. |
| `Ctrl-up arrow` | 기록에서 이전 명령을 표시합니다. 여러 줄 명령인 경우 이전 명령으로 이동합니다. |
| `Ctrl-down arrow` | 기록에서 다음 명령을 표시합니다. 여러 줄 명령인 경우 다음 명령으로 이동합니다. |

**표 1.3** 이스케이프 문자를 사용하는 키보드 단축키

| **이스케이프 문자** | **동작** |
| --- | --- |
| `Esc-Ctrl-h` | 커서 왼쪽의 단어 전체를 삭제합니다. |
| `Esc-Delete` | 커서 왼쪽의 단어 전체를 삭제합니다. |
| `Esc-space` | 위치를 표시(marks)합니다. |
| `Esc-.` | 마지막 명령의 마지막 인수를 커서 앞에 삽입합니다. |
| `Esc-<` | 기록의 첫 번째 명령을 표시합니다. |
| `Esc->` | 기록의 마지막 명령을 표시합니다. |
| `Esc-?` | 가능한 모든 파일 이름의 목록을 표시합니다. |
| `Esc-b` | 커서를 왼쪽 단어의 시작 위치로 이동합니다. |
| `Esc-d` | 커서 오른쪽의 단어를 삭제합니다. |
| `Esc-f` | 커서를 다음 단어의 시작 위치로 이동합니다. |
| `Esc-l` | 커서부터 단어 끝까지의 문자를 소문자로 변경합니다. |
| `Esc-p` | 기록에서 역방향 검색을 하여 현재 입력을 완성합니다. |
| `Esc-u` | 커서부터 단어 끝까지의 문자를 대문자로 변경합니다. |
| `Esc-w` | Esc-space로 표시된 위치와 커서 위치 사이의 문자열을 yank 버퍼에 저장합니다. |
| `Esc-y` | yank된 문자열을 커서 앞에 붙여넣습니다. |
| `Esc-up arrow` | 기록에서 이전 명령을 표시합니다. 여러 줄 명령인 경우 이전 줄로 이동합니다. |
| `Esc-down arrow` | 기록에서 다음 명령을 표시합니다. 여러 줄 명령인 경우 다음 줄로 이동합니다. |
| `Esc-left arrow` | 커서를 왼쪽으로 한 문자 이동합니다. Esc-b와 동일합니다. |
| `Esc-right arrow` | 커서를 오른쪽으로 한 문자 이동합니다. Esc-f와 동일합니다. |

---

**원본:** Genus User Guide, Product Version 23.1, November 2024
Copyright © 2024, Cadence Design Systems, Inc. All rights reserved.
