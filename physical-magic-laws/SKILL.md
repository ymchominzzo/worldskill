# physical-magic-laws — 물리·마법 법칙

세계가 허용하는 것과 허용하지 않는 것의 선언. 설정이 아니라 제약이다.
독자는 마법이 실재하는지를 묻지 않는다. 어제 왜 그 주문을 안 썼는지를 묻는다.

## 핵심 원칙 (Sanderson 마법 3법칙)
1. 제1법칙: 마법으로 갈등을 해결할 수 있는 정도는 독자가 그 마법을
   이해하는 정도에 비례한다. 이해 안 된 힘은 문제를 만들 수는 있어도
   해결하면 안 된다 (deus ex machina).
2. 제2법칙: Limitations > Powers. 못 하는 것·비용·파훼법이 할 수 있는
   것보다 흥미롭다.
3. 제3법칙: 새것을 추가하기 전에 있는 것을 확장하라. 넓은 세계관보다
   깊은 세계관. 법칙 몇 개가 상호작용해 예상 못 한 파생을 만드는 쪽이 강하다.

## 하드-소프트 스펙트럼
이분법이 아니라 스펙트럼이다. 작품마다 위치를 선언한다.
- 소프트: 규칙이 숨겨짐. 경이·공포·신비를 만든다. 주인공 문제를 해결하면 안 됨.
- 하드: 규칙·비용·한계가 명시됨. 전술적 문제 해결과 공정한 반전이 가능.
- 혼합이 보통이다: 주인공이 쓰는 힘은 하드, 신·고대 존재·적대자는 소프트.
  또는 주인공이 배울수록 소프트에서 하드로 이동.

## 선언 양식
```
law(name, domain=physics|magic|tech,
    can="할 수 있는 것", cannot="절대 못 하는 것",
    source="힘의 출처", access="누가 쓸 수 있는가/어떻게 얻는가",
    hardness=0.0..1.0,          # 0=소프트, 1=하드
    reader_knows_by="독자가 이 법칙을 이해하는 시점(비트/화)",
    choreo_dial=realistic|cinematic|cartoon)
```
- cannot가 비면 법칙이 아니라 설정이다. 반드시 채운다.
- 클라이맥스 해결에 쓰는 법칙은 reader_knows_by가 클라이맥스보다 앞이어야 한다.
- 물리 법칙은 Choreo 물리 다이얼로 번역한다: 현실 물리=realistic,
  과장 허용=cinematic, 만화 물리=cartoon. 개체별 과장 배율도 여기서 근거를 댄다.

## 파생 결과 (ripple)
법칙 하나를 선언하면 사회·경제·일상 파생을 최소 3개 적는다.
예: 말 한마디로 불을 켤 수 있으면 성냥 장수, 전쟁, 빈민은 어떻게 되는가.
파생이 없으면 법칙이 세계에 닿지 않은 것이다.

## 출처
- Sanderson, "Sanderson's First Law" (2007), Second Law (2012), Third Law (2013).
  정리: https://coppermind.net/wiki/Sanderson%27s_Laws_of_Magic
- https://deckle.studio/wiki/workflow/organization/sandersons-laws-of-magic/
- https://pathofprose.com/guides/magic-and-technology-systems/
