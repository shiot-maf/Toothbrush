# Claire Student Hub — 개발 단계 설정 (STAGE PLAN)

> 기준 문서: V2.1 개발명세 11개(`docs/`) · 작성일 2026-12-04 · 상태: **제안(원장 검토 대기)**
> V2.0 원본은 V2.1의 상위 요약이며, V2.1이 같은 11개 문서를 상세화했으므로 V2.1을 기준으로 삼는다.

이 문서는 PROGRESS.md의 STEP 01~10 골격을 **실제로 착수 가능한 작업 단위**로 쪼갠 것이다.
각 단계마다 ① 진입 조건 ② 작업 단위 ③ 구현 API·화면 ④ 담당 테스트 ID ⑤ 종료 조건을 둔다.
명세의 확정 정책 7개(POL-01~07)와 권한 불변식은 바꾸지 않았다. 일정·작업 분할·테스트 배정은 이 문서의 제안이다.

---

## 0. 한눈에 보기

| 단계 | 이름 | 핵심 산출물 | API 수 | 테스트 ID 수 | 막는 정책 | 예시 주차 |
|---|---|---|---|---|---|---|
| 01 | 개발명세 확정 | 11개 문서 승인, 정책 결정 일정 | – | – | POL-D05·D06 결정일 지정 | 0주 |
| 02 | 환경·DB·공통 기반 | 저장소 골격, Emulator, 스키마/규칙/인덱스, 공통 서버 모듈 | 0 | 1 | POL-D06(리전·프로젝트) | 1주 |
| 03 | 인증·권한 | 계정 API, rules, 라우팅 guard, OWNER bootstrap | 8 | 15 | POL-D05(운영 발급만) | 2주 |
| 04 | 학생·반·교사 관리 | 학적/수강/배정/일정/카테고리/관리자 메모 | 22 | 18 | – | 3주 |
| 05 | 관찰 작성 | 날짜별 카드, 초안, 제출 상태 머신 | 2 | 15 | POL-D02(퇴원생) | 4주 |
| 06 | 관찰 관리 | 조회/커서/본인 수정/삭제·복구/버전 | 5 | 10 | **POL-D01** | 5주 |
| 07 | 대시보드·설정 | 집계, 감사, 백업 상태, 운영 정책 | 4 | 7 | – | 6주 전반 |
| 08 | 보고서 | CSV/월간 ZIP, worker, 인증 스트리밍 | 4 | 12 | **POL-D03·D04** | 6주 후반 |
| 09 | 통합 검수 | 전체 89개 결과, 보안·접근성·성능, UAT | – | 5 (+전체 회귀) | – | 7주 |
| 10 | 배포·운영 개시 | 백업·복구 리허설, 운영 배포, 계정·초기 데이터 입력 (이전 없음) | – | 2 (+해당 없음 4) | **POL-D02~D07 전부** | 8주 |

- API 합계 **45개**(API_SPEC 전체), 테스트 ID 합계 **89개**(TEST_PLAN 전체) — 빠짐없이 한 단계에만 1차 배정했다(§11).
- 주차는 PROGRESS §4의 8주 예시를 따른 참고값이다. 확정 일정 아님.

### 핵심 판단
1. **미결 정책은 개발을 막지 않고 "운영"을 막는다.** 정책 값이 `null`이면 서버가 `POLICY_UNRESOLVED`를 반환하는 경로 자체를 구현·테스트한다. 따라서 POL-D01~07이 미결이어도 02~09 개발은 진행할 수 있고, 각 정책은 표의 "막는 단계" **종료 전**까지만 결정되면 된다.
2. **공통 서버 기반을 02에 앞당긴다.** 요청 영수증(멱등성), envelope/오류 매핑, 감사 로그, resourceLocks, 서명 커서, KST 날짜 유틸은 03~08 전부가 쓰므로 02에서 한 번 만들고 단위 테스트까지 끝낸다. (명세의 02는 "DB·환경"이지만 이 묶음을 02-C로 포함하자는 제안)
3. **새로 시작한다(2026-12-04 결정).** 기존 앱 코드·기존 Firebase DB를 조사하거나 이전하지 않는다. 그래서 02-A는 "기존 환경 조사"가 아니라 "새 프로젝트 구성"이고, 10단계는 데이터 이전 없이 "배포·운영 개시"만 한다(§10, §13).

