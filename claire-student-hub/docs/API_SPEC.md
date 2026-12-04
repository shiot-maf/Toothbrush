# 서버 API 명세

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 통신 계약 [설계안]
Firebase Callable Functions를 변경 API 기본 경로로 사용한다. 아래 예시는 Callable SDK가 반환하는 transport 래퍼 안의 업무 데이터다. `https://...` REST URL·실제 함수 리전은 환경 확인 후 README에 기록한다. 익명·공개 계정 생성 함수는 없다.

```ts
type Request<T> = { requestId: string; payload: T }; // requestId UUID
type Ok<T> = { success: true; data: T; requestId: string };
type Mutation = { id: string; version: number; updatedAt: string };
type Page<T> = { items: T[]; nextCursor: string | null; pageSize: number };
```
실패는 Callable 표준 오류이며 `details={businessCode,requestId,fieldErrors?,currentVersion?,retryable}`다. `fieldErrors`는 {path,message}[]이고 비밀번호 값·내부 예외·스택은 응답하지 않는다. 알려지지 않은 필드는 거절한다. 모든 ID 참조는 존재·유형을 확인하며 클라이언트가 보내는 teacherId/actorId/role/createdAt은 업무 필드로 받지 않는다. 함수가 인증 사용자와 서버 시각으로 결정한다. Version 충돌은 최신 버전 번호만 제공하고 최신 본문은 권한 있는 재조회로 가져온다.

`Date`, `Time`, 필드 길이·enum·null은 DATABASE_SCHEMA를 따른다. API 입력에서 선택값을 생략하면 create는 null/[] 기본, update는 변경하지 않음이다. update의 null은 해당 nullable 필드를 지운다. 빈 patch는 거절한다. 성공 응답의 Timestamp는 ISO UTC 문자열이다. 조회 응답도 같은 envelope를 쓴다.

## 2. 공통 검증·중복 방지
인증→활성 users 프로필→accessLocked/mustResetPassword(정해진 복구/본인 변경 예외만)→역할→입력 구조→대상·정책·버전→원자적 저장 순서다. 재시도 영수증 조회 전에도 인증·활성·현재 역할을 재검증한다. TTL이 만료되거나 폐기된 보고서는 과거 영수증이 있어도 다운로드를 허용하지 않는다.

모든 변경은 requestId 필수다. sha256(actorId+":"+requestId)로 영수증 키를 만든다. operation+정규화 payload를 hash한다. 같은 키·같은 payload는 기존 결과, 다른 payload/operation은 REQUEST_ID_CONFLICT다. 인증 비밀이 포함된 계정 작업은 서버 비밀키 HMAC을 사용하고 로그·DB에 원문을 저장하지 않는다. 일반 변경의 영수증·감사·실데이터는 한 트랜잭션이다. 외부 계정 작업과 비동기 보고서는 예약 영수증→작업 상태→완료 영수증 구조다. 재시도 중 상태는 OPERATION_IN_PROGRESS와 operationId를 반환한다. 재시도 보장 기간과 영수증 보존 기간은 POL-D03 확정 시 함께 정한다. 보존 만료 뒤 자동 재제출하지 않는다.

조회는 requestId를 추적용으로만 사용하고 requestReceipts를 생성하지 않는다. expectedVersion은 모든 기존 리소스 수정·삭제·복구에 필수다. 생성 완료 후 재시도는 정책이 바뀌어도 새 쓰기를 만들지 않고 기존 결과만 반환한다. 변경이 아직 커밋되지 않았으면 새 정책으로 검사한다.

## 3. 인증·교직원 API
로그인 자체는 Firebase Auth SDK의 이메일/비밀번호 흐름이다. 일반 ID는 normalize(loginId)=trim+lowercase 후 설정된 authDomain으로 인증 이메일을 구성한다. 도메인은 프로젝트에서 확인하며 임의 실제 도메인을 넣지 않는다. 공개 ID→UID 조회 API는 제공하지 않는다. 신규 교사 users.mustResetPassword=true, accessLocked=false로 완료하고 getSession의 lastLoginAt은 서버가 로그인 확인 시 갱신한다. 비밀번호 오류·미등록 ID는 같은 문구를 보여준다.

