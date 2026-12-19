# Using This Bot
The following document outlines how to use the bot, how to get the bot into a meeting, and more. Please read carefully as there are some specifics that matter to make this work.

## How it gets into a meeting

Zoom requires three things:

1. **A Zoom app registered on the group's own Zoom account.** It's free and is never published. At marketplace.zoom.us: Develop, Build App, General App. Name it something neutral, like "Safety Helper". Turn on Meeting SDK, mark it as a meeting bot, set the redirect address to https://zoom.us, and add the scope user:read:token. Copy the Client ID and Client Secret into `.env`.
2. **A one-time approval.** A user on that Zoom account approves the app in a browser. The browser lands on zoom.us with `?code=` at the end of the address. Within a few minutes, run `python3 -m safetybot.obf CODE`. That saves a refresh token in `.env`.
3. **That user signed in to the meeting.** Zoom only lets the bot join while the approving user is present. This person is the Anchor. Then a host makes the bot co-host.

More Anchors: each approves the app once with `python3 -m safetybot.obf CODE 2` (then 3, and so on). When joining, the bot tries each Anchor's approval in turn, so whichever Anchor is in the meeting works. List the Anchors' screen names in `[meeting] anchors` so the bot protects them.

**Anchors outside the account.** A group can submit its own copy of the app to Zoom for approval as an unlisted app, set up with its own server and settings, so Anchors don't need to be users on the group's account. Some limits on that:

1. Zoom's review can take weeks. It needs a privacy policy, terms of use, a support contact, and a way for the reviewer to test the app.
2. Later changes to the app's permissions, features or description go back through review, so the group can't change it freely the way it can change a private app.
3. The approval belongs to the Zoom developer account that submitted it. When that person rotates out of service, it has to be handed over.
4. Whoever approves the app still has to be signed in and in the meeting. An Anchor is still needed.

Even so, the best practice is for Anchors to be users on the account. With the waiting room on as the required safety setting, Zoom can let users on the account skip it: in the waiting room settings, under who goes into the waiting room, choose "Users not in your account" (Zoom's wording may shift over time). Then any Anchor can come straight in and open the meeting, so opening is shared among all the Anchors instead of resting on one person.

To let the bot make co-hosts on request, it must be host: put the meeting's host key in `.env` as `ZOOM_HOST_KEY` and set `claim_host = true` and `[team] host_mode = "keep"`. Keep a human co-host in the meeting at all times: if the bot stops, Zoom hands host to someone else.

## Connecting the team chat

**Telegram** (recommended; outgoing connections only, nothing else to set up):

1. In Telegram, message @BotFather, send /newbot, and follow the steps. Put the key it gives you in `.env` as `TELEGRAM_BOT_TOKEN`. Don't paste it anywhere else.
2. Leave privacy mode on (the default). Add the bot to the team chat as a plain member, never an admin.
3. Put the chat's number in `[telegram] team_chat_ids` and turn `enabled` on. (Send /help in the chat; the self-check, or the bot's log, helps find the number.)
4. Each servant sends the bot /start once in a private chat. Add each servant's Telegram account number and exact Zoom screen name to `[telegram.servants]`.

**WhatsApp** (official Cloud API only): needs a Meta business account and a phone number used only for the bot. Alerts go one-to-one to each number in `team_numbers`. For commands, WhatsApp sends messages to a webhook, which needs a public https address pointing at `webhook_port`, so this realistically means a server. WhatsApp only allows free-form messages within 24 hours of a person's last message to the bot; outside that, alerts use an approved template (`alert_template`). Never use unofficial WhatsApp Web automation: it breaks WhatsApp's terms and Meta bans those numbers. Cost: the account is free, but Meta charges a fraction of a cent for each alert sent outside the 24-hour window, and pricing changes often, so check Meta's current WhatsApp pricing page. Budget for a phone number used only for the bot, and for commands, a small server. Telegram costs nothing.

Because the app stays on the group's own account, each group runs its own copy with its own keys and lists. Nobody else ever sees that group's meetings.

## Running it

**On a Mac, with Docker** (fine for a meeting or two a day, as long as the Mac stays awake):

