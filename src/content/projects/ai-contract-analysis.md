---
title: { ko: "AI 계약서 분석", en: "AI Contract Analysis" }
summary: { ko: "서명하기 전에 위험 조항만 콕 짚어주는 웹 서비스 — 미래내일 일경험 8주 팀 프로젝트", en: "A web service that pinpoints risky clauses before you sign — 8-week team project" }
thumbnail: /images/projects/ai-contract-analysis/landing.png
images:
  - /images/projects/ai-contract-analysis/landing.png
  - /images/projects/ai-contract-analysis/report.png
  - /images/projects/ai-contract-analysis/steps.png
github: https://github.com/4thIS/ai-contract-analysis-project
demo: https://4this-ai-contract.4this.kr/
tech: [Claude API, RAG, pgvector, bge-m3, Vue, TypeScript, Python]
period: "2026.07.06 ~ 2026.08.30"
members: { ko: "박찬우, 이우진, 봉준표, 박효민", en: "Chanwoo Park, Woojin Lee, Junpyo Bong, Hyomin Park" }
featured: true
order: 2
---

<!-- ko -->
## 개요

**AI 계약서 분석** — 서명하기 전에 위험 조항만 콕 짚어주는 웹 서비스.

2026년 7월 6일부터 8월 30일까지 8주 동안 진행한 미래내일 일경험 프로젝트형 팀 프로젝트입니다. 우진(팀장·프론트엔드)·준표(인프라·인증·DB)·효민(분석 API)·찬우(AI 연결·프롬프트·RAG) 4인이 영역을 나눠 만들었습니다.

계약 분쟁 대부분은 내용을 충분히 이해하지 못한 채 서명하면서 시작됩니다. 한국소비자원 집계로 2022년부터 2024년 7월까지 웨딩박람회 피해구제 444건 중 97.9%가 계약 관련이었고, 사회초년생·프리랜서·임차인처럼 법률 지식이 부족한 쪽이 특히 취약합니다. 그렇다고 계약서마다 전문가에게 검토를 맡기기에는 비용과 접근성의 벽이 있습니다.

그래서 계약서(PDF·사진·텍스트)를 올리면 근로·프리랜서·부동산·서비스 중 어떤 계약인지 판별하고, 조항 단위로 나눠 위험·주의·안전을 매기고, 왜 불리한지와 어떻게 고쳐 달라고 할지를 관련 법령과 함께 보여주는 서비스를 만들었습니다. 법률자문이 아니라 참고용 보조분석 도구라는 성격을 지키기 위해 "무효입니다"처럼 단정하지 않고, 특정 전문가를 연결하는 대신 어느 분야에 물어봐야 하는지만 안내하며, 면책 고지를 모든 화면에 둡니다.

저는 **AI 연결·프롬프트·RAG**를 맡았습니다. 분석은 Claude API 단일 경로로 두고 CI는 mock 프로바이더로 돌려 비용과 키 노출을 없앴고, 구조화 출력(JSON 스키마) 프롬프트와 조항 분할기를 만들었습니다. 근거 법령은 근로기준법·주택임대차보호법·약관규제법·민법·저작권법 36개 조문을 로컬 bge-m3 임베딩 + pgvector 하이브리드 검색으로 조항마다 주입하고, 모델이 받지 않은 조문을 인용하면 코드가 걸러냅니다. 품질은 가공 계약서 18건·113조항 골든셋으로 쟀는데, Claude Sonnet 5 기준 **위험 조항 재현율 97.2%, F1 88.6%, 등급 일치율 83.3%**였습니다(1회 측정). 개발은 4인이 각자 브랜치에서 PR만 만들고 팀장이 머지하는 방식으로, Claude Code와 협업 헌법(CLAUDE.md)을 두고 진행해 커밋 444건·PR 100건·테스트 약 560개로 마감했습니다.

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| 계약서 업로드 | PDF·사진 여러 장(페이지 순서대로)·붙여넣은 텍스트. 사진과 스캔 PDF는 Claude 비전 OCR로 글자 추출. 원본 파일은 분석 직후 삭제하고 결과만 보관 |
| 유형 판별·조항 분할 | 근로·프리랜서·부동산·서비스·기타를 자동 판별. '제N조'뿐 아니라 1. / ① / (1) / 가. 같은 번호 체계도 인식해 조항 단위로 나눔 |
| 조항별 판정 | 조항마다 위험·주의·안전 플래그 + 위험 사유 + 개선 제안(현재 조항 ↔ 수정 조항 대비) + 관련 법령. 플래그는 아이콘·텍스트·색 3중 표기 |
| 근거 법령 (RAG) | 36개 법 조문을 로컬 bge-m3 임베딩 + pgvector 벡터·어휘 하이브리드 검색으로 찾아 프롬프트에 주입. 조항이 외부 임베딩 API로 나가지 않음. 주어지지 않은 조문을 인용하면 코드가 제거 |
| 안전도 | 0~100점, 높을수록 안전. 점수를 저장하지 않고 플래그 카운트에서 매번 계산(위험×3 · 주의×1). 핵심 범주(해고·보증금·지재권·위약금) 위험은 즉시 경고 배너 |
| 자문 도우미 | 특정 전문가를 연결하지 않고, 위험·주의 조항이 있을 때 어느 분야(노무사·변호사 등)에 물어야 하는지만 안내 |
| 진행률·리포트 | 서버가 실제로 센 조항 수로 진행률 표시(경과 시간 추정 없음). 결과는 브라우저 인쇄로 PDF 저장 |
| 보관함·계정 | 이메일 인증 가입 + Google·Kakao 로그인, httpOnly 쿠키 세션. 결과 보관·삭제, 본인 외 열람 불가 |
| 품질 평가 | 가공 골든셋 18건·113조항으로 precision/recall·등급 일치율을 재는 하네스. CI는 mock으로 실 LLM을 호출하지 않음 |

