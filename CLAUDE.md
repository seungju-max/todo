# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트
"todo list" 웹앱 — 비개발자 1인이 혼자 쓰는 작은 할 일 관리 앱.
할 일을 적고, 마감일을 화면 강조로 챙기며, 중요·완료 상태로 정리한다.
제품 요구사항은 `PRD.md`에 정리되어 있으니 기능 변경 전 먼저 참고할 것.

## 핵심 규칙 (반드시 준수)
- **데이터는 브라우저 localStorage에만 저장한다. 서버·DB·외부 API 없음.**
- **파일은 `index.html` 하나로 단순하게 유지한다.** (HTML+CSS+JS 인라인, 빌드 도구·의존성 없음)
- **화면에 보이는 글자는 모두 한국어로 쓴다.** (코드 변수·함수명은 영어, 주석은 한국어)

## 범위 (이번엔 만들지 않음)
- 로그인 / 계정 / 다중 사용자
- 데이터 공유 / 서버·클라우드 동기화 / 여러 기기 연동
- 통계 / 차트
- 그 외 `PRD.md`의 "이번엔 안 만들 것" — **브라우저 알림·푸시(리마인더는 화면 강조로만)**, 마감 시간(날짜까지만), 반복 일정, 하위 작업, 태그, 첨부, 휴지통 등

## 작업 방식
- **큰 변경 전에는 먼저 계획을 말로 설명한 뒤 진행한다.** (사용자 확인 후 코딩)

## 구조 / 아키텍처
단일 페이지 앱. `index.html` 하나에 모든 것이 들어 있으며, `<script>` 안이 다음 흐름으로 구성된다:
- **데이터 계층**: `loadData()` / `saveData()` 가 localStorage 키 `todoList`(JSON 배열)와 동기화. 메모리 상태는 전역 `todos` 배열.
- **할 일 1건 형태**: `{ id, title, done, dueDate, important, createdAt, updatedAt }`
  - `dueDate`: `YYYY-MM-DD` (시간 없음) 또는 빈 문자열
  - `updatedAt`: 수정 시각 ISO → 목록에 "수정: MM-DD HH:mm"으로 표시. **모든 변경(추가·완료 토글·중요 토글·수정) 시 `updatedAt`을 갱신**한다.
- **렌더링**: 모든 화면 갱신은 단일 `render()` 함수가 담당. 전역 상태(`filter`, `sortBy`, `todos`)를 읽어 필터→정렬 후 목록을 다시 그린다. **상태를 바꾼 뒤에는 반드시 `saveData()` → `render()` 순서로 호출.**
- **정렬 우선순위 (고정 규칙)**: ① 미완료 먼저 → ② 중요(별) 먼저 → ③ 선택 기준(`due` 마감일 빠른 순·마감없음 뒤 / `updated` 최근 수정순 / `created` 추가순). 정렬 로직을 바꿀 때 이 우선순위를 깨지 않도록 주의.
- **마감 강조 = 리마인더**: `dayDiff(dueDate)`로 오늘과의 일수 차를 구해 `dueBadge()`가 배지를 만든다 — 미완료이며 지남=⚠️(빨강), 당일=⏰(주황), 이후=D-n(파랑). 완료 항목은 긴급 강조 없이 흐리게.
- **이벤트 연결**: 버튼·체크박스는 인라인 `onclick`/`onchange`로 전역 함수(`addTodo`, `toggleDone`, `toggleImportant`, `removeTodo`, `openEdit`, `submitEdit`, `onFilter`, `onSort`)를 호출한다. 새 동작도 이 패턴을 따른다.
- 사용자 입력은 `escapeHtml()`로 이스케이프해 화면에 표시한다.

## 실행 / 확인
- 실행: `index.html`을 브라우저로 열면 됨. 빌드·서버 불필요.
- 변경 후 점검: 별도 테스트 프레임워크 없음. 스크립트 문법은 Node로 빠르게 검사 가능 —
  `<script>` 내용을 추출해 `new Function(code)`로 파싱하면 문법 오류를 잡을 수 있다.
