# 데이터베이스 명세

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 공통 타입·문서 규칙 [설계안]
Firestore 문서 ID와 업무 ID를 동일하게 둔다. users의 ID는 Auth UID, 나머지 일반 ID는 추측 불가능한 생성 ID다. Date=유효한 YYYY-MM-DD(KST 달력), Time=HH:mm, Timestamp=서버 시각, ID=비어 있지 않은 문자열(서버 생성), Version=1 이상 정수. 모든 아래 필드는 필수 저장이며 `T|null`은 null 허용이다. 배열은 []가 기본, 임의 필드 허용 금지다. `Base`는 createdAt:Timestamp, updatedAt:Timestamp, version:Version이다. 데이터 타입은 실제 Firestore Timestamp이고 API JSON에서는 ISO UTC 문자열로 직렬화한다. 이름·내용 문자열의 길이는 서버와 프런트에서 동일하게 계산한다.

## 2. P0 컬렉션과 정확한 필드
| 경로/키 | 필드:타입 | 제약 |
|---|---|---|
| users/{uid} | uid:ID, loginId:string, displayName:string, authEmail:string, contactEmail:string\|null, role:OWNER\|ADMIN\|TEACHER, status:ACTIVE\|DISABLED, mustResetPassword:boolean, accessLocked:boolean, lastLoginAt:Timestamp\|null, legacyTeacherId:string\|null, Base | loginId 3~32자 lowercase a-z/0-9/._-, 표시명 1~50자, contactEmail은 재설정 자동 전송에 사용하지 않음 |
| loginIds/{normalizedLoginId} | uid:ID, createdAt:Timestamp | 서버 전용 유일성 예약, 비밀번호 저장 금지 |
| teacherProfiles/{uid} | teacherId:ID, displayName:string, status:ACTIVE\|DISABLED, updatedAt:Timestamp | 전체 활성 교직원에게 공개할 최소 프로필, Auth 이메일·역할 없음 |
| students/{studentId} | studentId:ID, studentCode:string, name:string, nameSortKey:string, status:ACTIVE\|PAUSED\|WITHDRAWN, firstEnrolledOn:Date, school:string\|null, grade:string\|null, gender:FEMALE\|MALE\|OTHER\|UNSPECIFIED\|null, createdBy:ID, legacyStudentId:string\|null, Base | 이름 1~50자, 코드 STD-000001 순번·불변, nameSortKey=NFC(trim(name)), 학교 100자/학년 30자 이하 |
| classes/{classId} | classId:ID, name:string, level:string\|null, groupLabel:string, weekdays:integer[], startTime:Time\|null, endTime:Time\|null, status:ACTIVE\|CLOSED, displayOrder:integer, openedOn:Date, closedOn:Date\|null, Base | 이름 1~100, 그룹 1~50, 요일 중복 없는 1~7; 시간 둘 다 null 또는 start<end |
| enrollments/{enrollmentId} | enrollmentId:ID, studentId:ID, classId:ID, startDate:Date, endDateExclusive:Date\|null, reason:string\|null, createdBy:ID, endedBy:ID\|null, Base | 종료>시작; 같은 날 시작을 취소하는 경우 무효 수강 제거가 아니라 별도 정정 승인 필요 |
| teacherAssignments/{assignmentId} | assignmentId:ID, teacherId:ID, classId:ID, startDate:Date, endDateExclusive:Date\|null, createdBy:ID, Base | 동일 교사·반 기간 겹침 차단 |
| studentStatusHistory/{historyId} | historyId:ID, studentId:ID, previousStatus:학생상태\|null, status:학생상태, effectiveDate:Date, reason:string, actorId:ID, createdAt:Timestamp | 최초 입학 이벤트 previousStatus=null, status=ACTIVE; 날짜별 한 이벤트 |
| scheduleExceptions/{classId_YYYY-MM-DD} | exceptionId:string, classId:ID, date:Date, type:CANCEL\|MAKEUP\|SPECIAL\|TIME_CHANGE, startTime:Time\|null, endTime:Time\|null, reason:string, Base | CANCEL은 시간 null, 나머지는 시간 필수 |
| evaluationCategories/{categoryId} | categoryId:ID, name:string, parentId:ID\|null, enabled:boolean, displayOrder:integer, Base | 순환 참조 금지, 새 기록은 enabled만, 초기 8개 코드는 OPERATING_POLICY |
| privateNotes/{noteId} | noteId:ID, studentId:ID, content:string, createdBy:ID, updatedBy:ID, status:ACTIVE\|DELETED, deletedAt:Timestamp\|null, deletedBy:ID\|null, Base | 관리자만, 일반 관찰·CSV·AI 근거에 자동 혼합 금지 |
| observationVersions/{observationId_version} | observationId:ID, version:Version, previousSnapshot:Observation, changedBy:ID, changedAt:Timestamp, action:UPDATE\|DELETE\|RESTORE, requestId:string | version은 변경 직전 버전, append-only |
| privateNoteVersions/{noteId_version} | noteId:ID, version:Version, previousSnapshot:PrivateNote, changedBy:ID, changedAt:Timestamp, requestId:string | 관리자 메모 변경 전 이력, 서버 전용 |
| auditLogs/{auditId} | auditId:ID, actorId:ID, action:string, resourceType:string, resourceId:ID, requestId:string, oldVersion:integer\|null, newVersion:integer\|null, changedFields:string[], reason:string\|null, createdAt:Timestamp | 본문·비밀번호·토큰 저장 금지, append-only |
| reports/{reportId} | 아래 Report 참조 | 관리자 조회, 서버 쓰기 |
| settings/operatingPolicy | OPERATING_POLICY의 JSON + updatedAt:Timestamp, updatedBy:ID | OWNER 조회/서버 쓰기 |
| settings/publicPolicy | schemaVersion:integer, policyVersion:string, timezone:string, locale:string, observation:공개작성설정, categoriesEnabled:boolean, featureFlags:map<string,boolean>, hasUnresolvedPolicies:boolean, updatedAt:Timestamp | 서버가 운영 설정에서 투영, 개인정보·비용·내부 정책 미포함 |
| requestReceipts/{sha256(actorId+":"+requestId)} | actorId:ID, requestId:string, operation:string, payloadHash:string, state:RESERVED\|COMMITTED\|COMPENSATION_REQUIRED, result:map\|null, resourceId:ID\|null, createdAt:Timestamp, updatedAt:Timestamp | requestId는 UUID, 동작명 포함 hash, 평문 인증 비밀 포함 금지 |
| counters/students | counterName:"students", currentValue:integer, updatedAt:Timestamp | 코드 발급 트랜잭션, 1부터 시작, 6자리는 최소 패딩으로 초과 시 확장 |
| resourceLocks/{kind_hash} | kind:ENROLLMENT\|ASSIGNMENT\|STUDENT_TIMELINE\|CLASS_TIMELINE, resourceKey:string, revision:integer, updatedAt:Timestamp | 서버 전용, 동시성 직렬화 |
| accountOperations/{operationId} | operationId:ID, targetUid:ID, loginId:string, action:CREATE\|DISABLE\|RESET_PASSWORD\|CHANGE_PASSWORD, state:RESERVED\|AUTH_APPLIED\|COMPLETED\|COMPENSATION_REQUIRED, requestId:string, actorId:ID, errorCode:string\|null, createdAt:Timestamp, updatedAt:Timestamp | 외부 Auth/DB 비원자성 추적, 비밀번호 저장 금지 |
| settings/systemState | activeOwnerCount:integer, version:Version, updatedAt:Timestamp | OWNER 1인 이상 보호용 잠금·집계, 초기 bootstrap 때 검증 |
| settings/backupStatus | lastSuccessAt:Timestamp\|null, lastVerificationAt:Timestamp\|null, status:UNKNOWN\|OK\|FAILED, backupRef:string\|null, updatedAt:Timestamp | OWNER만 원본 조회, ADMIN은 API의 축약 상태 |

