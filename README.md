# Write a Latent Book · 모래의 책 쓰기

Start by reading [The Waiting Room](read.en.md) in your usual AI chat. Copy the whole file. [한국어로 읽기](read.md)

1. Copy this template. Edit **book.json**. Replace the example with your own ID, title, central question and language.
2. Define the concepts. Draw each connection as a claim. Ask what an editor should be able to find in a reading. Put that question in test.
3. Include the strongest objection you want to preserve. Put every relation once in path. Set freedom and form. Check against [the specification](https://github.com/latent-book/specification).
4. With the specification checkout next to this project, run these commands inside this project.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "jsonschema>=4.18,<5"
python ../specification/validate.py book.json
python sync.py
```

5. Read the generated prompts in separate conversations. Compare the evidence for every test. Save the source and both prompts in a commit. Cite the permanent commit URL.

## 한국어
먼저 예제의 같은 시계를 두 인물이 어떻게 다르게 읽는지 확인하세요. 원본의 질문과 개념을 바꾼 뒤 각 관계에 주장과 검토 질문을 적으세요. 가장 설득력 있는 반론을 남기세요. 위 명령으로 원본을 검증하고 두 언어의 지침을 생성하세요. 서로 다른 판본에서 근거 문단을 찾아 비교한 다음 원본과 지침을 함께 발행하세요.

