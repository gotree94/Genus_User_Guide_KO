# 2.Genus Design Information Hierarchy (Genus 설계 정보 계층)

<br><br>
Design Information Hierarchy는 설계 데이터(객체/속성)를 담는 Genus 내부 데이터베이스 구조입니다. <br>
Genus 세션이 시작되면 기본 계층이 메모리에 자동 생성되며, 라이브러리/설계를 로드하고 elaborate하기 전에는 최상위 디렉터리가 비어 있습니다.  <br>
라이브러리 로드 및 설계 로드/정교화(elaboration) 후 계층이 확장됩니다.

<br>

**그림 2.1: Design Information Hierarchy**

![](attachments/537085214/537085215.gif)

<br><br><br>

## 하위 문서
- [Describing the Design Information Hierarchy](#설계-정보-계층-설명)
- [Manipulating Objects in the Design Information Hierarchy](#설계-정보-계층의-객체-조작)
- [Finding Information in the Design Information Hierarchy](#설계-정보-계층에서-정보-찾기)
- [Saving the Design Information Hierarchy](#설계-정보-계층-저장)

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## Setting the Current Design (현재 설계 설정)

모든 Genus 작업은 현재 설계(current design)에 대해서만 수행됩니다. 최상위 설계가 하나만 있다면 Genus가 이를 자동으로 현재 설계로 취급합니다. 최상위 설계가 둘 이상이라면 현재 설계를 지정해야 합니다.

현재 설계를 설정하려면, 설계 디렉터리에서 최상위 설계로 이동(navigate)합니다.

```
genus:root: 1> vcd design:top_level_design
```

현재로 설정할 설계의 디렉터리로 이동한 후에 그 설계에 제약을 지정하거나 다른 작업을 수행할 수 있습니다. 예를 들어 `FSH` 모듈을 최적화으로부터 보호하려면 다음 명령을 입력합니다.

```
genus:root: 2> vcd module:SEQ_MULT/FSH/
genus:module:SEQ_MULT/FSH 3> set_db . .dont_touch true
```

대안적으로 `get_db` 명령을 사용하여 디렉터리를 변경하지 않고 개체에 접근할 수 있습니다.

```
genus:root: 3> set_db [get_db modules *FSH] .dont_touch true
```

`get_db` 명령을 이 경우에도 사용할 수 있으나, 나열된 모듈들이 속한 설계를 지정해야 합니다. 다음과 같이 사용할 수 있습니다.

```
genus:root: 3> set_db [get_db design:top_level_design .modules *FSH] .dont_touch true
```

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## Specifying Hierarchy Names (계층 이름 지정)

Genus가 내부적으로 생성하는 모듈(산술 연산, 논리, 레지스터 파일 모듈 등)에 대해 암시적으로 생성하는 계층 이름을 제어할 수 있습니다.

암시적으로 생성되는 모든 모듈의 접두사(prefix)를 지정하려면 다음 명령을 입력합니다.

```
genus:root: 1> set_db gen_module_prefix name_prefix
```

Genus는 지정된 `gen_module_prefix`를 내부적으로 생성되는 모든 모듈에 사용합니다. 기본적으로 Genus는 내부적으로 생성되는 모듈에 접두사를 추가하지 않습니다. 이 속성은 root 수준(`/`)에서만 유효합니다.

**이 명령은 HDL 파일을 읽기 전에 반드시 사용해야 합니다.**

<br><br>
---
[TOC](#2genus-design-information-hierarchy-genus-설계-정보-계층)

## 설계 정보 계층 설명

다음 절에서는 계층 구성 요소와 이들이 서로 어떻게 상호 작용하는지 설명합니다.

예제 설계는 **Navigating a Sample Design** 절을 참조하십시오.

Genus에서 조작할 수 있는 모든 것(설계, 프로세스, 함수, 인스턴스, 클록, 포트 등)은 "개체(object)"로 간주됩니다.


### Top-Level (root) 디렉터리에서 작업

`root`는 그 아래에 '트리' 형태로 표현되는 모든 다른 개체를 포함하는 특수 개체입니다. root 개체는 Genus에 항상 존재하며 `/`로 표현됩니다. 아래 그림과 같습니다. root 속성에는 로드된 모든 설계에 대한 정보가 포함됩니다.

![](attachments/537085234/537085235.gif)

그림 2.2: 최상위 디렉터리 (Top-Level Directory)

root 디렉터리로 빠르게 이동하려면 인자 없이 `vcd` 명령을 입력합니다.

```
genus:design:test 1> vcd
genus:root: 2>
```

Genus 설계 데이터 구조의 최상위(root) 디렉터리에는 다음의 하위 디렉터리가 포함됩니다.

<a id="commands"></a>

#### `commands`

Genus에서 사용할 수 있는 모든 명령의 목록을 포함합니다. `commands` 디렉터리의 하위 디렉터리가 명령 옵션입니다. 다음처럼 `vls -a`를 사용하여 명령 옵션에 대한 세부 정보를 볼 수 있습니다.

```
genus:command:filter_collection 18> vls -a
```

이렇게 하면 각 명령 옵션(Genus Stylus UI에서의 개체 타입)의 모든 속성이 목록으로 표시됩니다.

<a id="designs"></a>

#### `designs`

모든 설계 및 그 관련 구성 요소를 포함합니다. 이 디렉터리는 엘리보레이션 중에 채워지며, 엘리보레이션 이후에 사용됩니다. 자세한 내용은 다음 절 **designs 디렉터리에서 작업하기**를 참조하십시오.

<a id="flows"></a>

#### `flows`

플로우(flow)와 플로우 스텝(flow step)을 위한 저장소입니다. 자세한 내용은 _Genus Command Reference_ 의 **Flowkit** 을 참조하십시오.

<a id="hdl_libraries"></a>

#### `hdl_libraries`

모든 ChipWare, 서드파티(third party) 라이브러리 및 설계를 포함합니다. `read_hdl` 명령에 `-lib` 옵션을 지정하지 않은 경우 설계 정보는 기본(default) 디렉터리에 위치합니다. 그렇지 않은 경우 `read_hdl` 명령으로 지정한 라이브러리 아래에 설계 정보가 위치합니다. 어느 경우든 이 디렉터리는 엘리보레이션 **이전에만** 사용할 수 있습니다.

자세한 내용은 **hdl_libraries 디렉터리에서 작업하기**를 참조하십시오.

엘리보레이션 중에 `/hdl_libraries` 디렉터리에서 모듈(사용자 정의 모듈 포함)을 언그룹화(ungroup)할 수 있습니다. 즉, 설계를 읽은 직후에 설계 정보 계층을 제어할 수 있습니다. 자세한 내용은 **엘라보레이션 중 및 이후의 모듈 언그룹화**를 참조하십시오.

동일한 구성 요소 이름을 가진 ChipWare 구성 요소는 서로 다른 HDL 라이브러리에 속하는 한 등록할 수 있습니다. 그러나 이 방법은 권장하지 않습니다. 이러한 ChipWare 구성 요소의 이름 충돌은 예기치 않은 결과를 초래할 수 있습니다.

<a id="libraries"></a>

#### `libraries`

지정된 모든 기술 라이브러리(technology library)를 포함합니다. 자세한 내용은 **라이브러리 디렉터리에서 작업하기**를 참조하십시오.

<a id="messages"></a>

#### `messages`

Genus 세션 중에 표시된 모든 메시지를 포함합니다.

모든 메시지의 목록은 _Genus Message Reference_ 를 참조하십시오.

<a id="obj_types"></a>

#### `obj_types`

설계 정보 계층의 모든 개체 타입을 포함합니다. 자세한 내용은 **obj_types 디렉터리에서 작업하기**를 참조하십시오.

<a id="tech"></a>

#### `tech`

LEF에서 얻은 정보를 포함합니다. `layers`, `sites`, `vias`라는 세 개의 하위 디렉터리가 있으며, LEF의 정보로 채워집니다.

```
genus:root:.tech 27> vls
./                 layers/            sites/             vias/
```

<a id="working-in-the-designs-directory"></a>

### designs 디렉터리에서 작업

`designs` 디렉터리에는 Genus 세션 중에 읽어들인 모든 설계가 포함됩니다. 설계(design)는 인스턴스화되지 않은 Verilog 모듈에 해당합니다. 다시 말해, 이것은 최상위 Verilog 모듈입니다. `designs` 디렉터리는 엘리보레이션 중에 채워지고 엘리보레이션 이후에 사용됩니다.

계층에서 현재 위치를 `designs` 디렉터리로 변경합니다.

```
genus:root: 1> vcd designs
```

다음 그림은 각 설계에 대해 설계 디렉터리가 어떤 구성 요소로 채워지는지를 보여 줍니다.

![](attachments/537085234/537085236.gif)

그림 2.3: designs 디렉터리 (Designs Directory)

`designs` 디렉터리의 각 설계에는 다음의 하위 디렉터리가 포함됩니다.

<a id="constants-directory"></a>

#### `constants`

각 계층 수준에는 그 계층 수준 내의 다른 개체(예: `logic0`, `logic1` 핀)에만 연결할 수 있는 전용 논리 상수(logic constant)가 있습니다. `logic0`과 `logic1` 핀은 디렉터리에 표시되므로 이들에 연결하거나 연결 해제할 수 있습니다. 이들은 `constants` 디렉터리에 있으며 각각 `1`과 `0`이라고 불립니다. 다음 예는 `add`라는 이름의 설계에서 최상위 `logic1` 핀이 어떻게 나타나는지 보여 줍니다.

```
constant:add/1
```

다음 예는 계층의 더 깊은 위치에 있는 `logic0` 핀이 어떻게 나타나는지 보여 줍니다.

```
constant:add/add_b/0
```

<a id="dft-directory"></a>

#### `dft`

**Design for Test(DFT)** — 설계에 대한 DFT 관련 모든 정보를 포함합니다.

자세한 내용은 **설계 정보 계층의 DFT 정보** 를 참조하십시오.

<a id="hinsts-instances"></a>

#### `hinsts`, `insts`

`hinsts`는 Verilog 인스턴스화에 해당합니다. 인스턴스에는 네 가지 종류가 있습니다.

<a id="instantiated-modules"></a>

**인스턴스화된 모듈(Instantiated modules)** — 계층적 인스턴스(hierarchical instance)이며 `hinsts` 디렉터리에 위치합니다.

`sub`가 Verilog 모듈로 정의되어 있는 인스턴스화된 모듈의 예는 다음과 같습니다.

```verilog
   sub s(.in(in), .out(out));
```

이 인스턴스화가 `my_chip` 모듈 내부에서 직접 수행되면 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/hinsts/s
```

`module` 속성을 사용하여 인스턴스가 어떤 모듈을 인스턴스화하는지 확인합니다. 위 예에서 `module` 속성에는 다음과 같이 설정됩니다.

```
module:my_chip/s
```

`get_db`를 사용하여 `module` 속성의 값을 다음과 같이 얻을 수 있습니다.

```
get_db design:my_chip .module
```

<a id="instantiated-primitives-library-cells"></a>

**인스턴스화된 프리미티브(Instantiated primitives)** — 그 아래에 인스턴스가 없는 리프 수준(leaf level)의 인스턴스이며 `insts` 디렉터리에 위치합니다. 모든 조합논리(combinational) 및 순차논리(sequential) 인스턴스를 포함합니다.

조합논리란 게이트 출력이 입력의 현재 값만의 순수한 함수인 것을 의미하며, 예를 들어 NAND 게이트나 인버터가 있습니다. 순차논리란 게이트에 어떤 종류의 내부 상태가 있으며 일반적으로 클록 입력을 가진 것을 의미하며, 예를 들어 RAM, 플립플롭, 래치가 있습니다.

다음 예는 인스턴스화된 프리미티브로, 특수 Verilog 프리미티브 함수 키워드 중 하나인 `nor`를 사용합니다.

```verilog
   nor i1(a, b, c);
```

아래 그림과 같이 이 인스턴스화가 모듈 `s` 내부에서 직접 수행되면, 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/insts/i1
```

**Figure 2.4: Instantiated Primitive**

![](attachments/537085234/537085237.gif)

**인스턴스화된 라이브러리 셀(Instantiated library cells)** — 그 아래에 인스턴스가 없기 때문에 리프 수준 인스턴스라고도 하며, `insts` 디렉터리에 위치합니다.

어떤 인스턴스가 조합논리, 순차논리, 또는 인스턴스화된 라이브러리 셀인지를 확인하려면 다음 방식으로 `get_db` 명령을 사용할 수 있습니다.

```
get_db insts -if {.is_combinational == true}   # 모든 조합논리 인스턴스를 반환
get_db insts -if {.is_sequential == true}      # 모든 순차논리 인스턴스를 반환
get_db insts -if {.hdl_instantiated == true}   # 모든 인스턴스화된 라이브러리 셀을 반환
```

다음은 인스턴스화된 라이브러리 셀의 예로, `INVX1`은 기술 라이브러리에서 정의된 셀의 이름입니다.

```verilog
   INVX1 i1(.A(w1), .Y(w2));
```

이 인스턴스화가 모듈 `s` 내부에서 직접 수행되면, 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/hinsts/s/insts/i1
```

<a id="unresolved-references"></a>

**미해결 참조(Unresolved references)** — 계층적 인스턴스라고도 하며, 일반적으로 플로우의later 단계에서 Verilog 모듈이 채워进去됩니다.

다음 예는 미해결 참조의 예로, `unres`가 라이브러리에 없거나 Verilog 모듈로 정의되어 있지 않습니다.

```verilog
   unres u(.in(in), .out(out));
```

이 인스턴스화가 모듈 `s` 내부에서 직접 수행되면, 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/hinsts/s/insts/u
```

이 경우 인스턴스의 `unresolved` 속성을 질의하면 `true` 값이 반환됩니다.

```
get_db inst:my_chip/s/u .unresolved
```

<a id="hnets-nets"></a>

#### `hnets`, `nets`

`hnets`는 Verilog에서의 계층적 넷(hierarchical net)을 나타냅니다.

`my_chip` 모듈 내부에 `wire w1;`이 있다면 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/hnets/w1
```

`nets`는 Verilog에서의 와이어(wire)를 나타냅니다.

`my_chip` 모듈 내부에 `wire w1;`이 있다면 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/nets/w1
```

<a id="hpins-pins"></a>

#### `hpins`, `pins`

`hpins`와 `pins`는 인스턴스上の 단일 1비트 연결 지점입니다. `hpins`는 계층적 핀(hierarchical pin)입니다.

`my_chip` 모듈 내부에 다음 핀들이 인스턴스화되어 있다고 가정합니다.

```verilog
sub s(.in(in), .out(out))
```

`in`이 모듈 `s`에서 3:0 범위의 버스로 정의되어 있고 `out`이 단일 비트로 정의되어 있다면, 핀은 설계 계층에 다음과 같이 나열됩니다.

```
/designs/my_chip/hinsts/s/hpins/in[0]
/designs/my_chip/hinsts/s/hpins/in[1]
/designs/my_chip/hinsts/s/hpins/in[2]
/designs/my_chip/hinsts/s/hpins/in[3]
/designs/my_chip/hinsts/s/hpins/out
```

<a id="pg_hnets-pg_nets-pg_pins"></a>

#### `pg_hnets`, `pg_nets`, `pg_pins`

`pg_hnets`와 `pg_nets`는 `pg_pins`를 연결하는 와이어입니다. `pg_pins`는 인스턴스上の 전원 및 접지 핀입니다.

전원 및 접지 핀은 `.lib` 파일에서 `pg_pin` 구문을 통해 정의하거나, `USE` 속성이 `POWER` 또는 `GROUND`로 설정된 `PIN` 정의를 사용하여 LEF 라이브러리에서 정의할 수 있습니다.

`.lib`에서 논리적 핀(logical pin)으로 정의되어 있고 LEF 라이브러리에서 `USE` 속성이 `POWER` 또는 `GROUND`로 설정된 전원 및 접지 핀은 다음 조건을 만족하는 경우 `pg_pin`으로 변환할 수 있습니다.

- `use_power_ground_pin_from_lef` 속성이 `true`로 설정되어 있음 (기본값)
- 논리적 핀 정의가 너무 복잡하지 않음

논리적 핀 정의가 너무 복잡하다고 간주되는 경우는 다음과 같습니다.

- `.lib`의 핀 방향이 LEF의 핀 방향과 일치하지 않는 경우
- 핀에 타이밍 아크(timing arc)가 있는 경우
- 핀에 함수가 있거나 함수에서 사용되는 경우
- 핀이 버스(bus) 또는 번들(bundle)의 구성원인 경우
- 핀이 상태 유지(state retention) 핀인 경우
- 핀이 다음 속성 이외의 다른 속성을 가진 경우: `direction`, `input_signal_level`, `output_signal_level`, `capacitance`, `is_pad`, `max_fanout`, `max_transition`, `max_capacitance`, `connection_class`, `internal_power` 그룹

LEF 라이브러리도 함께 읽는 경우, **반드시 설계를 엘리보레이션하기 전에** 수행해야 합니다.

<a id="hpin_busses"></a>

#### `hpin_busses`

`hpin_busses`는 버스가 연결된 지점입니다.

위의 pin 예와 마찬가지로, 다음 `pin_busses`가 설계 계층에 나열됩니다.

```
/designs/my_chip/hinsts/s/hpin_busses/in
/designs/my_chip/hinsts/s/hpin_busses/out
```

인스턴스 연결 지점이 단일 비트이므로 버스화되어 있지 않은 경우에도, 여전히 `pin_bus` 개체와 단일 `pin` 개체로 나타납니다.

<a id="power"></a>

#### `power`

전원 및 CPF 관련 모든 정보를 포함합니다.

<a id="ports"></a>

#### `ports`

`ports`는 설계上の 단일 1비트 연결 지점입니다.

다음 Verilog 설계가 있다고 가정합니다.

```verilog
module my_chip(a, b, c, d);
input [2:0] a;
input b
...
```

이것은 `ports`를 생성하며, 설계 계층에 다음과 같이 나열됩니다.

```
a[0]           (port)
a[1]           (port)
a[2]           (port)
b              (port)
```

<a id="port_busses"></a>

#### `port_busses`

`port_busses`는 최상위 설계의 모든 버스화된 입출력 포트를 나타냅니다.

예를 들어, Genus는 `alu` 설계에서 포트와 버스 입력을 다음과 같이 표시합니다.

```
vls -long /designs/alu/port_busses/

a[0]           (port_bus)
a[1]           (port_bus)
a[2]           (port_bus)
b              (port_bus)
```

인스턴스 연결 지점이 단일 비트이므로 버스화되어 있지 않은 경우에도, 여전히 `port_bus` 개체와 단일 `port` 개체로 나타납니다.

<a id="hports"></a>

#### `hports`

`hports`는 인스턴스화된 모듈 내부의 단일 비트 단위 연결 지점입니다.

모듈 `sub`가 Verilog에서 다음과 같이 정의되어 있다고 가정합니다.

```verilog
module sub(in, out);
  input [1:0] in;
  output out;
```

또한 모듈 `sub`가 `my_chip` 설계 내부에 다음과 같이 인스턴스화되었다고 가정합니다.

```verilog
sub s(.in(in), .out(out))
```

그러면 다음 `hports`가 설계 계층에 다음과 같이 나열됩니다.

```
in[0]           (hport)
in[1]           (hport)
out             (hport)
```

자세한 내용은 `external_delays` 를 참조하십시오.

<a id="hport_bus"></a>

#### `hport_bus`

`hport_bus`는 모듈 내부의 버스화된 연결 지점입니다.

위 `hport` 예와 마찬가지로, `hport_bus` 개체가 설계 계층에 다음과 같이 나열됩니다.

```
in              (hport_bus)
out             (hport_bus)
```

버스화되지 않은 연결이 있는 경우, `pin`, `ports`, `pin_busses`/`port_busses` 디렉터리에서 동일한 신호 목록을 보게 됩니다. 위 `hport` 및 `hport_bus` 예에서 `out` 개체는 두 디렉터리에 모두 나타납니다. `out`이라는 이름의 `hport`와 `out`이라는 이름의 `hport_bus`가 모두 존재하기 때문입니다.

<a id="modules-directory"></a>

#### `modules`

`modules`는 다른 Verilog 모듈 내부에 인스턴스화된 Verilog 모듈입니다.

다음 인스턴스화가 `my_chip` 모듈 내부 또는 `my_chip` 모듈 내부에서 인스턴스화된 임의의 모듈 내부에 재귀적으로 다음과 같이 나타나는 경우를 가정합니다.

```verilog
sub s(.in(in), .out(out));
```

그러면 다음 module 개체가 설계 계층에 나열됩니다.

```
/designs/my_chip/modules/sub
```

어떤 모듈을 참조(인스턴스화)하는 인스턴스들을 나열하려면 `hinsts` 속성을 사용합니다. 예를 들어 위 module에 대해 `hinsts` 속성을 질의하면 다음 인스턴스를 포함하는 Tcl 목록이 반환됩니다.

```
get_db design:my_chip .hinsts

hinst:my_chip/s
```

모듈 `s`가 여러 번 인스턴스화된 경우 다른 인스턴스들도 포함될 수 있습니다.

설계 데이터 구조에서 모듈을 찾는 방법에 대한 정보는 **Modules** 절을 참조하십시오.

<a id="timing-directory"></a>

#### `timing`

`timing`에는 다음 타이밍 및 환경 제약 하위 디렉터리가 포함됩니다.

**`clocks`** — 정의된 클록 파형을 나타냅니다. 클록 개체는 `create_clock` 명령을 사용하여 생성됩니다. 이는 SDC 명령입니다.

```
create_clock -domain clock_domain
```

**`clock_domains`** — 서로 동기화되어 있기 때문에 함께 그룹화된 클록들을 나타내며, 이를 통해 이 클록들 간에 타이밍 분석을 수행할 수 있습니다. Genus는 동일한 클록 도메인 내의 클록들 간의 제약만 계산합니다. 기본적으로 Genus는 모든 클록 개체가 하나의 클록 도메인에 속한다고 가정합니다. `create_clock` 명령을 사용하여 clock_domain을 생성합니다.

**`cost_groups`** — 단일 타이밍 최적화 목표(cost group)를 가진 타이밍 경로의 그룹을 나타냅니다. 최적화 중에 Genus는 각 cost group의 모든 경로 중 최악의 네거티브 슬랙(negative slack)을 최소화하려고 시도합니다. 기본적으로 설계의 모든 타이밍 경로는 `default`라는 이름의 cost group에 포함됩니다. cost group이 생성되면 해당 신호들은 `default` 그룹에서 제거됩니다. `define_cost_group` 명령을 사용하여 cost group을 생성합니다. `path_group` 명령 또는 SDC 등가 명령인 `group_path` 명령을 사용하여 특정 cost group에 타이밍 경로를 할당합니다. 기본적으로 Genus는 `create_clock` 명령으로 생성된 각 클록마다 별도의 cost group을 생성합니다.

**`exceptions`** — 타이밍 예외(timing exception)를 나타냅니다. 타이밍 예외는 일련의 타이밍 경로에 대한 특수한 취급을 지정하는 지시문입니다. 다음 명령을 사용하여 타이밍 예외를 생성합니다.

```
set_multicycle_path
set_path_adjust
set_max_delay
set_false_path
group_path
define_cost_group
```

**`external_delays`** — 설계의 입출력 포트와 클록 파형의 특정 엣지 사이의 지연(예: 입력 지연 및 출력 지연)을 나타냅니다.

<a id="difference-between-hport-and-hpin"></a>

### hport와 hpin의 차이 (Difference between hport and hpin)

설계 계층을 조작하려면 hport와 hpin의 차이를 이해하는 것이 중요합니다. hport는 모듈 내부에서 넷과의 연결을 정의하는 데 사용되는 반면, pin은 해당 모듈을 그 즉시 환경(immediate environment) 내에서 연결을 정의하는 데 사용됩니다. 최상위 설계의 맥락에서 계층적 핀(hierarchical pin)은 조합논리 또는 순차논리 인스턴스의 다른 모든 핀과 같습니다. 주어진 모듈의 관점에서, 그 hport는 데이터가 통과하고 수신되는 포트와 유사합니다.

다음 예는 hport와 pin의 차이를 보여 줍니다. 다음 예는 Verilog 설계를 설명합니다.

<a id="verilog-design"></a>

#### Verilog 설계

아래 그림은 이 예의 회로도 표현을 보여 줍니다.

**그림 2.5: Design Directory Flow**

![](attachments/537085234/537085238.gif)

<a id="hport-and-hpin-attributes"></a>

#### 설계 계층의 hport 및 hpin 속성

엘라보레이션 중에 Genus는 설계 정보 계층에 hport와 pin을 생성합니다. 아래 예에서 `sub` 모듈의 hport와 hpin 속성을 확인하면 다음 정보를 볼 수 있습니다.

```
genus:hinst:a/sub1.hports 16> vls -a
Total: 3 items
./
in1[0]      (hport)
  Attributes:
    base_name = in1[0]
    bus = hport_bus:a/sub1/in1
    direction = in
    escaped_name = sub1/in1[0]
    hinst = hinst:a/sub1
    hnet = hnet:a/sub1/in1[0]
    hpin = hpin:a/sub1/in1[0]
    name = sub1/in1[0]
    net = net:a/in1[0]
    obj_type = hport
in1[1]      (hport)
  Attributes:
    base_name = in1[1]
    bus = hport_bus:a/sub1/in1
    direction = in
    escaped_name = sub1/in1[1]
    hinst = hinst:a/sub1
    hnet = hnet:a/sub1/in1[1]
    hpin = hpin:a/sub1/in1[1]
    name = sub1/in1[1]
    net = net:a/in1[1]
    obj_type = hport
genus:hinst:a/sub1.hpins 19> vls -a
Total: 3 items
./
in1[0]      (hpin)
  Attributes:
    base_name = in1[0]
    direction = in
    escaped_name = sub1/in1[0]
    hinst = hinst:a/sub1
    hnet = hnet:a/sub1/in1[0]
    hport = hport:a/sub1/in1[0]
    name = sub1/in1[0]
    net = net:a/in1[0]
    obj_type = hpin
in1[1]      (pin)
Attributes:
base_name = in1[1]
direction = in
escaped_name = sub1/in1[1]
hinst = hinst:a/sub1
hnet = hnet:a/sub1/in1[1]
hport = hport:a/sub1/in1[1]
name = sub1/in1[1]
net = net:a/in1[1]
obj_type = hpin
```

특히, 넷은 hport와 hpin에 연결됩니다. `hports/in1[0]`에 연결된 넷은 `sub1` 계층적 인스턴스 내의 계층 수준에서 정의됩니다. 따라서 이 넷은 `sub1` 모듈 **내부**의 연결을 설명합니다. `hpins/in1[0]`에 연결된 넷은 이 예에서 `sub1`을 캡슐화하는 모듈 수준, 즉 최상위 설계(`design:a`)에서 정의됩니다. 따라서 이 넷은 `sub1` 모듈과 **그 환경**의 연결을 설명합니다.

<a id="working-in-the-library-directory"></a>

### 라이브러리 디렉터리에서 작업하기 (Working in the Library Directory)

`libraries` 디렉터리에는 Genus 세션 중에 읽어들인 모든 라이브러리가 포함됩니다.

라이브러리는 기술 라이브러리에 해당하는 개체이며, `.lib` 파일에 다음과 같이 library 그룹으로 나타납니다.

```
library("my_technology") {}
```

기술 라이브러리는 `library` 디렉터리에 다음과 같이 나열됩니다.

```
/libraries/my_technology
```

설계와 라이브러리를 로드한 후에 이 정보 계층 내부에 새로운 계층 수준이 생성됩니다. 예를 들어 아래 그림과 같이 `vcd` 명령으로 `libraries` 디렉터리를 확인하고 `vls -long` 명령으로 내용을 나열하면, `/libraries/library_sets` 디렉터리에는 하나 라이브러리(`slow`)만 있습니다.

```
genus:root: 5> vcd libraries/library_sets
genus:libraries.library_set 6> vls -l
Total: 2 items
./
slow/    (library_set)
genus:libraries.library_set 6> vcd slow/
genus:library_set:slow 6> vls -l
./       (library_set)
slow1/   (library)
```

![](attachments/537085234/537085239.gif)

그림 2.6: 라이브러리 디렉터리 예 (Library Directory Example)

`vcd` 명령을 사용하여 이 라이브러리로 디렉터리를 변경하고 `vls -long` 명령으로 내용을 나열하면 다음 내용이 나열됩니다.

```
Total: 5 items
./    (library)
lib_cells/
operating_conditions/
wireload_models/
wireload_selections/
```

Genus는 다음 하위 디렉터리로 라이브러리 구조를 생성하고 관련 정보를 채웁니다.

<a id="lib_cells"></a>

#### `lib_cells/`

Genus가 매핑 및 타이밍 분석 중에 사용하는 라이브러리 셀 및 관련 속성.

**`lib_arcs`** — 라이브러리 셀의 두 핀 사이의 타이밍 경로에 해당합니다. 기술 `.lib` 파일에서는 timing 그룹으로 나타납니다.

```
    timing() {}
```

**`lib_pins`** — 라이브러리 셀 내의 라이브러리 핀에 해당합니다. `.lib` 파일에서 다음과 같이 pin 그룹으로 나타납니다.

```
    pin("A") {}
```

이것은 다음과 같은 개체를 생성할 수 있습니다.

```
lib_pin:my_technology/INVX1/invx/A
```

**`pg_lib_pins`** — 라이브러리 셀 내의 전원-접지 핀에 해당합니다.

핀 또는 셀에 대한 세부 정보를 얻으려면 `-long` 및 `-attribute` 옵션과 함께 `vls` 명령을 사용합니다.

```
genus:root: 7> vls -l -a lib_pin:design_name/cell_name/pin_name
```

Genus는 기능성(핀 값이 어떻게 할당되는지), 다른 핀을 참조하는 타이밍 아크, 그리고 다른 데이터를 표시합니다.

예를 들어, 다음 명령은 핀 `Y`에 대한 데이터를 표시합니다.

```
genus:root:lib_cell:slow/NAND4BBX1 12> vls -l -a Y
```

이렇게 하면 다음 정보가 표시됩니다.

```
Total: 1 item
./        (lib_pin)
    All attributes:
  alive_during_partial_power_down = false
  alive_during_power_up = false
  all_q_pin_of_d_pin =
  async_clear_polarity = none
  async_preset_polarity = none
......
......
  user_function =
  voltage_value =
  x_offset = no_value
  y_offset = no_value
```

타이밍 아크 디렉터리(`inarcs`)에는 Genus가 타이밍 분석에 사용하는 기술 라이브러리의 타이밍 룩업 테이블 데이터가 포함됩니다.

라이브러리 셀에 대해 Genus는 면적 값, 셀이 플롭/래치/트리스테이트 셀인지 여부, 그리고 매핑 중에 사용이 차단되었는지를 표시합니다.

예를 들어:

```
Total: 6 items
./        (lib_cell)
    All attributes:
        area = 26.611
        area_multiplier = 1.0
        async_clear_pins =
        async_preset_pins =
        avoid = false
        buffer = false
        combinational = true
        flop = false
        inverter = false
.......
        latch = false
        preserve = false
        sequential = false
        tristate = false
        usable = true
        …
```

어떤 라이브러리 셀(예: `NAND4BBXL` 라이브러리 셀)에 대한 자세한 정보를 얻으려면 해당 디렉터리로 `vcd`하여 내용을 나열합니다.

```
genus:library:slow.lib_cells 18> vcd NAND4BBXL
genus:lib_cell:slow/NAND4BBXL 19> vls -l
```

이렇게 하면 다음과 유사한 정보가 표시됩니다.

```
Total: 5items
./    (lib_cell)
lib_arcs/
lib_pins/
pg_lib_pins/
seq_functions/
operating_conditions/
```

<a id="operating_conditions"></a>

#### `operating_conditions/`

기술 라이브러리가 특성화(characterized)된 작업 조건(operating conditions).

<a id="wireload_models"></a>

#### `wireload_models/`

기술 라이브러리에서 사용 가능한 와이어로드 모델(wire-load model). 이 모델들은 설계의 인터커넥트 지연의 로딩 효과를 계산하는 데 사용됩니다.

와이어로드 모델에 대한 정보는 관련된 wireload 속성에 저장됩니다.

와이어로드 모델 사양을 찾고 나열하는 방법에 대한 정보는 **와이어로드 모델 찾기 및 나열하기**를 참조하십시오.

<a id="wireload_selections"></a>

#### `wireload_selections/`

사용자가 선택한 와이어로드 모델.

<a id="working-in-the-hdl_libraries-directory"></a>

### hdl_libraries 디렉터리에서 작업하기 (Working in the hdl_libraries Directory)

`hdl_libraries` 디렉터리에는 모든 ChipWare, 서드파티 라이브러리 및 설계가 포함됩니다. `read_hdl` 명령에 `-lib` 옵션을 지정하지 않은 경우 설계 정보는 기본 디렉터리에 위치합니다. 그렇지 않은 경우 `read_hdl` 명령으로 지정한 라이브러리 아래에 설계 정보가 위치합니다. 어느 경우든 이 디렉터리는 엘리보레이션 **이전에만** 사용할 수 있습니다.

각 `hdl_libraries` 하위 디렉터리 아래에는 네 개의 디렉터리가 있습니다. 네 개의 디렉터리는 `architectures`, `components`, `configurations`, `packages`입니다.

<a id="architectures"></a>

#### `.../architectures`

설계가 Verilog로 기술된 경우 `architectures` 디렉터리는 Verilog 모듈을 나타냅니다. 이 디렉터리에는 `read_hdl` 명령을 사용하여 읽어들인 모든 Verilog 모듈 또는 VHDL 아키텍처 및 엔티티가 포함됩니다.

<a id="components"></a>

#### `.../components`

Genus가 추가한 모든 ChipWare 구성 요소를 포함합니다. 바인딩(binding), 구현(implementation), 파라미터, 핀과 같은 구성 요소 정보는 이 디렉터리 아래에서 찾을 수 있습니다.

<a id="configurations"></a>

#### `.../configurations`

RTL에 존재하는 모든 configuration 이름을 포함합니다.

<a id="packages"></a>

#### `.../packages`

모든 VHDL package를 포함하며, Verilog 설계에는 적용되지 않습니다.

<a id="hdl-library-object-types"></a>

아래 그림과 같이 `hdl_libraries` 디렉터리에는 다음 개체 타입이 포함됩니다.

![그림 2.7: hdl_libraries Directory](_img/ch02/fig02_07.png)

그림 2.7: hdl_libraries 디렉터리 (hdl_libraries Directory)

HDL 라이브러리 디렉터리의 목록을 얻으려면 해당 디렉터리에서 `vls` 명령을 입력합니다. 예를 들어:

```
genus:hdl_libraries 21> vls -l
./
CADENCE/     (hdl_lib)
CW/          (hdl_lib)
DW01/        (hdl_lib)
DW02/        (hdl_lib)
DW03/        (hdl_lib)
DWARE/       (hdl_lib)
GTECH/       (hdl_lib)
.....
```

각 디렉터리 오른쪽의 `(hdl_lib)`는 개체 타입을 나타냅니다. 다음은 HDL 라이브러리 개체 타입의 전체 목록입니다.

<a id="hdl_lib-type"></a>

#### `hdl_lib`

다음 이름의 디렉터리에 있는 HDL 라이브러리를 나타냅니다.

```
/hdl_libraries
```

<a id="hdl_architecture-type"></a>

#### `hdl_architecture`

다음 이름의 디렉터리에 있는 VHDL 아키텍처/엔티티 또는 Verilog 모듈을 나타냅니다.

```
/hdl_libraries/library_name/architectures
```

VHDL 아키텍처는 `entityname(architecture_name)` 규칙을 사용하여 이름이 지정되고, Verilog 모듈은 `modulename` 규칙을 사용하여 이름이 지정됩니다. `hdl_architecture` 하위 디렉터리의 목록을 얻으려면 `vls` 명령을 입력합니다. 예를 들어:

```
genus:root: 4> read_hdl -language vhdl test.vhd
genus:root: 5> vls /hdl_libraries/default/architectures/test(rtl)/
blocks/         labels/         hdl_pins/          subprograms/
instances/      parameters/     processes/
```

<a id="hdl_block-type"></a>

#### `hdl_block`

아래 예와 같이 VHDL 블록, VHDL generate, 또는 Verilog generate를 나타내며, 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/architectures/module_or_architecture_name/blocks
```

블록의 목록을 얻으려면 `vls` 명령을 입력합니다. 예를 들어:

```
genus:root: 9> read_hdl -language vhdl test.vhd
genus:root: 10> vls /hdl_libraries/default/architectures/test(rtl)/
blocks/         labels/         pins/        subprograms/
instances/      parameters/     processes/
genus:root: 11> vls -l
/hdl_libraries/default/architectures/test(rtl)/blocks/
blok      (hdl_block)
VHDL Block
```

<a id="hdl_inst-type"></a>

#### `hdl_inst`

다음 이름의 디렉터리에 있는 HDL 인스턴스를 나타냅니다.

```
/hdl_libraries/library_name/architectures/module_or_architecture_name/instances
```

<a id="hdl_label-type"></a>

#### `hdl_label`

다음 이름의 디렉터리에 있는 Verilog 또는 VHDL 레이블을 나타냅니다.

```
/hdl_libraries/library_name/architectures/module_or_architecture_name/labels
```

<a id="hdl_parameter-type"></a>

#### `hdl_parameter`

다음 이름의 디렉터리에 있는 VHDL 엔티티의 generic, Verilog 모듈의 parameter, 또는 ChipWare 구성 요소의 parameter를 나타냅니다.

```
/hdl_libraries/library_name/architectures/module_or_architecture_name/parameters
```

또는

```
/hdl_libraries/library_name/architectures/module_or_architecture_name/components/parameters
```

<a id="hdl_pin-type"></a>

#### `hdl_pin`

다음 이름의 디렉터리에 있는 VHDL 엔티티, Verilog 모듈, 또는 ChipWare 구성 요소의 입출력 포트를 나타냅니다.

```
/hdl_libraries/default/architectures/module_or_architecture_name/pins
```

<a id="hdl_procedure-type"></a>

#### `hdl_procedure`

아래 예와 같이 VHDL 프로세스 또는 Verilog begin/end 블록을 나타내며, 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/default/architectures/module_or_architecture_name/processes
```

이름이 없는 프로세스는 `noname@linesourcelinenumber` 규칙을 사용하여 이름이 지정됩니다. `hdl_procedure` 프로세스의 목록을 얻으려면 `vls` 명령을 입력합니다. 예를 들어:

```
genus:root: 18> read_hdl -language vhdl test.vhd
genus:root: 19> vls /hdl_libraries/default/architectures/test(rtl)/
blocks/         labels/         hdl_pins/         subprograms/
instances/      parameters/     processes/
genus:root: 20> vls -l
/hdl_libraries/default/architectures/test(rtl)/processes/
blok      (hdl_procedure)
VHDL Process Begin and End Block
```

<a id="hdl_subprogram-type"></a>

#### `hdl_subprogram`

다음 이름의 디렉터리에 있는 VHDL function/procedure 또는 Verilog function/task를 나타냅니다.

```
/hdl_libraries/default/architectures/module_or_architecture_name/subprograms
```

오버로딩된(overloaded) 서브프로그램은 `functionname@linesourcelinenumber` 규칙을 사용하여 이름이 지정됩니다. 오버로딩된 서브프로그램은 서로 다른 타입의 인수에 대해 유사한 동작을 수행하는, 널리 사용되는 서브프로그램입니다. 아래 예와 같습니다.

**오버로딩된 서브프로그램 (Overloaded Subprograms)**

<a id="component-related-types"></a>

#### 구성 요소 관련 개체 타입

**`hdl_component`** — ChipWare 구성 요소를 나타내며 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/components/
```

**`hdl_bind`** — ChipWare 바인딩을 나타내며 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/components/component_name/bindings
```

**`hdl_implementation`** — ChipWare 구현을 나타내며 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/components/component_name/implementations
```

**`hdl_parameter`** — 구성 요소 내부에서 사용되는 HDL 파라미터를 나열합니다.

**`hdl_pin`** — ChipWare 구성 요소의 핀을 나열합니다.

<a id="hdl_configuration-type"></a>

#### `hdl_configuration`

Verilog 또는 VHDL configuration을 나타냅니다.

아래 예와 같이 VHDL configuration이 있으며, 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/components/component_name/configurations
```

configuration의 목록을 얻으려면 `vls` 명령을 입력합니다. 예를 들어:

```
genus:root: 16> read_hdl -language vhdl test.vhd
genus:root: 17> vls /hdl_libraries/default/
architectures/         configurations/
components/            packages/
genus:root: 18> vls -l /hdl_libraries/default/architectures/
one_gate(my_and)/   (hdl_architecture)
one_gate(my_or)/    (hdl_architecture)
one_gate(my_xor)/   (hdl_architecture)
top(xarch)/         (hdl_architecture)
genus:root: 19> vls -l /hdl_libraries/default/configurations/
VHDL Configuration
Verilog Configuration
```

다음 Verilog 및 VHDL configuration 예:

```verilog
module test(a, b, c);
    input [2:0] a;
    input [2:0] b;
    output [2:0] c;
    foo u0(a[0], b[0], c[0]);
    foo u1(a[1], b[1], c[1]);
    foo u2(a[2], b[2], c[2]);
endmodule

config cfg1;
    design work.test;
    instance test.u0 use lib2.foo;
    default liblist lib1 lib2;
endconfig

config cfg2;
    design work.test;
    default liblist lib1 lib2;
endconfig

config cfg3;
    design work.test;
    instance test.u0 liblist lib1 lib2;
    instance test.u1 use lib2.foo;
    instance test.u2 use foo;
endconfig
```

설계를 읽은 후, 위 예에서 특정 configuration을 사용합니다.

```
genus:root: 23> elab cfg2
```

<a id="operator-package-types"></a>

#### 기타 개체 타입

**`hdl_operator`** — ChipWare Developer 합성 연산자(synthetic operator)를 나타내며 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/components/component_name/operators
```

**`hdl_pin`** — ChipWare 구성 요소의 핀을 나타냅니다.

**`hdl_package`** — VHDL package를 나타내며 다음 이름의 디렉터리에 위치합니다.

```
/hdl_libraries/library_name/packages
```

**`hdl_subprogram`** — VHDL function/procedure 또는 Verilog function/task를 나타냅니다.

HDL 개체에 대한 정보를 찾는 방법은 **특정 개체 및 속성 값 찾기**를 참조하십시오.

<a id="working-in-the-obj_types-directory"></a>

### obj_types 디렉터리에서 작업하기 (Working in the obj_types Directory)

`obj_types` 디렉터리에는 아래 그림과 같이 다음 개체들이 포함됩니다.

![그림 2.8: obj_types Directory](_img/ch02/fig02_08.png)

그림 2.8: obj_types 디렉터리 (obj_types Directory)

`obj_types` 디렉터리에는 설계 정보 계층의 모든 개체 타입이 포함됩니다. 모든 개체 타입의 목록을 얻으려면 `obj_types` 디렉터리에 대해 `vls`를 입력합니다.

```
genus:root: 17> vls /obj_types/
/obj_types:
./         hdl_parameter  /      pnet/
actual_scan_chain/         hdl_pin/        port/
actual_scan_segment/         hdl_procedure/        port_bus/
...
```

각 개체 타입 아래에는 `attributes`라는 하위 디렉터리가 있습니다. 이 디렉터리에 `vls -attribute`를 입력하면, 이 특정 개체 타입에 어떤 속성이 유효한지뿐만 아니라 기본값, help 및 기타 정보도 보여 줍니다. 예를 들어:

```
genus:root: 19> vls -attribute  /obj_types/actual_scan_chain/attributes/
obj_type:actual_scan_chain.attributes:
Total: 30 items
./
analyzed                           (attribute)
  Attributes:
    base_name = analyzed
    category = dft
    data_type = bool
    default_value = false
    escaped_name = actual_scan_chain/analyzed
    help = Whether this is an analyzed chain.
    is_saved = true
    name = actual_scan_chain/analyzed
    obj_type = attribute
    parent = obj_type:actual_scan_chain
    possible_values = 1 0 true false
....
...
```

`define_attribute` 명령을 사용할 때, 새로 생성된 속성에 대한 경로를 얻게 됩니다.

```
genus:root: 20> define_attribute -category tui -data_type string -obj_type \
    inst bree_olson
attribute:inst/bree_olson
```

새로 생성한 속성을 삭제하려면 `delete_obj` 명령을 사용합니다.

```
genus:root: 21> delete_obj attribute:inst/bree_olson
Info    : Removed object. [TUI-58]
        : Removed attribute 'attribute:inst/bree_olson'.
```

<a id="manipulating-objects"></a>

### 설계 정보 계층에서 개체 조작하기 (Manipulating Objects in the Design Information Hierarchy)

각 개체 타입에 속성이 존재하므로 엘리보레이션 전에 설계를 조작할 수 있습니다. 전체 목록은 _Genus Attribute Reference_ 를 참조하십시오. 엘리보레이션 중 및 이후에 모듈을 언그룹화할 수 있으며, Tcl 명령을 사용하여 설계 정보 계층의 개체를 조작할 수 있습니다.

저전력 플로우에서는 CPF 파일과 활동성 파일(TCF, VCD)을 읽기 전에 언그룹화를 수행하는 것이 권장되지 않습니다.

<a id="ungrouping-modules"></a>

### 엘리보레이션 중 및 이후의 모듈 언그룹화 (Ungrouping Modules During and After Elaboration)

<a id="ungrouping-during-elaboration"></a>

#### 엘리보레이션 중 모듈 언그룹화

`/hdl_libraries` 디렉터리에서 엘리보레이션 중에 모듈(사용자 정의 모듈 포함)을 언그룹화할 수 있으며, 이를 통해 설계를 읽은 직후에 설계 정보 계층을 제어할 수 있습니다. `/hdl_libraries` 디렉터리에는 특정 데이터에 대응하는 특정 개체 타입이 포함됩니다. 다음 목록은 이 디렉터리에서 모듈과 관련된 개체 타입을 나열하고 설명합니다.

- `hdl_component` — Genus 또는 다른 도구가 정의한 구성 요소
- `hdl_implementation` — Genus 또는 다른 도구가 정의한 구성 요소의 아키텍처
- `hdl_architecture` — 사용자 정의 모듈
- `hdl_inst` — 사용자 정의 모듈의 인스턴스, Genus 또는 다른 도구가 정의한 구성 요소

기본적으로 Genus는 사용자 정의 모듈, ChipWare 구성 요소, DesignWare 구성 요소, GTECH 구성 요소를 언그룹화하지 않습니다.

`elaborate` 명령을 사용하기 **전에** 다음 중 하나면 사용자 정의 모듈이 엘리보레이션 중에 언그룹화됩니다.

- 특정 `hdl_architecture` 모듈에 `ungroup` 속성이 `true`로 설정된 경우

  예를 들어, 다음 명령은 `foo` 모듈의 모든 인스턴스가 엘리보레이션 중에 평탄화(flatten)되도록 지정합니다.

    ```
    genus:root: 16> set_db hdl_architecture:default/foo .ungroup true
    ```

- 특정 `hdl_inst` 인스턴스에 `ungroup` 속성이 `true`로 설정된 경우

  예를 들어, 다음 명령은 `inst1`이 엘리보레이션 중에 인라인화되도록 지정합니다.

    ```
    genus:root: 19> set_db inst:default/foo/inst1 .ungroup true
    ```

`elaborate` 명령을 사용하기 **전에** 다음 중 하나면 특정 도구 정의 구성 요소가 엘리보레이션 중에 언그룹화됩니다.

- 특정 `hdl_component` 구성 요소에 `ungroup` 속성이 `true`로 설정된 경우

  예를 들어, 다음 명령은 엘리보레이션 중에 도구 정의 구성 요소의 모든 인스턴스를 언그룹화합니다.

    ```
    genus:root: 21> set_db [get_db hdl_components $component_name] .ungroup true
    ```

- 특정 `hdl_implementation` 아키텍처에 `ungroup` 속성이 `true`로 설정된 경우

  예를 들어, 다음 명령은 엘리보레이션 중에 사용자 정의 모듈의 모든 인스턴스를 언그룹화합니다.

    ```
    genus:root: 23> set_db [get_db hdl_architectures $module_name] .ungroup true
    ```

- `hdl_inst` 인스턴스에 `ungroup` 속성이 `true`로 설정된 경우

  예를 들어, 다음 명령은 엘리보레이션 중에 특정 인스턴스를 언그룹화합니다.

    ```
    genus:root: 28> set_db [get_db hdl_insts $instance_name] .ungroup true
    ```

산술 ChipWare 구성 요소 주변에서 carry-save 변환(carrysave transformation)을 더 많이 촉진할 수 있도록, `CW_add`, `CW_sub`, `CW_addsub`, `CW_inc`, `CW_dec`, `CW_incdec`, `CW_mult`, `CW_square` 등의 구성 요소를 엘리보레이션 중에 언그룹화하는 것이 좋습니다. 예를 들어, 다음 명령은 엘리보레이션 중에 `CW_add` 구성 요소를 언그룹화합니다.

```
genus:root: 31> set_db [get_db hdl_components *CW_add] .ungroup true
```

<a id="ungrouping-after-elaboration"></a>

#### 엘리보레이션 후 모듈 언그룹화

언그룹화는 인스턴스에 대해서만 수행할 수 있습니다.

암시적으로 생성된 모든 모듈을 언그룹화하려면 다음 단계를 따릅니다.

1. Genus가 생성한 모듈에 대한 원하는 모듈 접두사를 설정합니다.

    ```
    genus:root: 32> set_db gen_module_prefix CDN_DP_
    ```

2. Verilog 파일을 읽습니다.

    ```
    genus:root: 34> read_hdl files
    ```

3. 설계를 엘리보레이션(빌드)합니다.

    ```
    genus:root: 38> elaborate
    ```

4. 제약을 지정합니다.

5. 설계를 합성합니다.

    ```
    genus:root: 41> syn_generic
    genus:root: 42> syn_map
    ```

6. 설계를 쓰기(shutdown)하기 전에 생성된 모듈을 언그룹화합니다.

    ```
    genus:root: 45> set all_subdes [get_db modules CDN_DP*]
      foreach sub_des $all_subdes { \
      set inst [get_db insts $sub_des] \
      ungroup $inst \
      }
    ```

<a id="finding-information"></a>

### 설계 정보 계층에서 정보 찾기 (Finding Information in the Design Information Hierarchy)

설계 데이터 구조에서 정보를 찾는 방법이 여러 가지 있으며, 다음을 포함합니다.

<a id="using-the-vcd-command"></a>

#### `vcd` 명령을 사용한 설계 정보 계층 탐색

`vcd` 명령을 사용하여 디렉터리의 다른 수준으로 이동합니다. `vcd`에는 옵션이 없습니다.

이동할 때 전체 디렉터리 또는 개체 이름을 입력할 필요가 없습니다. `*` 와일드카드 문자를 사용하여 더 적게 입력할 수 있습니다. 예를 들어:

```
genus:root: 46> vcd /des*
```

입력한 문자가 디렉터리 또는 개체를 유일하게 식별하는 한, Tab 키를 사용하여 경로를 완성할 수도 있습니다. 예를 들어, 다음 명령은 root 디렉터리에서 module 디렉터리로 이동합니다.

```
genus:root: 53> vcd /obj_types/module/
```

<a id="using-the-vls-command"></a>

#### `vls` 명령을 사용한 디렉터리 개체 및 속성 나열

`vls` 명령을 사용하여 디렉터리 개체를 나열하고 관련 속성을 봅니다.

이 두 명령을 사용할 때의 차이를 알아보려면 **`vls` 명령과 `get_db` 명령의 사용 비교**를 참조하십시오.

현재 디렉터리의 디렉터리 이름 및 기타 모든 개체를 보려면:

```
genus:root: 10> vls
```

모든 내용을 롱(long) 형식으로 나열하려면:

```
genus:root: 11> vls -long
```

또는 등가 단축 명령을 사용합니다.

```
genus:root: 12> vls -l
```

현재 디렉터리의 내용과 관련 속성을 나열하려면:

```
genus:root: 13> vls -attribute
```

또는 등가 단축 명령을 사용합니다.

```
genus:root: 14> vls -a
```

`-attribute` 옵션으로 표시되는 정보의 예는 다음과 같습니다.

```
genus:root: 15> vls -attribute /designs/alu/modules/
design:alu.modules
Total: 2 items
./
addinc65/    (module)
  Attributes:
arch_filename = /home/example1/Data/alu_mod.v
arch_name = addinc65
base_name = addinc65
design = design:alu
entity_filename = /home/example1/Data/alu_mod.v
entity_name = araddinc65b
escaped_name = addinc65
fplan_height = 1350.040 microns
fplan_width = 1375.660 microns
hdl_all_filelist = {default -v2001 {SYNTHESIS} {/home/example1/Data/alu_mod.v} {} {}}
hdl_filelist = {default -v2001 {SYNTHESIS} {//home/example1/Data/alu_mod.v} {} {}}
hinsts = hinst:alu/sub1
language = Verilog
library_name = default
lp_clock_gating_max_flops = inf
lp_clock_gating_min_flops = 3
name = addinc65
obj_type = module
```

`vls -a` 명령을 사용하면 **설정된** 속성만 표시됩니다. 전체 속성 목록을 보려면:

```
vls -a -l
```

또는

```
vls -la
```

`designs` 디렉터리의 내용을 롱 형식으로 나열하려면:

```
genus:root:.designs 18> vls -long
```

Genus는 다음과 유사한 정보를 표시합니다.

```
genus:root: 19> vls -long /designs/alu/port_busses/
design:alu.port_busses:
Total: 7 items
./
accum        (port_bus)
clock        (port_bus)
data         (port_bus)
ena          (port_bus)
opcode        (port_bus)
reset        (port_bus)
```

모든 계산된 속성(computed attribute)을 나열하려면(계산된 속성은 처리하는 데 매우 많은 시간이 걸릴 수 있으므로 기본적으로 나열되지 않음):

```
genus:root:.designs 21> vls -computed
```

Genus는 다음과 유사한 정보를 표시합니다.

```
genus:root:.designs 22> vls -computed
Total: 2 items
./
MOD69/    (design)
    Attributes:
       analysis_views = analysis_view:MOD69/default_emulate_view
       arch_filename = /home/abc/test1/Data/abc.v
       arch_name = test1
       aspect_ratio = 0.9814
       average_net_length = 59.605301426059775 microns
       base_name = test1
       bbox = {0.0 0.0 1375.66 1350.04} microns
       constant_0_loads =
       constant_0_nets =
       constant_1_loads =
       constant_1_nets =
       constants = /designs/test1/constants/0 /designs/test1/constants/1
       constraint_modes =
       cost_groups = /designs/test1/timing/cost_groups/default
       entity_filename = /home/abc/test1/Data/abc.v
       entity_name = test1
       .......
```

이는 모든 계산된 속성의 목록입니다. 값을 계산할 수 없는 속성에 대해서는 값이 빈칸으로 남아 있습니다.

<a id="using-the-get_db-command"></a>

#### `get_db` 명령을 사용하여 정보 검색하기

Genus의 `get_db` 명령은 설계 계층에서 현재 위치로부터 정보를 검색하고, 특정 개체 및 속성 값을 찾으며, 와이어로드 모델을 찾고 나열하는 데 사용할 수 있습니다.

`get_db` 명령을 사용하여 설계 데이터 구조에서 현재 위치를 변경하지 않고 정보를 추출할 수 있습니다.

root 디렉터리부터 검색하려면 첫 번째 인자로 슬래시(`/`)를 사용합니다.

```
genus:root: 8> get_db / <...>
```

이 검색은 root 디렉터리에서 시작하여 모든 하위 디렉터리를 내려갑니다.

현재 위치부터 검색을 시작하려면 마침표(`.`)를 사용합니다.

```
genus:root: 9> get_db . <...>
```

이 검색은 현재 디렉터리에서 시작하여 그 모든 하위 디렉터리를 내려갑니다.

계층적 개체를 찾으려면, root 또는 현재 디렉터리 대신 최상위 개체만 지정할 수 있습니다.这样做하면 Genus가 순회하는 계층 수가 최소화되므로 더 빠른 결과를 제공할 수 있습니다. 다음 예에서 `inst1`의 출력 핀만 찾고자 하는 경우, 첫 번째 지정 방식이 두 번째보다 효율적입니다. 두 번째 예는 더 많은 계층을 순회할 뿐만 아니라 `inst2` 인스턴스도 반환합니다.

```
genus:root: 14> get_db inst:woodward/inst1 .pin out*
pin:woodward/inst1/out1[3]
genus:root: 15> get_db pins out*
pin:woodward/inst1/out1[3]
pin:MOD69/inst2/out1[3]
```

<a id="finding-top-level-designs"></a>

#### 최상위 설계, module, 라이브러리 찾기

`get_db` 명령은 최상위 설계 이름도 검색할 수 있습니다.

```
genus:root: 25> get_db designs *
design:SEQ_MULT
```

최상위 설계(이 예에서는 `SEQ_MULT`) 아래에 있는 모든 module을 보려면 다음 명령을 입력합니다.

```
genus:root: 26> get_db modules *
```

이 예에서 `SEQ_MULT`에는 네 개의 module이 있습니다.

```
module:SEQ_MULT/cal
module:SEQ_MULT/chk_reg
module:SEQ_MULT/FSM
module:SEQ_MULT/reg_sft
```

GTECH 라이브러리를 찾으려면 다음 명령을 입력합니다.

```
genus:root: 27> get_db hdl_libraries _GTECH_
hdl_lib:GTECH
```

<a id="finding-specific-objects"></a>

#### 특정 개체 및 속성 값 찾기

적절한 개체 타입과 함께 `get_db` 명령을 사용하여 특정 개체를 찾습니다. 예를 들어, 다음 예는 ChipWare 라이브러리를 검색합니다.

```
get_db hdl_libraries *CW
```

`CW_add` ChipWare 구성 요소를 찾으려면 다음 명령을 입력합니다.

```
get_db hdl_components *CW_add
```

다음 예는 `CW_add` ChipWare 구성 요소의 사용 가능한 모든 아키텍처를 검색합니다.

```
get_db hdl_implementations _CW_add/_
```

또는:

```
get_db [get_db hdl_components _CW_add] hdl_implementations_
```

`vls -long -attribute` 명령을 사용하여 개체 타입, 속성 값, 위치 등의 정보를 찾습니다. 예를 들어 이 명령을 `CW_add` 구성 요소에 사용하면 다음 정보를 반환합니다.

```
genus:root: 36> vls -long -attribute /hdl_libraries/CW/components/CW_add
hdl_component:CW/CW_add:
Total: 5 items
./                               (hdl_component)
     All attributes:
        avoid = false
        base_name = CW_add
        designware_compatibility = false
        escaped_name = CW/CW_add
        hdl_lib = /hdl_lib:CW
        location =
        name = CW/CW_add
        obj_type = hdl_component
        obsolete = false/
        parameters = wA
..........
..........
```

<a id="finding-and-listing-wire-load-models"></a>

#### 와이어로드 모델 찾기 및 나열하기

`get_db` 명령을 사용하여 라이브러리 와이어로드 모델의 사양을 위치시키고 나열합니다.

모든 `wireload_models`를 찾으려면 다음 명령을 입력합니다.

```
genus:root: 21> get_db wireloads *
```

이 명령은 다음과 유사한 정보를 표시합니다.

```
wireload:slow/ForQA wireload:slow/CSM18_Conservative wireload:CSM18_Aggressive
```

유사한 와이어로드 모델이나 셀 이름을 가진 라이브러리가 여러 개 있는 경우, 해당 개체에 대한 작업을 지정하기 전에 소속된 라이브러리 이름을 지정합니다. 예를 들어 `slow` 라이브러리의 와이어로드 모델만 나열하려면 다음 명령을 입력합니다.

```
genus:root: 22> get_db library:slow .wireload_models *
```

<a id="finding-design-attributes"></a>

#### 설계 속성 찾기

`get_db` 명령을 사용하여 설계 개체와 연결된 임의의 속성의 현재 값을 표시합니다. `get_db` 명령을 사용할 때는 검색할 개체를 반드시 지정해야 합니다.

다음 명령은 `FSH` 모듈에서 `instances` 속성의 설정을 검색합니다.

```
genus:root: 11> get_db [get_db modules FSH] .instances
hinst:SEQ_MULT/I1
```

다음 명령은 `counter` 모듈에서 `instances` 속성의 값을 찾습니다.

```
genus:design:design1.modules 12> get_db module:design1/counter .instances
hinst:design1/I1
```

여러 설계 파일이 로드된 경우, 모듈을 그것을 인스턴스화한 파일과 연관 짓기 어려울 수 있습니다. 다음 예는 `get_db` 명령을 사용하여 특정 `dasein` 서브모듈의 Verilog 파일을 찾는 방법을 보여 줍니다.

```
genus:root: 15> get_db module:top/dasein .arch_filename
```

위 명령은 다음과 유사한 출력을 반환하며, `dasein` 서브모듈이 `top.v` 파일에서 인스턴스화되었음을 보여 줍니다.

```
../modules/intg_glue/rtl/top.v
```

<a id="vls-versus-get_db"></a>

#### `vls` 명령과 `get_db` 명령의 사용 비교

다음 예는 와이어로드 모델을 반환하기 위해 `vls` 명령과 `get_db` 명령을 사용하는 차이를 보여 줍니다.

다음 예는 `vls -attribute` 명령을 사용하여 와이어로드 모델을 반환합니다.

```
genus:root:.designs 12> vls -attribute
Total: 2 items
./
async_set_reset_flop_n/    (design)
    Attributes:
        dft_mix_clock_edges_in_scan_chains = false
        wireload = /libraries/slow/wireload_models/sartre18_Conservative
```

다음 예는 `get_db wireload` 명령을 사용합니다.

```
genus:root:.designs 15> get_db design:async_set_reset_flop_n .wireload
```

다음 와이어로드 모델을 반환합니다.

```
wireload:slow/sartre18_Conservative
```

`vls -attribute` 명령은 사용자가 수정한 모든 속성과 그 값을 나열합니다. `get_db` 명령은 지정된 속성의 값만 나열합니다. `get_db` 명령은 반환된 값을 다른 명령의 인수로 사용할 수 있는 스크립트에서 특히 유용합니다.

다음 예는 계산된 속성에 대한 정보를 반환하는 것을 포함합니다. 계산된 속성은 처리하는 데 매우 많은 시간이 걸릴 수 있으므로 기본적으로 나열되지 않습니다.

```
genus:root:.designs 23> vls -computed
Total: 2 items
./
MOD69/    (design)
    Attributes:
       arch_filename = /home/abc/test1/Data/abc.v
       arch_name = test1
       base_name = test1
       constant_0_loads =
       constant_0_nets =
       constant_1_loads =
       constant_1_nets =
       constants = /designs/test1/constants/0 /designs/test1/constants/1
       cost_groups = /designs/test1/timing/cost_groups/default
       entity_filename = /home/abc/test1/Data/abc.v
       entity_name = test1
       .......
```

`vls -computed` 명령은 모든 계산된 속성을 나열하는 반면, `get_db` 명령은 특정 계산된 속성에 대한 정보를 반환합니다.

```
genus:root:.designs 34> get_db design:stormy .total_area
106.444
```

<a id="navigating-a-sample-design"></a>

### 예제 설계 탐색하기 (Navigating a Sample Design)

다음 그림은 순차 곱셈기(sequential multiplier)인 `SEQ_MULT`를 보여 줍니다. **SEQ_MULT 설계의 최상위 뷰(Top-Level View for SEQ_MULT Design)** 그림은 `SEQ_MULT` 설계의 설계 정보 계층을 보여 줍니다. 다음의 모든 탐색 예제와 설명은 이 설계를 참조합니다.

자세한 설명은 **설계 정보 계층 설명하기**를 참조하십시오.

![그림 2.9: SEQ_MULT Design](_img/ch02/fig02_09.png)

그림 2.9: SEQ_MULT 설계 (SEQ_MULT Design)

![그림 2.10: Top-Level View for SEQ_MULT Design](_img/ch02/fig02_10.png)

그림 2.10: SEQ_MULT 설계의 최상위 뷰 (Top-Level View for SEQ_MULT Design)

<a id="modules-sample"></a>

#### Modules

다음 명령은 `SEQ_MULT` 데이터 구조에서 module을 찾습니다.

```
genus:root: 12> vcd des*/*/modules/*
genus:design:SEQ_MULT.modules 13> vls -l
```

다음과 같이 반환됩니다.

```
Total: 3 items
./
cal/        (module)
chk_zro/    (module)
fsm         (module)
reg_sft/    (module)
```

<a id="input-and-output-ports-sample"></a>

#### 입력 및 출력 포트 (Input and Output Ports)

최상위 입력 및 출력 포트를 보려면 `ports` 디렉터리로 이동합니다(위 그림 참조).

다음 명령은 `get_db` 명령으로 입력 및 출력 포트를 찾습니다.

```
genus:root: 16> get_db [get_db designs SEQ_MULT] .ports *
```

이 명령은 다음과 유사한 정보를 표시합니다.

```
{port:SEQ_MULT/rst} {port:SEQ_MULT/clk} {port:SEQ_MULT/a[3]} {port:SEQ_MULT/a[2]} {port:SEQ_MULT/a[1]} {port:SEQ_MULT/a[0]} {port:SEQ_MULT/b[7]} {port:SEQ_MULT/b[6]} {port:SEQ_MULT/b[5]} {port:SEQ_MULT/b[4]} {port:SEQ_MULT/b[3]} {port:SEQ_MULT/b[2]} {port:SEQ_MULT/b[1]} {port:SEQ_MULT/b[0]} {port:SEQ_MULT/start} {port:SEQ_MULT/load} {port:SEQ_MULT/result_reg[7]} {port:SEQ_MULT/result_reg[6]} {port:SEQ_MULT/result_reg[5]} {port:SEQ_MULT/result_reg[4]} {port:SEQ_MULT/result_reg[3]} {port:SEQ_MULT/result_reg[2]} {port:SEQ_MULT/result_reg[1]} {port:SEQ_MULT/result_reg[0]} {port:SEQ_MULT/done} {port:SEQ_MULT/shift} {port:SEQ_MULT/lsb} port:SEQ_MULT/dir
```

ports 디렉터리에 대한 자세한 설명은 **designs 디렉터리에서 작업하기**의 `port` 를 참조하십시오.

<a id="hierarchical-instances-sample"></a>

#### 계층적 인스턴스 (Hierarchical Instances)

설계의 계층적 인스턴스는 다음 디렉터리에 나열됩니다.

```
/designs/SEQ_MULT/hinsts/
```

`/designs/SEQ_MULT/hinsts` 디렉터리에는 `SEQ_MULT` 최상위 설계의 모든 계층적 인스턴스가 포함됩니다(아래 그림 참조).

<a id="sequential-instances-sample"></a>

#### 순차 인스턴스 (Sequential Instances)

최상위 설계의 모든 순차 인스턴스는 위 그림에示된 `/designs/SEQ_MULT/instances_seq` 디렉터리에 나열됩니다. `SEQ_MULT` 설계는 이 수준에 순차 인스턴스가 없습니다. 그러나 아래 그림과 같이 계층의 더 낮은 수준에는 몇 개 있습니다.

<a id="lower-level-hierarchies"></a>

#### 낮은 수준의 계층 (Lower-level Hierarchies)

다음 그림은 `SEQ_MULT` 설계의 일부 낮은 수준 디렉터리를 보여 줍니다.

낮은 수준의 디렉터리 구조는 `/designs/SEQ_MULT`의 내용과 매우 유사합니다. 설계 데이터 구조는 설계 계층 수준 및 데이터의 구조 방식에 기반합니다. 설계 계층에 따라 설계 정보 수준이 생성됩니다.

![그림 2.11: Low-Level for SEQ_MULT Design](_img/ch02/fig02_11.png)

그림 2.11: SEQ_MULT 설계의 낮은 수준 (Low-Level for SEQ_MULT Design)

<a id="library-information-sample"></a>

#### 라이브러리 정보 (Library Information)

다음 그림은 `libraries` 디렉터리와 그 내용을 보여 줍니다. 내용은 설계에 따라 달라지지만, 각 라이브러리마다 다음 디렉터리가 항상 생성됩니다.

![그림 2.12: Libraries Directory Structure](_img/ch02/fig02_12.png)

그림 2.12: 라이브러리 디렉터리 구조 (Libraries Directory Structure)

이 디렉터리에 대한 자세한 설명은 **라이브러리 디렉터리에서 작업하기**를 참조하십시오.

<a id="saving-the-design-information-hierarchy"></a>

### 설계 정보 계층 저장하기 (Saving the Design Information Hierarchy)

계층을 저장하고 싶은 상황이 있을 수 있습니다. 예를 들어 백업 목적이나 설계를 문서화하기 위해서입니다. 다음 예는 Tcl 및 Genus 명령을 사용하여 계층을 저장하는 방법을 보여 줍니다.

**설계 정보 계층 저장하기 (Saving the Design Information Hierarchy)**

```tcl
proc vdir_save {args} {
  set pov [parse_options [calling_proc] fil $args \
    "-detail bos include detailed info" detail \
    "drs root vdir from which to start saving data" vdir]
  switch -- $pov {
    -2 {return}
    0 {error "Failed on [calling_proc]"}
  }
  foreach x [lsort -dictionary [find $vdir * *]] {
    # simple data
    set data $x
    # detail data
      if {$detail} {
        redirect -variable data "ls -a $x"
      }
    puts $fil $data
  }
  if {![string equal $fil "stdout"]} {
    close $fil
  }
}