## 느낀점

이번 프로젝트는 팀 프로젝트 전 과정을 Claude Code 기반의 바이브 코딩 환경에서 진행한 첫 경험이었습니다. 이전에는 간단한 개발이나 자동화 작업에만 에이전트형 AI를 활용해 왔기 때문에, 4명의 팀원이 각자 독립된 개발 환경에서 AI와 함께 개발을 이어가는 방식은 새로운 도전이었습니다.

개발 도중 AI의 작업 속도와 범위가 제 통제를 벗어난다고 느낀 순간들이 있었습니다. 제가 미처 인지하지 못한 문제를 AI가 먼저 해결하거나, 제 생각이 정리되기도 전에 구현이 끝나 있는 경우가 그랬습니다. 이런 경험을 거치며 두 가지를 배웠습니다.

첫째, AI가 빠르게 나아갈수록 프로젝트의 진행 상황과 방향성을 제가 이해하기 쉬운 방식으로 꾸준히 점검하고 짚고 넘어가야 한다는 점입니다. 둘째, AI를 제 통제 안에서 활용하려면 기획 단계에 충분히 공을 들이고, 명확한 지시와 정해진 개발 순서를 따라야 한다는 점입니다.

결국 AI와의 협업에서 중요한 것은 AI의 능력 자체보다, 그 흐름을 주도하고 이해하는 개발자의 역할이라는 것을 깨달을 수 있었습니다.

<!-- en -->
## Overview

**AI Contract Analysis** — a web service that pinpoints the risky clauses before you sign.

An 8-week team project (July 6 – August 30, 2026) in the Future-Work Experience program. Four of us split the work: Woojin (lead, frontend), Junpyo (infra, auth, DB), Hyomin (analysis API), and me (AI integration, prompts, RAG).

Most contract disputes start with signing something not fully understood. Per the Korea Consumer Agency, 97.9% of 444 wedding-fair relief cases (2022 – July 2024) were contract-related, and people with little legal knowledge — new grads, freelancers, tenants — are especially exposed. Yet expert review for every contract is costly and hard to reach.

So we built a service where you upload a contract (PDF, photos, or text); it identifies the contract type (employment, freelance, real estate, service), splits it into clauses, flags each as risky / caution / safe, and explains why it's unfavorable and how to ask for a fix — alongside the relevant statutes. To stay an assistive reference rather than legal advice, it never makes absolute claims like "this is void," points you to the right field of expert instead of a specific one, and shows a disclaimer on every screen.

I owned **AI integration, prompts, and RAG**. Analysis runs through a single Claude API path, with CI on a mock provider to eliminate cost and key exposure; I built the structured-output (JSON schema) prompts and the clause splitter. For grounding, 36 articles from the Labor Standards Act, Housing Lease Protection Act, Standardized Contracts Act, Civil Act, and Copyright Act are retrieved per clause via local bge-m3 embeddings + pgvector hybrid search, and any citation of an article the model wasn't given is stripped by code. On a golden set of 18 synthetic contracts / 113 clauses, Claude Sonnet 5 scored **97.2% recall on risky clauses, F1 88.6%, and 83.3% grade agreement** (single run). Everyone worked on their own branch and opened PRs for the lead to merge, guided by Claude Code and a shared collaboration charter (CLAUDE.md) — closing with 444 commits, 100 PRs, and ~560 tests.

## Features

| Feature | Description |
| --- | --- |
| Upload | PDF, multiple photos (in page order), or pasted text. Photos and scanned PDFs go through Claude vision OCR. Originals are deleted right after analysis; only results are kept |
| Type detection & splitting | Auto-detects employment / freelance / real estate / service / other. Recognizes "Article N" plus 1. / ① / (1) / 가. numbering to split into clauses |
| Per-clause verdicts | Risky / caution / safe flag + why + suggested revision (current ↔ revised side by side) + related statutes. Flags shown by icon, text, and color |
| Statute grounding (RAG) | 36 statute articles retrieved with local bge-m3 embeddings + pgvector vector/lexical hybrid search and injected into the prompt. Clauses never leave for an external embedding API. Citations of articles not provided are removed by code |
| Safety score | 0–100, higher is safer; computed from flag counts each time (risky×3, caution×1), never stored. Risks in core categories (dismissal, deposit, IP, penalty) trigger an instant warning banner |
| Advisory guide | Instead of connecting a specific expert, tells you which field (labor attorney, lawyer, etc.) to ask when risky or caution clauses exist |
| Progress & report | Progress based on clauses actually counted by the server (no time estimates). Results saved to PDF via browser print |
| Library & accounts | Email-verified sign-up + Google/Kakao login, httpOnly cookie sessions. Save and delete results; visible only to the owner |
| Quality evaluation | Harness measuring precision/recall and grade agreement on 18 synthetic contracts / 113 clauses. CI uses a mock and never calls a real LLM |

## Takeaways

This was my first team project run end to end in a Claude Code–based vibe-coding environment. I had only used agentic AI for small builds and automation before, so four teammates each developing alongside AI in independent environments was a new challenge.

At times the AI's speed and scope felt beyond my control — it solved problems I hadn't noticed yet, or finished implementing before my thinking had settled. That taught me two things. First, the faster the AI moves, the more I need to regularly check the project's progress and direction in a form I can easily follow. Second, keeping the AI within my control means investing heavily in planning and following clear instructions and a fixed development order.

In the end, what matters in collaborating with AI is not the AI's raw capability but the developer's role in leading and understanding the flow.
