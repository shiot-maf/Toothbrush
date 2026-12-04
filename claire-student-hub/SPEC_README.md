# Claire Student Hub — V2.1 개발명세 파일

2026-12-04 한국 날짜 기준. 제공된 V2.0 ZIP 안의 11개 문서를 읽고 STEP 01 개발 기준을 상세화했다. 원래 문서 이름과 docs/ 구성을 유지했다. 문서 파일을 읽어 개발하는 패키지이며 실행 가능한 웹앱/설치 프로그램이 아니다.

## 구성·읽는 순서
| 순서 | 파일 | 목적 |
|---|---|---|
| 1 | [PRD](docs/PRD.md) | 범위·요구사항·인수 추적 |
| 2 | [OPERATING_POLICY](docs/OPERATING_POLICY.md) | 확정 정책·미결 결정·설정 |
| 3 | [PERMISSIONS](docs/PERMISSIONS.md) | 역할·서버/DB/파일 접근 |
| 4 | [DATABASE_SCHEMA](docs/DATABASE_SCHEMA.md) | 타입·참조·이력·트랜잭션·인덱스 |
| 5 | [API_SPEC](docs/API_SPEC.md) | 함수별 요청/응답·오류·조회·보상 |
| 6 | [UI_SPEC](docs/UI_SPEC.md) | 경로·화면·입력/실패 상태·보고서 |
| 7 | [DESIGN_SYSTEM](docs/DESIGN_SYSTEM.md) | 브랜드 토큰·컴포넌트·반응형 |
| 8 | [TEST_PLAN](docs/TEST_PLAN.md) | 테스트 ID·기대 결과·출시 게이트 |
| 9 | [DEVELOPMENT_RULES](docs/DEVELOPMENT_RULES.md) | 단계별 개발·이전·복구 규칙 |
| 10 | [PROGRESS](docs/PROGRESS.md) | 현재 상태·의사결정·다음 단계 |
| 11 | [CHANGELOG](docs/CHANGELOG.md) | 원본 대비 변경·복구 |

**[확정]**은 원문 확정 정책, **[설계안]**은 구체화한 구현 계약, **[승인 필요]**는 운영 결정, **[환경 확인]**은 실제 프로젝트 조사 항목이다. 달리 표시하지 않은 새 상세 계약도 설계안이며 운영 승인을 뜻하지 않는다. 현재 STEP 01 문서 작성 완료·검토 대기, STEP 02~10 미착수다.

## 개발 담당자에게 전달할 지시문
> docs/의 11개 문서를 모두 읽고 PROGRESS의 현재 단계와 POL-D01~07을 먼저 확인하세요. 현 패키지만으로 다음 단계 구현·운영 배포를 승인받았다고 해석하지 마세요. STEP 02 진입이 승인되면 실제 저장소·Firebase 환경을 조사하고 미확인 버전/리전/구조를 기록한 뒤 승인된 범위만 구현하세요. 확정 정책을 임의 변경하지 말고, 단계 종료 때 실행 테스트와 미실행 항목을 구분하여 CHANGELOG/PROGRESS를 갱신하세요.

## 검토할 결정
오래된 관찰 수정/삭제 기간, 퇴원생 접근·각 데이터 보존/파기, 보고서 만료·공유·폐기, 인증 도메인/OWNER 복구, 비용·백업 담당, 미성년자 정보 처리 기준은 OPERATING_POLICY의 POL-D01~07에 남겼다. 현재 값 null을 임의 허용값으로 바꾸지 않는다. 앱 테스트는 모두 미실행이며 승인 후 실제 환경에서 검증한다.

## 검수 결과
[DOCUMENT_VALIDATION.json](DOCUMENT_VALIDATION.json)은 본문 11개·상호참조·정책 및 테스트 ID·파일 해시·ZIP 내용 일치 여부에 대한 정적 검사다. 의미상 모든 오류가 없다는 보증이나 실제 앱 인수 테스트 통과 증거가 아니다. 운영 DB/코드/배포 변경은 없다. 원본 ZIP은 수정하지 않았다.
