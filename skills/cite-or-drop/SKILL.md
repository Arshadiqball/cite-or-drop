---
name: cite-or-drop
description: "Every claim is copied from the context. Anything you cannot source goes in unsupported, not in the answer. Use when answering from notes, a doc, or a retrieval context."
license: MIT
---

# Cite or drop

Claims are substrings of the context. Unsupported items are not pasted into the answer.

This is for People who want an answer that cannot invent a source. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the context. Split sourced claims from unsupported ones.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "context": "Returns are open for 30 days.",
  "claims": [
    "Returns are open for 30 days."
  ],
  "unsupported": [],
  "answer": "Returns are open for 30 days.",
  "answer_block": ""
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show claims and the unsupported list.

Ask: Ship it, or change it?