| 함수 | payload (필수 / 선택 `?`) | 응답 data | 권한 |
|---|---|---|---|
| getSession | {} | {user:{uid,loginId,displayName,role,status,mustResetPassword},publicPolicy,serverToday} | 인증, 비활성은 차단 |
| createTeacher | {loginId,displayName,temporaryPassword,contactEmail?:string\|null} | {teacherId,version,status:"ACTIVE"} | ADMIN/OWNER, TEACHER로만 생성 |
| updateTeacher | {teacherId,expectedVersion,patch:{displayName?,contactEmail?}} | Mutation | ADMIN은 TEACHER만, OWNER는 모든 역할 |
| disableTeacher | {teacherId,expectedVersion,reason} | Mutation | ADMIN은 TEACHER만, OWNER는 보호 규칙 적용 |
| resetTeacherPassword | {teacherId,expectedVersion,temporaryPassword,reason} | {teacherId,version,mustResetPassword:true} | 관리 대상 제한은 위와 동일 |
| changeOwnPassword | {newPassword} | {uid,mustResetPassword:false} | 활성 본인, 최근 5분 이내 재인증 |
| updateUserRole | {uid,expectedVersion,role,reason} | Mutation | OWNER만 |
| listTeachers | {status?:ACTIVE\|DISABLED,cursor?,pageSize?} | Page<UserAdminDto> | ADMIN/OWNER |

UserAdminDto는 uid/loginId/displayName/role/status/contactEmail/version이며 authEmail은 설정·복구 필요시에 OWNER 전용 상세로만 제공한다. 모든 비밀번호는 12~128자 설계안이며 Auth 설정과 함께 확인한다. 발급 ID는 P0에서 변경 불가다. 재설정 화면은 관리자에게 요청하도록 안내한다. 이메일 자동 발송·초대 메시지를 이번 명세 작성 작업에서 수행하지 않는다. 임시 비밀번호 전달은 학원 운영 채널에서 하며 비밀번호를 명세/CSV/감사에 넣지 않는다. staff는 초기 임시 암호를 본인 변경할 수 있다. 학생용 계정 정책은 이번 앱 범위가 아니다.

**Auth/Firestore 보상:** (1) 서버 전용 loginIds·accountOperations·영수증 예약, UID 선발급, users DISABLED 생성 (2) 해당 UID Auth 생성 또는 변경 (3) 프로필/teacherProfiles/감사/영수증 확정, 필요한 경우 ACTIVE 전환. 실패하면 신규 Auth 계정은 비활성 유지하고 보상 상태를 기록한다. 생성이 이미 됐는지는 operationId/UID로 확인하여 중복 계정을 만들지 않는다. disable은 Firestore DISABLED를 우선하여 다음 서버 요청을 즉시 막고 Auth 비활성·세션 철회를 수행한다. Auth 후속 실패도 장애로 기록하고 재처리한다. reset/changeOwnPassword 중에는 users.accessLocked=true로 업무 접근을 잠그고 완료 후 false로 복원한다. 계정의 ACTIVE/DISABLED 상태와 임시 잠금을 혼동하지 않는다. accessLocked 동안 getSession 및 같은 계정 작업 requestId 재시도만 허용하고 다른 업무는 OPERATION_IN_PROGRESS로 차단한다. 보상 중 실제 비활성화가 확인되면 ACTIVE로 복원하지 않는다. 비밀번호 변경으로 인한 세션 재로그인 안내를 한다. 토큰만으로 역할을 신뢰하지 않는다. 마지막 활성 OWNER·본인 비활성·관리자의 권한 상승은 금지한다. OWNER 수 변경은 settings/systemState 잠금으로 직렬화한다. 최초 OWNER는 환경 구축 중 별도 bootstrap으로만 생성한다.