---

## 1. STEP 01 — 개발명세 확정 (현재 단계)

### 1.1 할 일
| # | 작업 | 결정/담당 |
|---|---|---|
| 01-1 | V2.1 11개 문서의 [설계안] 검토·승인 | 원장 + 개발 |
| 01-2 | POL-D01~07 각각 **결정 기한**을 아래 단계에 묶어 확정 | 원장 |
| 01-3 | STEP 02 진입 승인 | 원장 |

| 정책 | 내용 | 결정 기한(제안) |
|---|---|---|
| POL-D06 | 비용·리전·프로젝트 분리·백업 담당 | **02 착수 전** (리전은 나중에 바꾸기 어렵다) |
| POL-D05 | loginId 인증 도메인·임시 비밀번호 전달·OWNER 복구 | 03 종료 전 (개발은 Emulator 가상 도메인으로 진행) |
| POL-D02 | 퇴원생 기록 교사 접근·보존 | 05 종료 전 (미결 시 차단 경로로 구현) |
| POL-D01 | 오래된 관찰 수정·삭제 기간, 관리자 예외 | 06 종료 전 |
| POL-D03 | 본문·버전·감사·백업·보고서 보관/파기 | 08 종료 전 |
| POL-D04 | 보고서 TTL·공유·폐기 | 08 종료 전 |
| POL-D07 | 미성년자·민감정보 처리 기준 | 10 운영 전환 전 |

### 1.2 STEP 02 진입 전에 받아야 할 것
- [x] 기존 앱 코드·DB: **사용하지 않음** (새로 시작)
- [ ] 신규 Firebase 프로젝트 생성 — 구성과 리전은 §13
- [ ] 요금제: Blaze(종량제) 필요 — Cloud Functions가 Blaze에서만 동작
- [ ] 코드 저장소 위치: 별도 저장소 vs 이 저장소의 `claire-student-hub/` 하위 (권장: 별도 저장소. 배포·CI·권한이 분리되기 때문)

### 1.3 종료 조건
11개 문서 승인 기록, 위 정책 결정 기한표 확정, STEP 02 진입 승인이 PROGRESS/CHANGELOG에 기록됨.

---

## 2. STEP 02 — 환경·DB·공통 기반

**진입:** 01 승인, POL-D06의 리전·프로젝트 결정.

| # | 작업 단위 | 산출물 |
|---|---|---|
| 02-A | 새 프로젝트 구성 | Firebase 프로젝트(§13)에 Auth(이메일/비밀번호)·Firestore·Storage·Functions 활성화, 환경표(Node·React·Firebase SDK 버전·리전·프로젝트 ID) |
| 02-B | 저장소 골격 | DEVELOPMENT_RULES §3 구조, Vite+React+TS strict+Tailwind+Router+TanStack Query+Zod, `functions/`, lockfile, `.env.example`(이름만) |
| 02-C | 공통 서버 기반 | Callable 래퍼(`Request/Ok/Page` envelope), 업무 오류코드→Callable 매핑, `requestReceipts`(sha256 키·canonical payload hash·RESERVED/COMMITTED), `auditLogs` writer, `resourceLocks` 헬퍼, 서명 opaque 커서, KST 날짜 유틸(30일 경계·자정·윤년) |
| 02-D | 스키마·규칙·인덱스 | DATABASE_SCHEMA 전체 Zod 스키마(프런트·서버 공유), `firestore.rules`/`storage.rules` **전면 deny 기준선**, `firestore.indexes.json`(Q-OBS-* ~ Q-REPORT 15개 + DATE_ASC 변형) |
| 02-E | 개발 루프 | Emulator Suite, 가상 데이터 seed(O1/A1/T1/T2/D1, 동명이인 S1/S2, 복수 반 C1/C2), 고정시계, CI(typecheck·lint·unit·emulator) |
| 02-F | 설정 문서 | `settings/operatingPolicy` 초기값(미결 null 유지)·`publicPolicy` 투영 함수, `counters/students` |

