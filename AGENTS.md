# Azure CLI Commands Reference

Maintain the learning cheatsheet in [README.md](README.md). Keep its filename,
existing categories, examples and warnings. Write in British English.
Explain what each command does and mark any placeholders to replace.

## Safe Examples

Show how to check the tenant and subscription with `az account show`. Use fictional resource names. Flag costs, permission changes and deletion. Never include account output, keys or connection strings.

## Verification

Preview the Markdown. Check the contents links against the headings,
code fences, quoting and line continuations. Verify unfamiliar flags
against the relevant command help. No build is required. Do not run
examples against live systems to check the documentation.

## Source Control

Use an isolated branch and worktree. Preserve unrelated edits and history.
Keep secrets, private notes, live data and generated logs out of Git.
Review the full diff and run `git diff --cached --check` after staging.
Obtain explicit approval before merging into `main` and separate approval
before pushing, publishing or deploying.
