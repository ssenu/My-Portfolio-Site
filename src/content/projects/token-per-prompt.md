---
title: { ko: "token-per-prompt", en: "token-per-prompt" }
summary: { ko: "질문 하나가 토큰을 얼마나 썼는지 보여주는 Claude Code 플러그인", en: "A Claude Code plugin that shows how many tokens each prompt cost" }
thumbnail: /images/projects/token-per-prompt/overview.png
images:
  - /images/projects/token-per-prompt/overview.png
github: https://github.com/ssenu/token-per-prompt
tech: [Python, Claude Code Plugin, Hooks, TDD]
period: "2026.07"
members: { ko: "박찬우", en: "Chanwoo Park" }
featured: true
order: 7
---

<!-- ko -->
## 개요

**token-per-prompt** — 질문 하나가 토큰을 얼마나 썼는지 보여주는 Claude Code 플러그인.

Claude Code는 화면에 현재 컨텍스트 창 크기를, 사용량 대시보드는 세션 누적량이나 요금제 사용률(%)을 보여줍니다. 하지만 "방금 그 질문 하나가 얼마나 썼는지"는 어디에도 나오지 않습니다. 어떤 질문이 비싸고 어떤 질문이 싼지 알 수 없으니, 5시간 사용 한도가 어디서 새는지도 알기 어려웠습니다.

그래서 **질문(턴) 단위 토큰 사용량**을 답변 바로 아래, 화면 하단 상태줄, 세션 전체 리포트 표 세 곳에 보여주는 플러그인을 만들었습니다. 대화 기록 파일(transcript)만 읽어 100% 로컬에서 동작하고, 모델을 호출하지 않아 **토큰을 전혀 소모하지 않으며**, 외부 라이브러리 없이 파이썬 표준 라이브러리만으로 macOS·Windows 모두에서 돌아갑니다.

가장 고민한 부분은 "5시간 리밋의 약 N%" 계산입니다. 서버가 알려주는 실제 사용률은 1% 단위라 질문 하나(보통 1% 미만)를 표시하기엔 너무 거칩니다. 그래서 사용률이 Δ% 오르는 동안 쓴 토큰 T로 실제 리밋을 **T ÷ (Δ/100)으로 역산**하고, 이를 지수평활로 계속 갱신해 토큰 기반의 세밀함과 실제 값의 정확도를 함께 얻도록 했습니다. 이후 새 세션에서도 학습된 보정값을 이어 쓰도록 개선했는데, 이 작업은 설계서와 작업 계획서를 쓴 뒤 TDD로 구현했습니다.

설치: `claude plugin marketplace add ssenu/token-per-prompt`

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| 답변 아래 기록 (훅) | 매 답변이 끝나면 그 질문의 출력·새 컨텍스트·캐시읽기 토큰과 5시간 리밋 대비 %를 한 줄로 고정 기록. Stop 훅으로 동작 |
| 실시간 상태줄 | 화면 하단에 현재 턴 값을 실시간 표시. 질문마다 0으로 리셋 후 단계별로 오르고, 🔄 진행중 / ✅ 완료로 상태 구분 |
| 리포트 표 | `/token-report`로 현재 세션의 모든 질문을 시각·출력·새 컨텍스트·5시간%·질문 요약 표로 출력, 합계 포함 |
| 설정 마법사 | `/token-setup`으로 표시 위치·표시 수준·요금제(pro/max5/max20)·테마·새로고침 주기를 묻고 settings.json 배선까지 자동 처리 |
| 토큰 종류 구분 | 출력(가장 비쌈)·새 컨텍스트(캐시 쓰기)·캐시읽기(정가의 약 10%)를 나눠 표시. 실질 소비 = 출력 + 새 컨텍스트 |
| 5시간 리밋 자동보정 | 서버 실측 사용률 변화와 그동안 쓴 토큰으로 실제 리밋을 역산, 지수평활로 갱신. 서버 조회는 5분 캐시, 토큰 소모 0 |
| 보정값 이어쓰기 | 학습된 리밋을 세션·5시간 윈도우를 넘어 유지. 이번 세션에서 재확인되기 전까지 `(보정중)` 마커 표시 |
| 자연어 호출 | "토큰 사용량 표 보여줘", "토큰 스킬 설정해줘" 같은 말로도 스킬이 동작 |

