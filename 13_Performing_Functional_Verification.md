# 12. Performing Functional Verification (기능 검증 수행)

> 원본: `Performing_Functional_Verification.html`  
> 문서: Genus User Guide / Product Version 23.1

합성은 복잡한 최적화/변환을 포함하므로, 합성 후 기능 검증을 수행하는 것이 강력히 권장됩니다. 기능 검증은 합성된 netlist가 원래 RTL 설계와 기능적으로 동등한지 확인하는 데 도움이 됩니다.

Genus에서는 Conformal Logical Equivalence Checker(Conformal)와의 인터페이스를 통해 등가성 검사(equivalence checking)를 수행할 수 있습니다.


<br><br>
---
[TOC](#12Performing-Functional-Verification-기능-검증-수행)

## Conformal용 dofile 생성

Genus는 Conformal에 로드할 수 있는 "dofile"을 생성할 수 있습니다.

### 1) 최종 netlist vs 초기 RTL 등가성 확인

`write_do_lec` 명령으로 Conformal 연동용 dofile을 생성합니다.

```tcl
genus:root: 1> write_do_lec -revised UNIX_path_to_the_netlist > Dofile
```

### 2) CPF 기반 저전력 규칙 준수 확인

`write_do_clp` 명령으로 Conformal Low Power 연동용 dofile을 생성합니다.

```tcl
genus:root: 12> write_do_clp -netlist UNIX_path_to_the_netlist > Dofile
```

> 자세한 설명/예제는 *Genus Interface to Conformal* 문서를 참조하십시오.

<br><br>
---
[TOC](#12Performing-Functional-Verification-기능-검증-수행)

## 실습 체크 포인트
- 합성 후 LEC(dofile) 생성 자동화
- 저전력 설계는 CPF 기반 CLP 점검도 함께 수행
- RTL/넷리스트/CPF 경로를 스크립트 변수로 관리