## 4. 학생·반·수강 API
| 함수 | payload | 응답 data | 권한 |
|---|---|---|---|
| createStudent | {name,firstEnrolledOn,school?,grade?,gender?,enrollments?:{classId,startDate}[]} | {studentId,studentCode,version,enrollmentIds:ID[]} | ADMIN/OWNER |
| updateStudent | {studentId,expectedVersion,patch:{name?,school?,grade?,gender?}} | Mutation | ADMIN/OWNER |
| previewStudentStatusChange | {studentId,status,effectiveDate} | {affectedEnrollmentIds,blockingObservationIds,canApply} | ADMIN/OWNER, 조회 |
| changeStudentStatus | {studentId,expectedVersion,status,effectiveDate,reason} | {id,version,historyId,endedEnrollmentIds} | ADMIN/OWNER |
| createClass | {name,groupLabel,weekdays,openedOn,level?,startTime?,endTime?,displayOrder?} | Mutation | ADMIN/OWNER |
| updateClass | {classId,expectedVersion,patch:{name?,groupLabel?,weekdays?,level?,startTime?,endTime?,displayOrder?}} | Mutation | ADMIN/OWNER |
| closeClass | {classId,expectedVersion,closedOn,reason} | {id,version,endedEnrollmentIds} | ADMIN/OWNER |
| createEnrollment | {studentId,classId,startDate,endDateExclusive?:Date\|null,reason?:string} | Mutation | ADMIN/OWNER |
| endEnrollment | {enrollmentId,expectedVersion,endDateExclusive,reason} | Mutation | ADMIN/OWNER |
| changeEnrollment | {enrollmentId,expectedVersion,newClassId,effectiveDate,reason} | {oldEnrollmentId,oldVersion,newEnrollmentId,newVersion:1} | ADMIN/OWNER |
| assignTeacher | {teacherId,classId,startDate,endDateExclusive?:Date\|null} | Mutation | ADMIN/OWNER |
| endTeacherAssignment | {assignmentId,expectedVersion,endDateExclusive,reason} | Mutation | ADMIN/OWNER |
| saveScheduleException | {classId,date,expectedVersion?:number,type,startTime?:Time\|null,endTime?:Time\|null,reason} | Mutation | ADMIN/OWNER |
| deleteScheduleException | {exceptionId,expectedVersion,reason} | {id,deleted:true} | ADMIN/OWNER |
| saveCategory | {categoryId?:ID,expectedVersion?:number,name,parentId?:ID\|null,enabled,displayOrder} | Mutation | ADMIN/OWNER |

createStudent는 최초 ACTIVE 이력을 생성한다. 최초 입학일과 openedOn은 일반 수정으로 변경하지 않는다. createStudent의 초기 수강 시작은 최초 입학일 이상이다. 학생 소급 상태 변경 preview는 참고이며 실제 적용 때 영향 검사를 다시 한다. 학적 변경 시 startDate=종료일인 수강을 무효 구간으로 만들 상황은 DATA_DEPENDENCY_CONFLICT로 차단한다. same-state 변경·동일 반 이동은 거절한다. closeClass는 처리 한도 내 수강/배정·이력을 원자 변경하고 초과 시 BATCH_LIMIT_EXCEEDED로 거절한다. 예외 신규는 expectedVersion 생략, 기존은 필수이고 누락 시 ALREADY_EXISTS다. 실제 삭제하는 일정 예외는 감사에 이전 구조를 남기되 개인정보 본문은 없다.

