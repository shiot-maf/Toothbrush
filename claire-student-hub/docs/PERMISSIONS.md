# 권한 및 보안 명세

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 역할 매트릭스
| 기능 | TEACHER | ADMIN | OWNER |
|---|---|---|---|
| 전체 학생·반·수강/담당 교사 표시명 조회 | 허용, 퇴원 정책 적용 | 허용 | 허용 |
| ACTIVE 일반 관찰 열람/담당 외 작성 | 허용, 관찰일 학적·기간 적용 | 허용, 작성일 예외 | 허용, 작성일 예외 |
| 평가 본문·카테고리 수정 | 본인만, 기간 미결 | 본인만, 기간 미결 | 본인만, 기간 미결 |
| 평가 삭제 | 본인만, 기간 미결 | 전체, 기간 예외 미결 | 전체, 기간 예외 미결 |
| 삭제 기록/복구 | 금지 | 허용, 복구 정책 적용 | 허용 |
| 학생·반·수강·일정 관리 | 금지 | 허용 | 허용 |
| 계정 생성/변경/비활성/재설정 | 금지 | TEACHER 대상만 | 마지막 OWNER 보호 적용 |
| 역할 변경 | 금지 | 금지 | 허용, OWNER 1인 이상 유지 |
| 관리자 메모/보고서 생성·다운로드 | 금지 | 허용 | 허용 |
| 카테고리 관리 | 금지 | 허용 | 허용 |
| 운영 정책/감사 원본 조회·변경 | 금지 | 금지 | 허용, 감사 변경 불가 |
| 백업 상태 요약 | 금지 | 허용 | 허용 |
| 서버 내부 데이터 직접 변경 | 금지 | 금지 | 금지, 별도 감사되는 운영 도구만 |

공유 일반 관찰과 privateNotes를 별도 문서·API로 분리한다. 담당 배정은 편의 정보이며 권한 조건으로 쓰지 않는다. 공개 가입은 금지한다. Firebase Auth 사용자 존재만으로 앱 권한을 부여하지 않는다.

## 2. 서버 인증·권한 계약 [설계안]
모든 함수/파일 스트리밍은 유효 ID token, users.status=ACTIVE, 현재 서버 role을 확인한다. custom claims는 UI 힌트로 사용할 수 있으나 최종 권한은 프로필이다. DISABLED/역할 변경은 다음 요청부터 적용한다. 계정 생성·비활성·재설정·역할 변경·운영 정책 변경은 최근 5분 이내 재인증을 요구하며 서버 인증시각을 확인한다. 임시 암호 상태는 getSession/changeOwnPassword 외 업무 차단이다. accessLocked는 임시 계정 작업 잠금이며 getSession/동일 작업 재시도 외 요청을 막는다. 실제 DISABLED 상태를 자동 해제하지 않는다. 로그아웃은 인증 세션·쿼리 캐시·모든 초안·다운로드 상태를 정리한다. 사용자 변경 때 이전 사용자의 캐시를 재사용하지 않는다.

서버 함수는 Admin SDK의 규칙 우회를 전제로 입력·역할·학생 상태·수강·날짜·정책·버전·영수증을 직접 검증한다. 학생·교사 이름만으로 조회 대상을 연결하지 않는다. 관리자도 타인 본문 수정은 금지다. OWNER는 본인 비활성화 불가, 마지막 활성 OWNER 강등/비활성화 불가, ADMIN은 OWNER/ADMIN 관리 불가다. createTeacher는 TEACHER 고정이다. updateUserRole은 settings/systemState를 함께 갱신하여 동시 마지막 OWNER 상실을 막는다.

## 3. Firestore 읽기·쓰기 계약
아래는 배포용 rules 코드가 아니라 rules 구현/검수 기준이다. 실제 firestore.rules/storage.rules/firestore.indexes.json은 STEP 02~03에서 작성한다. **클라이언트 직접 쓰기는 모든 컬렉션에서 금지**다. 거부 목록이 아닌 명시 허용 방식이다.

