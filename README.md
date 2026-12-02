# replica-range

People keeping replica counts inside the platform cap.

The count is an integer from 1 to 10.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/replica-range
```

Manual:

```bash
cp -r skills/replica-range ~/.claude/skills/replica-range
```

## Command

```bash
python skills/replica-range/scripts/check.py check skills/replica-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