1. Install Docker Desktop for Mac. In Settings, then General, turn on "Use Rosetta for x86_64/amd64 emulation on Apple Silicon".
2. In this folder, copy `config.example.toml` to `config.toml` and `.env.example` to `.env`, then fill them in.
3. In Terminal, in this folder: `docker compose up --build`. The first run takes several minutes.
4. Joining takes 1 to 2 minutes. It keeps running between meetings and rejoins on its own, as long as the Mac stays awake.
5. To stop it: press Control-C, then run `docker compose down`. The team chat is told it was turned off.

**On a server:** Ubuntu 24.04 on Intel or AMD (x86_64) with 2 processors and 2 to 4 GB of memory. ARM servers won't run Zoom's toolkit. No domain name or HTTPS is needed, because the bot only makes outgoing connections (WhatsApp commands are the exception, below). Copy the folder up, run `bash server/setup.sh`, fill in `/opt/safetybot/.env` and `/opt/safetybot/config.toml`, then `systemctl start zoom-safety-bot`.

The setup locks things down: only the bot's own user can read `.env`, `config.toml` and the logs folder, and the firewall lets in SSH and nothing else. Zoom's own debug log is off unless you turn on `zoom_debug_log` to chase a problem; it can hold participants' names.

**WhatsApp on a server** (only for WhatsApp commands; alerts need none of this): WhatsApp needs a public https address. Point a domain or subdomain at the server (a free one from a service like DuckDNS works), then:

1. `apt install caddy`
2. Put this in `/etc/caddy/Caddyfile`, with your own address and `webhook_port`: `bot.example.org { reverse_proxy 127.0.0.1:8080 }`, then `systemctl reload caddy`. Caddy gets the https certificate by itself.
3. `ufw allow 80,443/tcp`. Don't open `webhook_port` itself: the bot listens only inside the server, and Caddy passes messages to it.
4. In Meta's WhatsApp settings, the webhook address is `https://bot.example.org/`, with your `WHATSAPP_VERIFY_TOKEN`.

## Self-check

Before a real meeting, run the self-check. It reads the settings, tries the Zoom approval for each Anchor, checks the Telegram key, privacy mode and team chat, and the WhatsApp token, and says OK, PROBLEM or NOTE for each. It never prints a key.

- On a Mac: `docker compose run --rm safetybot /venv/bin/python -m safetybot.selfcheck`
- On a server, in the bot folder: `python3 -m safetybot.selfcheck`

## Testing it yourself

Use a practice meeting and a second device (a phone or iPad, joined as a guest) to play the disruptor. In the Zoom web settings, allow deleting chat messages and renaming in the waiting room. For a first test, set `action = "hold"` on the removal rules, so your test device goes back to the waiting room instead of being removed. Then try a chat flood, hand spam, a banned word, a link, and a duplicate name, and read `logs/actions.log`. Any line that says FAILED is something to fix. For everything else, use the full checklist in `docs/test-checklist.md`.

Never share `.env`, `config.toml`, or the `logs` folder.

## Getting help

There's no support desk. If you get stuck, an AI assistant you already use (ChatGPT, Claude, Gemini, or another) can usually help. Start a new chat, paste in the prompt below, then attach or paste this README and the file you're asking about.

Never paste in your `.env` file, your Client Secret, your refresh token, or anyone's name from a meeting. If you need to show a settings file, send `config.example.toml`, or blank out the lists in your own copy first.

The prompt:

> I'm a volunteer setting up "Safety Helper," a free Python bot that joins a Zoom meeting as co-host and helps with the waiting room and chat. It uses Zoom's Meeting SDK through the zoom-meeting-sdk Python package (version 0.0.28) and runs in Docker on a Mac, or on an Ubuntu 24.04 x86_64 server. I've attached its README and the file I'm asking about.
>
> My problem: [say what you tried, what you expected, and what happened instead. Copy any error message exactly.]
>
> Please help me in plain words, one step at a time, and wait for me to report back before going on. I'm not a programmer. If a step involves Zoom settings, tell me exactly where to click, and say so if you're not sure the setting still has that name. Don't ask me for my secret keys or tokens; I won't share them. If the fix means changing the code, show me the exact lines to change and explain what the change does before I make it. This bot is used in recovery meetings where anonymity matters, so don't suggest anything that records people, stores their names, or makes it harder for someone new to get into the meeting.