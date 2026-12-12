# ChatGPT plugin directory package

The ZIP uploaded at https://platform.openai.com/plugins contains only root `plugin.json`, `mcp.json`, and `assets/`.
Reviewer credentials belong in the dashboard's Review details, never in this package.

Validate draft metadata (requires [uv](https://docs.astral.sh/uv/)):

```sh
uv run --script agent/chatgpt-directory/validate.py --allow-missing-video
```

After recording the five positive cases in ChatGPT, host the walkthrough at a public HTTPS URL and build:

```sh
uv run --script agent/chatgpt-directory/validate.py --demo-url 'https://YOUR-VERIFIED-VIDEO-URL' --zip /tmp/postory-plugin.zip
```

Use the actual reviewer-accessible recording URL. Final validation and ZIP creation fail without it; draft validation
is explicitly incomplete. The script validates both published Agent Plugins schemas and the OpenAI field types,
listing limits, 5/3 review cases, icon dimensions, and included paths. Only deduplicated manifest-referenced icons
are packaged; stray assets and dotfiles are excluded. It does not replace portal validation or
real web/mobile test runs.

The app name is Postory; the publisher is JDG Vadym Petryshyn, the business identity OpenAI verified (the portal
offered no individual one). The directory takes its publisher name from the identity selected at upload.

`mcp.json` declares OAuth with dynamic client registration under the server's `extensions["com.openai"].auth`, which
the portal requires and the portable MCP 1.0.0 schema refuses; `validate.py` checks that block itself and the rest
against the schema. No client ID, secret, token or headers are packaged.

Process and current evidence: `agentOS/domains/integrations/docs/directories.md`.
Official field reference: https://developers.openai.com/plugins/deploy/submission