## 5. 관찰·비공개 메모 API
| 함수 | payload | 응답 data | 권한 |
|---|---|---|---|
| createObservation | {studentId,observedOn,contextType:CLASS\|GENERAL,enrollmentId?:ID\|null,content,categoryIds:ID[]} | {observationId,version:1,createdAt,observation:ObservationDto} | 활성 교직원, 학적/기간 검증 |
| updateObservation | {observationId,expectedVersion,content,categoryIds:ID[]} | {observationId,version,updatedAt,observation:ObservationDto} | 작성자만+승인된 수정 기간 |
| deleteObservation | {observationId,expectedVersion,reason} | {observationId,version,status:"DELETED"} | 작성자 또는 관리자+승인된 기간 |
| restoreObservation | {observationId,expectedVersion,reason} | {observationId,version,status:"ACTIVE"} | ADMIN/OWNER |
| createPrivateNote | {studentId,content} | Mutation | ADMIN/OWNER |
| updatePrivateNote | {noteId,expectedVersion,content} | Mutation | ADMIN/OWNER |
| deletePrivateNote | {noteId,expectedVersion,reason} | Mutation | ADMIN/OWNER |

ObservationDto는 DATABASE_SCHEMA Observation 전체의 Timestamp JSON 변환이다. classId/teacherId/스냅샷은 서버가 조회하여 결정한다. GENERAL의 enrollmentId는 생략/null만 허용한다. 최초 평가 저장과 수정 모두 categoryIds 필수이며 미선택은 []다. reason은 trim 1~500자다. 삭제된 관찰 수정·중복 삭제·ACTIVE 복구는 INVALID_STATE이며 같은 requestId 재시도만 기존 성공을 반환한다. 복구 시 과거 학적·수강 검증을 다시 한다. 정정 API는 P0에 없다. 메모 변경 전 스냅샷은 privateNoteVersions에 보존하고 삭제 메모는 관리자 기본 목록에서 제외한다.

## 6. 조회 API와 커서
모든 조회도 Callable envelope다. pageSize 기본 30/최대 50. cursor는 서버가 서명한 opaque 토큰이다. 쿼리 필터·정렬 hash, 마지막 정렬값과 ID, scope를 포함하고 사용자/역할이 바뀌면 재검증한다. 변조/다른 필터 재사용은 INVALID_CURSOR. 일반 목록은 실시간 스냅샷을 보장하지 않으며 동일 날짜 ID 정렬로 페이지 중복을 방지한다. 기간·상태가 변경되면 첫 페이지부터 새로 조회한다. 과거 페이지를 브라우저에서 무한 누적하지 않는다.

| 함수 | payload | data/규칙 |
|---|---|---|
| listStudents | {status?:학생상태,search?:string,classId?,asOf?:Date,cursor?,pageSize?} | Page<StudentListDto>; 이름 prefix/코드 정확검색, 반 필터는 당시 수강 기준, 관리자만 전체 상태 선택; 교사 퇴원 접근은 정책 검사 |
| getStudentDetail | {studentId,asOf?:Date} | {student:StudentDto,enrollments:EnrollmentDto[],statusHistory:StatusDto[]}; 메모 별도 |
| listClasses | {status?:ACTIVE\|CLOSED,cursor?,pageSize?} | Page<ClassDto> |
| listTeachingCards | {date:Date,mode:TODAY_CLASSES\|ALL_STUDENTS,search?,cursor?,pageSize?} | Page<{studentId,enrollmentId:null\|ID,classId:null\|ID,contextType:CLASS\|GENERAL,studentCode,studentName,className:null\|string,recordCount}>; 수강별 카드·GENERAL 선택, 날짜·학적 검증 |
| listObservations | {startDate,endDate,studentId?,classId?,teacherId?,categoryId?,status?:ACTIVE\|DELETED\|ALL,classMode?:AT_OBSERVATION\|CURRENT_MEMBERS,sort?:DATE_ASC\|DATE_DESC,cursor?,pageSize?} | Page<ObservationDto>; 교사는 ACTIVE 강제, 카테고리는 한 번에 한 개, 다중 조건은 서버의 검증된 인덱스 사용 |
| listObservationVersions | {observationId,cursor?,pageSize?} | Page<ObservationVersionDto>; 교사는 본인의 열람 가능한 ACTIVE 관찰만 |
| listPrivateNotes | {studentId,cursor?,pageSize?} | Page<PrivateNoteDto>; 관리자만 |
| getDashboard | {date:Date} | {activeStudentCount,activeEnrollmentCount,activeClassCount,todayUniqueStudentCount,todayObservationCount,recent7Days:{date,count}[],recentStatusChanges:StatusDto[],asOf:string} |
| listAuditLogs | {resourceType,resourceId,cursor?,pageSize?} | Page<AuditDto>; OWNER만 |
| getBackupStatus | {} | {status,lastSuccessAt,lastVerificationAt}; ADMIN/OWNER |

