# 변경 이력

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## V2.1 — 2026-12-04 개발명세 상세화
**변경 이유:** 첨부 V2.0 11개 문서가 구현 단계에서 필수값·정책·보상·정렬을 개발자마다 다르게 해석할 여지가 있어 STEP 01 계약을 구체화했다. 기존 확정 7개 정책을 유지하며 새 설계와 미결 정책을 구분했다.

| 문서 | 변경 내용 | 영향 |
|---|---|---|
| PRD | 요구사항 ID·인수 추적·측정 조건·단계 범위 | P0 경계 명시, 학생/부모 포털 제외 유지 |
| OPERATING_POLICY | KST 30일 경계·상태/수강 효력·미결 7건·null 차단 | 확정 정책 변경 없음, 세부안 검토 필요 |
| DATABASE_SCHEMA | 필드 타입/nullable·스냅샷·영수증·잠금·계정 보상·쿼리 | 문서 설계만, 실제 DB 변경 없음 |
| PERMISSIONS | 역할 대상 보호·공개 프로필/설정·API 우선 조회·Storage deny | 실제 rules 미작성·미배포 |
| API_SPEC | envelope 통일·함수 payload/response·조회·버전·보상·오류 | 구현 계약 작성, 실제 함수 미구현 |
| UI_SPEC | 라우팅·초안/제출 상태·집계/반 모드·CSV/ZIP | 실제 UI 변경 없음 |
| TEST_PLAN | 고유 테스트 ID·경계/경합/보상/정책/출시 게이트 | 앱 테스트 전부 NOT_RUN |
| DESIGN_SYSTEM | 기존 토큰·컴포넌트·접근성/반응형 검수 | 시안/화면 구현 없음 |
| DEVELOPMENT_RULES | 단계 승인·구조·보고서 변환·이전/복구·정직한 종료 보고 | 후속 개발 실행 기준 |
| PROGRESS | STEP 01 산출물·미착수 단계·의사결정/환경 대장 | 완료·승인·검증 상태 분리 |
| CHANGELOG | V2.0 원본 이력 유지·이번 변경과 복구 방법 | 문서 버전 추적 |

추가된 보조물: README.md(읽기/사용 안내), DOCUMENT_VALIDATION.json(정적 검사 결과). 본문 명세는 원래와 같은 docs/11개 파일이다. 보고서·Auth·정책 등의 실제 작동을 검증한 파일이 아니다.

### 문서상 해소한 충돌
공통 envelope와 평면 requestId 혼용은 envelope로 통일했다. 운영 설정 전체 공개 대신 publicPolicy를 분리했다. 타 교사 이름 표시용 teacherProfiles를 분리했다. Auth/Firestore 비원자성은 accountOperations 보상 계약으로 분리했다. 당시 반/현재 소속 반 조회를 명시했고 CSV/ZIP 집계를 고유 관찰 집합으로 정의했다. 월간 필터는 기본 전체·지정 시 교집합으로 명시했다. 상세화로 추가한 컬렉션은 기존 운영 DB에 생성하지 않았다.

### 미해결·실행 상태
POL-D01~07 및 실제 환경 확인은 미결이다. 날짜·수강·인증·다운로드 세부 규격은 설계안 검토 대상이다. Git 저장소·원본 코드·Firebase 접근이 없으므로 커밋/배포/이전은 없다. 문서 구조/링크/요구사항 연결 검사는 DOCUMENT_VALIDATION.json으로 확인하고 실제 앱 테스트는 TEST_PLAN의 NOT_RUN을 유지한다.

### 복구
원본 첨부 Claire_Student_Hub_V2_Development_Specs.zip을 변경하지 않았다. 문서 변경을 취소하려면 원본 11개 문서를 기준으로 되돌린다. 실제 데이터/배포 변화가 없으므로 이번 작업에 DB 롤백은 필요 없다. 후속 구현에서 이 명세를 사용했다면 코드·DB 롤백은 해당 단계 보고서에 따로 기록한다.

## V2.0 — 2026-12-04 문서 분리 (원본 이력)
최종 통합 기획서의 기능/정책/DB/권한/UI/API/테스트/디자인/개발 규칙을 11개 문서로 나눴다. 전체 학생/일반 평가 공유, 선택 평가·카테고리, 30일 작성, 복수 반, AI 후속을 유지했다. 고유 ID/수강 이력/GENERAL·LEGACY_UNKNOWN/버전/소프트 삭제/요청 중복 방지/관리자 메모/월간 ZIP을 반영했다. 실제 코드·Firebase·배포 변경 및 테스트 실행 없이 승인 대기였다.

## 향후 기록 템플릿
날짜 / 문서·앱 버전 구분 / 단계 / 변경 이유 / 파일·커밋 / 정책 결정 ID·결정자 / DB 영향 / 실제 테스트·증거 / 미실행 / 승인 / 복구 방법.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [PERMISSIONS](PERMISSIONS.md) · [UI_SPEC](UI_SPEC.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [PROGRESS](PROGRESS.md)