공개작성설정의 필드는 teacherBackdateDays:integer,includeToday:boolean,maxContentLength:integer,categoryRequired:boolean,allowMultipleCategories:boolean,canEditOwn:boolean,canDeleteOwn:boolean이다. canEditOwn/canDeleteOwn은 정책 승인 여부를 포함한 UI 가능 여부이며 서버 권한 검증을 대체하지 않는다. featureFlags의 허용 키는 pdfReports/persistentDrafts/followUps/aiAnalysis/externalLearningIntegration 다섯 개다. 운영 정책의 전체 값은 공개 문서에 복사하지 않는다.

## 3. Observation 타입
| 필드 | 타입/의미 |
|---|---|
| observationId/studentId/teacherId | ID, 생성 후 불변 |
| contextType | CLASS / GENERAL / LEGACY_UNKNOWN |
| enrollmentId/classId | ID\|null, CLASS일 때 둘 다 필수, 나머지 null |
| studentNameSnapshot/teacherNameSnapshot | string, 생성 당시 참조 표시명 |
| classNameSnapshot | string\|null, CLASS만 이름 |
| observedOn | Date, 일반 API 수정 불가 |
| content | trim 후 1~5,000자 |
| categoryIds | ID[], 중복 없음 |
| categorySnapshots | {categoryId:ID,name:string}[], categoryIds와 1:1 |
| followUpRequired | boolean, P0 false 고정·P1 기능 플래그 후 사용 |
| status/version | ACTIVE\|DELETED / Version |
| createdAt/updatedAt | Timestamp |
| deletedAt/deletedBy/deletionReason | Timestamp\|null / ID\|null / string\|null, ACTIVE이면 모두 null |
| legacyCommentId | string\|null, 이전 전용 원본 참조 |

