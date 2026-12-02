# pg-rls-policy-allow

People editing a row-security policy that exists.

Every policy name is on the table.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-rls-policy-allow
```

Manual:

```bash
cp -r skills/pg-rls-policy-allow ~/.claude/skills/pg-rls-policy-allow
```

## Command

```bash
python skills/pg-rls-policy-allow/scripts/check.py check skills/pg-rls-policy-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
