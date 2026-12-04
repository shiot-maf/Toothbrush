# 디자인 시스템

> Claire Student Hub | 문서 V2.1 | 2026-12-04 | STEP 01 상세 명세 · 설계 검토/정책 승인 대기

## 1. 원칙과 토큰
가독성·교사의 빠른 입력·기존 화면의 연속성을 우선한다. 기존 UI 원본이 제공되지 않았으므로 현 문서만으로 기존 디자인과 동일하다고 주장하지 않는다. 구현 전 기존 화면을 확인하고 불필요한 메뉴·브랜드 변경을 하지 않는다.

| 토큰 | 값 | 용도 |
|---|---|---|
| color.primary | #183D32 | 주요 버튼·선택·브랜드 |
| color.secondary | #35604F | 보조 강조 |
| color.accent | #E2EEE6 | 반 그룹 헤더·선택 배경 |
| color.background | #F6F7F5 | 전체 배경 |
| color.surface | #FFFFFF | 입력·카드 |
| color.text | #24312B | 기본 글자 |
| font.family | Pretendard, Noto Sans KR, sans-serif | 배포 시 폰트 사용권/로딩 확인 |
| font.body | 14~16px, line-height 1.5 이상 | 본문·도움말 |
| font.pageTitle | 24~28px | 페이지 제목 |
| font.sectionTitle | 18~20px | 섹션 제목 |
| size.sidebar | 약 240px | PC 내비게이션 |
| size.touchTarget | 최소 44×44px | 버튼·아이콘 조작 영역 |
| radius | 8~12px | 카드·입력·대화상자 |
| spacing | 8px 단위 | 8/16/24/32, 밀도 필요 시 4px 보조 |

의미 색 danger/warning/success/disabled/focus의 정확한 값은 기존 디자인 확인 후 대비 검수하여 고정한다. 미작성 관찰에는 danger/warning을 쓰지 않는다. 일반 텍스트 대비 4.5:1, 큰 텍스트 3:1을 검수 목표로 하며 현 문서에서 통과로 주장하지 않는다. 색 외 아이콘·문구를 함께 쓴다.

## 2. 레이아웃·반응형
| 폭 | 레이아웃 | 검수 기준 |
|---|---|---|
| >=1024px | 고정 사이드바, 주요 콘텐츠·표, 반별 카드 묶음 | 입력 중 레이아웃 이동 최소 |
| 768~1023px | 접이식 내비게이션, 1~2열 카드 | 긴 학생명·버튼·날짜 잘림 없음 |
| <=767px | 한 열 카드, 접이식 메뉴, 관리 표를 라벨 있는 카드로 변환 | 360px에서 페이지 전체 가로 스크롤 없음 |

보고서의 긴 본문·관리 표처럼 필요한 영역만 가로 스크롤을 허용한다. 모바일에서 텍스트 입력 시 화면 확대·키보드가 저장 버튼을 완전히 가리지 않는지 확인한다. 애니메이션 최소, reduced-motion 존중, 로딩 중 높이 유지. 포커스를 자동으로 다른 학생 카드로 옮기지 않는다.

## 3. 컴포넌트 계약
| 컴포넌트 | 구성/상태 |
|---|---|
| AppShell | 역할 메뉴, 현재 사용자, 날짜, 로그아웃, 권한 로드 전 메뉴 숨김 |
| PrimaryButton | 등록/저장, loading label, 중복 제출 잠금, 최소 터치 크기 |
| SecondaryButton | 취소/상세/재조회, 주요 동작과 대비 |
| DangerAction | 삭제/비활성, 설명·확인·이유 입력, 권한 상태 |
| StudentObservationCard | 학생 코드/이름/반/일자/건수, textarea/글자수/선택 카테고리/등록/기존 관찰 |
| CategorySelector | 복수 토글·선택 안 해도 저장 가능, 키보드 상태와 스크린리더 이름 |
| ObservationItem | 관찰일/교사/맥락/본문/카테고리, 허용된 수정·삭제, 버전 |
| StudentPicker | 동명이인 구별용 코드·반, 키보드 검색/선택 |
| FilterBar | 기간·대상·상태·정렬, 적용 범위와 결과 내 검색 표시 |
| ConfirmDialog | 제목·대상·효력일/사유, 취소 기본 포커스, Tab 제한·Esc·포커스 복귀 |
| DataState | 로딩/빈 상태/오류/오프라인, 재조회와 초안 상태 설명 |
| ReportJobCard | QUEUED/RUNNING/READY/FAILED/EXPIRED, 조건 요약·진행·다운로드 |
| PrivateNotePanel | “관리자 전용” 텍스트 표시, 일반 관찰과 분리 |

인증 에러는 ID 존재 여부를 드러내지 않는다. placeholder만으로 label을 대신하지 않는다. 필수 입력만 명확히 표시하며 카테고리에 필수 별표를 넣지 않는다. 성공 토스트만으로 저장 완료를 전달하지 않고 목록/상태도 갱신한다.

## 4. 글쓰기·표기
서비스 이름 Claire Student Hub, 학원명 Claire Language School. 업무 문구는 한국어, 짧고 구체적으로 쓴다. 예: “아직 관찰 기록이 없습니다”, “저장하지 않은 내용이 있습니다”, “다른 변경이 먼저 저장되었습니다. 최신 기록을 확인해 주세요.” 평가 없음은 정상이다. “미달성/미완료 학생” 같은 문구를 만들지 않는다. 데이터는 가상임을 예시 화면에 표시한다.

## 5. 구현·검수 산출물
공통 토큰/컴포넌트는 src/styles, src/components에 두고 feature마다 임의 복제하지 않는다. 기존 화면 비교·키보드만 사용·스크린리더 상태 알림·360/768/1024/1440 폭·200% 확대·IME·긴 본문·긴 이름·빈 목록·오프라인을 검수한다. 실제 구현 전 시안과 컴포넌트 검수는 미실행이다. 스크린샷/시연은 앱 동작 테스트 증거로 대체하지 않는다.

관련 문서: [PRD](PRD.md) · [OPERATING_POLICY](OPERATING_POLICY.md) · [DATABASE_SCHEMA](DATABASE_SCHEMA.md) · [PERMISSIONS](PERMISSIONS.md) · [UI_SPEC](UI_SPEC.md) · [API_SPEC](API_SPEC.md) · [TEST_PLAN](TEST_PLAN.md) · [DEVELOPMENT_RULES](DEVELOPMENT_RULES.md) · [CHANGELOG](CHANGELOG.md) · [PROGRESS](PROGRESS.md)