## 느낀점

Claude Code를 막 사용하기 시작할 때 만들어 본 프로그램입니다. Pro 요금제로 바이브 코딩을 배우면서 가장 먼저 필요성을 느낀 부분이 토큰 관리였습니다. 그러기 위해 제가 입력하는 프롬프트와 Claude Code가 출력하는 결과가 얼마만큼의 토큰을 소모하는지 알고 싶었고, 그 궁금증을 직접 도구로 만들어 해결한 프로젝트입니다.

다른 사람들이 만든 대시보드는 세션 총량만 보여줘서, "질문 하나의 비용"이라는 빈자리를 찾아 채웠다는 점이 가장 뿌듯했습니다. 또한 이 과정에서 Claude Code의 훅, 상태줄, 플러그인, 마켓플레이스 구조를 다뤄 보며 이 생태계에 대한 이해도를 높일 수 있었습니다.

<!-- en -->
## Overview

**token-per-prompt** — a Claude Code plugin that shows how many tokens a single prompt used.

Claude Code shows the current context-window size, and usage dashboards show session totals or plan usage (%). But nowhere does it tell you "how much did that one prompt just cost?" Without knowing which prompts are expensive, it was hard to tell where the 5-hour usage limit was draining.

So I built a plugin that shows **per-prompt (per-turn) token usage** in three places: right under each answer, in the status line, and in a session-wide report table. It runs 100% locally by reading only the transcript file, **consumes zero tokens** since it never calls a model, and uses only the Python standard library on macOS and Windows.

The trickiest part was the "≈N% of the 5-hour limit" figure. The server reports actual usage only in 1% steps — far too coarse for a single prompt (usually under 1%). Instead, I **back-calculate the real limit as T ÷ (Δ/100)** from the tokens T spent while usage rose by Δ%, and keep refining it with exponential smoothing — combining token-level granularity with real-world accuracy. A later improvement carries the learned value over to new sessions; for that I wrote a spec and work plan first, then implemented it test-first.

Install: `claude plugin marketplace add ssenu/token-per-prompt`

## Features

| Feature | Description |
| --- | --- |
| Per-answer record (hook) | After each answer, a fixed one-line record of output / new-context / cache-read tokens and % of the 5-hour limit, via a Stop hook |
| Live status line | Current turn's values in real time; resets to 0 per prompt and climbs step by step, with 🔄 in progress / ✅ done |
| Report table | `/token-report` lists every prompt in the session — time, output, new context, 5-hour %, prompt summary — with totals |
| Setup wizard | `/token-setup` asks for placement, detail level, plan (pro/max5/max20), theme, and refresh rate, then wires settings.json |
| Token types | Output (most expensive), new context (cache write), and cache read (~10% of list price) shown separately; real cost = output + new context |
| 5-hour limit calibration | Back-calculates the real limit from server-measured usage changes and tokens spent, smoothed exponentially; server queries cached 5 minutes, zero tokens |
| Carry-over calibration | Learned limit persists across sessions and 5-hour windows, marked `(calibrating)` until re-confirmed in the current session |
| Natural language | Also triggered by phrases like "show my token usage table" |

## Takeaways

I built this when I had just started using Claude Code. Learning vibe coding on the Pro plan, the first thing I felt I needed was token management — I wanted to know how many tokens my prompts and Claude Code's outputs actually consumed, and I answered that curiosity by building the tool myself.

Existing dashboards only showed session totals, so I'm proudest of finding and filling that gap: "the cost of a single prompt." Working with Claude Code's hooks, status line, plugins, and marketplace along the way also deepened my understanding of the ecosystem.
