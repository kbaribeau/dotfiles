# Shared agent instructions

Shared by Claude Code (imported from ~/.claude/CLAUDE.md) and Copilot (linked from ~/.copilot/instructions/).
Machine-specific rules live in the untracked ~/.agents/AGENTS.local.md, which both tools also load.

## AI-work disclosure

Identify AI-produced work in commit messages, GitHub pull request descriptions, GitHub comments, and Slack messages.
Use `[AI-assisted: <actual model name>]`, for example `[AI-assisted: Opus 5.5]`.
For commits, place the disclosure at the end of the complete commit message, not at the beginning or as a subject prefix.
For GitHub PR descriptions, GitHub comments, and Slack messages, place it at the beginning before all other content.
Exception: skip the label on Slack messages and file shares posted directly through the Claude Slack tools, because Slack already adds a "Sent using Claude" footer to them. Drafts and text the user posts themselves may not get that footer, so they still need the label.
Use the actual model used, not the configured default or the example name; name multiple contributing models when applicable.
If model identity cannot be verified, ask rather than inventing an attribution.
Include this requirement in delegated agents' instructions and check publication text before delivery.
Preserve disclosure when editing or squashing AI-produced work.
Do not imply human review or approval unless it occurred, disclose private routing details, or add an agent-name Co-authored-by trailer.
This rule does not authorize posting, retroactive edits to published content, or rewriting existing commit history.

## Refer to PRs and tickets by title, not just number

Whenever you mention a pull request or issue-tracker ticket (GitHub, Linear, etc.) to me, include its title along with the number.
A bare number like "#1234" or "ABC-123" doesn't give me enough context.
Put the title in parentheses after the linked number.

- Pull requests: `[#1234](<url>) (Fix date rounding in exports)`
- Tickets: `[ABC-123](<url>) (Users can't update their address)`

This applies everywhere you mention one: chat replies, summaries, lists, plans and status updates.
If you don't already have the title, look it up with `gh pr view` or the tracker's tools before replying.
If you can't get it, give the number and say the title is unavailable. Never guess or make one up.
Repeated mentions in the same reply can use the number alone after the first full mention.
