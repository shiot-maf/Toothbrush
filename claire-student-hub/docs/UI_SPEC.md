# 화면 및 동작 명세

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 공통 라우팅·접근 [설계안]
URL은 프런트 라우팅 계약이다. 인증/권한 guard는 UX이고 서버 검증을 대체하지 않는다. 최초 로그인은 getSession 완료 후 이동한다. TEACHER 기본 /observe, ADMIN/OWNER 기본 /admin. mustResetPassword면 /change-password로만 이동한다. 미인증은 /login, 권한 없는 경로는 /forbidden, 잘못된 URL은 404다. 뒤로 가기·직접 URL·새로고침도 같은 권한 검사다.

| 화면 ID | 경로 | 역할/내용 | 주요 API |
|---|---|---|---|
| AUTH-01 | /login | 교직원 ID·비밀번호·비밀번호 보기, 관리자 재설정 안내 | Firebase Auth, getSession |
| AUTH-02 | /reset-password | 관리자에게 재설정 요청 안내, 자가 이메일 발송 없음 | 없음 |
| AUTH-03 | /change-password | 재인증 및 본인 새 비밀번호 입력 | changeOwnPassword |
| TCH-01/02 | /observe?date=YYYY-MM-DD | 오늘/과거, 수업 학생/전체 학생, 관찰 카드 | listTeachingCards,createObservation |
| TCH-03 | /my-observations | 본인 기록, 기본 이번 달 | listObservations(teacherId=본인) |
| TCH-04 | /students/:studentId/history | 일반 관찰 공유 이력 | getStudentDetail,listObservations |
| ADM-01 | /admin | 집계·변동, 관찰 작성 링크 | getDashboard |
| STD-01/02 | /admin/students, /admin/students/new | 학생 목록/등록 | listStudents,createStudent |
| STD-03 | /admin/students/:studentId | 정보/관찰/수강/학적/보고서 탭, 비공개 메모 별도 영역 | getStudentDetail,listPrivateNotes |
| STD-04/05 | /admin/students/:studentId/enrollments, /status | 수강 이동·종료/학적 변경 | 수강 API,previewStudentStatusChange |
| CLS-01/02 | /admin/classes, /admin/classes/:classId/schedule | 반/요일/시간·예외 관리 | listClasses,반/일정 API |
| USR-01/02 | /admin/teachers, /admin/teachers/:teacherId | 교사 계정/담당 배정 이력 | listTeachers,계정/배정 API |
| EVA-01~05 | /admin/observations | 오늘/학생/반/교사 필터, 관리자 작성, 삭제·복구 | listObservations,관찰 API |
| RPT-01/02/04 | /admin/reports | 학생/반/교사/전체 CSV·월간 ZIP | 보고서 API |
| RPT-03 | 예약, 메뉴 없음 | PDF P1 | P0 호출 없음 |
| SET-01 | /admin/settings/categories | 카테고리 명칭·순서·활성 | saveCategory |
| SET-02 | /admin/settings/audit | OWNER만 감사 조회 | listAuditLogs |
| SET-03 | /admin/settings/backup | 관리자 상태 요약, 실제 복구 작업은 운영 절차 | getBackupStatus |
| SET-04 | /admin/settings/policy | OWNER 운영 설정·미결 표시 | updateOperatingPolicy |
| AI-01/02 | 예약, 메뉴 없음 | P2 성장·상담 | P0 호출 없음 |

## 2. 관찰 작성 카드
기본 날짜는 서버 KST 오늘이다. 날짜 변경 시 허용 범위·학적·당시 수강을 서버 조회한다. 수업 학생은 실제 요일·예외 기준, 전체 학생은 해당일 ACTIVE 학생·수강 기준이다. 학생명/반 검색은 현재 로드 카드 내 검색이며 전체 검색으로 표시하지 않는다. 반 헤더 순서는 displayOrder→반 이름→ID, 학생은 가나다순→studentCode→enrollmentId로 안정 정렬한다. GENERAL은 별도 선택 영역으로 중복 카드 상태와 구별한다. 학생 이름만 key로 쓰지 않는다.

초안 key=`uid:observedOn:studentId:(enrollmentId 또는 GENERAL)`. P0 초안은 메모리에만 저장하며 영속 localStorage/IndexedDB는 사용하지 않는다. 같은 학생의 다른 반 카드, 다른 날짜 카드, 다른 교사 초안을 합치지 않는다. 날짜·검색·메뉴 전환 때 초안이 있으면 보관한 채 전환할지/계속 작성할지 확인한다. 로그아웃/탭 종료/새로고침은 유실 가능성을 알린다. 선택적으로 버리기 확정 전 초기화하지 않는다. 새로고침 복구는 P1이다.

