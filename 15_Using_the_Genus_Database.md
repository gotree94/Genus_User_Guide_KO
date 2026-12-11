# 14.Using the Genus Database (Genus 데이터베이스 사용)

> 원본: `Using_the_Genus_Database.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

Genus는 설계 보관(archive)과 복원을 위한 네이티브 바이너리 데이터베이스를 지원합니다. 합성 플로우 중 elaboration 이후 어느 시점에서든 메모리상의 설계 스냅샷을 저장할 수 있습니다.

데이터베이스에는 다음 정보가 저장됩니다.
- 설계 정보(넷리스트, 타이밍, 저전력, DFT 제약, 물리 정보)
- Setup(설정)

이 방식은 netlist/`write_script`/`write_sdc`를 따로 저장하는 것보다 더 효율적이고 빠르게 저장/복원할 수 있습니다.

> 주의: 플로우의 사용자 정의 변수(user-defined variables)는 데이터베이스에 저장되지 않습니다.



<br><br>
---
[TOC](#14Using-the-Genus-Database-Genus-데이터베이스-사용)

## Setup에 포함되는 내용
- 기본값이 아닌 root attribute 설정
- 사용자 정의 attribute 정의
- library domain 정의
- 메시지/라이브러리/라이브러리 객체(libcell, pin, arc)의 비기본 attribute 값

Setup은 DB에 함께 저장하거나 별도 스크립트로 저장할 수 있습니다.

### Setup을 DB에 저장할 때 장점
- 읽기 과정이 덜 noisy함: 이미 같은 값인 root attribute는 다시 설정하지 않음 (`library`, `lef_library` 등 재설정으로 인한 시간/메시지 감소)
- Tcl 스크립트로는 저장하기 어려운 일부 attribute 설정도 저장 가능

### Setup을 스크립트로 저장할 때 특징
- 모든 attribute를 (이미 같은 값이어도) 다시 설정
- library domain도 이미 존재하더라도 생성 시도
- 사용자가 쓰기 불가한 root attribute 설정은 주석 처리될 수 있음

별도 스크립트 저장은 setup을 검토/수정해야 할 때 유용합니다.


<br><br>
---
[TOC](#14Using-the-Genus-Database-Genus-데이터베이스-사용)

## 하위 문서
- [Saving the Netlist and Setup](#넷리스트setup-저장)
- [Restoring the Netlist and Setup](#넷리스트setup-복원)
- [Splitting the Database](#데이터베이스-분리)


<br><br>
---
[TOC](#14Using-the-Genus-Database-Genus-데이터베이스-사용)

## 넷리스트/Setup 저장

`write_db` 명령을 사용합니다.

```tcl
write_db -to_file db_file \
  [-all_root_attributes | -no_root_attributes] [-script file] [design] [-quiet] [-verbose]
```

- 기본적으로 setup은 DB에 함께 저장됩니다.
- setup을 별도 스크립트로 저장하려면 `-script` 사용
- setup 저장을 원치 않으면 `-no_root_attributes` 사용


<br><br>
---
[TOC](#14Using-the-Genus-Database-Genus-데이터베이스-사용)

## 넷리스트/Setup 복원

### DB에 netlist + setup이 함께 있는 경우
```tcl
read_db [db_file] [-from_tcl string] [-quiet] [-verbose] [-mmmc_file file]
```

### setup이 별도 스크립트로 저장된 경우
```tcl
source script_file
read_db db_file [-quiet] [-verbose]
```


<br><br>
---
[TOC](#14Using-the-Genus-Database-Genus-데이터베이스-사용)

## 데이터베이스 분리

DB에서 setup 정보를 분리해 setup 스크립트로 저장하려면 `split_db`를 사용합니다.

```tcl
split_db [input_db_file] [-from_tcl file] -script file [-to_file file]
```

setup을 리뷰/수정해야 할 때 유용합니다.


<br><br>
---
[TOC](#14Using-the-Genus-Database-Genus-데이터베이스-사용)

## 실습 체크 포인트
- 합성 중간 milestone마다 `write_db`로 스냅샷 저장
- setup 검토가 필요하면 `-script` 또는 `split_db` 활용
- 사용자 Tcl 변수는 DB에 저장되지 않으므로 별도 관리
