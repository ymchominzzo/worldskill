# social-laws — 사회 법칙

권력·돈·계급이 어떻게 도는가의 선언. 배경 장식이 아니라 갈등 생성기다.
배경은 바꿔도 플롯이 안 무너지지만, 사회 법칙을 바꾸면 이야기가 무너진다.

## 선언 항목
- 권력: 누가 결정하고, 결정이 어떻게 집행되는가. 집행자가 법칙 밖에 있는가 안에 있는가.
- 돈/자원: 무엇이 희소하고, 누가 통제하고, 어떻게 이동하는가.
  도시가 식량과 돈을 어디서 얻는지 답할 수 있어야 한다.
- 계급/접근: 능력·지위·정보에 누가 접근 가능한가. 힘에 대한 접근 자체가 정치다.
- 금기: 어기면 무슨 일이 일어나는가. 처벌이 실제로 집행되는 사례가 있는가.
- 신앙/이념: 사람들이 세계를 어떻게 설명하고, 그 설명이 행동을 어떻게 제약하는가.

## 선언 양식
```
social_law(name, domain=power|money|class|taboo|belief,
           rule="법칙 한 문장", enforcer="집행 주체",
           violation_cost="어겼을 때 대가",
           who_benefits="누가 이득 보는가", who_pays="누가 비용 치르는가",
           scene_hook="이 법칙이 만드는 장면/갈등")
```
- enforcer가 없거나 집행 사례가 없으면 법칙이 아니라 관습이다. 구분해 선언한다.
- who_benefits와 who_pays가 같으면 갈등이 안 나온다. 다르게 설계한다.
- scene_hook이 비면 아직 이야기에 닿지 않은 설정이다.

## 물리·마법 법칙과의 연결
사회 법칙은 물리·마법 법칙의 파생이다. 능력을 누가 쓸 수 있는가(access)가
계급을 만들고, 비용을 누가 치르는가가 경제를 만든다.
새 사회 설정을 추가하기 전에 기존 법칙의 파생으로 설명되는지 먼저 본다
(Sanderson 제3법칙).

## 연출·감정 연결
- 계급·금기는 감정 표현 허용 범위를 정한다 (affectskill 강도 상한).
- 권력 관계는 샷 앵글·거리의 근거다 (directingskill: 앵글=권력).

## 출처
- Tolkien, "On Fairy-Stories" (1939 강연, 1947 출판): Secondary World와
  내적 일관성. 정리: https://grintale.it/en/blog/how-to-build-a-believable-setting-for-your-novel
- https://vellam.pl/en/blog/how-to-build-fictional-worlds/
- https://pathofprose.com/guides/magic-and-technology-systems/ (접근=정치, 파생 결과)
