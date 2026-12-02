# json-example-keys

People writing an API example that includes mystery fields.

Example keys are a subset of the schema keys.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/json-example-keys
```

Manual:

```bash
cp -r skills/json-example-keys ~/.claude/skills/json-example-keys
```

## Command

```bash
python skills/json-example-keys/scripts/check.py check skills/json-example-keys/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