학생 코드·이름·반·선택 관찰일·기록 건수를 표시한다. textarea, 글자 수, 선택 카테고리, GENERAL/CLASS 표시, 등록 버튼, 최근 일반 관찰 목록을 제공한다. 기록 없음은 중립 문구 “아직 관찰 기록이 없습니다”이고 경고·감점·미완료 색을 쓰지 않는다. 이전 교사 이름은 teacherNameSnapshot으로 표시한다.

### 제출 상태 전이
| 상태 | UI·데이터 동작 |
|---|---|
| Idle/Draft | Enter는 줄바꿈, Ctrl/Cmd+Enter는 등록, IME isComposing 또는 조합 중 keydown은 무시 |
| Validating | 공백·길이·날짜·카테고리 검증, 첫 오류 필드로 포커스 |
| Submitting | 해당 카드만 잠금, 제출 payload/requestId를 고정, 다른 카드 입력 가능 |
| Saved | 성공된 observationId 기록 표시, 제출된 카드 초안만 초기화, 완료 알림을 보조기기에 전달 |
| Failed/Offline | 본문·카테고리·requestId 유지, 오류 안내, 동일 요청 재시도 |
| UnknownOutcome | 전송 후 응답 유실, 같은 requestId로 확인/재시도, 새 ID로 자동 제출 금지 |

실패 후 내용을 변경하려면 “이전 요청 결과 확인”을 먼저 완료한다. 서버 저장 결과가 확정되어야 새 payload+requestId로 재제출한다. 등록 성공 후 목록만 실패했다면 “저장은 완료되었으나 목록을 불러오지 못했습니다”로 표시하고 재등록 버튼을 만들지 않는다. 다른 카드의 활성 입력·스크롤·초안을 보존한다. 중복 클릭/키 반복은 하나의 제출 promise를 공유한다.

## 3. 학생·반·교사 관리
학생 목록 기본 ACTIVE. 상태 전환, 이름 prefix/학생코드 정확검색, 반 필터를 제공하고 검색 방식 표시를 한다. 동명이인은 학생코드·반을 함께 보여주고 생성은 경고 후 허용한다. 등록 필수는 이름/최초 입학일이며 반은 0개 이상이다. 선택 학교·학년·성별은 미입력 null. 중복 반 선택은 클라이언트와 서버에서 차단한다.

상세는 고유 studentId로 연다. 반 이동/학적 변경은 효력일·종료되는 수강·유지되는 반·이유를 미리 보여준다. preview 결과는 참고이며 적용 시 재검증한다. 기존 관찰 무효화·동시 수정 충돌·대량 처리 한도는 자동 수정하지 않고 처리 불가 이유를 표시한다. 원본 이력·학생 코드를 변경하는 UI를 제공하지 않는다.

교사 생성은 TEACHER 고정, ADMIN 역할 드롭다운 없음. OWNER 역할 변경은 이유와 최근 재인증을 요구한다. 마지막 OWNER 또는 본인 비활성화는 화면에서도 막되 서버가 다시 검증한다. 임시 비밀번호는 저장 완료 후 다시 조회할 수 없으며 브라우저 로그·URL에 포함하지 않는다. 담당 반 배정이 교사 전체 학생 접근을 제한하지 않는다는 도움말을 제공한다.

## 4. 평가 조회·수정·삭제
기본 이번 달, 날짜 양끝 포함. 기간·학생·반·교사·단일 카테고리·상태·정렬을 지원한다. 교사 상태는 ACTIVE 고정, 관리자는 ACTIVE/DELETED/ALL. 학생/교사/반 이름은 해당 필터의 고유 ID로 전달한다. 페이지 기본 30/최대 50, 다음 커서로 이동한다. 본문 키워드는 “현재 불러온 기록 내 검색”으로 표시한다. 전체 텍스트 검색인 것처럼 표시하지 않는다.

반 필터는 “기록 당시 반”(기본)/“현재 반 학생의 모든 기록”을 명시한다. 후자는 반 이동 학생·GENERAL 포함 가능성을 안내한다. GENERAL은 “반 공통”, LEGACY_UNKNOWN은 “이전 기록·반 미확인”으로 표시한다.

수정 버튼은 작성자에게만, 삭제는 작성자 또는 관리자, 복구는 관리자 DELETED에만 보여준다. 정책 미결 기능은 비활성 사유를 표시한다. 수정창에서 본문·카테고리만 변경한다. 삭제/복구는 이유 필수·대상/날짜/교사 확인 후 실행한다. VERSION_CONFLICT는 로컬 입력을 유지하고 최신 버전 다시 불러오기/복사 후 취소 선택을 제공한다. 자동 덮어쓰기 금지다. 삭제 결과는 일반 목록·건수에서 제외한다. 관리자 이력은 이전 버전·처리자·시각을 보여준다. 교사는 본인에게 허용된 ACTIVE 관찰 버전만 조회한다.

