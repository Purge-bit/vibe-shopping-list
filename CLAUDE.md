# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`shopping-list.html` — 단일 파일 쇼핑 리스트 웹 앱. 외부 의존성 없음 (Google Fonts CDN 제외). 브라우저에서 직접 열면 동작.

## Running

파일을 브라우저로 열기:
```
start shopping-list.html   # Windows
open shopping-list.html    # macOS
```

빌드/컴파일 단계 없음. 서버 불필요.

## Architecture

단일 HTML 파일 구조:
- **CSS** (`<style>`) — CSS 변수 기반 다크 테마, 애니메이션 포함
- **HTML** (`<body>`) — 헤더, 통계 바, 진행 바, 입력 영역, 리스트, 빈 상태
- **JS** (`<script>`) — `items` 배열 상태, `render()` 전체 재렌더, `localStorage`로 영속화

상태 관리: `items` 배열 → 조작 후 `save()` → `render()` 순서.  
이벤트는 `listEl`에 단일 위임(`data-action`, `data-idx` 속성 활용).
