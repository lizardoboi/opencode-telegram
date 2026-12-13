# opencode-telegram

Telegram bridge for a local [OpenCode](https://opencode.ai) server. One chat
with a full coding assistant: streamed progress, photos and files, model and
agent switching, inline buttons, message queueing, tool-permission approvals
and voice notes.

The bridge is a single Python file with no third-party dependencies. It talks
to the OpenCode HTTP API over loopback and to Telegram over HTTPS.

## What it can do

- **Stream progress live** — thinking/tool steps are edited into one message
  with a typing indicator, then replaced by the final answer as a new message.
- **Full assistant surface** — model, agent and provider switching from inline
  buttons; session list, switch, create; `/status`.
- **Message queue** — messages sent while a turn is running are queued and
  delivered after the current one finishes.
- **Tool permissions** — `permission.asked` events become inline buttons
  (once / always / reject).
- **Photos and files** — send an image or document as a prompt; files written
  by tools can be sent back to the chat (100 MB limit).
- **Voice notes** — OGG voice messages are transcribed locally with
  [superwhisper](https://superwhisper.com) and injected as text.
- **Resilient delivery** — a poller re-checks the session tail, so an answer is
  never lost if an event is missed or the bridge restarts.

## Requirements

- Linux with a running OpenCode server (`~/.local/state/opencode/service.json`).
- Python 3.10+ (standard library only).
- A Telegram bot token from [@BotFather](https://t.me/BotFather).
- Optional: a local HTTP proxy for Telegram if direct access is blocked.

## Install

```sh
git clone https://github.com/lizardoboi/opencode-telegram.git
install -m 755 opencode-telegram/opencode-telegram ~/.local/bin/opencode-telegram
install -d -m 700 ~/.config/opencode-telegram
printf '%s' '123456:ABC-DEF...' > ~/.config/opencode-telegram/token
chmod 600 ~/.config/opencode-telegram/token
```

Run it in the foreground:

```sh
opencode-telegram run
```

Open the bot in Telegram and send `/start` — the first chat to write to the
bot is paired automatically. Then create or pick a session with `/new` or
`/sessions`.

### systemd user service

`~/.config/systemd/user/opencode-telegram.service`:

```ini
[Unit]
Description=OpenCode Telegram bridge
After=network-online.target

[Service]
ExecStart=%h/.local/bin/opencode-telegram run
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

```sh
systemctl --user daemon-reload
systemctl --user enable --now opencode-telegram.service
```

## Commands

| Command | Action |
| --- | --- |
| `/sessions` | list sessions as buttons |
| `/use N` / `/use ses_…` | switch to a session |
| `/new [title]` | new session |
| `/status` | session, model, VPN/proxy state |
| `/model` | pick model and provider |
| `/agent` | pick agent |
| `/stt [lang]` | voice-note language (default `ru`) |
| `/refresh` | light up the buttons again |

CLI: `opencode-telegram setup | run | status | send MSG`.

## Configuration

| Path / variable | Purpose |
| --- | --- |
| `~/.config/opencode-telegram/token` | bot token, mode 600 |
| `~/.local/state/opencode-telegram/` | paired chat, session, queue |
| `~/.local/state/opencode/service.json` | OpenCode server URL and password |
| `OPENCODE_TELEGRAM_PROXY` | proxy URL for Telegram (default `http://127.0.0.1:2080`) |

Telegram is contacted directly when `vpn-tun.service` is active, otherwise
through the proxy when it is listening. The OpenCode API is always local.

## Security notes

- The bot token and the paired chat id are the only credentials; state files
  are written with mode 600.
- Any message from the paired chat is forwarded to OpenCode, including tool
  runs. Pair only a chat you control.
- Permission prompts are shown for every main session, not only the selected
  one, so background work cannot get stuck.

## License

MIT
