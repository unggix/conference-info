# Conference Info

https://unggix.github.io/conference-info/ 의 소스입니다. `main` 브랜치 루트가 GitHub Pages로 배포됩니다.

- `index.html`: 페이지. 구성은 [AI Conference Deadlines](https://aideadlin.es/)를 참고했습니다.
- `conferences.json`: 학회 데이터. 일정은 이 파일만 고치면 됩니다.
- `scripts/check_cfps.py`: 매월 1일 공식 링크 접속을 점검해 Issue를 만듭니다. 날짜는 바꾸지 않습니다.

## 데이터 규칙

- 날짜는 공식 사이트에서 확인한 것만 적습니다. 발표 전이면 `deadline`은 `null`로 둡니다.
- `deadline`은 D-day 계산용 KST 시각입니다. AoE 마감은 다음 날 20:59 KST입니다. 공식 사이트에 시간대가 없으면 당일 23:59 KST로 적고 `deadlineText`에 "시간대 미표기"라고 씁니다.
- 라운드가 여러 번이면 첫 라운드를 `deadline`에, 나머지를 `rounds`에 적습니다. 페이지는 아직 열려 있는 첫 라운드를 보여 줍니다.
- 다음 회차가 발표되면 `year`부터 `cfp`까지 새 회차로 바꿉니다.
- `checked`는 공식 사이트를 마지막으로 확인한 날짜입니다.
