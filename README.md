# thread-length

People writing a short thread, not a blog in posts.

Two to eight posts. Each is within 280 characters. The first post includes the hook. No duplicates.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/thread-length
```

Manual:

```bash
cp -r skills/thread-length ~/.claude/skills/thread-length
```

## Command

```bash
python skills/thread-length/scripts/check.py check skills/thread-length/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