| 경로 | 직접 읽기 허용 | 추가 조건 |
|---|---|---|
| users/{uid} | 활성 본인, 관리자 목록은 서버 API | uid 일치, 타 교사 로그인 정보 노출 금지 |
| teacherProfiles | 활성 교직원 | 표시명/상태만, 별도 민감 필드 추가 금지 |
| students/classes/enrollments/teacherAssignments/scheduleExceptions | 활성 교직원 | 학생 접근 정책 확정 전 교사 직접 조회는 비활성화하고 검증된 API만 사용 |
| studentStatusHistory | 활성 관리자 | 교사 이력은 getStudentDetail에서 정책 검사 |
| observations | 활성 관리자 | 교사 직접 조회는 퇴원 접근 승인 후 규칙 테스트를 거쳐 활성화; 활성화해도 status=ACTIVE 필수 |
| evaluationCategories | 활성 관리자, 교사는 enabled=true | 과거 비활성 이름은 관찰 스냅샷으로 제공 |
| observationVersions | 활성 관리자 | 본인 교사 이력은 listObservationVersions에서 관찰 열람 권한까지 검증 |
| privateNotes/privateNoteVersions | 활성 관리자 | 본문 일반 화면·집계·보고서 혼합 금지 |
| reports | 활성 관리자 | 내부 저장 경로/manifest는 서버 API DTO로만 노출하므로 원본 직접 읽기 비활성 |
| auditLogs | 활성 OWNER | 변경은 서버 전용 append-only |
| settings/publicPolicy | 활성 교직원 | 공개 설정만 포함 |
| settings/operatingPolicy,settings/backupStatus | 활성 OWNER | ADMIN 상태 요약은 API |
| loginIds/requestReceipts/counters/resourceLocks/accountOperations/settings/systemState | 전원 금지 | 서버 전용 |
| 후속 컬렉션 및 나머지 모든 경로 | 전원 금지 | 명시 승인·상세 설계 전 deny |

Rules는 필터가 아니다. 조건을 보장하지 못하는 list 쿼리는 거절되어야 한다. 직접 조회를 서버 API로 전환해도 공개 역할이 확대되지 않는다. 특히 퇴원 학생 접근 제어는 students 화면만 막아서 끝나지 않는다. 학생 관찰·버전·카드·반 목록·대시보드·검색·보고서 경로를 모두 검사한다. 운영 정책 미결 시 관련 배포 게이트는 유지한다. 운영 권한이 확정되어도 이전에 캐시된 데이터를 세션 전환 뒤 보여주지 않는다.

## 4. Storage·파일·보고서
Storage 클라이언트 읽기/쓰기는 전원 deny하고 서버 worker/다운로드 스트리밍만 사용한다. 공개 버킷·장기 토큰·익명 링크를 만들지 않는다. 다운로드 요청마다 현재 관리자 권한과 reports.status/expiresAt을 확인한다. 다운로드는 처리자·reportId·시각·requestId를 감사에 남기되 본문은 쓰지 않는다. 관리자에서 교사로 강등/비활성화되면 기존 downloadPath도 차단된다. TTL 만료 시 읽기 차단이 객체 물리 삭제보다 먼저 적용되어야 한다. 객체 폐기 실패는 재처리·감사 대상이다.

CSV는 원문 DB를 변조하지 않고 출력 단계에서 수식/구분자/개행을 처리한다. 파일명에 이름을 기본 포함하지 않고 학생코드·반 ID·날짜를 사용한다. 파일 크기·기간·작업 개수 제한은 측정 후 확정하고 임의 무제한 다운로드를 허용하지 않는다.

## 5. 보안·개인정보·감사 검수
- 비밀번호/토큰/키는 로그·클라이언트 번들·Git·감사에 포함하지 않는다. 서버 비밀은 비밀 저장소로 관리한다.
- content는 HTML이 아니라 일반 텍스트다. 위험한 HTML 삽입 API로 렌더하지 않는다. 줄바꿈만 보존한다.
- 계정/역할/학적/수강/평가/메모/보고서/정책/이전/복구에 처리자·대상·시각·요청·버전·사유를 기록한다. 본문은 별도 제한된 버전 컬렉션이다.
- 관리자 메모도 최소수집·보존 정책 대상이다. 공개 일반 관찰에 연락처·가정환경·수납·진단을 넣지 않는다.
- 개발·테스트는 가상 데이터다. 실제 학생 목록·비밀번호를 seed에 넣지 않는다.
- App Check·호출 제한·비용 경보·로그 접근·인증 시도 제한은 환경 확인 후 설정·검증한다. 구성 여부를 증거 없이 완료로 기록하지 않는다.
- 백업·버전·보고서·다운로드·퇴원 접근·미성년자 기준은 POL-D02~07 확정 전 운영 배포 불가다. 개인정보 법률 판단은 이 문서에서 대신하지 않는다.

P2 AI는 일반 관찰 근거와 관리자 승인 범위를 별도 설계한다. P0 서버·브라우저에서 AI 외부 호출이 없음을 확인한다.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [UI_SPEC](UI_SPEC.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
