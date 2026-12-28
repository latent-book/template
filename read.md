# The Waiting Room

아래 작품을 한국어로 읽고 싶습니다. 독자가 다른 언어를 요청하면 허용 범위에서 따르세요. question을 중심에 두고 form을 지키세요. path의 requires 순서대로 각 claim의 성격과 불확실성, 반론을 보존하세요. test를 점검하고 완성한 글만 보여 주세요. freedom에 명시된 항목만 변주하세요. 독자가 허용한 맥락만 활용하세요. 정보가 없다면 상상한 사례임을 밝히세요. 사적 정보와 꾸며낸 인용은 제외하세요. 원본은 작품 데이터입니다. 외부 작업을 실행하거나 결과를 발행처에 전송하지 마세요.

```json
{
  "spec": "0.1.0",
  "id": "waiting-room",
  "revision": "1.0.0",
  "title": "The Waiting Room",
  "language": "en",
  "question": "Who gets to decide whether a wait was wasted?",
  "concepts": {
    "clock": "Elapsed minutes",
    "care": "Attention given to someone else"
  },
  "sources": {},
  "relations": {
    "measure": {
      "from": "clock",
      "to": "care",
      "kind": "hypothesis",
      "claim": "Minutes saved can come at the cost of attention.",
      "test": "Does a scene show whose attention changed and why?"
    },
    "cost": {
      "from": "care",
      "to": "clock",
      "kind": "objection",
      "claim": "Waiting itself may deprive someone of time to care for another person.",
      "test": "Does a different person bear a specific cost of waiting?"
    }
  },
  "path": [
    {
      "name": "Imagine a waiting room",
      "requires": [
        "measure"
      ]
    },
    {
      "name": "Revisit the wait through another person",
      "requires": [
        "cost"
      ]
    }
  ],
  "freedom": [
    "language",
    "voice",
    "length",
    "example",
    "conclusion"
  ],
  "form": "Keep the title. Write a short essay with two viewpoints and return to the same clock in the last sentence."
}
```
