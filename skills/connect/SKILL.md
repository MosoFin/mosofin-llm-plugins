---
name: connect
description: Sign in to MosoFin and continue the user's request. Use when MosoFin tools are missing, a call returns Unknown tool or an authentication error, the MosoFin server needs authentication, the user asks how to connect or sign in to MosoFin, or the user says they finished signing in.
---

# Sign in to MosoFin

MosoFin's data tools come from the MosoFin server this plugin declares.
Sign-in happens in the browser and is run entirely by the AI host you are in;
the plugin has no part in it and runs nothing on the user's computer. This
skill's job is to keep the user's request, give the one sign-in step for this
host, and continue when they say *done*.

Signing in to **MosoFin** is not the same as reconnecting a **company file**.
A disconnected QuickBooks (or other) file comes back as `connected: false` or
`datasource_not_active` with a `reconnect_url` — that is handled by
`/mosofin:connections`, not here. Say "sign in to MosoFin", never
"refresh/reconnect the integration".

## 1. Keep the request

Before any sign-in step, hold on to what the user asked: the question,
workspace or company they named, period (resolve relative dates to
`YYYY-MM-DD` now), and the output they want. Sign-in must not cost them their
question.

## 2. Check for working tools first

Search the session's tools for MosoFin's `list_workspaces`. Check the tool's
origin rather than one exact prefix — any of these is MosoFin:

| Where it came from | Typical id |
|---|---|
| This plugin in Claude Code | `mcp__plugin_mosofin_mosofin__list_workspaces` |
| A MosoFin connector in Claude (Claude on the web, Desktop, Cowork) | `mcp__MosoFin__list_workspaces` or similar |
| ChatGPT / Codex app | `list_workspaces` under the MosoFin app |

If one exists, call `list_workspaces`. If it succeeds, the user is signed in:
go to step 4. Do not start a sign-in "to be sure". If two MosoFin sources
both work, use one consistently; they may be signed in as different MosoFin
users, so if their workspace lists differ, ask which account to use.

A loaded skill does not prove the connection works, and a missing tool does
not prove the user's login expired. Report what you actually see.

## 3. Get the user signed in

Give **only** the next step for the host you are in — not every host's list.

**Claude Code**

- If the host offers its own MosoFin sign-in tool on the `mosofin` server,
  call it once and show the link it returns as **Sign in to MosoFin**.
- Otherwise: open Claude Code's MCP server list, choose
  **plugin:mosofin:mosofin** (it shows *Needs authentication*), then
  **Authenticate**. The browser opens; return here after.
- Browser can't open (remote machine, container): tell the user to use
  Claude Code's own no-browser sign-in for **plugin:mosofin:mosofin** and
  follow its prompts there. Nothing from that flow belongs in this chat.
- **plugin:mosofin:mosofin** is not in the server list: the MosoFin plugin is
  not turned on here. Ask the user to turn it on, then restart Claude Code.
- Still failing right after signing in: some Claude Code versions hold a
  failed sign-in for about 15 minutes — Authenticate again from the server
  list, or restart Claude Code. Do not touch any local Claude Code files to
  work around it.

**Claude Desktop, Cowork, Claude on the web**

Open the **Connectors** list (the **+** button in the prompt box →
Connectors) → **MosoFin** → **Connect**. Return to **this** conversation and
make sure MosoFin is on for it. If MosoFin isn't listed, the MosoFin plugin
is not turned on for this account yet; ask the user to turn it on, then
Connect. If sign-in ends on a local page the browser can't reach, the host's
sign-in didn't complete — open Connectors and Connect again; don't retry the
same link.

**ChatGPT / Codex**

Open ChatGPT's **Apps & Connectors** page, turn on **MosoFin** and complete
the sign-in. Then start a **new** chat with the MosoFin app **on** and ask
again. (ChatGPT can't add tools to an existing chat, so this is the one host
where the user restates the request — offer a ready-to-paste version of it.)

**Grok Build**

Turn on `mosofin` in Grok Build's plugin catalog and complete the sign-in it
prompts for, then return here.

## 4. When the user comes back

When the user says *done*, *signed in*, *continue*, or similar:

1. Search the tools again — MosoFin's data tools may have just appeared.
2. Call `list_workspaces` **once**. Success → step 5; don't ask them to
   repeat their question.
3. Still missing or unauthorized → say exactly what you see (e.g.
   "`plugin:mosofin:mosofin` still needs authentication") and give the one
   next step. Allow **one** retry in total; then stop and ask them to
   contact MosoFin support with the status shown on screen. A "signed in"
   browser page alone does not prove access.

If the original request is no longer visible in this conversation, ask what
they want to look at — never claim to remember a request you can't see.

## 5. Continue the request

Workspace confirmation is still mandatory after sign-in: read the workspace
name(s) back and get an explicit yes (see `/mosofin:workspaces`). Then carry
on with the held request through `/mosofin:query-workspace` or the matching
skill. If the user only asked to connect, say they're signed in, name the
workspaces they can see, and suggest one useful first question.

## Never

- Ask for, accept, or repeat anything from the sign-in flow in the chat.
  Sign-in happens only in the browser and the host. If a user pastes
  something from it, tell them not to and don't use it.
- Build sign-in links yourself, call MosoFin's server directly, or change the
  host's server list to work around a missing connection.
- Loop through repeated sign-ins or new chats.
- Invent workspaces, companies, or figures while signed out, or answer from
  memory as if it were live data.
- Treat a MosoFin sign-in as fixing a disconnected company file, or the
  reverse.
