# MosoFin

MosoFin connects your AI assistant to your business's financial data —
accounting platforms and the other business software you connect — through
the MosoFin MCP server. You sign in once in your AI app; the plugin is
read-only and works only in the workspace you confirm in the chat. A MosoFin
account is required.

## Getting started

Turn on **MosoFin** in the Claude plugin directory, then ask a question about
your business data. If you aren't signed in yet, the `/mosofin:connect` skill
keeps your question, gives you the one sign-in step for the app you're in,
and carries on when you say *done*.

Signing in to MosoFin is separate from a company file (for example
QuickBooks) showing as disconnected. That is fixed with the reconnect link
MosoFin returns; `/mosofin:connections` shows which company files are
connected.

Then:

1. Confirm the workspace for this chat.
2. Ask a business-data question, or run `/mosofin:query-workspace`.

## Skills

| Skill | When to use |
|-------|-------------|
| `/mosofin:connect` | Sign in to MosoFin from the conversation, then continue |
| `/mosofin:workspaces` | List, confirm, or switch the workspace for this chat |
| `/mosofin:connections` | See which company files are connected |
| `/mosofin:list-tools` | What API operations are available |
| `/mosofin:run-tool` | Run one named catalog operation |
| `/mosofin:list-skills` | List saved MosoFin skills in the workspace |
| `/mosofin:replay-skill` | Replay a saved skill after you confirm |
| `/mosofin:query-workspace` | Any open data question, end to end |
| `/mosofin:save-skill` | Save a proven workflow after results exist |

## Public workflow resources

- [Financial review prompt library](docs/financial-review-prompt-library.md) — starting prompts for P&L review, cash questions, A/R exceptions, multi-client work, and selected-company analysis.
- [Implementation notes](docs/implementation-notes.md) — the workspace, permission, source-grounding, and human-review decisions behind the plugin.
- The multi-client month-end review checklist is on MosoFin's website.

These resources are examples, not accounting conclusions. Confirm the workspace,
company, period, basis, and available source coverage before a run. MosoFin tools
are read-only; the responsible person reviews the support and owns every decision,
correction, communication, and sign-off.

## Security and data access

| Item | Detail |
|---|---|
| Network | One MosoFin server, fixed in the plugin. There is no address to change, and nothing else is added to your computer. |
| Sign-in | Done in the browser by your AI app. The plugin takes no part in sign-in, stores nothing, and never asks you to type or paste anything from sign-in into the chat. It reads nothing from your computer. |
| Data access | Read-only, scoped to the one workspace you confirm in the chat. No write, post, pay, or reconcile operations. `create_skill` saves a workflow description to your own MosoFin workspace only after you confirm. |
| Code | None. The plugin is one MosoFin server entry, nine skills, and one read-only analyst, all plain Markdown. No scripts, binaries, or local servers. |
| Account | A MosoFin account is required to sign in; the plugin is free. |
| Telemetry | None from the plugin itself. |

## Contributing

Issues and pull requests are welcome for documentation fixes, additional
read-only review patterns, and improvements to this connector plugin. Keep
examples synthetic, state required source coverage, separate facts from
assumptions, and do not add instructions that post, send, pay, reconcile, or
otherwise change source records. For a new workflow, include its audience,
required inputs, expected output, review checkpoints, and failure behavior.
When releasing, bump the version in both plugin manifests and both catalog
entries together.

## License

MIT. See [LICENSE](LICENSE).