observationVersions.previousSnapshot은 이 타입 전체다. 새 기록 version=1, 변경 때 이전 버전을 저장하고 +1한다. 복구도 버전 증가, 삭제 전 내용/맥락/스냅샷을 유지한다. 비활성 카테고리의 기존 스냅샷은 수정 시 유지하며 신규 선택에만 현재 이름을 사용한다.

## 4. Report 타입과 상태
reportId:ID, scope:STUDENT|CLASS|TEACHER|ALL|MONTHLY, targetId:ID|null, startDate:Date, endDate:Date, format:CSV|ZIP, classMode:AT_OBSERVATION|CURRENT_MEMBERS|null, sort:DATE_ASC|DATE_DESC, includeCategory:boolean, includeCreatedAt:boolean, status:QUEUED|RUNNING|READY|FAILED|EXPIRED, progress:{processed:integer,total:integer|null}, storagePath:string|null, createdBy:ID, requestId:string, createdAt:Timestamp, updatedAt:Timestamp, snapshotAt:Timestamp|null, expiresAt:Timestamp|null, rowCount:integer|null, byteSize:integer|null, sha256:string|null, schemaVersion:integer, errorCode:string|null, policyVersion:string, sourceManifestPath:string|null.

상태 전이는 QUEUED→RUNNING→READY 또는 FAILED, READY→EXPIRED다. READY일 때만 저장 경로·행수·해시·만료시각 필수다. sourceManifest에는 채택한 observationId+version과 스냅샷 기준만 담아 비공개로 보관한다. 출처의 원문은 감사 로그에 쓰지 않는다.

## 5. 트랜잭션·잠금 불변식
1. 학생 생성: 카운터·학생·최초 상태 이력·수강·감사·요청 영수증을 함께 커밋한다. 학생 코드 재사용 금지.
2. 수강 변경: 학생 타임라인 잠금과 반 타임라인 잠금 문서를 읽고 revision을 증가시킨다. 기존 구간과 overlap=(a.start<b.end && b.start<a.end), null 종료는 무한대로 계산한다. 동일 학생의 학적 변경도 같은 학생 잠금을 사용하고, 반 종료는 같은 반 잠금을 사용하여 신규 수강과 충돌시킨다. 잠금 읽기→관련 조회→쓰기 순서를 지킨다.
3. CLASS/GENERAL 관찰 생성도 학생 및 관련 반 잠금을 읽어 상태 변경/반 종료와 경합 시 재검증한다. 생성은 잠금을 불필요하게 증가시키지 않는다.
4. 학적 변경: 과거 타임라인 정합성·ACTIVE 관찰 영향 검사를 트랜잭션에서 수행한다. 복구할 DELETED 관찰도 복구 시 당시 유효성을 다시 검사한다.
5. 수정·삭제·복구: 관찰·기대 버전·권한·정책→이전 스냅샷+새 상태+감사+영수증을 원자 저장한다. 모든 idempotency hash는 operation과 canonical payload(객체 키 정렬, 배열 순서 보존, 문자열 NFC)를 포함한다.
6. Auth 계정 작업은 Firestore와 단일 트랜잭션이 아니다. accountOperations로 예약/보상한다. 신규 생성 완료 전과 실제 비활성화는 users.status=DISABLED이고, 암호 재설정/변경의 일시 잠금은 accessLocked=true로 구분한다. 최종 비활성 계정을 보상 과정에서 자동 재활성화하지 않는다. API_SPEC의 계정 보상 절차를 따른다.