**테스트:** NFR-02(KST·월말·윤년·기기 timezone) — 02-C 유틸 단위 테스트로 여기서 완료.
**종료:** 빈 앱이 Emulator에서 기동, CI 녹색, 환경표가 PROGRESS에 기록, 공통 모듈 단위 테스트 PASS.

---

## 3. STEP 03 — 인증·권한

**진입:** 02 종료. (POL-D05 미결이어도 Emulator 가상 도메인으로 개발 가능, **운영 계정 발급만 금지**)

| # | 작업 단위 |
|---|---|
| 03-A | OWNER bootstrap 스크립트(최초 1회, `settings/systemState` 검증) |
| 03-B | 계정 API + `accountOperations` 보상 흐름(DISABLED 선생성→Auth→ACTIVE, accessLocked) |
| 03-C | 서버 권한 미들웨어: ID token → users.status ACTIVE → accessLocked/mustResetPassword → 역할(프로필 기준, claims 불신) → 5분 재인증 |
| 03-D | `firestore.rules`/`storage.rules` 명시 허용 방식 작성(PERMISSIONS §3 표), rules 테스트 매트릭스 |
| 03-E | 프런트: 로그인, 라우팅 guard, `/forbidden`·404, AppShell, 로그아웃 시 캐시·초안 정리, 교사 계정 관리 화면 |

- **API(8):** getSession, createTeacher, updateTeacher, disableTeacher, resetTeacherPassword, changeOwnPassword, updateUserRole, listTeachers
- **화면:** AUTH-01/02/03, USR-01(목록·생성·비활성·재설정), AppShell
- **테스트(15):** AUTH-01~08, SEC-01, SEC-02, SEC-04, SEC-05, SEC-06, SEC-09, SEC-10
  - AUTH-05의 "기존 downloadPath 차단"은 08에서 재검증
- **종료:** 15개 PASS, 마지막 OWNER 동시성 테스트(SEC-06) 통과, POL-D05 결정 여부 기록.

---

## 4. STEP 04 — 학생·반·교사 관리

**진입:** 03 종료.

| # | 작업 단위 | API |
|---|---|---|
| 04-A | 학생 | createStudent, updateStudent, previewStudentStatusChange, changeStudentStatus, listStudents, getStudentDetail |
| 04-B | 반·수강 | createClass, updateClass, closeClass, listClasses, createEnrollment, endEnrollment, changeEnrollment |
| 04-C | 담당 배정·일정 | assignTeacher, endTeacherAssignment, saveScheduleException, deleteScheduleException |
| 04-D | 카테고리·관리자 메모 | saveCategory, createPrivateNote, updatePrivateNote, deletePrivateNote, listPrivateNotes |

- **API(22)** — 위 표 전체
- **핵심 구현 주의:** 학생 생성 = 카운터·학생·최초 이력·수강·감사·영수증 단일 트랜잭션 / 수강 `[start, endExclusive)` overlap + 학생·반 타임라인 잠금 / 학적 변경이 기존 ACTIVE 관찰을 무효화하면 `DATA_DEPENDENCY_CONFLICT` / 대량 처리 한도 초과 시 `BATCH_LIMIT_EXCEEDED`(부분 성공 0) / 효력일은 오늘 이하
- **화면:** STD-01~05, CLS-01/02, USR-02(담당 배정 이력), SET-01(카테고리), PrivateNotePanel
- **초기 카테고리 8개** 한국어 명칭을 원장에게 확인 후 seed
- **테스트(18):** STD-01~08, CLS-01~08, SET-03, SET-04
- **종료:** 18개 PASS, 동시성 테스트(STD-07, CLS-02, CLS-05) Emulator에서 반복 실행 안정.

> 04는 API가 가장 많다(22개). 04-A·04-B를 먼저, 04-C·04-D는 병렬 진행 가능.

---

## 5. STEP 05 — 관찰 작성

**진입:** 04 종료(학생·수강 데이터가 있어야 카드가 생김).

