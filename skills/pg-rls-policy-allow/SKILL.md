---
name: pg-rls-policy-allow
description: "Checks that every policy name is on the table. Use when writing CREATE POLICY or ALTER POLICY."
license: MIT
---

# RLS policies

Every policy name is on the table.

This is for People editing a row-security policy that exists. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "tenant_isolation",
    "owner_read",
    "owner_write"
  ],
  "used": [
    "tenant_isolation"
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

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
