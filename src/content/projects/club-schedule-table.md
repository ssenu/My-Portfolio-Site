---
title: { ko: "동아리 주간 시간표", en: "Club Weekly Schedule" }
summary: { ko: "동아리원들의 반복 일정을 엑셀형 격자에 나란히 놓고 비교하는 웹 앱", en: "A web app that lays club members' recurring weekly schedules side by side on one grid" }
thumbnail: /images/projects/club-schedule-table/board.png
images:
  - /images/projects/club-schedule-table/board.png
  - /images/projects/club-schedule-table/edit.png
github: https://github.com/ssenu/4thIS-schedule-table
tech: [FastAPI, SQLite, Vue 3, Pinia, TypeScript, Docker]
period: "2026.07 ~ 2026.08"
members: { ko: "박찬우", en: "Chanwoo Park" }
featured: true
order: 6
---

<!-- ko -->
## 개요

**동아리 주간 시간표** — 동아리원들의 매주 반복되는 고정 일정을 엑셀형 격자에 나란히 놓고 비교하는 웹 앱.

동아리 모임 시간을 잡으려면 매번 단톡방에서 각자의 수업·알바·강의 시간을 물어보고 일일이 맞춰 봐야 했습니다. 그래서 동아리원이 각자 접속해 고정 일정을 한 번만 등록해 두면, 여러 명의 시간표를 요일별로 나란히 펼쳐 놓고 누가 언제 비는지 한눈에 볼 수 있는 웹 앱을 만들었습니다.

이 서비스에는 날짜 개념이 없습니다. 다루는 정보는 **"어느 요일 몇 시부터 몇 시까지 무슨 일정"** 뿐입니다. 달력이 아니라 반복되는 주간표라는 점에 맞춰 시간을 30분 단위 정수(0=06:00 ~ 36=24:00)로 다뤘고, 덕분에 겹침 검사는 정수 비교 한 줄로, 격자 배치는 CSS Grid의 행 번호로 바로 이어집니다.

백엔드는 FastAPI + SQLite, 프론트엔드는 Vue 3 + Pinia + TypeScript로 만들고 Docker 이미지 하나로 배포했습니다(현재 서비스는 종료). 설계서와 구현 계획서를 먼저 쓴 뒤 진행했고, 커밋 53건·테스트 약 300개(백엔드 183개, 프론트엔드 116개)로 마무리했습니다.

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| 나란히 비교 | 보고 싶은 사람을 여러 명 고르면 요일마다 열이 나뉘어 나란히 표시. 세로 06:00~24:00(30분 36줄), 가로 스크롤 |
| 블록 일정 | 여러 칸에 걸친 일정은 세로로 긴 블록 하나로 그리고 제목은 한 번만 표시. 일정 색은 파스텔 10색 중 선택 |
| 드래그 편집 | 빈 칸을 끌어 점선 상자 생성 → 위아래 끝으로 길이 조절, 가운데를 잡아 다른 요일로 이동 → ⊕로 제목 입력. Ctrl을 누른 채 옮기면 복제 |
| 겹침 방지 | 이미 있는 일정과 자리가 겹치면 빨갛게 바뀌고 놓이지 않음 |
| 3단계 비밀번호 | 입장(동아리 공용) · 개인 4자리(내 일정 수정) · 관리자(전체 수정·입장 설정). 입장 비밀번호 없이는 서버 요청 자체가 막힘 |
| 권한 구분 | 익명은 조회·이름 등록·순서 정리만, 본인은 자기 일정, 관리자는 전부 + 카테고리(학년) 관리 |
| 이름 순서·소속 정리 | 이름을 끌어서 순서와 카테고리를 누구나 바꿀 수 있음. 모바일에서는 길게 눌러 이동, 좁은 화면에서는 이름 목록이 서랍으로 접힘 |
| 보안 | 비밀번호는 bcrypt 해시 저장, 시도 횟수 제한. 환경변수가 없으면 서버가 아예 뜨지 않게 해 게이트 없는 배포를 방지 |
| 백업·이전 | 관리자가 SQLite 온라인 백업으로 DB 파일 하나를 통째로 내려받아 다른 서버로 그대로 옮길 수 있음 |

## 느낀점

동아리원끼리 만나 회의를 해야 하는 경우가 많았는데, 일일이 시간을 물어봐 가며 시간을 맞추는 불편함에서 시작해 만든 웹 사이트입니다.

직관적인 UI/UX를 만드는 데 노력을 기울였습니다. 여러 명을 선택해 시간표를 비교하고, 좌우로 길어지는 시간표 격자를 마우스로 간단히 끌어서 넘기는 등 어색함 없이 부드럽게 작동하는 UX를 고민하고 배울 수 있는 프로젝트였습니다. 제가 생각하는 편리함과 세련됨이 다른 사람에게는 다르게 느껴질 수 있고, 사람마다 편하고 익숙한 UI/UX가 다르듯, 그 차이를 생각하며 웹사이트를 만드는 것의 중요함을 배웠습니다.

<!-- en -->
## Overview

**Club Weekly Schedule** — a web app that lays club members' fixed weekly schedules side by side on a spreadsheet-like grid.

Scheduling a club meeting meant asking everyone in the group chat about their classes, part-time jobs, and lectures, then matching them by hand. So I built an app where each member registers their fixed schedule once, and everyone's timetables spread out side by side by weekday — showing at a glance who is free when.

There is no notion of dates: the only data is **"which weekday, from when to when, doing what."** Fitting the domain of a recurring weekly table rather than a calendar, time is stored as 30-minute integer slots (0 = 06:00 to 36 = 24:00), so overlap checks are a single integer comparison and grid placement maps directly to CSS Grid row numbers.

The backend is FastAPI + SQLite and the frontend Vue 3 + Pinia + TypeScript, shipped as a single Docker image (the service has since been shut down). I wrote a spec and implementation plan first, and closed with 53 commits and ~300 tests (183 backend, 116 frontend).

## Features

| Feature | Description |
| --- | --- |
| Side-by-side view | Pick several people and each weekday splits into columns; 06:00–24:00 vertically (36 rows of 30 min), horizontal scroll |
| Block events | Multi-slot events drawn as one tall block with the title shown once; color chosen from 10 pastels |
| Drag editing | Drag an empty area to create a dashed box → resize from either end, move by the middle to another day → ⊕ to add a title; Ctrl-drag duplicates |
| Overlap guard | Turns red and refuses to drop when it would overlap an existing event |
| Three-tier passwords | Gate (shared by the club) · personal 4-digit (edit your own) · admin (edit all, gate settings); without the gate password even API requests are blocked |
| Permissions | Anonymous: view, register a name, reorder only; owners: their own events; admin: everything plus category (grade) management |
| Name ordering | Anyone can drag names to reorder or recategorize; long-press on mobile; the name list collapses into a drawer on narrow screens |
| Security | bcrypt-hashed passwords with attempt limits; the server refuses to start without required env vars, preventing an ungated deploy |
| Backup & migration | Admin downloads the whole DB file via SQLite online backup and moves it to another server as is |

## Takeaways

The club often needed to meet, and this site started from the hassle of asking everyone's availability one by one.

I put real effort into intuitive UI/UX — comparing several people's timetables and smoothly dragging across a grid that stretches sideways, so nothing feels awkward. I learned that what feels convenient and polished to me can feel different to others, and that building a site means keeping those differences in mind, since everyone has their own familiar UI/UX.
