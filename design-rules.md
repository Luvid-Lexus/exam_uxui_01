# 공유공간 센터 — UX/UI 디자인 규칙 (`design-rules.md`)

[exam_uxui_01](file:///c:/Users/ANE/Desktop/exam_uxui_01/exam_uxui_01) 구현을 기준으로 정리한 **공유공간 센터(공간 예약 웹 앱)**의 디자인 시스템 및 UX/UI 설계 규칙입니다.

---

## 1. 디자인 원칙 (Design Principles)

1. **따뜻하고 차분한 라이트 톤**: 웜 아이보리 바탕(`#fbf8f2`)과 페이퍼 카드(`#fffefa`), 우드 브라운 포인트(`#87502c`)를 사용해 신뢰감 있고 편안한 공간 예약 경험을 제공합니다.
2. **단계별 순차 공개 (Progressive Disclosure)**: 5단계 페이지 플로우와 단계 내 순차 필드 노출(`hidden` 토글)을 통해 한 번에 하나의 결정에만 집중하게 합니다.
3. **모바일 퍼스트 터치·키보드 친화성**: 모든 상호작용 요소는 최소 `44px` 이상의 터치 타깃을 확보하고, 키보드 포커스·한글 IME 조합·가상 키보드 리사이즈(`visualViewport`)를 기본 지원합니다.
4. **명확한 상태 피드백**: 선택 완료(`.set`), 비활성(`disabled`), 경고(`.warn`), 처리 중(`신청 중…`), 토스트(`#toast`)를 시각적·의미적으로 분명하게 구분합니다.

---

## 2. 컬러 시스템 (Color Palette)

`color-scheme: light` 단일 라이트 테마를 사용합니다.

### 2.1 핵심 CSS 변수 (`:root`)

| 토큰 | 값 | 용도 |
| --- | --- | --- |
| `--ink` | `#352b23` | 기본 본문, 제목, 접수번호 강조 텍스트 |
| `--muted` | `#786b5c` | 설명 문구(`.lead`), 힌트/노트(`.hint`, `.note`), 보조 레이블, 화살표 |
| `--accent` | `#87502c` | 주요 CTA 버튼(`.main`), 선택 상태(`.set .value`, `[aria-pressed=true]`), 가격, 아이콘 포인트 |
| `--line` | `#e6dbcb` | 헤더 하단 경계, 공간 카드/확인 패널/복사 영역 보더 |
| `--paper` | `#fffefa` | 카드, 입력창, 선택 행, 다이얼로그/바텀시트 표면 |
| `--tint` | `#f5e8d6` | 접수 완료 체크 아이콘 원형 배지 배경 |
| `--green` | `#23804e` | 접수번호 복사 완료(`#copy.copied`) 텍스트/아이콘 |

### 2.2 확장·상태 컬러

| 구분 | 값 | 적용 대상 |
| --- | --- | --- |
| 페이지/헤더 바탕 | `#fbf8f2` / `#fffdf8` | `body` 배경 / `header` sticky 바 배경 |
| 이미지 플레이스홀더 | `#ebdfcc` | `.photo` 로딩 전 배경 |
| 입력·컨트롤 보더 | `#dbccba`, `#dbcebe`, `#ded2c2`, `#efe7dc` | `.pick`/`.row`/`.entry`, `.chip`, 속성 구분선, `.panel` 내부 구분선 |
| 보조 버튼 배경 | `#f6ebdc`, `#f7efe4` | 인원 증감 버튼/`.inline-ok`, `#copy` 기본 배경 |
| 보조 아웃라인 버튼 | 텍스트 `#704226`, 보더 `rgb(135 80 44 / 20%)` | `.sub` (취소, 처음으로) |
| 선택된 칩 (`.chip[aria-pressed=true]`) | 배경 `#f3dec2`, 보더 `#ae7441`, 텍스트 `#693c19` | 선택된 비품 칩 |
| 예약 가능 날짜 셀 (`.date`) | 배경 `#f7efe3`, 텍스트 `#714021` | 선택 가능한 달력 날짜 |
| 달력 주말 헤더 | 일요일 `#a55439`, 토요일 `#526e89` | `.weekday:first-child`, `.weekday:nth-child(7)` |
| Hover 상태 (`@media(hover:hover)`) | 카드 보더 `#ba9879` + 그림자 `#78542a12`, 컨트롤 보더 `#a77349`, 아이콘/보조 배경 `#f3e8d8`, Primary 배경 `#714021` | 포인터 호버 피드백 |
| Disabled 상태 | Primary 배경 `#e9e2d8`/텍스트 `#84796b`, 카운트 배경 `#f4f1eb`/텍스트 `#a79c8e`, 시간 배경 `#f2eee8`/텍스트 `#a69989`(+취소선), 날짜 투명/`#aba297`, 월 이동 투명/`#d1c8bf` | 선택 불가·비활성 요소 |
| 포커스 링 | `#ae784b` (`3px solid`, `outline-offset: 3px`) | `:focus-visible` 키보드 포커스 |
| 경고/오류 | `#a03f23` | `.warn`, `#phone-hint.warn`, `#schedule-error` |
| 토스트 / 완료 복사 | 토스트 배경 `#362c24` + `white` / 복사 완료 배경 `#ebf6ea` | `#toast`, `#copy.copied` |
| 모달 백드롭 | `rgb(42 30 19 / 38%)` | `dialog::backdrop` |

---

## 3. 타이포그래피 (Typography)

### 3.1 폰트 및 기본 규칙

- **Font Family**: `Pretendard, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", "Noto Sans CJK KR", sans-serif`
- **본문 줄바꿈 및 행간**: `line-height: 1.5`, `letter-spacing: -.035em`, `word-break: keep-all`
- **고정폭 숫자**: 운영시간(`.tel`)과 달력 그리드(`.month-grid`)에는 `font-variant-numeric: tabular-nums` 적용

### 3.2 타입 스케일 (Type Scale)

| 역할 | 크기 (Desktop → Mobile ≤580px) | 굵기 / 자간 / 행간 |
| --- | --- | --- |
| 공간 목록 `h1` (`#page-rooms h1`) | `33px` → `26px` | `800` / `-.055em` / `1.35` |
| 일반 페이지 `h1` | `30px` → `26px` | `800` / `-.055em` / `1.35` |
| 접수번호 (`#number`) | `24px` | `700` / `.04em` (`user-select: all`) |
| 다이얼로그 제목 / 월 제목 | `21px` / `19px` | `700` |
| 헤더 로고 (`.logo`) | `20px` → `17px` (≤360px: `16px`) | `800` / `-.05em` |
| 공간 카드명 (`.room strong`) | `20px` → `19px` | `700` / `-.045em` / `1.4` |
| 확인 질문(`#question`) / 인원(`#people`) | `19px` | 확인 질문: `-.04em`, `1.65`, `text-wrap: balance` / 인원: `700` |
| 요금 (`.price`) | `18px` (접두 `<small>` `14px`, `500`) | `700` |
| 텍스트 입력 (`.entry input`) | `17px` | `400` |
| 리드(`.lead`), 필드 제목, 날짜·시간 버튼 | `16px` (`date`/`time` `600`, 모바일 `15px`) | 기본/굵게 |
| 선택값(`.value`), 칩, 인라인 확인, 동의, 토스트 | `15px` (모바일 `.value`/`.chip` `14px`, ≤360px `13px`) | 선택 완료 시 `700` |
| 운영시간(`.tel`), 속성(`.attrs`), 안내/경고, 요일 | `14px` (모바일 `.tel` `12px`, ≤360px `11px`) | `400` |

---

## 4. 레이아웃, 간격 및 반응형 규칙

### 4.1 컨테이너 및 여백

- **최대 폭**: `.bar`, `main` 모두 `max-width: 1120px`, 중앙 정렬
- **폼 폭**: `.form` (일정·정보·확인·완료 페이지) `max-width: 560px`
- **헤더 높이 (`--bar`)**: `68px` (≤580px: `60px`), `position: sticky; top: 0; z-index: 3`
- **좌우 패딩**: 기본 `32px` → `≤880px`: `24px` → `≤580px`: `18px` → `≤360px`: `12px`
- **수직 간격**:
  - `main` 상하 패딩: `34px` / `calc(46px + env(safe-area-inset-bottom))` (≤580px: `24px` / `26px + safe-area`)
  - `.field + .field`: 기본 `22px` (일정 페이지 `#page-schedule`는 `14px`)
  - `.actions`: 상단 여백 `30px`, 버튼 간 `gap: 12px`
- **Safe Area & 키보드 대응**: `viewport-fit=cover, interactive-widget=resizes-content` 메타 설정과 함께 헤더·메인·바텀시트·토스트에 `env(safe-area-inset-*)`를 반영합니다.

### 4.2 반응형 브레이크포인트

| 조건 | 주요 변화 |
| --- | --- |
| `max-width: 880px` | 공간 카드 그리드 3열 → 2열(`gap: 16px`), 좌우 패딩 `24px` |
| `max-width: 580px` | 공간 카드 1열, `--bar: 60px`, 뒤로가기 표시 시 로고 SVG 아이콘 숨김, 상단 사진 비율 `3.3` → `2.65`, 토스트 하단 오프셋 조정 |
| `max-width: 450px` | 달력 그리드 간격 `4px 2px`, 날짜 바텀시트 좌우 패딩 `10px` |
| `max-width: 360px` | 좌우 패딩 `12px`, 시간 선택 그리드 4열 → 3열, `.tel`·`.row` 아이콘 숨김 |
| `max-height: 600px` | 날짜 셀 `min-height: 38px`, 달력 상하 여백 축소 |
| `max-height: 540px` | `#room-photo` 숨김, 다이얼로그 상단 여백 축소 |

---

## 5. 컴포넌트 규격 (Components)

### 5.1 곡률 (Border Radius) 및 터치 타깃

- **모서리 곡률**: 바텀시트 상단 `24px`, 칩 `24px` (pill), 센터 모달 `22px`, 공간 카드 `18px`, 상단 사진 `16px`, 토스트 `14px`, 입력·선택행·버튼·패널 `13px`, 아이콘 버튼 `12px`, 선택 셀(`.choice`/`.date`/`.time`) `11px`, 카운트/인라인 확인 `10px`, 완료 배지 `50%`
- **최소 크기 기준**:
  - `.icon`, `.count button`, `.inline-ok`, `.chip`, `.entry input`: `44px` 이상
  - `.agree`, `#dialog-actions button`: `min-height: 48px`
  - `.choice`, `.time`: `min-height: 50px` / `.date`: `min-height: 46px`
  - `.main`, `.sub`, `.actions button`: `min-height: 54px`
  - `.pick`, `.row`: `min-height: 64px`

### 5.2 주요 컴포넌트 규칙

- **헤더 (`.bar`)**: 좌측 뒤로가기(`#back`, `schedule`·`info`·`confirm` 화면에서만 표시), 브랜드 로고(`공유공간 센터`), 우측 운영시간(`매일 09:00~21:00 운영`).
- **공간 카드 (`.room`)**: 상단 썸네일(`aspect-ratio: 2.06`, `object-fit: cover`), 공간명, 우측 상단 화살표, 시간당 요금(`시간당 X,XXX원`), 층수·면적 메타(`.attrs`).
- **선택 행 (`.pick`) & 인원 스텝퍼 (`.row`)**: 좌측 아이콘 + 굵은 레이블 + 우측 정렬 값(`.value`) + 우측 쉐브론. 값이 설정되면 `.set` 클래스로 강조색(`--accent`, 굵게) 전환.
- **텍스트 입력 (`.entry`)**: 내부 borderless input + 우측 인라인 확인 버튼(`.inline-ok`). 포커스 시 `:focus-within`으로 테두리(`--accent`) 및 미세 링(`#87502c18`) 표시.
- **비품 칩 (`.chip`)**: 다중 선택 토글(`aria-pressed`). 한국어 가나다순 → 영문 알파벳순으로 정렬하며, 선택 시에만 체크 아이콘을 노출. 선택 개수에 따라 버튼 문구를 `선택 없이 계속` / `선택 완료`로 전환.
- **아이콘 (SVG)**: `viewBox="0 0 24 24"`, `fill: none`, `stroke: currentColor`, `stroke-width: 1.75` (칩 체크 `2.5`, 완료 체크 `2.3`), `stroke-linecap/join: round`. 장식 아이콘은 모두 `aria-hidden="true"` 적용.
- **다이얼로그 & 바텀시트 (`<dialog id="popup">`)**:
  - 단일 `<dialog>` 요소를 재사용해 한 번에 하나의 팝업만 엽니다(`openDialog` 가드).
  - 날짜(`dates`)·시간(`times`)은 하단 시트(`.sheet`), 대관 구분(`kinds`)·확인(`ask`)은 중앙 모달.
  - 열릴 때 `html.locked`로 배경 스크롤을 잠그고, 닫기 버튼·취소 버튼·`Esc`(`oncancel`)·백드롭 클릭 모두 165ms 닫기 애니메이션(`.closing`)을 거쳐 닫힙니다.

---

## 6. 사용자 플로우 및 비즈니스 규칙 (UX Flow & Validation)

### 6.1 5단계 페이지 구조

1. **공간 목록 (`#page-rooms`)**: 6개 공간 카드 중 1개 선택. 다른 공간 선택 시 기존 일정 초기화, 같은 공간 재진입 시 기존 일정 유지.
2. **일정 선택 (`#page-schedule`)**:
   - **날짜**: 오늘부터 14일간(`dayAt(0)` ~ `dayAt(13)`)만 활성, 이전/다음 달 버튼도 해당 범위 기준으로 비활성화.
   - **시간**: 날짜 선택 후 노출. `09:00`~`20:00` 1시간 단위, 기예약(`booked`) 및 현재 시각 이전 슬롯은 비활성 + 취소선.
   - **인원**: 시간 선택 후 노출. `1` ~ `room.max` 범위 제한, 지수/기호(`e`, `E`, `+`, `-`, `.`, `,`) 입력 차단.
   - 탭 복귀(`visibilitychange`) 또는 다음 단계 이동 시 `validateSchedule()`로 재검증해 만료된 시간은 에러(`#schedule-error`)와 함께 재선택 유도.
3. **신청 정보 (`#page-info`)**:
   - **신청자**: 공백 제외 문자 입력 및 IME 조합 완료 후 `다음`(또는 `Enter`)으로 확정 시 연락처 단계 공개.
   - **연락처**: 숫자만 추출(최대 11자리)해 `010-0000-0000` 자동 포맷, 커서 위치 유지 및 하이픈 삭제 시 인접 숫자 삭제 처리. `^010\d{8}$` 충족 시 대관 구분 단계 공개, 미충족 입력 중에는 힌트를 `.warn` 색상으로 강조.
   - **대관 구분**: `개별 대관`, `정기 대관`, `기관 대관`, `협약 대관` 중 모달 선택 후 비품 단계 공개.
   - **비품 및 동의**: 비품 확정(`#items-ok`) 후 동의 체크박스(`#agree`) 노출, 체크 완료 시 `다음`(`#to-confirm`) 활성화.
4. **신청 확인 (`#page-confirm`)**: 신청자·대관 구분·이용 요금·승인 방식(`선착순 자동 승인`) 요약 표시. `뒤로가기`/`처음으로`는 확인 모달(`ask`)로 이탈 방지, `신청`은 확인 모달 후 3초간 `busy(true)`(`신청 중…`, 관련 버튼 잠금) 상태로 중복 제출 차단.
5. **접수 완료 (`#page-done`)**: 8자리 접수번호 표시, 클립보드 복사(`navigator.clipboard` + `execCommand` 폴백) 및 2초 토스트 알림(`#toast`), `확인` 클릭 시 전체 상태 초기화(`reset()`) 후 목록으로 복귀.

---

## 7. 모션 및 접근성 규칙 (Motion & Accessibility)

### 7.1 모션 규칙

- **등장**: 페이지·필드·액션·모달 `reveal` (`0.22s ease-out`, `translateY(7px)` → `none`), 바텀시트 `slide` (`0.24s cubic-bezier(.2, .7, .25, 1)`), 백드롭 `fade` (`0.19s ease-out`)
- **퇴장**: `.closing` 상태 `0.16s` 역방향(`exit`, `down`, `dim`), 퇴장 중 `pointer-events: none`
- **저모션 존중**: `@media(prefers-reduced-motion: reduce)`에서 모든 애니메이션/트랜지션을 비활성화하고, 모달 닫기 콜백도 대기 시간 없이 즉시 실행.

### 7.2 접근성(A11y) 체크리스트

- 페이지 전환 시 새 페이지 `<h1>`에 `tabIndex = -1` 및 `focus({ preventScroll: true })`를 적용해 스크린 리더 초점을 동기화합니다.
- 확인 모달(`ask`)이 열릴 때는 실수 방지를 위해 기본 포커스를 `#cancel`(취소)에 둡니다.
- 토글 상태(`aria-pressed`), 팝업 호출(`aria-haspopup="dialog"`), 오늘 날짜(`aria-current="date"`), 모달 레이블(`aria-labelledby`), 입력 설명(`aria-describedby="phone-hint"`), 상태 알림(`role="status"`, `aria-live="polite"`)을 누락 없이 유지합니다.
- 모든 `<button>`에는 `touch-action: manipulation`을 적용해 모바일 더블탭 지연을 방지합니다.
