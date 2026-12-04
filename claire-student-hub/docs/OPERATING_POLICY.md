# 운영 정책

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 확정 정책
| ID | 정책 | 구현 불변식 |
|---|---|---|
| POL-01 | 전체 교사가 전체 학생 조회 | 담당 반으로 교사 조회 범위 축소 금지. 퇴원생 기록의 보존·접근 기간은 POL-D02 별도 |
| POL-02 | 다른 교사의 일반 평가 열람 | ACTIVE 일반 관찰 공유, 관리자 전용 메모는 분리 |
| POL-03 | 관찰은 필요할 때만 작성 | 미작성 경고·완료율·의무 제출 없음 |
| POL-04 | 과거 작성 최근 30일 | KST 달력 날짜 기반, 세부 경계는 아래 설계안 |
| POL-05 | 카테고리 선택 | 미선택 [] 허용, 복수 선택 허용 |
| POL-06 | 복수 반 수강 | 동일 학생·반의 겹치는 기간만 차단 |
| POL-07 | AI 후속 개발 | P0/P1 핵심 기능에서 AI 호출 없음 |

본인 평가만 수정·삭제한다. ADMIN/OWNER는 타인 평가 삭제·복구가 가능하고 원문 수정은 불가하다. 내보내기는 ADMIN/OWNER만 가능하다. 일반 관찰에 연락처·가정환경·수납 정보·진단을 기록하지 않는다. 행동과 성과를 중심으로 작성한다.

## 2. 날짜·내용 계약 [설계안]
업무 날짜는 Asia/Seoul의 YYYY-MM-DD, 시각은 서버 Timestamp다. 오늘 포함 30개 날짜로 계산한다. 예: 한국 오늘이 2026-12-04이면 교사 작성 가능 범위는 2026-11-05~2026-12-04 양끝 포함이고 2026-11-04는 차단한다. 클라이언트 시각 변경으로 우회할 수 없다. 관리자 과거 날짜 예외는 작성 기간만 우회하며 당시 학생 학적·수강 검증은 유지한다. 미래 날짜 관찰은 모든 역할에서 금지한다.

내용은 앞뒤 공백을 제거한 후 Unicode 코드 포인트 기준 1~5,000자, 공백만이면 거절한다. 내부 줄바꿈은 유지하고 서버도 같은 검증을 한다. 같은 날짜·학생·교사에 서로 다른 관찰을 여러 개 허용한다. 내용 유사도로 중복 삭제하지 않는다. 동일 요청 재시도만 중복 방지한다.

CLASS는 관찰일에 유효한 enrollmentId와 그 반을 참조한다. GENERAL은 enrollmentId/classId가 null이다. LEGACY_UNKNOWN은 당시 반을 확인하지 못한 이전 자료에만 사용한다. 일반 API로 생성하거나 CLASS로 임의 추정하지 않는다. 작성 시점 이름 스냅샷을 보존하며 당시 실제 명칭을 알 수 없으면 현재 참조명임을 이전 로그에 표시한다.

## 3. 학적·수강·일정 [설계안]
학생 상태 ACTIVE/PAUSED/WITHDRAWN. 상태 구간은 변경일 포함 다음 변경일 제외이며 같은 학생·같은 날짜 상태 변경은 한 건만 허용한다. 최초 입학일 이전 기록은 거절한다. 관찰일 학적이 ACTIVE인 학생에게만 새 일반 관찰을 작성한다. 현재 휴원·퇴원이더라도 과거 ACTIVE 날짜 작성 여부는 접근 정책 확정 뒤 허용한다.