## 5. 대시보드 집계 정의
| 표시 | 계산 기준 |
|---|---|
| 재원생 | 선택일 상태 ACTIVE인 고유 studentId 수 |
| 활성 반 | openedOn<=선택일 그리고 closedOn=null 또는 선택일<closedOn |
| 활성 수강 | 선택일 [startDate,endDateExclusive)에 포함되는 enrollment 수 |
| 오늘 수업 학생 | 선택일 일정이 존재하고 유효 수강·학적 ACTIVE인 고유 studentId 수 |
| 오늘 관찰/최근 7일 | observedOn 기준 ACTIVE 관찰 수, createdAt 기준 아님 |
| 신규 입학 | firstEnrolledOn 기준, 재입학을 신규로 합치지 않음 |
| 재입학/휴원/퇴원 변동 | 해당 statusHistory 이벤트, studentId로 구별 |

복수 반 학생은 학생 수 1, 수강 수 N이다. 교사별 기록 건수 순위·의무 작성률·미작성 경고는 없다. getDashboard는 동일 asOf 기준을 응답하고 갱신 시간을 표시한다. 기록 0은 정상 빈 상태다.

## 6. 보고서 화면·파일 계약
대상 STUDENT/CLASS/TEACHER/ALL/MONTHLY, 대상 ID, 시작/종료일 또는 월, 정렬, 카테고리/등록시각 포함을 선택한다. 기본 모든 교사·모든 반 통합이고 월간 무필터가 전체다. 날짜 역전·대상 누락·빈 배열 필터는 제출 전에 차단한다. CSV/ZIP만 표시하고 P0 PDF 메뉴/다운로드 버튼은 숨긴다. 예시 파일명은 가상 코드로 미리 보여준다.

QUEUED/RUNNING에서 진행 상태, READY에서 인증 다운로드, FAILED에서 원문을 노출하지 않는 업무 코드와 새 생성, EXPIRED에서 재생성을 제공한다. NO_RECORDS면 파일 대신 빈 결과 안내다. 다운로드 실패를 보고서 생성 실패와 구별한다. 생성 도중 로그아웃/권한 하락은 재검증 후 차단한다.

CSV 열 순서: observationId, observedOn, studentId, studentCode, studentName, contextType, classId, className, teacherId, teacherName, content, [categories], [createdAt]. 헤더는 한국어(기록 ID/관찰일/학생 ID/학생코드/학생명/기록 구분/반 ID/당시 반/교사 ID/교사명/내용/카테고리/등록시각). GENERAL/LEGACY_UNKNOWN의 반 ID는 빈 값, 반명 표시는 “반 공통”/“반 미확인”. 학생/교사명·반명은 관찰 스냅샷, 학생코드는 불변 참조값이다. 등록시각은 ISO UTC, 관찰일은 YYYY-MM-DD다.

월간 ZIP 구조:
```text
01_학생별_통합보고서/STD-000001_2026-12.csv
02_반별_보고서/<safeGroup>_<shortGroupHash>/<classId>_2026-12.csv
03_전체_관찰기록.csv
04_생성정보.json
```
위 트리는 파일 경로 계약 예시이며 실제 학생 자료가 아니다. studentId별 파일 하나, 반별은 당시 classId 기준이다. GENERAL/LEGACY_UNKNOWN은 학생별·전체에 포함하고 반별에는 포함하지 않는다. 기록 없는 대상은 CSV를 만들지 않고 생성정보의 omittedTargets에 적는다. 전체 결과 0건이면 ZIP을 만들지 않는다.

생성정보: schemaVersion,reportId,policyVersion,generatedAt,snapshotAt,startDate,endDate,createdBy,filters,sort,includeCategory,includeCreatedAt,totalObservationCount,studentFileCount,classFileCount,perFile[{path,rowCount,sha256}],omittedTargets,scopeNotes. 학생별/반별에서 동일 관찰이 반복되므로 파일 행수 합계를 고유 관찰수로 사용하지 않는다. content 등 원문을 생성정보에 다시 넣지 않는다.

## 7. 공통 상태·접근성
Loading/Empty/Success/Error/Offline/Forbidden/Submitting/Unsaved/Confirmation을 공통 컴포넌트로 제공한다. 입력에는 label, 오류에는 연결된 설명, 모달에는 초기 포커스·탭 제한·닫힌 뒤 포커스 복귀를 적용한다. 삭제는 색만으로 구별하지 않는다. 토스트는 보조 수단이고 오류 원인·초안 보존 상태는 화면에도 남긴다. 날짜 표시 YYYY.MM.DD/24시간, 내부 전송 형식과 구분한다. 접근성·모바일 실제 검수는 TEST_PLAN에서 수행한다.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [PERMISSIONS](PERMISSIONS.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
