---
name: thread-length
description: "Two to eight posts, each within 280 characters, no duplicates, and the first post uses the hook. Use when writing an X thread or a short post series."
license: MIT
---

# Thread length

Two to eight posts. Each is within 280 characters. The first post includes the hook. No duplicates.

This is for People writing a short thread, not a blog in posts. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the hook and the posts.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "hook": "lines must match",
  "posts": [
    "The lines must match the total.",
    "I typed the total by hand once. That was the bug."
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

Show the posts in order. Nothing is posted.

Ask: Ship it, or change it?