수강/담당 배정 구간은 [startDate, endDateExclusive), 종료 null은 무기한이다. 휴원·퇴원 효력일 D이면 수강 종료도 D이며 D 당일 수강은 유효하지 않다. 복귀·재입학은 기존 studentId와 studentCode를 유지하고 새 수강을 만든다. 반 이동은 기존 반 종료와 새 반 시작을 같은 트랜잭션에서 처리한다. 한 반만 종료할 때 다른 반은 유지한다. 과거 변경이 기존 ACTIVE 관찰의 당시 학적·수강을 무효화하면 영향 목록과 DATA_DEPENDENCY_CONFLICT로 차단한다. 기록·이력을 자동 변경하지 않는다. 별도 정정 절차 승인 전 충돌 상태 변경을 실행하지 않는다.

P0 학적·수강 변경 효력일은 오늘 이하로 제한한다. 미래 예약 적용은 별도 스케줄러가 필요한 후속 범위다. 향후 반 수업 예외일 등록은 허용한다. 소급 상태 변경도 마지막 상태 이력의 effectiveDate보다 뒤여야 한다. 이미 후속 이력이 있는 과거 구간 정정은 P0 일반 API에서 금지한다. 수강 구간 전체가 ACTIVE 학적·열린 반 기간에 포함되어야 하며 시작일만 검사해서는 안 된다. 반 종료는 활성 수강도 종료일에 닫고 과거 기록은 유지한다. 대량 종료는 사전 영향 검토 후 원자 처리 한도 내일 때만 실행하며 한도 초과는 부분 성공 없이 거절한다.

정규 요일 ISO 1(월)~7(일), 시간 HH:mm, 자정 넘김 수업은 P0에서 미지원이다. classId+date당 예외 하나: CANCEL/MAKEUP/SPECIAL/TIME_CHANGE. CANCEL 우선으로 그날 수업을 제거하고 나머지는 그날 시간으로 대체/추가한다. TIME_CHANGE는 정규 수업일에만 허용, MAKEUP/SPECIAL은 비정규일에도 가능하다. 주말도 실제 일정으로 처리한다. 수업 없는 날도 전체 학생 조회·허용 날짜 작성은 가능하다. 일정 예외가 수강·권한을 새로 만들지는 않는다.

## 4. 카테고리·기록 이력
초기 제안: ACHIEVEMENT(성취), ATTITUDE(태도), HOMEWORK(과제), LANGUAGE(언어), SOCIAL(교우), BEHAVIOR(행동), GROWTH(성장), SPECIAL(특이사항). 한국어 명칭 최종 확인 후 등록한다. 새 선택은 enabled=true만 가능하다. 기존 기록 수정 시 기존 비활성 항목은 유지·제거 가능하나 새로 추가하지 않는다. 명칭 변경은 과거 categorySnapshots를 바꾸지 않는다. 항목 비활성화는 기록 삭제가 아니다.

수정·삭제·복구 시 변경 전 스냅샷·버전·감사를 보존한다. 소프트 삭제는 보존 정책상 최종 파기를 대체하지 않는다. P0에서는 관찰일·학생·반·작성자 정정을 일반 수정 API에서 금지한다. 정정이 필요하면 사유 있는 삭제와 새 관찰 작성 또는 승인된 별도 이전 정정 절차를 사용한다.

