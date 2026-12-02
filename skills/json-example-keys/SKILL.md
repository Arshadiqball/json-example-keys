---
name: json-example-keys
description: "Every key in the example is in the schema. Use when writing an API example, a sample payload, or docs JSON."
license: MIT
---

# JSON example keys

Example keys are a subset of the schema keys.

This is for People writing an API example that includes mystery fields. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the schema keys, then the example keys.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema_keys": [
    "total",
    "lines"
  ],
  "example_keys": [
    "total",
    "lines"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the example.

Ask: Ship it, or change it?