| # | 작업 단위 |
|---|---|
| 05-A | listTeachingCards: KST 오늘, 요일+예외 기준 "수업 학생" / 해당일 ACTIVE "전체 학생", 수강별 카드 + GENERAL 영역, 안정 정렬 |
| 05-B | createObservation: 30일 경계·미래 차단·학적/수강 검증·잠금 재검증·이름/카테고리 스냅샷·영수증 |
| 05-C | 카드 UI 상태 머신: Idle→Validating→Submitting→Saved / Failed / UnknownOutcome, 카드별 잠금, requestId 고정 재시도 |
| 05-D | 메모리 초안(`uid:observedOn:studentId:enrollmentId|GENERAL`), 전환 확인, Ctrl/Cmd+Enter·IME 조합 무시 |
| 05-E | 카드 하단 "최근 관찰" — listObservations의 학생 단일 필터 최소 구현(전체 필터·커서는 06) |

- **API(2):** listTeachingCards, createObservation
- **화면:** TCH-01/02 `/observe?date=`
- **POL-D02 미결 처리:** 현재 퇴원/휴원 학생의 과거 ACTIVE 날짜 작성 → 서버 차단 경로 구현
- **테스트(15):** OBS-01~12, EVA-01, EVA-02(작성일 경계), SEC-08(본문 텍스트 렌더)
- **종료:** 15개 PASS, 응답 유실 재시도 시 관찰·감사·영수증 각 1건(OBS-08) 확인.

---

## 6. STEP 06 — 관찰 관리

**진입:** 05 종료. **POL-D01 결정이 06 종료 조건**(미결이면 수정·삭제 경로는 `POLICY_UNRESOLVED`로 구현하고 EVA-08은 BLOCKED).

| # | 작업 단위 |
|---|---|
| 06-A | listObservations 전체: 기간·학생·반(AT_OBSERVATION/CURRENT_MEMBERS)·교사·단일 카테고리·상태·정렬, 서명 커서, 교사 ACTIVE 강제 |
| 06-B | updateObservation(작성자만, 본문·카테고리만), deleteObservation(사유), restoreObservation(관리자, 당시 학적 재검증) + `observationVersions` append-only |
| 06-C | listObservationVersions, VERSION_CONFLICT UI(로컬 입력 유지·최신 재조회·자동 덮어쓰기 금지) |
| 06-D | 퇴원생 접근 차단을 목록·버전·카드 경로 전체에 적용(SEC-07) |

- **API(5):** listObservations, updateObservation, deleteObservation, restoreObservation, listObservationVersions
- **화면:** TCH-03 `/my-observations`, TCH-04 학생 이력, EVA-01~05 `/admin/observations`
- **테스트(10):** EVA-03~10, SEC-03, SEC-07 (SEC-07의 집계 부분은 07에서 재검증)
- **종료:** 10개 PASS(EVA-08은 POL-D01 결정 후 PASS 필요).

---

## 7. STEP 07 — 대시보드·설정

**진입:** 04~06 종료.

- **API(4):** getDashboard, listAuditLogs, getBackupStatus, updateOperatingPolicy
- **작업:** UI_SPEC §5 집계 정의 그대로(고유 studentId vs 수강 수, observedOn 기준, 삭제 제외), 완료율·미작성 경고·교사 순위 **만들지 않음**; 운영 정책 변경 시 `operatingPolicy`+`publicPolicy`+감사 원자 갱신, 고정 정책 우회 patch 거절
- **화면:** ADM-01 `/admin`, SET-02 감사(OWNER), SET-03 백업 요약, SET-04 운영 정책
- **테스트(7):** DASH-01~04, SET-01, SET-02, SET-05
- **종료:** fixture 기반 집계가 모든 카드에서 일치(DASH-04), 7개 PASS.

> 07과 08은 서로 의존하지 않는다. 인력이 둘이면 병렬 진행.

---

## 8. STEP 08 — 보고서

**진입:** 06 종료. STEP 02에서 확인한 **일관된 읽기(snapshot) 수단**이 없으면 설계 재검토 후 진입.
**POL-D03·D04 결정이 08 운영 활성 조건** — 미결 동안 `readyTtlHours=null` → 운영 생성 차단, 개발은 명시된 임시 fixture 정책으로 테스트.

