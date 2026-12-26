# Try HA-MCP in a test environment

A test environment is a separate Home Assistant with demo devices and HA-MCP
connected to it. You can let an AI build, change and break things there without
touching your own smart home.

| Option | Fits when |
|---|---|
| [Docker on your computer](#docker-on-your-computer) | Docker already works on your computer. No GitHub account needed |
| [Dev environment on your GitHub fork](#dev-environment-on-your-github-fork) | You have a GitHub account (free) and no Docker, use an AI app on your phone or the web, or want to test your own changes to HA-MCP |

## Let your AI agent set it up

Give this prompt to Claude Code, Codex or another coding agent:

```text
Help me try HA-MCP on a throwaway Home Assistant. Follow
https://github.com/homeassistant-ai/ha-mcp/blob/master/docs/test-environment.md
First check what I already have, as described there. Then tell me in plain
words which option fits and what is missing, and ask me before you install
anything, create an account or fork, or start it. Do not connect to my real
Home Assistant. When it runs, connect yourself to HA-MCP, give me the address
and login of the test Home Assistant, suggest three things to try, and tell me
how to stop it.
```

What the agent checks first, without changing anything:

1. **Goal:** does the user want to test their own changes to HA-MCP, or use an
   AI app on the phone or the web? Then go straight to step 3.
2. **Docker:** does `docker info` reach a running Docker? If so, use
   [Docker on your computer](#docker-on-your-computer).
3. **GitHub:** ask whether the user has a GitHub account. If so, use the
   [dev environment on a fork](#dev-environment-on-your-github-fork);
   `gh auth status` shows whether the GitHub CLI is ready or needs a login.
4. **Neither:** explain both options and let the user choose: install Docker, or
   create a free GitHub account. For an app on the phone or the web, only the
   GitHub account helps.

Then check the other tools the chosen option lists.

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

## Dev environment on your GitHub fork

GitHub runs the test Home Assistant for you. To start it, you or your agent
need a GitHub account, the
[GitHub CLI](https://cli.github.com/) (`gh`) logged in to it, and `openssl`.

1. [Fork the repository](https://github.com/homeassistant-ai/ha-mcp/fork), or run
   `gh repo fork homeassistant-ai/ha-mcp --clone=false`.
2. Follow steps 1 to 4 of the [dev environment guide](dev-ha-env.md), with
   `track_ref=master` for the latest development version. You get two links:
   `HA:` is the test Home Assistant, `MCP:` is HA-MCP connected to it.
3. Add the `MCP:` link to your AI app as an HTTP MCP server. It is reachable
   from the internet, so it also works for claude.ai and on your phone.
4. Open the `HA:` link to watch. Login and language are the same as in the
   Docker option.

Cancel the run on your fork's **Actions** tab when you are done. It ends by
itself after about 5.5 hours, and the Home Assistant is gone with it.
Use it to test HA-MCP, not as a permanent playground: GitHub's
[terms](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features#actions)
allow its runners only for work on the project in the repository.

The same warning applies: never enter real data, passwords or tokens there.
Anyone who has the links can log in.
