# mongo-field-allow

People filtering on fields the collection stores.

Every field is on the collection list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-field-allow
```

Manual:

```bash
cp -r skills/mongo-field-allow ~/.claude/skills/mongo-field-allow
```

## Command

```bash
python skills/mongo-field-allow/scripts/check.py check skills/mongo-field-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
