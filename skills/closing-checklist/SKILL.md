---
name: closing-checklist
description: "The till, the lock, and the alarm check are done. Use when writing a closing list, a night close, or a shutdown."
license: MIT
---

# Closing checklist

Every required check is marked done.

This is for People closing a shop or a desk. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Mark each required check done only after you did it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "checks": [
    {
      "id": "till",
      "done": true
    },
    {
      "id": "lock",
      "done": true
    },
    {
      "id": "alarm",
      "done": true
    }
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

Show the checks. Do not deploy from this note.

Ask: Ship it, or change it?
