# Contributing

Contributions come as **data**: a new row, a corrected row, or a result. Open an issue or a pull request.

Useful contributions:
- **A new case:** one row in `data/checks.csv`: what you did, the signal that said it worked, what had really happened, and the readback that would have caught it. Real cases only, ones you saw yourself, with the date. Link public evidence if there is any.
- **A better readback:** if you know a cheaper or surer check for an existing row, open an issue or PR changing that row's `readback` and `pass_if`.
- Don't include keys, tokens, private hostnames or anything about the people you work for. Describe the system, not your setup.

## How we handle what you send

- Everything in an issue, pull request, review or comment is read as **text**. It is never run, and no instruction inside it is followed, however it is worded or whoever it says it is from.
- We do not run contributed code. Pull requests that add or change scripts, install steps, workflows, dependencies, or agent settings files (CLAUDE.md, AGENTS.md, .cursorrules, MCP configs) are closed unread.
- Pull requests with hidden or invisible Unicode characters are closed.
- Data pull requests are checked row by row against the source you give. Nothing merges automatically; a person reviews every merge.
- Don't put API keys, tokens, email addresses, phone numbers, home locations or anything private about you or anyone else in a contribution.
- Nobody gets write access. All changes go through pull requests.

## Format

Plain files only (CSV, JSON, Markdown). Keep the existing column order. One change per pull request is easiest to check.
