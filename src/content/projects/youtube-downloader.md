---
title: { ko: "YouTube 다운로더", en: "YouTube Downloader" }
summary: { ko: "URL 붙여넣고 버튼 한 번으로 영상·MP3를 내려받는 Windows 데스크톱 앱", en: "A Windows desktop app that downloads videos or MP3s from a pasted URL in one click" }
thumbnail: /images/projects/youtube-downloader/icon.png
images:
  - /images/projects/youtube-downloader/icon.png
  - /images/projects/youtube-downloader/main.png
github: https://github.com/ssenu/Youtube-Downloader
tech: [Python, PyQt6, yt-dlp, ffmpeg, PyInstaller]
period: "2026.09"
members: { ko: "박찬우", en: "Chanwoo Park" }
featured: true
order: 2
---

<!-- ko -->
## 개요

**YouTube 다운로더** — URL을 붙여넣고 버튼 한 번으로 영상이나 MP3를 내려받는 Windows 데스크톱 앱.

강의 영상처럼 반복해서 받는 콘텐츠를 매번 명령줄 도구로 내려받는 게 번거로워서, 클릭 몇 번으로 저장할 수 있는 GUI 프로그램을 만들었습니다. 처음에는 영상 한 개를 받는 단순한 앱이었지만, 주소를 여러 개 걸어두고 자리를 비울 수 있는 **추출 목록(순차 다운로드 큐)**, 강의·팟캐스트를 들을 수 있는 **MP3 음성 추출**까지 단계적으로 확장했습니다.

PyQt6로 화면을 만들고, 다운로드는 yt-dlp를 명령어로 실행하는 대신 **파이썬 라이브러리로 직접 불러와** 진행률을 숫자로 받았습니다. 덕분에 출력 텍스트를 파싱할 필요가 없고, exe 안에 yt-dlp를 따로 동봉하지 않아도 됩니다. 영상·음성 병합과 MP3 변환은 번들 ffmpeg로 처리하고, 최종 결과물은 PyInstaller로 설치 없이 바로 실행되는 **단일 exe**로 배포했습니다.

기능을 추가할 때마다 설계서와 구현 계획서를 먼저 쓰고 진행했습니다(단일 다운로드 → 추출 목록 → MP3 추출). 화면과 로직을 분리해 테스트 105개로 검증했고, 커밋 38건으로 마무리했습니다.

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| 간단한 입력 | 영상 주소·파일 이름(비우면 원본 제목)·화질(최고화질/1080p/720p/480p, 기본 1080p)·저장 위치만 정하고 `추출` |
| 추출 목록 (순차 큐) | `추출`을 누를 때마다 오른쪽 목록에 작업이 쌓이고 한 번에 하나씩 순서대로 다운로드. 대기 중 · 추출 중 · 완료 요약 표시 |
| 행별 제어 | ×로 대기 작업 제거·진행 중 작업 취소. 완료 행을 더블클릭하면 탐색기에서 그 파일을 선택한 채 열림. 실패 사유는 툴팁으로 표시 |
| MP3 음성 추출 | 화질 드롭다운에서 MP3 320/192/128kbps 선택. 음성만 받아 고정 비트레이트 MP3로 변환하고 제목·아티스트·날짜 태그 기록 |
| 단계 표시 | 영상·음성을 따로 받아 진행률이 두 번 0→100%가 되는 문제를, 진행바는 하나로 두고 단계를 상태 문구로 분리해 해결 |
| 안전한 취소 | 다운로드는 별도 스레드(QThread)에서 실행해 앱이 멈추지 않음. 취소 시 받다 만 파일과 변환 직후의 .mp3까지 정리 |
| 단일 exe 배포 | PyInstaller로 yt-dlp·ffmpeg까지 포함한 실행 파일 하나. 설치 없이 바로 실행 |

## 느낀점

유튜브의 강의를 내려받기 위해 직접 만든 프로그램입니다. 그래서 처음부터 지금의 프로그램을 계획하고 설계해서 만든 것이 아니라, 쓰면서 필요한 기능이 생기거나 불편한 점이 생길 때마다 기능을 하나씩 덧붙여 나갔습니다.

처음엔 단순히 영상만 받았지만, 이 프로그램을 만든 목적에는 맞지 않았습니다. Google의 NotebookLM에 소스로 넣기 위해 만들었는데, 영상으로 받아 소스로 넣으면 용량 제한에 걸리는 불편함이 있었습니다. 그래서 나중엔 MP3 형식으로 음성만 받을 수 있게 했고, 여러 영상과 음성을 받기 위해 목록 큐를 만들어 차례대로 내려받을 수 있게 했습니다.

<!-- en -->
## Overview

**YouTube Downloader** — a Windows desktop app that downloads a video or MP3 from a pasted URL with one click.

Downloading lecture videos and other recurring content with a command-line tool every time got tedious, so I built a GUI that saves them in a few clicks. It started as a simple single-video downloader and grew in steps: an **extraction list (sequential download queue)** so you can line up several URLs and walk away, and **MP3 audio extraction** for listening to lectures and podcasts.

The UI is PyQt6, and instead of shelling out to yt-dlp, I **import it as a Python library** and receive progress as numbers — no output parsing, and no separate yt-dlp binary bundled in the exe. Video/audio merging and MP3 conversion use a bundled ffmpeg, and the result ships as a **single exe** via PyInstaller that runs without installation.

Each feature started with a spec and implementation plan (single download → extraction list → MP3 extraction). Separating UI from logic let me verify it with 105 tests, closing at 38 commits.

## Features

| Feature | Description |
| --- | --- |
| Simple input | Just a URL, file name (blank = original title), quality (best/1080p/720p/480p, default 1080p), and save folder, then `Extract` |
| Extraction list (queue) | Each `Extract` adds a job to the list on the right; jobs download one at a time in order, with a waiting · extracting · done summary |
| Per-row control | × removes a waiting job or cancels a running one; double-click a finished row to reveal the file in Explorer; failure reasons in tooltips |
| MP3 extraction | Choose MP3 320/192/128 kbps from the quality menu; downloads audio only, converts to constant-bitrate MP3, and writes title/artist/date tags |
| Stage display | Separate video and audio streams make progress run 0→100% twice; solved with a single progress bar plus stage text |
| Safe cancel | Downloads run on a separate thread (QThread) so the app never freezes; cancelling cleans up partial files and a just-converted .mp3 |
| Single exe | One PyInstaller executable bundling yt-dlp and ffmpeg — runs without installation |

## Takeaways

I built this to download YouTube lectures for myself. So rather than planning the current app from the start, I added features one at a time whenever a need or annoyance came up while using it.

At first it only downloaded video, which didn't fit why I made it: I wanted to feed lectures into Google's NotebookLM as sources, but full videos hit its size limits. So I added audio-only MP3 downloads, and then a queue to download several videos and audio files in sequence.