| # | 작업 단위 |
|---|---|
| 08-A | CSV 변환 순수 모듈: BOM·CRLF·전 셀 인용·수식 방지(선행 공백/BOM/zero-width 건너뛰고 `=+-@`·탭·CR/LF면 `'` 접두)·카테고리 `; ` 결합 — 단위 테스트 먼저 |
| 08-B | 추출: 동일 snapshotAt, ACTIVE만, privateNotes 제외, manifest(observationId+version) 고정 |
| 08-C | worker: QUEUED→RUNNING→READY/FAILED, 비공개 임시 경로→검증→READY 원자 확정, 재시도 시 단일 READY |
| 08-D | 월간 ZIP: 경로 안전화+groupLabel hash, 학생별·반별·전체·`04_생성정보.json`, omittedTargets, 0건이면 NO_RECORDS |
| 08-E | 인증 다운로드 HTTP 스트리밍(요청마다 권한·만료 재검증, no-store, 감사), Storage 직접 접근 전원 deny |

- **API(4):** generateReport, generateMonthlyReports, getReport, downloadReport (+ worker, 스트리밍 엔드포인트)
- **화면:** RPT-01/02/04 `/admin/reports`, ReportJobCard. PDF 메뉴 숨김.
- **테스트(12):** RPT-01~12 (+AUTH-05 다운로드 부분 재검증)
- **종료:** 12개 PASS, Excel/LibreOffice 실제 열기 검수(RPT-05·12) 증거 기록.

---

## 9. STEP 09 — 통합 검수

**진입:** 03~08 종료.

- **전체 회귀:** TEST_PLAN 89개 전부 재실행, 결과를 증거 양식(testId/commit/environment/…/status)으로 기록
- **이 단계 1차 담당(5):** NFR-01(360/768/1024/1440·200%·키보드·스크린리더), NFR-03(1,000학생/100반/10만 관찰 스테이징 p50/p95), NFR-04(AI·외부 호출 0, P1/P2 메뉴 숨김), NFR-05(쿼리·페이지·인덱스 누락), NFR-06(배포·코드 롤백 리허설)
- **UAT:** 원장 1명 + 교사 2명, 가상 데이터 업무 시나리오(PRD §5의 6개 시나리오)
- **종료(=출시 게이트 일부):** P0 89개 100% PASS(BLOCKED/NOT_RUN은 분모에서 빼지 않음), 심각 결함 0, UAT 서명.

---

## 10. STEP 10 — 배포·운영 개시 (데이터 이전 없음)

**진입:** 09 통과 + **POL-D02~D07 전부 결정** + 운영 승인.

새로 시작하므로 기존 데이터 이전(DEVELOPMENT_RULES §6)은 하지 않는다. 순서: 운영 프로젝트 백업 설정 → 백업→격리 복원 리허설 → 운영 배포(앱·rules·indexes·functions) → OWNER bootstrap → 교사 계정 발급 → 학생·반 초기 입력(관리 화면 또는 승인된 일괄 입력) → 시범 운영 → 정식 운영.

- **테스트:** MIG-04(백업→격리 복원), MIG-06(RPO/RTO 실측·담당·보존 범위). MIG-01~03·05는 이전이 없어 **해당 없음**(§13.3)
- **종료:** 복구 리허설 성공, RPO/RTO 실측값 기록, 운영 개시 승인.

---

## 11. 테스트 ID 배정표 (89개, 1차 담당 단계)

| 단계 | 테스트 ID | 개수 |
|---|---|---|
| 02 | NFR-02 | 1 |
| 03 | AUTH-01~08, SEC-01, 02, 04, 05, 06, 09, 10 | 15 |
| 04 | STD-01~08, CLS-01~08, SET-03, SET-04 | 18 |
| 05 | OBS-01~12, EVA-01, EVA-02, SEC-08 | 15 |
| 06 | EVA-03~10, SEC-03, SEC-07 | 10 |
| 07 | DASH-01~04, SET-01, SET-02, SET-05 | 7 |
| 08 | RPT-01~12 | 12 |
| 09 | NFR-01, 03, 04, 05, 06 (+89개 전체 회귀) | 5 |
| 10 | MIG-04, MIG-06 | 2 |
| 해당 없음 | MIG-01, 02, 03, 05 (데이터 이전 없음, §13.3) | 4 |
| **합계** | | **89** |

