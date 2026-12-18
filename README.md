# worldskill

세계관 법칙 스킬 팩. 시나리오의 상류다. 설정 나열이 아니라 제약 선언이다.
법칙이 있어야 갈등이 자동으로 나오고, 시리즈 일관성이 유지된다.
엔진이 아니라 어휘·선언 양식이다.

순서: 세계관 법칙(worldskill) → 시나리오 비트(scenarioskill) → 감정선(affectskill)
→ 연출(directingskill) → 동작(Choreo 판정) → 이미지(stillframe/canvaslint/framecheck)

## 구조
- [physical-magic-laws](physical-magic-laws/SKILL.md): 물리·마법 법칙 (할 수 있는 것/없는 것, 하드-소프트 스펙트럼)
- [social-laws](social-laws/SKILL.md): 사회 법칙 (권력·돈·계급이 도는 방식)
- [ability-cost](ability-cost/SKILL.md): 능력 비용 (쓰면 뭘 잃는지, 한계·약점·비용 구분)
- [consistency-lint](consistency-lint/SKILL.md): 일관성 lint 후보 (법칙 위반 검출 규칙)

원칙: 법칙은 적게, 비용은 명확하게. 새 능력을 추가하기 전에 기존 법칙을
깊게 파서 파생 결과를 먼저 쓴다.
한계: 법칙 선언은 일관성 검사의 입력이지, 좋은 세계의 창작 판단을 대신하지 않는다.

## 연결점
- scenarioskill: 법칙이 비트의 갈등 원천. Catalyst·Midpoint·All Is Lost는
  법칙과 비용에서 도출한다. 클라이맥스 해결에 쓰는 법칙은 사전에 독자에게
  이해돼 있어야 한다 (Sanderson 제1법칙).
- Choreo: 물리 법칙 선언은 물리 다이얼(realistic/cinematic/cartoon)과
  개체별 과장 배율의 근거. 세계가 허용하는 불가능의 정도를 다이얼 값으로 번역한다.
  운동량·파괴 임계 같은 수치 법칙은 Choreo lint 판정 입력이 된다.
- affectskill/directingskill: 사회 법칙(계급·금기)이 감정 표현 허용 범위와
  샷 거리·앵글의 권력 표기를 정한다.
- 판정 결과는 공통 `verdict/1` 스키마:
  `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`.
  severity는 SARIF 2.1.0 `error|warning|note|none`만 (`warn` 금지).

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 법칙 선언은 `trace_id` 사슬의 출발점이다. 재현 메타데이터에는 사용한 스킬 팩 커밋 해시(`skill_packs`)를 기록한다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
