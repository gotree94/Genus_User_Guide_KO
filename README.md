# Genus User Guide (한글 번역)

- 원본: `C:\Users\Administrator\Desktop\cadence-doc\GENUS231-doc\doc\genus_user`
- 제품 버전: 23.1 (November 2024)
- 범위: `genus_user.xml` / `genus_userTOC.html` 기준 순차 변환

## 진행 현황
- [x] TOC (`00_genus_userTOC.md`) - `genus_userTOC.html` 기반 목차 정리 (번역본 링크 포함)
- [x] About This Manual (`01_About_This_Manual.md`)
- [x] Overview (`02_Overview.md`) - 설치/라이선스/시작/셸/도움말/팁 포함
- [x] Genus Design Information Hierarchy (`03_Genus_Design_Information_Hierarchy.md`)
- [x] Using the Libraries (`04_Using_the_Libraries.md`) - 검색경로/라이브러리 설정/Liberty/전압스케일링/트러블슈팅
- [x] Loading Files (`05_Loading_Files.md`) - 패치/스크립트/HDL(Verilog,VHDL,혼합,netlist)/플로어플랜
- [x] Elaborating the Design (`06_Elaborating_the_Design.md`) - elaborate/파라미터/명명규칙/RTL추적/그룹화
- [x] Applying Constraints (`07_Applying_Constraints.md`) - SDC/타이밍/물리/DRC/ideal
- [x] Defining Optimization Settings (`08_Defining_Optimization_Settings.md`) - dont_touch/group/ungroup/boundary/DRC/hard region
- [x] Reducing Runtime Using Super-Threading (`09_Reducing_Runtime_Using_Super-Threading.md`) - CPU/라이선스/로컬·원격·LSF·SGE
- [x] Performing Synthesis (`10_Performing_Synthesis.md`) - syn_generic/syn_map/IOPT/effort/generic gates
- [x] Clock Mapping Flow (`11_Clock_Mapping_Flow.md`)
- [x] Retiming the Design (`12_Retiming_the_Design.md`)
- [x] Performing Functional Verification (`13_Performing_Functional_Verification.md`)
- [x] Generating Reports (`14_Generating_Reports.md`)
- [x] Using the Genus Database (`15_Using_the_Genus_Database.md`)
- [ ] Interfacing to Place and Route
- [ ] (이후 챕터 순차 진행)

## 폴더 구성
- `00_genus_userTOC.md` : 목차(한글 정리, 원본 HTML + 번역본 링크)
- `01~15_*.md` : 챕터별 한글 번역/정리본
- `images/` : 원본 문서 이미지 복사본
- `attachments/` : 원본 첨부 파일 복사본
- `toc.json` : `genus_user.xml`에서 추출한 목차 구조

## 참고
- 번역은 교육용으로 핵심 의미를 살리되, 명령/속성/제품명은 원문을 유지했습니다.
- 새 챕터를 추가할 때 `00_genus_userTOC.md`와 `README.md`의 진행 현황/번역 링크를 함께 갱신합니다.
- 원본 이미지 중 일부는 `attachments/<id>/...` 경로를 사용합니다(원본 구조 그대로 복사).
