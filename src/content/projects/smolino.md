---
title: 'Smolino'
description: 'Claude Code가 지금 무엇을 하는지 책상 위 작은 화면으로 보여 주는 기기'
kind: side
role: '기획·개발'
startDate: 2026-12-14
stack: ['ESP32-S3', 'ESP-IDF', 'PlatformIO', 'Electron', 'TypeScript']
links: { repo: 'https://github.com/smolsmith/smolino' }
featured: true
---

Smolino는 Claude Code의 상태를 보여 주는 480×480 화면의 책상 기기입니다. 쉬는지, 작업 중인지, 제 답을 기다리는지에 따라 화면 속 캐릭터가 움직이고, 사용량 화면에서는 5시간 한도와 7일 한도를 볼 수 있습니다.

## PC 밖으로 꺼내 보고 싶었다

계기는 [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk)라는 오픈소스였습니다. 직접 써 보니 PC 위에서 동작하는 것보다 다마고치처럼 외부 기기와 연동되면 더 재미있겠다는 생각이 들었습니다.

그래서 세워 놓을 수 있는 몸체, 작은 컬러 화면, 스피커, 블루투스, USB 연결, 버튼 두세 개를 조건으로 개발용 보드를 찾았고, Waveshare의 ESP32-S3-Touch-AMOLED-2.16을 골랐습니다.

## 승인 버튼은 일단 뺐다

기기에서 승인이나 거부를 하려면 무엇을 고르는지 화면에 보여 줘야 합니다. 그런데 상황에 따라 보여 줄 내용이 많아져서 작은 화면에 담기에는 무리가 있었고, 일단 이 부분은 빼고 상태를 보여 주는 데 집중했습니다.

## 훅에서 보드까지

Claude Code의 훅과 상태 표시줄이 이벤트를 넘기면, 메뉴 막대 앱이 받아 USB로 보드에 전달합니다.

```text
Claude Code ── 훅, 상태 표시줄 ──▶ Smolino 앱(메뉴 막대) ── USB ──▶ 보드
```

이벤트는 로컬 소켓으로만 오가고, 보드는 네트워크에 연결되지 않습니다. 앱이나 보드가 없어도 Claude Code는 그대로 동작합니다. 펌웨어는 Anthropic이 공개한 [claude-desktop-buddy](https://github.com/anthropics/claude-desktop-buddy)를 바탕으로 이 보드에 맞게 옮겼습니다.

무료판의 앱과 펌웨어 소스는 [GitHub](https://github.com/smolsmith/smolino)에 공개했습니다. Smolino는 독립 프로젝트이며 Anthropic이 만들거나 보증하지 않습니다.