재검증 대상: AUTH-05(08 다운로드), SEC-07(07 집계).

## 12. 단계 공통 규칙 (명세에서 발췌)
- 각 단계는 **승인된 범위만** 구현하고, 종료 시 PROGRESS §5 템플릿으로 기록 + CHANGELOG 갱신 + 커밋 SHA 기재.
- 실행한 테스트와 NOT_RUN/BLOCKED를 구분한다. 스크린샷·정적 검사를 통과 증거로 쓰지 않는다.
- 운영 데이터 삭제·초기화·무승인 이전 금지. 개발·테스트는 가상 데이터만.
- 클라이언트 직접 쓰기 전면 금지, 업무 변경은 Callable만. 정책 `null`은 허용이 아니라 차단.

## 13. Firebase 프로젝트·리전 (POL-D06 중 리전 부분)

### 13.1 리전
**제안: `asia-northeast3` (서울)** — Firestore·Cloud Functions·Cloud Storage를 모두 같은 리전에 둔다.

| 서비스 | 위치 | 비고 |
|---|---|---|
| Firestore | `asia-northeast3` | **생성 후 변경 불가.** 바꾸려면 새 DB를 만들고 데이터를 옮겨야 한다 |
| Cloud Functions | `asia-northeast3` | 코드에서 지정. Firestore와 같은 리전이어야 지연이 적다 |
| Cloud Storage(보고서 파일) | `asia-northeast3` | 서버만 읽고 쓰는 비공개 버킷 |
| Hosting | 리전 없음 | 전 세계 CDN |

선택 이유: 사용자가 모두 한국에 있어 응답이 빠르다(관찰 등록 약 1초 목표, PRD §7). 학생 데이터가 국내에 저장된다. 참고로 Storage 무료 사용량은 미국 리전에만 적용되지만, 이 앱의 보고서 파일 규모에서는 비용 차이가 매우 작다. 정확한 비용은 02에서 확인한다.

### 13.2 프로젝트 구성 (제안)
| 프로젝트 | 용도 | 시점 |
|---|---|---|
| `claire-hub-dev` | 개발·실험. 평소 개발은 로컬 Emulator로 해서 실제 프로젝트 사용은 적다 | 02 |
| `claire-hub-staging` | 실제 환경 검수(성능·다운로드·Auth 설정·UAT) | 08~09 전 |
| `claire-hub-prod` | 운영 | 10 |

- 프로젝트 ID는 전역 고유라 위 이름이 이미 쓰였으면 접미사를 붙인다. ID는 생성 후 바꿀 수 없다.
- 세 프로젝트 모두 Blaze 요금제, 예산 알림(예: 월 1만 원) 설정을 권장한다.
- 프로젝트 생성 시 Google Analytics는 필요 없다(P0 범위 아님).

### 13.3 새로 시작에 따른 명세 영향 (승인 필요)
- MIG-01·02·03·05(원본 대조·격리·재실행·전환 동기화)는 이전 원본이 없어 **해당 없음**. TEST_PLAN §8 출시 게이트는 "모든 ID PASS"이므로, 이 4개를 범위에서 빼는 결정을 CHANGELOG에 기록해야 한다.
- `legacyStudentId`·`legacyTeacherId`·`legacyCommentId` 필드와 `LEGACY_UNKNOWN` 관찰 구분은 쓰지 않는다. 스키마에는 null로 남겨 두되(나중에 다른 자료를 가져올 여지), UI 문구·보고서 처리는 구현만 하고 실제로는 나타나지 않는다.
- 학생·반 초기 데이터는 관리 화면에서 입력한다. 엑셀 일괄 입력이 필요하면 별도 요구사항으로 정한다.
