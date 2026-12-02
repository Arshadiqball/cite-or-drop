# cite-or-drop

People who want an answer that cannot invent a source.

Claims are substrings of the context. Unsupported items are not pasted into the answer.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cite-or-drop
```

Manual:

```bash
cp -r skills/cite-or-drop ~/.claude/skills/cite-or-drop
```

## Command

```bash
python skills/cite-or-drop/scripts/check.py check skills/cite-or-drop/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