조회 권한: listStudents/getStudentDetail/listClasses/listTeachingCards/listObservations는 활성 교직원(대상 정책 검사), getDashboard는 ADMIN/OWNER다. listObservationVersions/listPrivateNotes/listAuditLogs/getBackupStatus는 표의 제한을 따른다. 다른 교사 users 문서를 조회하여 표시명을 모으지 않는다.

StudentDto/ClassDto/EnrollmentDto/StatusDto/PrivateNoteDto는 해당 DB 문서의 직렬화이며 users 데이터나 내부 잠금·legacy 원문을 포함하지 않는다. StudentListDto는 studentId/studentCode/name/status/version/classes:{classId,name}[]다. 공개 teacherProfiles는 교직원 표시명용이다. 조회 결과 내 본문 검색은 UI에서 현재 로드된 결과만 검색하며 전 기간 검색으로 표시하지 않는다. 학생 이름 prefix는 부분 문자열 검색이 아님을 UI에 표시한다. 퇴원생 접근 미결 시 관찰/집계/카드/이력 모두 서버가 차단 대상 유출을 막는다.

반 AT_OBSERVATION은 저장된 classId 기준, CURRENT_MEMBERS는 한국 오늘 현재 선택 반 수강 studentId 집합의 기간 내 전체 관찰 기준이다. CURRENT_MEMBERS 모드는 화면에 명확히 표시한다. 기본은 AT_OBSERVATION이다. GENERAL/LEGACY_UNKNOWN은 해당 반의 AT_OBSERVATION 조회에 포함되지 않는다.

## 7. 보고서·설정 API
| 함수 | payload | 응답 data | 권한 |
|---|---|---|---|
| generateReport | {scope:STUDENT\|CLASS\|TEACHER\|ALL,targetId?:ID\|null,startDate,endDate,format:CSV,sort:DATE_ASC\|DATE_DESC,includeCategory,includeCreatedAt,classMode?:AT_OBSERVATION\|CURRENT_MEMBERS} | {reportId,status:"QUEUED"} | ADMIN/OWNER |
| generateMonthlyReports | {month:"YYYY-MM",studentIds?:ID[],classIds?:ID[],sort,includeCategory,includeCreatedAt} | {reportId,status:"QUEUED"} | ADMIN/OWNER |
| getReport | {reportId} | ReportDto(저장 경로·내부 manifest 제외) | ADMIN/OWNER |
| downloadReport | {reportId} | {downloadPath:string,expiresAt:string,byteSize,sha256} | ADMIN/OWNER, 요청마다 재검증 |
| updateOperatingPolicy | {expectedVersion,patch,reason} | {version,policyVersion,updatedAt} | OWNER |

scope=ALL은 targetId null, 나머지는 필수이며 정확한 대상 유형을 확인한다. classMode는 CLASS에만, 기본 AT_OBSERVATION이다. 월간 필터 생략은 전체 범위, []는 잘못된 입력이다. 월간 필터 studentIds/classIds를 함께 쓰면 두 조건의 교집합(반은 당시 기록 기준), 학생별 파일은 필터된 원천 기록을 모든 교사 기준으로 통합한다. 기본 무필터는 모든 반·교사를 포함한다. 월의 일수·윤년을 검증한다. PDF는 FEATURE_DISABLED다.

