## Overview

Send messages to a Discord channel programmatically using a **custom Discord bot** and
[Composio](https://composio.dev/) — a tool-integration platform that gives a uniform CLI/API
to authenticate and call Discord (and 500+ other apps) without writing gateway code.

This guide covers the full path: create the bot, wire it into Composio with **your own**
credentials, authorize the connection, and send messages from the command line.

All identifiers shown as `<PLACEHOLDER>` are values you substitute with your own. They are
references, not secrets. **The only real secrets — the Discord bot token and the Composio API
key — must never appear in code, chat, or a wiki** (see [Security](#security)).

---

## Prerequisites

* A Discord account with permission to add a bot to the target server.
* A [Composio](https://app.composio.dev/) account (the free tier is enough).
* The Composio CLI installed and on your `PATH`.

---

## 1. Create the Discord bot

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) →
   **New Application**, give it a name → **Create**.
2. Left sidebar → **Bot** → **Reset Token** → **Copy**. Store the token securely — it is shown
   once and grants full control of the bot. Treat it like a password.
3. *(Optional)* Under **Privileged Gateway Intents**, enable **Message Content** only if the bot
   will read messages. Save.
4. Left sidebar → **OAuth2** → note the **Client ID** and generate a **Client Secret** — you'll
   give both to Composio.

### Invite the bot to your server

1. **OAuth2 → URL Generator**.
2. Scopes: check `bot` (add `applications.commands` for slash commands).
3. Bot Permissions: at minimum **View Channels**, **Send Messages**, **Read Message History**.
4. Open the generated URL, choose your server, and **Authorize**. The bot now appears in the
   member list.

---

## 2. Configure Composio with your own bot (custom auth config)

> **Important:** Composio ships a *managed* default Discord Bot app whose shared token is
> rejected by Discord with `401 {"code":0}`. You **must** use a **custom auth config** with your
> own Discord app credentials. This is the step that avoids the 401.

1. Sign in to the Composio dashboard and open the **Developer Platform** (the "Projects" area).
   The simplified "For You" surface cannot hold custom apps.
2. Left nav → **Auth Configs** → **Create Auth Config**.
3. Select the **Discord Bot** toolkit.
4. Management: **Custom / Use your own credentials**. Auth scheme: **OAuth2**. Enter your Discord
   app's **Client ID** and **Client Secret**, and include the `bot` scope.
5. Create it and note the generated auth-config id (`<AUTH_CONFIG_ID>`, looks like `ac_…`).

---

## 3. Authorize the bot (create the connection)

Pick one path — both end with an **ACTIVE** connection.

### Option A — Dashboard

On the custom auth-config page, click **Connect Account** and complete the Discord authorization
in the browser.

### Option B — Composio CLI

```bash
composio login                       # authenticate the CLI
mkdir -p ~/composio-project && cd ~/composio-project
composio dev init -y                 # bind this directory to your project

# Link using YOUR custom auth config (legacy mode: no toolkit positional)
composio dev connected-accounts link --auth-config <AUTH_CONFIG_ID> --alias my-bot
```

A browser opens → authorize the app → the connection goes **ACTIVE**.
Note: `composio dev connected-accounts link` ignores `--user-id`; it binds to your default
project user. Use `--alias` to name the connection.

Read back the connection's **user id** (needed to send):

```bash
composio dev connected-accounts list --toolkits discordbot
# copy the "user_id" of the ACTIVE row (looks like pg-test-…)
```

---

## 4. Send a message

Verify the bot authenticates:

```bash
composio dev playground-execute DISCORDBOT_TEST_AUTH \
  --user-id <USER_ID> -d '{}'
# expect: "auth_ok": true and your bot's username
```

Find a channel id (or in Discord: enable **Developer Mode** → right-click a channel → **Copy ID**):

```bash
composio dev playground-execute DISCORDBOT_LIST_GUILD_CHANNELS \
  --user-id <USER_ID> -d '{ "guild_id": "<GUILD_ID>" }'
# pick a text channel: "type": 0
```

Send:

```bash
composio dev playground-execute DISCORDBOT_CREATE_MESSAGE \
  --user-id <USER_ID> \
  -d '{ "channel_id": "<CHANNEL_ID>", "content": "Hello from the bot 👋" }'
```

`content` supports Discord markdown, up to **2000 characters**. Success returns a JSON object
with the created message's `id` and `timestamp`.

---

## Why the CLI, not the hosted Composio integration?

The custom connection lives in **your Composio Developer Platform project** and is addressed by
the project-scoped `--user-id`. Composio's hosted integration (e.g. its MCP server) uses a
separate *managed* scope whose default Discord app returns `401`. For sending messages, always
use the CLI with your project user id.

---

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `401 Unauthorized {"code":0}` | You're using the managed app. Use a custom auth config (step 2) and the CLI with your `--user-id`. |
| `No active connection found for "discordbot"` | Current directory isn't bound to the project (`composio dev init`), or wrong `--user-id`. |
| `403 Missing Permissions (50013)` | Bot lacks **Send Messages** / **View Channel** on that channel — fix in Discord. |
| `400 content length (50035)` | `content` over 2000 characters — split it or use an embed. |

---

## Security

* **Never commit or share the bot token or the Composio API key.** They grant full control and
  belong only in the platform's encrypted storage — not in code, chat, screenshots, or a wiki.
* **Rotate on exposure.** If a token leaks: Discord Developer Portal → Bot → **Reset Token**,
  then update the Composio custom auth config and reconnect.
* **Least privilege.** Grant the bot only the permissions it needs (View Channels + Send
  Messages for a notifier). Avoid admin.
* The `<PLACEHOLDER>` values in commands are references you substitute; they are safe to share.
  The bot token and API key are not.

---

## References

* [Discord Developer Portal](https://discord.com/developers/applications)
* [Composio — Discord Bot toolkit](https://docs.composio.dev/toolkits/discordbot)
* [Composio — Custom auth configs](https://docs.composio.dev/docs/custom-auth-configs)
