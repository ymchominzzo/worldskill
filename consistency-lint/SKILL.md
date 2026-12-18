# consistency-lint — 일관성 lint 후보

법칙 위반을 기계적으로 검출하기 위한 규칙 후보 목록. 엔진 구현이 아니라
선언 양식과 판정 기준이다. 판정 결과는 공통 `verdict/1` 스키마로 낸다:
`{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`
severity는 SARIF 2.1.0 `error|warning|note|none`만 (`warn` 금지).

전제: Tolkien의 Secondary World는 그 세계의 법칙과 일치하는 동안만
"참"이다. 모순 하나가 이차적 믿음(secondary belief)을 깨뜨린다.
현실성보다 일관성이 먼저다.

## lint 후보
| rule | 검사 | severity |
|---|---|---|
| law_without_cannot | 법칙에 cannot(못 하는 것) 없음 | error |
| ability_without_limit | 능력에 한계·약점·비용 전부 없음 | error |
| climax_untaught_law | 클라이맥스 해결 법칙의 reader_knows_by가 클라이맥스 이후 | error |
| soft_magic_rescue | 소프트(hardness 낮음) 능력이 주인공 문제를 해결 | error |
| cost_not_paid | 선언된 비용을 장면에서 치르지 않음 | error |
| cost_scale_mismatch | 같은 능력의 비용이 회차마다 다름 (선언 변경 없이) | error |
| earlier_solution | 같은 법칙으로 앞선 갈등을 해결할 수 있었는데 안 함, 이유 없음 | warning |
| tier_power_only | 등급 상승에 새 제한·약점·비용 없음 | warning |
| law_without_ripple | 법칙 파생 결과 3개 미만 | warning |
| social_without_enforcer | 사회 법칙에 집행 주체/집행 사례 없음 | warning |
| new_law_late | 후반부에 새 법칙 추가 (기존 확장으로 설명 가능한지 검토) | note |
| dial_cost_imbalance | Choreo 물리 다이얼 상향에 비용 선언이 비례하지 않음 | note |

## 장면 단위 점검 질문 (수동 검수)
1. 이 장면이 같은 법칙으로 더 일찍 일어날 수 있었는가? 그렇다면 왜 안 일어났는가?
2. 앞 회차 인물이 이 법칙을 알았다면 다르게 행동했을까?
3. 비용이 지난번과 같은가?
4. 이 해결은 독자가 이미 이해한 법칙 안에 있는가?

## 시리즈 운용
- 법칙 장부(law ledger)를 회차마다 누적한다: 선언된 법칙, 독자가 알게 된 시점,
  비용 지불 기록. scenarioskill scene-ledger와 같은 키로 연결한다.
- 법칙 변경은 버전으로 선언한다. 조용한 변경은 cost_scale_mismatch로 잡는다.
- 설정 설명 덩어리(infodump) 대신 incluing: 소품·습관·한마디로 흩뿌린다.
  법칙을 독자에게 가르치는 시점 자체가 장부 항목이다.

## 한계
- lint는 선언된 법칙과의 모순만 잡는다. 법칙 자체의 좋고 나쁨,
  세계의 매력은 판정 대상이 아니다.
- 의미 모순(문장으로는 안 잡히는 설정 충돌)은 사람 검수 몫이다.

## 출처
- Tolkien, "On Fairy-Stories" (1939/1947): Secondary World, 내적 일관성.
  정리: https://vellam.pl/en/blog/how-to-build-fictional-worlds/
- https://chapterchase.com/blog/worldbuilding-for-fantasy-web-novels/ (일관성 점검 질문)
- Sanderson 마법 3법칙: https://coppermind.net/wiki/Sanderson%27s_Laws_of_Magic
