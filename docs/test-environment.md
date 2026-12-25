# Try HA-MCP on a throwaway Home Assistant

A test environment is a separate Home Assistant with demo devices and HA-MCP
connected to it. You can let an AI build, change and break things there without
touching your own smart home.

| Your goal | Use |
|---|---|
| Try HA-MCP | [Docker on your computer](#docker-on-your-computer) |
| Change HA-MCP and test your changes, also without Docker | [GitHub Actions on your fork](dev-ha-env.md) |

## Let your AI agent set it up

Give this prompt to Claude Code, Codex or another coding agent on your computer:

```text
Set up a throwaway Home Assistant on this computer so I can try HA-MCP safely.
Follow https://github.com/homeassistant-ai/ha-mcp/blob/master/docs/test-environment.md
and use the Docker option. Ask me before you install anything, and do not
connect to my real Home Assistant. When it runs, connect yourself to HA-MCP,
give me the address and login of the test Home Assistant, suggest three things
to try, and tell me how to stop it.
```

## Docker on your computer

You need [Docker](https://docs.docker.com/get-started/get-docker/) (running),
[Git](https://git-scm.com/downloads) and
[uv](https://docs.astral.sh/uv/getting-started/installation/). The commands are
for macOS and Linux; on Windows, run them in WSL.

1. Start the test Home Assistant and leave it running:

   ```bash
   git clone --depth 1 https://github.com/homeassistant-ai/ha-mcp.git
   cd ha-mcp
   HA_TEST_PORT=18123 uv run --no-project --python 3.14 --with testcontainers --with requests \
     python tests/test_env_manager.py --no-interactive
   ```

   The first start downloads the Home Assistant image. When it is ready, it
   prints two `export` lines with the address and the access token.

2. In a second terminal, paste the two `export` lines, then start HA-MCP:

   ```bash
   MCP_HOST=127.0.0.1 MCP_PORT=18086 HA_MCP_CONFIG_DIR="$(mktemp -d)" \
     uvx --python 3.14 --from ha-mcp@latest ha-mcp-web
   ```

3. Add `http://127.0.0.1:18086/mcp` to your AI app as an HTTP MCP server. In
   Claude Code:

   ```bash
   claude mcp add --transport http ha-mcp-test http://127.0.0.1:18086/mcp
   ```

   Start a new session if the tools do not show up. The
   [Setup Wizard](https://homeassistant-ai.github.io/ha-mcp/setup/) covers other
   apps. An app that connects from the internet, such as claude.ai, cannot reach
   this address.

4. Open `http://localhost:18123` to watch. Log in with user `mcp`, password
   `mcp`. The interface starts in French; change it under your profile (your
   name at the bottom of the sidebar) → **Localisation** → **Language**.

Things to ask your AI:

- *"Turn on the ceiling lights at sunset."*
- *"Build me a dashboard for the living room."*
- *"Which automations do I have, and does any of them have a problem?"*

To stop, press Ctrl+C in both terminals. Every start begins with a fresh copy,
so your changes are gone. Then remove the server from your AI app, in Claude
Code with `claude mcp remove ha-mcp-test`.

**Never enter real data, passwords or tokens there.** The login and token are
public in this repository, and other devices on your network can reach the test
Home Assistant while it runs.