## 6. 조회/인덱스 계약
인덱스는 아래 논리 조합을 STEP 02에서 firestore.indexes.json으로 작성하여 Emulator/스테이징에서 확인한다. __name__은 마지막 타이브레이커로 같은 방향을 사용한다. 일반 관찰은 관찰일 DESC+ID DESC, 기간은 observedOn 양끝 포함이다.
| ID | 컬렉션/필터 | 정렬·인덱스 |
|---|---|---|
| Q-OBS-ALL | observations status=ACTIVE, observedOn 범위 | status ASC, observedOn DESC, __name__ DESC |
| Q-OBS-STUDENT | +studentId= | studentId ASC,status ASC,observedOn DESC,__name__ DESC |
| Q-OBS-CLASS | +classId= | classId ASC,status ASC,observedOn DESC,__name__ DESC |
| Q-OBS-TEACHER | +teacherId= | teacherId ASC,status ASC,observedOn DESC,__name__ DESC |
| Q-OBS-CATEGORY | categoryIds array-contains, status,날짜 | categoryIds ARRAY,status ASC,observedOn DESC,__name__ DESC |
| Q-OBS-ADMIN | 삭제 포함 또는 DELETED, 날짜 | 상태 필터 없음: observedOn DESC,__name__ DESC; DELETED는 Q-OBS-ALL 동형 |
| Q-ENR-STUDENT | studentId, startDate<=D | studentId ASC,startDate DESC,__name__ DESC; 종료 필터는 서버에서 검증 |
| Q-ENR-CLASS | classId, startDate<=D | classId ASC,startDate DESC,__name__ DESC |
| Q-STD | status=, nameSortKey prefix 선택 | status ASC,nameSortKey ASC,__name__ ASC |
| Q-STATUS | studentStatusHistory studentId,effectiveDate<=D | studentId ASC,effectiveDate DESC,__name__ DESC |
| Q-ASSIGN | teacherAssignments teacherId 또는 classId,startDate<=D | 해당 ID ASC,startDate DESC,__name__ DESC |
| Q-EXCEPTION | scheduleExceptions classId,date 범위 | classId ASC,date ASC,__name__ ASC |
| Q-VERSION | observationVersions observationId= | observationId ASC,version DESC |
| Q-AUDIT | auditLogs resourceType=,resourceId= | resourceType ASC,resourceId ASC,createdAt DESC,__name__ DESC |
| Q-REPORT | reports createdBy= | createdBy ASC,createdAt DESC,__name__ DESC |

Q-OBS의 역순은 DATE_ASC 보고서/관리 조회에 한해 ASC 변형 인덱스를 만든다. 교사+학생+카테고리 등 복합 UI 필터는 listObservations 서버 경로로 처리하되, 서버도 필요한 조합 인덱스를 배포 전에 추가·검증한다. 누락 시 전체 DB 다운로드로 우회하지 않는다. 교사 퇴원생 접근 미결 동안 관찰 직접 공유 쿼리는 열지 않으며 API가 허용 대상을 검사한다. 승인 후 직접 쿼리를 활성화해도 규칙 테스트 통과가 선행이다.

## 7. 이전과 후속 컬렉션
실제 원본 DB는 미확인이다. 예상 매핑: 학생명 문서ID→신규 studentId/legacyStudentId, teachers 문서ID→Auth UID, comments.student/teacher/date/comment→studentId/teacherId/observedOn/content. YYYY.MM.DD는 실제 유효 날짜 확인 후 YYYY-MM-DD로 변환한다. 같은 이름을 자동 병합하지 않는다. 반 불명은 LEGACY_UNKNOWN, 교사 불명·학생 불명·날짜 오류는 검토 목록에 격리한다. 원본 ID·원문은 접근 제한 이전 백업에 보존하고 운영 문서에는 원본 참조만 둔다. 재실행 시 동일 legacy 키 매핑을 사용하며 자동 삭제·중복 제거하지 않는다.

followUps(P1), aiAnalyses/learningRecords(P2)는 예약 이름으로만 남긴다. P0 보안은 deny이며 실제 문서 생성하지 않는다. P2 계약에는 sourceObservationVersions, model/promptVersion, 승인/재검토, sourceSystem+externalRecordId 유일성을 별도 상세화한다.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [PERMISSIONS](PERMISSIONS.md) · [UI_SPEC](UI_SPEC.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
