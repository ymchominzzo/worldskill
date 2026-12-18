# ability-cost — 능력 비용

능력을 쓰면 뭘 잃는가의 선언. 비용이 선택을 만들고, 선택이 드라마를 만든다.
비용 없는 힘은 갈등을 녹인다.

## 세 가지 제한 도구 (Sanderson 제2법칙)
서로 다른 도구다. 섞지 말고 구분해 선언한다.
- 한계(limitation): 능력이 절대로 못 하는 것. 예: 액체만 움직이고 고체는 못 움직임.
- 약점(weakness): 적이 파고들 수 있는 취약점. 예: 하늘을 볼 수 없으면 힘이 풀림.
  단순한 크립토나이트식 약점은 진부함 경고 대상.
- 비용(cost): 사용이 사용자나 세계에서 가져가는 것. 예: 쓸수록 광기, 수명, 기억,
  체력, 돈, 빚, 희생.

## 선언 양식
```
ability(name, effect="효과", limitation="못 하는 것",
        weakness="파훼법", cost="쓰면 잃는 것",
        cost_scale="효과 크기에 비례하는가, 고정인가",
        recovery="회복 조건/시간", who_can="사용 자격",
        tier="등급(있으면)", tier_new_limit="등급이 오를 때 새로 생기는 제한")
```
- limitation·weakness·cost 중 최소 하나는 필수. 셋 다 비면 반려.
- 등급(tier) 체계가 있으면 등급 상승은 힘만이 아니라 새 제한·약점·비용을
  함께 추가한다. 힘만 오르는 등급은 인플레이션이다.
- cost_scale이 비례가 아니면 남용 경로를 선언한다 (작게 여러 번 쓰기 등).

## 비용 설계 질문
- 비용을 누가 치르는가: 사용자 본인, 타인, 세계. 타인이 치르면 윤리 갈등이 된다.
- 비용이 누적되는가, 회복되는가. 누적 비용은 시리즈 장기 아크의 재료다.
- 비용을 회피하는 방법이 있는가. 있으면 그 회피 자체가 새 갈등·범죄가 된다.
- 클라이맥스에서 비용을 실제로 치르는가. 치르지 않으면 비용 선언이 거짓이 된다.

## Choreo 연결
- 비용의 물리 표현: 반동은 운동량으로, 파괴는 임계값으로 번역해
  Choreo lint 판정 입력으로 쓴다.
- 과장된 능력 연출은 물리 다이얼 값과 함께 선언한다. 다이얼이 높을수록
  비용 선언도 비례해 커져야 균형이 맞는다 (가정, 작품별 조정).

## 출처
- Sanderson Second Law (2012): Limitations > Powers, 한계·약점·비용 구분.
  정리: https://coppermind.net/wiki/Sanderson%27s_Laws_of_Magic
- https://www.zachsimms.com/writing/worldbuilding/magic-technology/
- https://chapterchase.com/blog/worldbuilding-for-fantasy-web-novels/ (등급별 새 제한)
