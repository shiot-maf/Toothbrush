# AI 개발 에이전트 공통 규칙

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 작업 범위·승인
11개 명세와 PROGRESS/CHANGELOG를 읽고 현재 승인된 단계만 구현한다. 이번 산출물은 STEP 01 개발명세이며 STEP 02 이후 실제 앱 코드는 작성하지 않는다. 문서의 설계안은 정책 승인·환경 검증과 다르다. 확정 7개 정책을 임의 변경하지 않는다. 명세·기존 코드가 충돌하면 충돌과 영향을 기록한다. 운영 데이터의 삭제·초기화·실험·무승인 이전을 금지한다. 다음 단계 진입은 해당 단계 산출물을 검토할 수 있는 상태로 만든 뒤 관리자 승인에 따라 진행한다.

문서 작성·가상 데이터 검토·정적 검사는 현재 요청 범위에서 수행한다. 운영 배포·이전·보존/파기·미결 정책 확정·계정 발급·외부 메시지 발송은 이 문서 작성 요청으로 승인된 것이 아니다. 요청하지 않은 기능·메뉴·디자인 변경을 추가하지 않는다.

## 2. 시작/종료 절차
시작: 명세→기존 소스/구성/현재 Git 상태→현재 단계와 정책 이슈→대상 파일/의존성/DB 영향→복구 지점 확인 순서로 진행한다. 기존 변경을 덮어쓰지 않는다. 저장소가 제공되지 않았다면 가상의 Git SHA·환경·테스트 결과를 만들지 않는다.

종료: 구현/미구현, 변경 파일, 데이터 영향, 실행 명령과 결과, 미실행 테스트 이유, 보안 검수, 남은 결정, 복구 방법을 보고한다. 실제 저장소에서는 변경을 검토 가능한 커밋으로 만들고 SHA를 PROGRESS/CHANGELOG에 남긴다. 현재 문서 패키지는 연결된 저장소가 없으므로 Git 커밋이 없다. 단계별 실제 테스트 통과가 문서 정적 검사와 혼동되지 않게 한다.

## 3. 저장소 구조 [설계안]
```text
README.md
.env.example
firebase.json
firestore.rules
firestore.indexes.json
storage.rules
docs/                  # 본 11개 기준 문서, CHANGELOG/PROGRESS도 여기에 유지
src/
  app/ components/ layouts/ hooks/ services/ repositories/
  schemas/ types/ utils/ styles/
  features/
    auth/ dashboard/ students/ classes/ teachers/ schedules/
    observations/ reports/ settings/
functions/src/
  auth/ students/ classes/ enrollments/ observations/ reports/ audit/ shared/
scripts/
  migration/ backup/ seed/
tests/
  unit/ integration/ security/ e2e/
```
위는 구축 대상 구조이며 이번 패키지에 실제 앱 디렉터리·빈 구현 파일을 만들어 구현한 것처럼 보이게 하지 않는다. 정확한 Node/패키지/Firebase 버전·리전은 STEP 02 환경표에 기록하고 lockfile로 고정한다. 환경변수 예시는 이름만 제공하고 실제 키·학생·비밀번호를 넣지 않는다.

## 4. 코드·업무 규칙
TypeScript strict, 검증 스키마 Zod, 기능 모듈·서비스·저장소를 분리한다. 공통 날짜·길이·권한 검증은 서버와 프런트에서 공유 가능한 순수 모듈로 둔다. 프런트 검증이 서버 검증을 대신하지 않는다. 학생·반·교사 이름을 코드에 하드코딩하지 않는다. UI 상태와 DB 캐시는 구별한다. 초안은 uid/날짜/학생/수강 맥락을 key로 하고 로그아웃 시 폐기한다.

서버 Timestamp를 사용하고 날짜는 KST 달력 계산으로 처리한다. 과거 날짜를 밀리초 24시간 차이로만 계산하지 않는다. 이름은 표시용·정렬용, 관계는 고유 ID로 연결한다. 이름 변경으로 과거 스냅샷을 갱신하지 않는다. 반/학적 변경도 관찰 원문과 맥락을 바꾸지 않는다. API 변경 시 공통 envelope·오류·영수증·버전 계약을 함께 업데이트한다.