## 5. 승인 필요 정책 대장
| 결정 ID | 결정 대상 | 문서상 제안 | 영향·미결 시 처리 |
|---|---|---|---|
| POL-D01 | 오래된 기록 수정·삭제 | 교사는 관찰일 최근 30일인 본인 기록만 수정·삭제, 관리자는 본인 수정/전체 삭제·복구 날짜 예외 | 승인 전 제한값은 null, 해당 변경 API는 POLICY_UNRESOLVED. 조회·허용된 새 작성은 독립 개발 가능 |
| POL-D02 | 퇴원생 기록 접근·보존 | 전체 교사 열람 허용을 검토하되 기간과 파기 기준을 함께 결정 | null일 때 교사 퇴원생 개별 이력 조회·신규 작성 차단. 관련 목록·집계·일반 관찰 공유 경로까지 구현 검수, 운영 배포 차단 |
| POL-D03 | 본문·버전·감사·백업·보고서 보관/파기 | 매일 백업 30일 보관은 제안, 나머지는 원장 기준 필요 | 법적 기준 및 원장 정책 미확정. 자동 파기 작업·운영 배포 차단 |
| POL-D04 | 보고서 다운로드 | 비공개 저장, 관리자 재검증, 준비 후 24시간 만료 제안 | 운영 TTL/폐기·공유 기준 확정 필요 |
| POL-D05 | 인증 ID 매핑·재설정 | 학원 관리 loginId→전용 인증 도메인, 관리자 임시 비밀번호 발급 | 실제 도메인·연락 수단·OWNER 복구 경로 확인 전 운영 인증 발급 금지 |
| POL-D06 | 비용·백업 운영 | 별도 프로젝트/비용 경보/복구 담당 지정 | 리전·요금·보관 방법·책임자 확인 후 운영 |
| POL-D07 | 민감정보·미성년자 정보 처리 | 관찰 최소수집, 일반 메모와 비공개 메모 분리 | 동의·접근·파기 등 적용 기준 검토 전 운영 배포 차단 |

이 표는 새로운 개인정보 법률 해석이 아니라 원문에 남아 있던 운영 결정 목록이다. 정확한 정책 값·결정자·결정일을 채운 뒤 policyVersion을 올린다. P2 AI 위탁·국외 이전·근거 보존은 P2 시작 전에 별도 검토한다.

## 6. settings/operatingPolicy [설계안]
OWNER만 서버 API로 변경한다. 서버 전용 전체 설정과 교직원 공개 설정은 별도 문서로 분리한다. null은 미결이며 허용으로 해석하지 않는다.
```json
{
  "schemaVersion": 2, "policyVersion": "2.1-draft", "version": 1,
  "timezone": "Asia/Seoul", "locale": "ko-KR",
  "studentAccess": {"teacherReadScope":"ALL_STUDENTS", "teacherObservationReadScope":"ALL_STANDARD", "teacherObservationWriteScope":"ALL_ELIGIBLE_STUDENTS", "allowWithdrawnStudentHistory":null},
  "observation": {"required":false,"categoryRequired":false,"allowMultipleCategories":true,"allowMultipleDailyEntries":true,"teacherBackdateDays":30,"includeToday":true,"allowFutureDate":false,"adminBackdateOverride":true,"teacherEditOwnOnly":true,"teacherDeleteOwnOnly":true,"restrictOldRecordEdits":null,"teacherMutationLookbackDays":null,"adminOwnEditBackdateOverride":null,"adminDeleteRestoreBackdateOverride":null,"softDelete":true,"maxContentLength":5000},
  "enrollment":{"allowMultipleClasses":true,"preventDuplicateEnrollment":true,"preserveEnrollmentHistory":true},
  "report":{"teacherExportEnabled":false,"includeAllTeachers":true,"includeAllClasses":true,"excludeDeletedObservations":true,"readyTtlHours":null},
  "dashboard":{"showCompletionRate":false,"showMissingEvaluationWarning":false},
  "features":{"pdfReports":false,"persistentDrafts":false,"followUps":false,"aiAnalysis":false,"externalLearningIntegration":false},
  "retention":{"observationsDays":null,"versionsDays":null,"auditDays":null,"backupDays":null}
}
```
운영 설정의 updatedAt/updatedBy는 서버가 관리한다. 앞의 JSON은 시드 명령이 아니라 계약 예시다. 정책 미결 시 settings/publicPolicy에 hasUnresolvedPolicies 및 허용 기능만 노출한다. 확정 7개와 권한 불변식을 설정으로 우회할 수 없다. 변경은 expectedVersion으로 충돌 검증하고 감사·공개 설정 갱신을 원자 처리한다.

관련 문서: [PRD](PRD.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [PERMISSIONS](PERMISSIONS.md) · [UI_SPEC](UI_SPEC.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
