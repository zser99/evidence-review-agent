---
name: jev
description: TypeSafe Jev(System One 결정 모델) 지식. Jev·TypeSafe·systemone·noul/choice/score/box 질문, 결정 모델(ai-server/app/decision), 규정 YAML의 judgments, 확신도·보정, JEV_* 설정을 다루거나 Jev 호출 오류를 고칠 때 먼저 읽는다.
---

# Jev — TypeSafe의 결정 모델

이 프로젝트(증빙 검수 Agent)에서 "의미 판단이 필요한 규정 조건"을 판정하는 외부 모델이다.
구현: [ai-server/app/decision/jev.py](../../../ai-server/app/decision/jev.py), 공통 타입: [base.py](../../../ai-server/app/decision/base.py), 요청 분할·확신도: [service.py](../../../ai-server/app/decision/service.py).
전체 API 규격(한도·오류·가격·confidence 공식)은 [reference.md](reference.md).

## 한 줄 정의

Jev는 **LLM이 아니다.** 텍스트를 생성하지 않고, 주어진 `state`(판단 대상)에 대해 *타입이 정해진 질문*을 평가해 **값 + 확률 분포**를 돌려준다. 파싱할 자유 텍스트가 없다. TypeSafe가 "System One 모델"이라 부르는 첫 모델이며, 고객 데이터로 미세조정하지 않는다(모든 계정이 같은 가중치). 맞춤화는 오직 `state`·`instructions`·`criteria` 로 한다.

## 호출 형태

```
POST https://api.typesafe.ai/v1/systemone      Authorization: Bearer apikey_…
{"model": "jev-1.14.0", "state": <문자열|객체|배열>, "questions": {<키>: <질문>, ...}}
→ {"model": "jev-1.14.0", "answers": {<키>: <답>}, "usage": {"input_tokens", "output_tokens"}}
```

| 유형 | 질문 | 답 | 쓰는 곳(이 프로젝트) |
|---|---|---|---|
| `noul` | `instructions`, 선택 `criteria: {true, false}` | `{"noul": p}` — "예"일 확률. **confidence 없음** | 대상자별 과정 지원 가능 여부, 의료기관 여부 |
| `choice` | `instructions`, `criteria: {옵션: 설명 \| null}` (≤255) | `choice`, `confidence`, `probabilities` | 교육기관·과정 유형, 납입 항목, 진료 목적 |
| `score` | `instructions`, `criteria: [낮은 수준 → 높은 수준]` (2~10) | `score`(가중 평균, 소수), `confidence`, `legend`, `probabilities` ("0","1",…) | 정식 증빙 요건을 갖춘 정도 |
| `box` | `instructions` (이미지 위치 찾기) | `box{top,bottom,left,right}` 0~1 | 쓰지 않음 (1.14 실험 기능, 이미지 헤더 필요) |

## 반드시 알아야 할 성질

1. **질문끼리 서로 보지 않는다.** 공식 문서: 질문은 같은 state에 대해 "병렬로, 서로 격리되어" 평가된다. 그래서 앞 판정에 기대는 조건은 YAML `depends_on` 으로 적고 **요청을 나눠** 앞 결과를 다음 요청의 state에 넣는다(예: 과정 유형 → 대상자별 지원 가능 여부). 이 분할을 없애지 말 것.
2. **Jev의 `confidence` ≠ 정답 확률.** 분포의 집중도다(choice: `(p_max−1/n)/(1−1/n)`). 이 프로젝트의 확신도는 "충족으로 보는 답"의 확률 합 P를 구해 `max(P, 1−P)` 로 따로 계산하고, Jev `confidence` 는 `native_confidence` 로 참고 보관만 한다.
3. **버전은 고정한다.** 기본값 `JEV_MODEL=jev-1.14.0`. 별칭 `jev-latest`(현재 → `jev-1.14.0`)·`jev-preview` 는 움직이므로 쓰지 않는다. `GET /v1/models` 는 별칭만 보여 주지만 직접 API는 버전 ID(`jev-1.14.0`·`jev-1.13.0`)를 받는다(2026-11-29 실제 호출로 확인, `jev-1.14` 같은 축약형·없는 버전은 HTTP 400 `Unknown model`). 응답의 `model` 도 검수 기록에 남긴다. 버전을 올리거나 질문 문구를 바꾸면 정답 세트(`seed/golden`) 검증을 다시 돌려 확신도 기준(현재 0.85, 잠정)을 확인한다.
4. **출력 토큰은 무료**, 입력 토큰만 과금($0.042 / 1M tok). 질문을 더 넣어도 "context rot"은 없다고 문서가 말한다 — 대신 요청당 64k / 질문당(state+질문) 32k 토큰 한도.
5. **개인정보**: state로 나가는 것은 조건의 `inputs` 에 적은, 마스킹된 값뿐이다. state에 원본 필드를 새로 넣지 말 것.

## 질문 잘 쓰기 (공식 가이드 요약)

- noul: 조건 하나만, "높을수록 예"가 되게 묻는다(부정형 금지). 경계가 미묘하면 `criteria.true/false` 로 설명.
- choice: 옵션마다 다른 옵션과 구별되는 설명을 쓴다. 옵션 목록은 빠짐없이. "해당 없음" 옵션은 잘 안 먹힌다 → 별도 noul로 묻는다.
- score: 정도("조금/많이")가 아니라 **상황**을 묘사한다. "0","1","2" 같은 숫자 레이블은 성능이 나쁘다. 한 질문엔 한 차원만.
- 넓은 판단은 쪼개서 여러 질문으로 묻고 코드에서 합친다.

## 대체 모델

`JEV_API_KEY` 없음 → OpenAI 로그 확률(`openai_logprob.py`) → 둘 다 없음 → 로컬 분류기(`local.py`). 셋 다 같은 `Question`/`Answer` 타입과 확신도 분기를 쓴다. aimlapi 경유: `JEV_BASE_URL=https://api.aimlapi.com`, `JEV_PATH=/v1/decisions`, `JEV_MODEL=typesafe/jev-1.14` (응답에 `meta` 추가).
