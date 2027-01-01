---
title: 작은 화면에서 승인·거부를 뺀 이유
description: Claude Code 상태를 보여주는 외부 기기를 만들며 보드를 고르고 기능을 뺀 과정
pubDate: 2027-01-01
tags:
  - smolino
  - claude-code
  - hardware
project: smolino
---

Claude Code의 상태를 보여주는 작은 기기를 만들었습니다. 이름은 Smolino입니다. 보드 화면 속 캐릭터가 Claude Code의 상태를 따라 움직입니다.

다만 이 기기에서 승인이나 거부를 할 수는 없습니다. 선택 사항을 작은 화면에 담기에는 무리가 있어서 일단 뺐거든요.

## PC 밖에 있으면 재미있겠다 싶었습니다

계기는 [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk)라는 오픈소스였습니다. PC 위에서 동작하는 프로그램인데, 써보니 다른 생각이 들더라고요. PC 위가 아니라 다마고치처럼 외부 기기와 연동되면 재미있겠다 싶었습니다.

그래서 보드를 찾기 시작했습니다.

## 조건을 정하고 보드를 찾았습니다

개발용 보드를 찾으면서 정한 조건은 여섯 가지였습니다.

- 세워 놓을 수 있는 몸체
- 작은 컬러 화면
- 스피커
- 블루투스
- USB 연결
- 조작할 수 있는 버튼 2~3개

이 조건에 맞는 것을 찾다 보니 Waveshare ESP32-S3-Touch-AMOLED-2.16을 사게 됐습니다. 화면은 480×480입니다.

비교할 만한 다른 보드는 거의 없었습니다. 더 찾아보려고 해도 제가 생각했던 조건에 이만큼 들어맞는 개발 보드가 없더라고요. 조건이 모두 잘 맞았고, 심지어 위아래를 구분하는 가속도 센서까지 있었습니다.

다만 블루투스는 무료판에 없습니다. 유료와 무료를 나눌 때, USB 케이블로 연결해 쓰는 것은 무료로 하고 블루투스로 무선 동작하는 것은 유료로 하는 게 좋겠다 싶었습니다.

## 승인·거부는 빼고 상태 표시만 했습니다

기기에서 승인이나 거부를 하려면 선택 사항을 화면에 보여줘야 합니다. 그런데 이 내용은 상황에 따라 많아집니다.

화면을 만들어 보고 뺀 것은 아닙니다. 작은 화면에 많은 선택지를 넣는 것은 시험해 볼 것도 없이 무리라고 판단했습니다. 그래서 승인·거부는 일단 빼고, 캐릭터와 사용량 정도만 바로 만들기로 했습니다.

## 공개한 무료판 0.1.0

무료판은 macOS 메뉴 막대 앱과 보드 펌웨어로 되어 있습니다. 캐릭터가 Claude Code의 상태를 따라 움직이고, 사용량 화면에서 5시간 한도와 7일 한도를 볼 수 있습니다.

필요한 것은 세 가지입니다.

- Apple silicon Mac(macOS 13 이상)
- Waveshare ESP32-S3-Touch-AMOLED-2.16 보드와 USB-C 케이블
- Claude Code

앱에 Apple Developer ID 서명이 없어서 처음에는 macOS가 열어 주지 않습니다. 여는 방법은 [README](https://github.com/smolsmith/smolino/blob/main/README.ko.md)에 있습니다.

펌웨어는 Anthropic의 [claude-desktop-buddy](https://github.com/anthropics/claude-desktop-buddy)를 이식한 것입니다. Smolino는 독립 프로젝트이고, Anthropic이 만들거나 보증하지 않습니다.

설치 파일은 [GitHub 릴리스](https://github.com/smolsmith/smolino/releases/tag/v0.1.0)에 있습니다.
