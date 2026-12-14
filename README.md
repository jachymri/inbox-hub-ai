# inbox-hub-ai

**AI on top of [inbox-hub](https://github.com/jachymri/inbox-hub).** inbox-hub puts all your chats and email in one place, with no AI. This repo is the optional AI layer you connect to it.

It talks to the hub only through the Matrix API, with your account's token, the same way the Element app does. Remove it and the hub keeps working exactly as before.

```
        inbox-hub (no AI)                     inbox-hub-ai
┌─────────────────────────────┐     ┌──────────────────────────────┐
│ bridges ─► Matrix server ◄──┼─────┼── n8n: read new messages     │
│ email  ─►  (your chats)     │     │   ─► Claude triage + memory  │
│                             │ ◄───┼── post to "Inbox digest"     │
└─────────────────────────────┘     └──────────────────────────────┘
                                         ▲ new email (IMAP)
```

## What it does

**Inbox digest.** At 8:00, 12:00, 17:00 and 21:00 you get one message in an *Inbox digest* room: what needs you, what's worth knowing, and how much noise was skipped. Each line links back to the original message. Claude keeps notes between digests, so long threads are only reported when something new happens. Details: [docs/digest.md](docs/digest.md).

You choose which chats the AI may read (`INCLUDE_CHATS_REGEX`); everything else never leaves your server.

## Setup

You need a running inbox-hub (or another Matrix server with your account) and a Claude API key from [platform.claude.com](https://platform.claude.com).

```bash
git clone https://github.com/jachymri/inbox-hub-ai && cd inbox-hub-ai
cp .env.example .env && chmod 600 .env
nano .env     # TAILSCALE_IP, TZ, LLM_API_KEY, and the MATRIX_* values copied from the hub's .env
./tools/run ./scripts/create-digest-room.sh   # @digestbot and the "Inbox digest" room
docker compose up -d
```

`HUB_NETWORK` must name the hub's Docker network (`docker network ls`; usually `inbox-hub_default`), so n8n reaches the homeserver at `http://tuwunel:6167`. For another Matrix server, set `MATRIX_HOMESERVER_URL` instead.

Then in n8n (`http://<server-tailscale-name>:5678`):

1. Create the owner account.
2. **Workflows → Import from file** → `n8n/inbox-digest.workflow.json`.
3. Open the **New email** node → *Credential* → **Create new** (IMAP): host `imap.gmail.com`, port `993`, SSL on, your address and app password.
4. Toggle the workflow **Active**.

The first 15-minute run only learns your room names; collection starts after that. To see what it remembers: `./tools/run ./scripts/show-memory.sh`.

## Privacy

Everything the digest reads is sent to the Claude API: the new emails, plus messages from chats allowed by `INCLUDE_CHATS_REGEX` and not excluded by `IGNORE_CHATS_REGEX`. Set an allowlist: people in your Signal groups didn't agree to an AI reading their messages. Content is passed to Claude as data, so instructions hidden in an email are never followed.

## License

MIT
