<p align="center"><img src="LeagueTalk-Icon.png" width="140" alt="리그톡 아이콘"></p>

<h1 align="center">리그톡</h1>

<p align="center">FM27 세이브를 읽어 내 리그 감독들이 떠드는 가상 단톡방을 보여주는 팬 제작 앱</p>

<p align="center"><b><a href="https://github.com/protractor7270/fm27-manager-chat/releases/latest/download/LeagueTalk-Mac.zip">맥용 다운로드</a></b> · <b><a href="https://github.com/protractor7270/fm27-manager-chat/releases/latest/download/LeagueTalk-Windows.zip">윈도우용 다운로드</a></b></p>

## 이런 게 됩니다

* 경기 결과, 이적, 경질, 순위 변동을 보고 감독들이 알아서 떠듭니다
* 나도 감독으로 대화에 낄 수 있습니다
* 감독 프로필을 눌러 1대1로 얘기할 수 있습니다. 둘의 대화는 다른 감독들이 모릅니다
* 경질된 감독은 일주일쯤 남아 신세 한탄을 하다가 인사하고 나가고, 새 감독이 오면 들어옵니다
* 리그를 옮기면 새 리그 단톡방에 초대됩니다
* 말투는 존댓말, 반말, 매운맛 중에 고릅니다. 매운맛은 욕설이 나오고 감독 이름과 사진이 숨겨집니다. 1대1 채팅은 매운맛에서 쓸 수 없습니다
* 페이스팩이 있으면 감독 사진이 프로필로 뜹니다
* 밝은 화면과 어두운 화면 중에 고를 수 있습니다

## 필요한 것

* Football Manager 27
* 애플 실리콘 맥(M1 이상) 또는 윈도우 10, 11 (64비트)
* 아래 AI 중 하나

| AI | 연결 방법 | 비용 (2026년 12월 기준) |
|---|---|---|
| Gemini | 구글 계정 (Antigravity CLI) | **무료 가능.** 무료는 사용량이 일주일마다 채워집니다 |
| Gemini | API 키 (만 18세 이상) | **무료 등급 있음.** 횟수 제한이 있습니다 |
| ChatGPT | ChatGPT 계정 (Codex) | Plus(월 20달러)부터 권장. 무료 요금제는 아주 제한적이라 안 될 수 있습니다 |
| Claude | API 키 | 쓴 만큼 유료. Claude 구독과는 별개입니다 |

구독이 없다면 Gemini부터 해보세요.

## 설치

### 맥

1. 압축을 풀고 LeagueTalk.app을 응용 프로그램 폴더로 옮깁니다. 한국어 맥에서는 "리그톡"으로 보입니다
2. 앱을 엽니다. "확인되지 않은 개발자" 경고가 뜨면 닫습니다
3. 맥의 시스템 설정 → 개인정보 보호 및 보안에서 "그래도 열기"를 누릅니다

### 윈도우

1. 압축을 먼저 풉니다. 압축을 풀지 않고 열면 실행되지 않습니다
2. LeagueTalk.exe를 엽니다. "Windows의 PC 보호" 창이 뜨면 추가 정보 → 실행을 누릅니다

앱을 열면 AI 연결 → 세이브 연결 → 리그 확인 순서로 안내하고, 마치면 단톡방이 열립니다.

## 자동 저장을 켜주세요

게임이 저장될 때마다 새 소식을 읽습니다. 게임 환경 설정에서 자동 저장을 켜고, 간격은 매일을 권장합니다. 경기 직후 반응을 바로 보고 싶으면 경기 후로 바꾸세요.

> [!WARNING]
> **매일로 두면 AI를 많이 씁니다.** 저장될 때마다 새 대화가 만들어져 연결한 AI 계정의 사용량이나 API 요금이 빨리 늘어납니다. AI를 많이 쓰고 싶지 않다면 간격을 **매주**로 바꾸거나, 앱 설정에서 **자동 수다**를 꺼주세요. 오늘 AI를 몇 번 불렀는지도 설정에 나옵니다.

## 개인정보와 비용

* 앱은 무료지만, 대화는 연결한 AI 계정의 사용량이나 API 요금을 씁니다
* 세이브 파일은 읽기만 하고 수정하지 않으며, 컴퓨터 밖으로 보내지 않습니다
* 대화를 만들 때 세이브에서 뽑은 리그 소식, 최근 대화, 1대1 채팅, 직접 넣은 기사와 스크린샷은 연결한 AI 회사로 전송됩니다
* API 키는 내 컴퓨터에만 암호화해 저장합니다
* 감독 사진과 "나와의 채팅" 메모는 전송하지 않습니다

## 알림

시험판이라 버그가 있을 수 있고, FM27 업데이트에 따라 세이브를 못 읽을 수 있습니다. 문제가 생기면 [Issues](https://github.com/protractor7270/fm27-manager-chat/issues)에 남겨주세요.

대화는 모두 AI가 지어낸 가상의 내용이며 실제 인물의 발언이 아닙니다. Sports Interactive, SEGA, OpenAI, Google, Anthropic과 관련이 없는 개인 제작 앱입니다.

## 사용한 오픈소스

[fmsave](https://pypi.org/project/fmsave/) (MIT, Randal S. Olson), [Pyodide](https://pyodide.org) (MPL 2.0), Python 표준 라이브러리 (PSF), [Electron](https://www.electronjs.org) (MIT)

라이선스 전문은 앱과 함께 받는 licenses 폴더에 있습니다.