모든 보고서 생성은 비동기 계약이며 대기·진행·완료·실패를 표시한다. 동일 요청 재시도는 동일 reportId다. FAILED 재실행은 명시적으로 새 requestId로 요청한다. 생성 worker 재시도는 동일 임시 객체/manifest를 사용하고 READY를 중복 발행하지 않는다. 작업 도중 생성자 비활성/권한 상실 시 실패 처리한다.

다운로드는 앱의 인증된 서버 스트리밍 경로로 제공한다. downloadPath는 공개 URL·Storage 장기 토큰이 아니며 실제 GET에서 Firebase ID token을 검증한다. 서버의 권한 재검증 후 파일 바이트를 전달하고 no-store, attachment 파일명을 적용한다. 만료·비활성·권한 하락은 REPORT_EXPIRED/권한 오류다. 직접 Storage 읽기는 전원 deny한다. 스트리밍 엔드포인트 주소는 배포 환경에서 설정한다. downloadPath 수명은 보고서 만료와 같고 POL-D04 미결이면 운영 생성이 차단된다.

설정 patch는 허용된 키와 타입만 받으며 고정 불변식 변경은 거절한다. 운영 정책의 미결값 해소·feature flag 변경은 CHANGELOG에 결정 근거가 필요하다. 요청/완료 감사는 원문을 담지 않는다.

## 8. 오류 매핑
| 업무 코드 | Callable 코드 | 사용자 안내/대응 |
|---|---|---|
| AUTH_REQUIRED | unauthenticated | 다시 로그인 |
| ACCOUNT_DISABLED / PERMISSION_DENIED | permission-denied | 이용 권한 없음, 원문·대상정보 비노출 |
| PASSWORD_CHANGE_REQUIRED | failed-precondition | 비밀번호 변경 화면 |
| INVALID_INPUT / FUTURE_DATE / DATE_OUT_OF_RANGE | invalid-argument | 해당 필드·허용 범위 표시, 초안 유지 |
| STUDENT_NOT_FOUND / RESOURCE_NOT_FOUND | not-found | 대상 없음, 목록 새로고침 |
| INVALID_ENROLLMENT / INVALID_STATE / DATA_DEPENDENCY_CONFLICT | failed-precondition | 수강·상태 또는 영향 목록 확인 |
| DUPLICATE_ENROLLMENT / ALREADY_EXISTS | already-exists | 이미 존재하는 구간/ID 안내 |
| REQUEST_ID_CONFLICT / VERSION_CONFLICT | aborted | 새 요청 확인/최신 버전 재조회, 덮어쓰기 금지 |
| POLICY_UNRESOLVED / FEATURE_DISABLED | failed-precondition | 미확정 정책/제공 전 기능 안내 |
| INVALID_CURSOR | invalid-argument | 필터 유지, 첫 페이지 재조회 |
| NO_RECORDS | not-found | 결과 없음, 빈 파일 생성 금지 |
| REPORT_NOT_READY / OPERATION_IN_PROGRESS | failed-precondition | 진행 상태 확인 |
| REPORT_EXPIRED | failed-precondition | 새 보고서 생성 |
| BATCH_LIMIT_EXCEEDED | resource-exhausted | 작업 범위 축소 또는 운영 절차 검토 |
| INTERNAL_ERROR | internal | 재시도 가능 여부 안내, requestId로 확인 |

NETWORK_ERROR는 전송 실패에 대한 클라이언트 업무 코드다. 서버가 저장했을 수 있으므로 요청 payload와 requestId를 유지한다. 응답 후 최신 목록 조회 실패는 저장 실패와 구별하여 중복 입력하지 않게 한다. rate limit/재시도 간격은 STEP 02 부하·비용 확인 후 고정한다. 무제한 자동 재시도는 금지한다.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [PERMISSIONS](PERMISSIONS.md) · [UI_SPEC](UI_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
