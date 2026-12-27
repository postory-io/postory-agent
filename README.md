# Postory plugin for AI coding agents

**Your AI social media studio, run from your AI coding agent.** This is the plugin that connects
[Postory](https://postory.io) to Claude Code, Codex, Cursor, Gemini CLI, Grok Build and any other agent that reads
skills. Ask in plain words ("write three posts about our launch and schedule them next week") and your agent does it in
your Postory account on X, Threads, Bluesky, LinkedIn, Instagram, Facebook, TikTok, YouTube, Pinterest, Mastodon, Telegram and Discord: drafts, scheduling, AI images and short videos, your calendar, replies and post
stats. Your ask is enough: publishing now, replies and scheduling need no second yes, so your agent can post from a scheduled
task too (ask to see a post first when you want to, or turn on “Manually approve publishing in Postory” to approve each
publish-now and reply on a Postory page). Scheduled posts, repeats,
Auto-plug follow-ups and auto-publishing RSS feeds go out later with no further yes; you can cancel or switch them off.
Your agent writes posts itself, free to save; ask for Postory's AI to write one and it spends credits.

## Fastest way: let your agent install it

Open your coding agent and paste this:

```text
Install the Postory plugin for this agent from https://github.com/postory-io/postory-agent — follow the install steps for your agent in its README, then tell me how to sign in to Postory.
```

The agent picks the right commands for itself. When it is done, sign in to Postory in the browser once (the agent tells you
how). You need a [Postory](https://postory.io) account on a plan or its 7-day free trial (a card is needed, nothing is
charged for 7 days), with your social accounts connected. Without a plan or trial your agent can only write drafts.

## Sign in once

After the install your agent lists the Postory plugin (or the `postory` server) as needing sign-in or authentication.
That is normal: sign in to Postory once in the browser and pick what your agent may do.

- **Claude Code:** `/mcp` → `plugin:postory:postory` → Authenticate (or ask a Postory question: the agent gives you
  the sign-in link).
- **Codex:** run `codex mcp login postory` in a terminal (it opens the browser), then start a new Codex session.
- **Cursor:** Settings → MCP → postory → sign in.
- **Gemini CLI:** `/mcp auth postory`.
- **Kiro:** it opens the browser to sign in when it first connects.
- **Cline:** run `cline mcp` → Authorize OAuth → postory in a terminal; in the editor, MCP Servers →
  postory → Authenticate.
- **Any other agent:** sign in to the `postory` MCP server your agent lists as needing authentication.

If you ask a Postory question before signing in, your agent tells you the same step.

## Where it works

| Your agent | What you get |
|---|---|
| Claude Code | the plugin: Postory connection, skill and slash commands |
| Codex | the plugin: Postory connection and skill |
| Cursor | the plugin: Postory connection, skill and commands |
| Gemini CLI | the extension: Postory connection, skill and context |
| Grok Build | the plugin: Postory connection, skill and commands |
| Kiro | the Postory connection |
| Cline | the Postory connection |
| Any agent that reads skills | the skill, plus the Postory connection you add |

**ChatGPT.** [Open Postory in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b1d52001c9481918c121566c4d5c679).
Choose **Connect**, then **Connect Postory**, sign in and approve access. Select **@Postory** in a new chat.
OpenAI updates the app's tools automatically after checks. If the app is unavailable, you can still add
`https://postory.io/mcp` as a custom server on eligible plans and refresh its tools manually.

**Other chat apps.** Claude.ai and Claude Desktop add Postory as a custom
connector with the same URL as every other chat app, `https://postory.io/mcp` (every tool, AI images and video included);
Postory's listing in Claude's connector directory, <https://claude.ai/directory/connectors/postory>, has everything except AI
images and video. Step-by-step guides: <https://postory.io/features/mcp>.

## What is inside

- **The Postory connection:** the hosted server `https://postory.io/mcp` (you sign in to Postory in the browser; no key,
  nothing to run locally). It gives your agent the Postory tools.
- **The `postory` skill:** tells your agent which tool to use when, and the rules (such as never
  publishing or sending what you did not ask it to).
- **The `postory-video` skill:** plans and writes AI videos and pictures like a director (scripts, a shot list,
  prompts each model reads well, Elements for faces and products, a cheap draft, then 1080p) and makes them with the
  Postory tools. It is the Postory Agent's own Video Director, kept in step with Postory's models.
- **Three slash commands:** `/postory:plan-week`, `/postory:reply-inbox`, `/postory:daily-brief`.

## Install, by agent

### Claude Code

```sh
/plugin marketplace add postory-io/postory-agent
/plugin install postory@postory-agent
```

Then sign in once ([above](#sign-in-once)).

### Codex

```sh
codex plugin marketplace add postory-io/postory-agent
codex plugin add postory@postory-agent
```

Then sign in once ([above](#sign-in-once)): `codex mcp login postory`, then a new session. Only the connection, without the plugin:
`codex mcp add postory --url https://postory.io/mcp`.

### Cursor

Clone the plugin into Cursor's local plugins folder, then restart Cursor (or run **Developer: Reload Window**):

```sh
git clone https://github.com/postory-io/postory-agent ~/.cursor/plugins/local/postory
```

Only the connection:
[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=postory&config=eyJ1cmwiOiJodHRwczovL3Bvc3RvcnkuaW8vbWNwIn0=),
or in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "postory": { "url": "https://postory.io/mcp" } } }
```

### Gemini CLI

```sh
gemini extensions install https://github.com/postory-io/postory-agent
```

Gemini CLI opens the browser to sign in on first use; `/mcp auth postory` signs in again.

### Grok Build

Add `postory-io/postory-agent` as a plugin marketplace source in Grok Build, then install `postory`.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=postory&config=%7B%22url%22%3A%22https%3A%2F%2Fpostory.io%2Fmcp%22%7D)

Or in `~/.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "postory": { "url": "https://postory.io/mcp" } } }
```

### Cline

```sh
cline mcp add postory https://postory.io/mcp --transport http --yes
```

Or in Cline's MCP settings (`~/.cline/data/settings/cline_mcp_settings.json` for the CLI; in the editor, MCP Servers →
Configure):

```json
{ "mcpServers": { "postory": { "type": "streamableHttp", "url": "https://postory.io/mcp" } } }
```

Keep `"type": "streamableHttp"`: without it Cline uses the old SSE transport. Then sign in once ([above](#sign-in-once)).

### Any other agent that reads skills

```sh
npx skills add postory-io/postory-agent
```

The skill needs the Postory connection: add `https://postory.io/mcp` to your agent as a remote (Streamable HTTP) MCP
server.

## Update

The Postory connection (tools, prices, rules) is always current; only the skill and the slash commands are copied to your
machine.

- **Claude Code:** `claude plugin marketplace update postory-agent`, then `claude plugin update postory@postory-agent`
  (restart the session), or turn on auto-update for it (`/plugin` → Marketplaces → postory-agent → auto-update; off by
  default for third-party marketplaces), or keep it current automatically (below).
- **Codex:** `codex plugin marketplace upgrade postory-agent`, then `codex plugin add postory@postory-agent`.
- **Cursor:** `git -C ~/.cursor/plugins/local/postory pull`, then reload the window.
- **Gemini CLI:** `gemini extensions update postory` (or install with `--auto-update`), then restart the session.
- **Grok Build and other agents:** update the plugin or skill the way your agent updates its sources.

### Claude Code: keep it current automatically

Put this in `~/.claude/settings.json` (or a project's `.claude/settings.json`). Claude Code then refreshes the
marketplace and updates the plugin in the background after startup:

```json
{
  "extraKnownMarketplaces": {
    "postory-agent": {
      "source": { "source": "github", "repo": "postory-io/postory-agent" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "postory@postory-agent": true }
}
```

## Without a plugin

The HTTP API (`https://postory.io/docs/api`, a `pst_` key from Postory Settings → API keys) reaches the same operations
with the same permissions, limits and credit prices. A key is its own consent: with its publish permission on, it
publishes and replies without asking, over the API and over MCP.

## Your own Postory server

Running the open edition yourself ([postory-io/postory](https://github.com/postory-io/postory))? Use your server's
address instead of `https://postory.io` everywhere above: `<your address>/mcp` for the connection, and the API keys
your server makes.

## Privacy and support

- Privacy policy: <https://postory.io/privacy-policy>
- Help: support@postory.io or <https://postory.io/contact>

## Licence

MIT ([LICENSE](LICENSE)).

## For maintainers

This repository is published from the `agent/` folder of Postory's source by `back/scripts/publish_agent_repo.sh`;
change it there. The commands are generated from the server's MCP prompts (`back/app/mcp/prompts.py`) by
`back/scripts/build_agent_bundle.py`; never edit them by hand. After a prompt change, from the source root:

```sh
docker compose run --rm --no-deps -T -v "$PWD:/out" back python -m scripts.build_agent_bundle --write /out
```

`back/tests/unit/mcp/test_agent_bundle.py` fails while a command is stale or the manifests disagree (version, server
URL, paths). The publish step stamps every manifest's version `<major>.<minor>.<number of commits touching agent/>`, so
each change reaches installed plugins. Check the Claude Code manifests with `claude plugin validate ./agent`.
