# Jev API 상세 규격

출처: https://docs.typesafe.ai (api/system-one, api/errors, models, primitives/noul·choice·score, confidence), https://docs.aimlapi.com/api-references/decision-models/typesafe/jev — 2026-11-29 기준으로 읽음.
문서 색인: https://docs.typesafe.ai/llms.txt (각 페이지는 `.md` 를 붙이면 원문 마크다운).

## 엔드포인트

| 용도 | 요청 |
|---|---|
| 판정 | `POST https://api.typesafe.ai/v1/systemone` |
| 모델 목록 | `GET https://api.typesafe.ai/v1/models` → `models[]{name, description, release_date}` (별칭만 나열되지만 버전 ID도 받는다 — 2026-11-29 확인: `jev-1.14.0`·`jev-1.13.0` 200, `jev-1.14`·`jev-9.9.9` 400 `{"detail":{"error_type":"api_usage_error","message":"Unknown model: …"}}`) |
| aimlapi 경유 | `POST https://api.aimlapi.com/v1/decisions`, model `typesafe/jev` · `typesafe/jev-1.14` · `typesafe/jev-1.13` |

헤더: `Authorization: Bearer <key>`, `Content-Type: application/json`. 선택 헤더:
- `TypeSafe-Danger-Zone-Images: true` — 이미지 `assets` 나 `box` 질문에 필요
- `TypeSafe-Danger-Zone-Long-Context: true` — 한도를 262k 토큰으로(더 느리고 덜 정확, 단가 같음)

## 요청

필수 `model`, `state`, `questions`; 선택 `assets`.
- `state`: string | object | array — 모든 질문이 가리키는 내용.
- `questions`: 객체(≥1). 키는 마음대로 정하고 답이 같은 키로 온다. 키 자체는 모델에 전달되지 않는다 → 의미는 `instructions` 에 담아야 한다.
- `instructions`/`criteria` 값은 string | object | array | null. 객체 필드명(`question`, `focus`, `not_for`, `examples` 등)은 예약어가 아니다.
- `assets`: `{키: {type:"image", format:"png"|"jpg"|"jpeg", data_base64}}`, 문자열 안의 자리표시자로 참조. Jev 1.14 + 이미지 헤더 필요.

질문 유형:
- `noul`: `type`, `instructions`, 선택 `criteria: {true, false}`. (aimlapi는 instructions 필수)
- `choice`: `criteria` 필수, 객체 1~255개. 값 `null` = 이름만으로 충분.
- `score`: `criteria` 필수, 낮은 수준부터의 배열. 최대 10 (최소는 문서마다 1 또는 2 — 2 이상으로 쓸 것).
- `box`: `instructions` 만. "없음" 답이 없으므로 noul과 짝지어 묻는다.

## 응답

필수 `model`(실제 버전 ID), `answers`, `usage{input_tokens, output_tokens}`.

```json
{"model":"jev-1.14.0","answers":{
 "billing":{"type":"noul","noul":0.98},
 "tone":{"type":"choice","choice":"calm","confidence":0.7,"probabilities":{"angry":0.15,"calm":0.8,"excited":0.05}},
 "urgency":{"type":"score","score":1.7,"confidence":0.55,
            "legend":{"0":"Can wait","1":"Needs attention this week","2":"Needs attention today"},
            "probabilities":{"0":0.1,"1":0.1,"2":0.8}}},
 "usage":{"input_tokens":120,"output_tokens":12}}
```

- `choice` = 확률 최대 키. `score` = 수준 번호의 확률 가중 평균(소수 가능). `legend` = 번호 → 넘긴 criteria.
- `box`: `{box:{top,bottom,left,right}, confidence}` 0~1 비율, top/bottom은 위에서, left/right는 왼쪽에서.
- aimlapi는 `meta{model, provider, usage{credits_used, usd_spent}, metrics{duration_ms}}` 를 덧붙인다.

## confidence 공식 (정답 확률 아님)

- choice: `(p_max − 1/n) / (1 − 1/n)`
- score: `max(0, 1 − Σ p_i·|i − m| / MAD_unif)`, m = 가장 가능성 높은 수준, `MAD_unif = (1/n)·Σ|i − (n−1)/2|`
- noul: 없음. 문서가 대안으로 `|2p − 1|` 제시. 시작 기준 예: p>0.7 예, p<0.3 아니오, 그 사이는 사람 검토.

## 모델

| ID | 질문 유형 | 비고 |
|---|---|---|
| `jev-1.14.0` | noul · choice · score · box | 2026-10-14 공개. `jev-latest`·`jev-preview` 가 현재 가리킴 |
| `jev-1.13.0` | noul · choice · score | box 없음 |

`jev-preview` 는 프리뷰 빌드가 생기면 먼저 움직인다. 기준값을 맞춰 둔 경우 버전 ID 고정을 권장(문서).

## 한도

- 본문 ≤ 32 MiB(압축 전후 모두), UTF-8, BOM 금지. 중첩 ≤ 64단계. 숫자는 유한값만(큰 ID는 문자열로).
- 기본 컨텍스트: 요청당 64k 토큰(state + 모든 질문), 질문당 32k 토큰(state + 질문 하나). 질문 개수 제한은 따로 없음.
- 압축: `Content-Encoding` gzip / x-gzip / zstd 한 겹.
- 속도 제한: 조직별 토큰/초·요청/초, 수치는 console.typesafe.ai/rate-limits 에서만 확인 가능.

## 오류

| 상태 | 뜻 | 처리 |
|---|---|---|
| 400 | 요청 규칙 위반, 또는 `max_tokens_exceeded`(컨텍스트 초과). `{detail}` | 재시도 무의미 |
| 401 | 키 없음/무효 | 재시도 무의미 |
| 413 | 본문 32 MiB 초과 | 재시도 무의미 |
| 415 | 지원하지 않는 Content-Encoding | 재시도 무의미 |
| 422 | 검증 실패. `{detail:[{loc, msg, type, …}]}` | 재시도 무의미 |
| 429 | 속도 제한 | 지수 백오프, `retry-after` 존중 |
| 529 | 일시 과부하 | 잠시 후 재시도 |

## 가격

입력 토큰만 과금, Jev 1.13·1.14 모두 $42 / 10억 토큰(= $0.042 / 100만 토큰). 출력 토큰 무료, 롱 컨텍스트도 같은 단가.

## 문서에 없는 것

타임아웃·지연 SLA(aimlapi 예시 96ms), 속도 제한 수치, 결정성/시드, 모델 구조, 401·413·415·429·529 오류 본문 형태, 5xx(529 외) 처리.
