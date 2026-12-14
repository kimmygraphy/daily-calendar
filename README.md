# newsdelivery

매일 밤 한국 및 글로벌 언론사에서 가장 많이 다룬 뉴스 주제 TOP10을 자동으로 수집해 Discord로 보내고, GitHub에 저장해 지난 날짜도 캘린더에서 다시 볼 수 있게 한 뉴스 아카이브입니다.

## 데모
- 웹사이트: https://kimmygraphy.github.io/daily-calendar/
- 디스코드 메세지
  
<img src="doc/discord.jpeg" width="400" alt="Discord 메시지">

- 웹사이트
  
<img src="doc/calendar.jpeg" width="400" alt="웹사이트 캘린더">

## 주요 기능
- **국내 뉴스 TOP10:** 뉴스보이에서 수집
- **해외 뉴스 TOP10:** 해외 언론사 8곳에서 수집, Claude Haiku로 요약·순위화
- **경제 지표:** Yahoo Economics에서 그날의 지표 수집
- **날짜별 조회:** 웹사이트 캘린더에서 지난 날짜의 TOP10과 경제 지표 조회
- **알림:** Discord 메시지로 전송

## 동작 흐름
```
cron-job.org (매일 밤 10시)
  → Python 크롤링 (뉴스보이 / 해외 언론사 / 경제 지표)
  → Claude Haiku 요약·순위 (해외)
  → Discord Webhook 전송
  → GitHub 레포 저장
  → HTML 웹사이트 (캘린더 조회)
```

## 레포 구성
| 레포 | 역할 |
| --- | --- |
| [newsdelivery](https://github.com/kimmygraphy/daily-calendar) | 국내 뉴스 TOP10 수집 |
| [daily-intl-news](https://github.com/kimmygraphy/daily-calendar) | 해외 뉴스 TOP10 수집·요약 |
| [daily-econ-stats](https://github.com/kimmygraphy/daily-calendar) | 경제 지표 수집 |
| [daily-calendar](https://github.com/kimmygraphy/daily-calendar) | 웹사이트 구현 |

## 기술 스택
- 수집: Python 크롤링
- 요약·순위(해외): Claude Haiku
- 자동화: cron-job.org로 매일 밤 10시에 실행
- 웹사이트: HTML (캘린더로 날짜별 조회)
- 알림: Discord Webhook

## 설계 선택

### 왜 뉴스보이인가
- 언론사별 TOP10은 각자의 알고리즘에 따라 달라집니다. 국내 대규모 포털 사이트인 N사조차도 언론사별 인기 기사만 보여 주고, 전체 언론사를 통합한 순위는 없습니다.
- 조회수 기준 순위는 헤드라인의 자극성이나 언론사 인지도에 크게 좌우됩니다.
- 뉴스보이는 국내 언론사 기사를 모아 AI로 비슷한 주제끼리 묶고, 언급이 많이 된 주제 순서로 순위를 매깁니다. 요약 과정에서 기사 속 의견도 최대한 덜어내기 때문에, 팩트 위주로만 요약됩니다.
- 클릭 수가 아니라 "언론사들이 실제로 많이 다룬 주제"가 TOP10이라는 점이 제 목적(팩트는 보고, 의견은 직접 전개)에 가장 맞았습니다.

### 해외 TOP10은 어떻게 정했나
- 한국 TOP10은 정치 비중이 높아, 미국 등 글로벌 흐름을 보려고 같은 구조로 만들었습니다.
- 뉴스보이와 같은 방식입니다. 수집한 기사를 Claude Haiku로 요약해 비슷한 주제끼리 묶고, 언급이 많은 순서로 순위를 매깁니다.
- 개인 프로젝트라 모든 영문 언론사를 수집·요약할 수는 없어서, API 크레딧과 시간의 한계를 고려해 가장 널리 알려진 8곳만 선정했습니다: Reuters, AP, BBC, NPR, NBC News, DW, The Guardian, The New York Times

### 왜 경제 지표를 함께 모으나
- 경제 지표를 매일 꾸준히 보면서 "왜 올랐나/내렸나"를 생각하는 습관을 만들기 위해 시작했습니다.
- 급등락한 날에 어떤 뉴스가 있었는지 함께 볼 수 있습니다.

## 왜 만들었나
- 뉴스 알고리즘에 대한 연구를 진행할 당시 데이터 품질 검수를 위해 헤드라인만 들여다봤음에도 세상 돌아가는 일을 수월하게 알 수 있다는 것을 느끼게 되었습니다.
- 매일 헤드라인을 보기 위해 선택한 뉴스보이 어플의 단점은 지난 날의 기사는 보여주지 않는다는 점이었습니다.
- TOP10은 하루 뉴스가 쌓인 밤 9시쯤에야 확정되는데, 올라오는 시간도 들쭉날쭉해서 하루만 놓쳐도 기록에 빈칸이 생겼습니다.
- 개발자에게 날짜별 조회 기능을 문의했지만 "고려해 보겠다"는 답을 받았고, 직접 만들기로 했습니다.

## 한계
- 해외 TOP10은 8곳 기준이라 전 세계 모든 매체를 대표하지는 않습니다.
