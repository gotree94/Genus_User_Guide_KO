# 8.Reducing Runtime Using Super-Threading (슈퍼스레딩으로 런타임 단축)

> 원본: `Reducing_Runtime_Using_Super-Threading.html` 및 하위 페이지  
> 문서: Genus User Guide / Product Version 23.1

Genus는 대규모 병렬 아키텍처를 제공하며, 동일 머신 또는 네트워크상의 여러 머신에서 병렬 합성(multi-threading, super-threading, distributed processing)을 수행할 수 있습니다.

여러 머신(M)에 작업을 분산하고, 머신당 여러 CPU(N)를 사용할 수 있습니다.

## 하위 문서
- [Licensing and CPU Usage](#라이선스-및-cpu-사용)
- [Using Super-Threading on Local Host](#로컬-호스트에서-사용)
- [Using Super-Threading on Remote Shell](#원격-셸에서-사용)
- [Using Super-Threading on Platform LSF](#platform-lsf에서-사용)
- [Using Super-Threading on Sun Grid Engine (SGE)](#sun-grid-engine-sge에서-사용)


<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## 기본 설정

### 사용할 머신(M) 지정
```tcl
set_db super_thread_servers {machine_names}
```
- `machine_names`에는 실제 머신 이름, `batch`, `localhost` 등을 지정할 수 있습니다.
- `super_thread_servers`는 원격 서버 프로세스를 실행할 머신 집합을 지정합니다.
- 지정하지 않으면 기본값은 `localhost`입니다.

### 머신당 CPU 수(N) 지정
```tcl
set_db max_cpus_per_server integer
```

### 리소스 대기 시간 상한(분) 지정
```tcl
set_db st_launch_wait_time integer
```
- 기본 대기 시간은 10분입니다.
- 더 큰 값을 주면 필요한 리소스를 확보할 기회가 늘어납니다.
- 필요한 리소스를 모두 확보하면 즉시 작업을 시작합니다.
- 대기 시간 내에 모두 확보하지 못하면, 확보된 리소스로 계속 진행합니다.

<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## 라이선스 및 CPU 사용

**Genus 기본 라이선스는 8 CPU 사용을 허용합니다.**

- Genus 라이선스로 시작하면 초기 라이선스로 8개의 원격 서버 프로세스에 접근할 수 있습니다.
- 이후 라이선스마다 8 CPU씩 추가됩니다.

| Product/Option | 첫 라이선스 | 추가 라이선스 |
|---|---:|---:|
| Genus (GEN100) | 8 | 8 |
| Genus CPU Accelerator Option (GEN80) | 8 | 8 |

예: 총 16개 서버를 요청하면 Genus는 다음 순서로 추가 라이선스를 자동 탐색합니다.
- Genus_CPU_Option
- Genus_Synthesis

### 권장 사항
- 150만 인스턴스 미만: 8 CPU
- 150만 ~ 500만 인스턴스: 8~16 CPU
- 500만 인스턴스 초과: 16~32 CPU
- 최적 성능을 위해 유사한 구성의 머신 사용 권장

<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## 로컬 호스트에서 사용

`max_cpus_per_server`로 머신당 사용 가능한 CPU 수를 제어합니다.

```tcl
# 로컬 머신에서 16 CPU 사용
set_db max_cpus_per_server 16
set_db super_thread_servers "localhost"
```

<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## 원격 셸에서 사용

원격 머신 이름을 `super_thread_servers`에 지정하여 원격 셸 기반으로 분산 실행할 수 있습니다.

```tcl
set_db max_cpus_per_server 8
set_db super_thread_servers {host1 host2 host3}
```

운영 환경에 맞게 SSH/rsh 접근, 동일 툴 버전/라이브러리 경로, 쓰기 권한 등을 사전에 확인해야 합니다.

<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## Platform LSF에서 사용

LSF 환경에서는 `batch`/큐 기반 실행을 사용하도록 설정할 수 있습니다. (환경에 따라 제출 명령/옵션이 다를 수 있음)

예시 개념:
```tcl
set_db super_thread_servers {batch}
set_db max_cpus_per_server 8
# 필요 시 LSF 관련 제출/자원 옵션을 환경 정책에 맞게 설정
```

실제 큐 이름, 코어 수, 메모리, 작업 제한은 사이트 LSF 정책에 맞춰야 합니다.

<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## Sun Grid Engine (SGE)에서 사용

SGE 환경에서도 배치 스케줄러를 통해 원격 워커를 실행할 수 있습니다.

예시 개념:
```tcl
set_db super_thread_servers {batch}
set_db max_cpus_per_server 8
# 필요 시 SGE 관련 제출/자원 옵션을 환경 정책에 맞게 설정
```

큐/병렬 환경 슬롯(pe), 노드 자원 제한은 사이트 SGE 설정에 맞춰 조정하십시오.

<br><br>
---
[TOC](#8Reducing-Runtime-Using-Super-Threading-슈퍼스레딩으로-런타임-단축)

## 실습 체크 포인트 (교육용)
- `super_thread_servers`(머신 수)와 `max_cpus_per_server`(머신당 CPU 수)를 분리해서 설정
- 라이선스 수(8 CPU 단위)와 요청 CPU 총량이 맞는지 확인
- 배치 환경(LSF/SGE)에서는 사이트 스케줄러 정책/제출 옵션 확인
- `st_launch_wait_time`으로 리소스 대기 전략 조정