## 5. 보고서 변환 계약 [설계안]
1. 서버가 권한·필터를 검증하여 **동일 snapshotAt의 일관된 원천 데이터**를 읽는다. 생성 중 변경된 값을 파일마다 다르게 읽어 합치지 않는다. STEP 02에서 일관된 읽기 수단·작업 한도를 확인하고 STEP 08에서 동시 수정 테스트로 입증한다. 해당 수단을 사용할 수 없으면 생성 실패로 처리하며 근사 결과를 READY로 제공하지 않는다.
2. ACTIVE 일반 관찰만 사용하고 privateNotes/DELETED는 제외한다. 학생·반·교사 이름은 관찰 스냅샷이다. 매니페스트에 observationId/version을 고정하고 모든 CSV를 이 동일 추출본에서 만든다. 기간 양끝 포함, 기본 observedOn ASC→studentId ASC→observationId ASC다. DATE_DESC는 observedOn/observationId 방향을 반대로 하되 학생 tie 정렬은 ASC다.
3. UTF-8 BOM(파일 시작 1회), CRLF 행 구분, 모든 셀을 큰따옴표로 감싸고 내부 `"`는 `""`로 변환한다. 본문 내부 개행은 따옴표 안에 보존한다. 헤더/열 순서는 UI_SPEC와 동일하다.
4. 수식 방지: 각 문자열 셀의 첫 유효 문자가 =,+,-,@인지 검사한다. 검사 시 선행 공백/탭/CR/LF/BOM/zero-width space를 건너뛰되 원문 자체는 삭제하지 않는다. 해당 문자열 또는 탭/CR/LF로 시작하는 문자열은 **전체 원문 앞에 작은따옴표 하나**를 추가한 뒤 CSV escape한다. 내용·이름·카테고리 등 모든 텍스트 셀에 같은 함수를 적용한다. 이미 '로 시작한 셀은 중복 방지 변형을 하지 않는다. DB 원문은 바꾸지 않는다. Excel/LibreOffice 실제 셀 표시와 수식 미실행을 검수한다.
5. categories는 categorySnapshots의 이름을 `; `로 합친다. 선택하지 않은 항목은 빈 셀이다. 선택 열은 필터가 아니라 출력 열만 바꾼다.
6. ZIP 경로에서 `/`, `\\`, 제어문자, `..`, 선행 점을 제거/치환하고 길이를 제한한다. 그룹 폴더에 원래 groupLabel의 짧은 hash를 붙여 치환 후 이름 충돌을 막는다. 학생 파일명은 studentCode, 반 파일명은 classId를 사용한다. 이름의 변환은 출력 경로만 바꾸며 DB를 수정하지 않는다.
7. 전체 CSV 고유 observationId 수=totalObservationCount, 학생 CSV들의 observationId 합집합=전체, 반 CSV 합집합=CLASS 원천 집합이다. 파일 SHA-256과 행수를 생성정보에 남긴다. 파일 행수는 CSV parser로 측정하며 본문 줄바꿈을 별도 행으로 세지 않는다.
8. 작업은 비공개 임시 경로에 생성→파일/manifest 검증→READY 메타데이터 원자 확정→인증 다운로드 순서다. 실패 시 READY를 만들지 않고 임시 객체를 정리한다. 보고서 만료 TTL·영수증/manifest 보관은 정책 승인 후 적용한다.

## 6. 이전 실행 절차 [실제 실행 전 계획]
원본 구조/코드/권한/건수 조사→읽기 전용 백업과 hash→원본 ID별 학생/교사/반 매핑 검토→dry-run→오류/모호 항목 격리→스테이징 이전→건수·날짜·원문·ID·수강 대조→재실행 무중복 검증→원장 승인→쓰기 중단/최종 동기화→전환→시범 운영→복구 가능 기간 유지 순서다.

이전 스크립트는 원본 hash·실행 ID·매핑 버전·오류 목록·대상 상태를 기록한다. 동명이인·교사 불명·날짜 오류를 추정 확정하지 않는다. oldId→newId mapping을 고정하며 재실행 때 새 ID를 다시 만들지 않는다. 당시 반 불명은 LEGACY_UNKNOWN이다. 변환 후 공백/길이/참조 이상을 검토한다. 실제 자료 조사 전 이전 스크립트를 운영 실행하지 않는다.

## 7. 백업·배포·복구
개발/스테이징/운영 프로젝트·서비스 계정·버킷·환경변수를 분리한다. 백업 범위는 Auth 프로필 매핑·Firestore·Storage 보고서/manifest·정책/인덱스/규칙을 포함하되 비밀번호 원문을 내보내지 않는다. 실제 백업 방법·암호화·접근·보관 기간·비용·책임자는 확인 후 기록한다. RPO/RTO는 목표이고 실제 복구 측정값을 별도 기입한다.

복구는 별도 격리 환경에서 복원→관계/권한/학적/보고서 대조→Auth DISABLED·역할 차이 재동기화→승인된 전환 순서다. 단순 앱 코드 롤백으로 데이터 이전을 취소했다고 간주하지 않는다. 운영 쓰기가 생긴 뒤 이전 DB로 즉시 되돌리면 기록 유실 위험이 있으므로 차분 보존·재적용 계획이 있어야 한다. 운영 파기는 보존 정책과 별도 승인된 절차로만 수행한다.

## 8. 단계 인수 보고 양식
단계 / 요청 범위 / 구현·미구현 / 파일·커밋 / DB·권한 영향 / 실행 테스트·환경·증거 / 미실행·결함 / 정책 결정 / 복구 방법 / 다음 단계 승인 상태. 시연·가상 UI·정적 검사를 실제 통합 테스트 통과로 표시하지 않는다.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [PERMISSIONS](PERMISSIONS.md) · [UI_SPEC](UI_SPEC.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
