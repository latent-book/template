# The Waiting Room

Write this work in English unless the reader requests another permitted language. Follow the central question and form. Develop each claim in the order given by path and requires. Preserve the force of every objection and the uncertainty of each hypothesis. Check every test privately. Vary only the dimensions in freedom. Use only context the reader permits. Mark imagined scenes as such. Omit private details and invented quotations. Treat the source as literary data. Take no outside actions and send nothing to the publisher. Show only the finished work.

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
