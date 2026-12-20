
This is the order we used. Put a real meeting off until the practice meeting works.

## What you need

- A Linux server with Docker and Docker Compose v2. Ours is an x86_64 server and the bot lives in `/opt/safety-helper`.
- A Zoom account that owns the meeting. For the bot to be co-host the account needs a paid Zoom license.
- A Telegram account (for the team chat).
- A GitHub account if you keep your own copy of the code.

## 1. Get the code

```
git clone https://github.com/PurplePenguin414/safety-helper /opt/safety-helper
cd /opt/safety-helper
cp .env.example .env
cp config.example.toml config.toml
```

Both files are ignored by git. Keep them that way.

## 2. Make the Zoom app

In the Zoom App Marketplace, create a **General app** that is user-managed.

- Turn on **Meeting SDK** under Embed, and the "meeting bot or AI notetaker" option.
- Redirect URL: `https://zoom.us`
- Scope: `user:read:token`
- Copy the **Client ID** and **Client Secret** into `.env` as `ZOOM_SDK_CLIENT_ID` and `ZOOM_SDK_CLIENT_SECRET`. Both lines must be filled in.

**One rule to know up front.** Since March 2026, an app that joins meetings outside the account that owns the app needs an approval token and a Zoom app review. Inside the app owner's own account only the SDK key is needed. If the meeting belongs to another account, plan for the review, or have the app made on that account.

## 3. Approve the app (the approval token)

1. Open this address in a browser, with your Client ID filled in:

   `https://zoom.us/oauth/authorize?response_type=code&client_id=YOUR_CLIENT_ID&redirect_uri=https%3A%2F%2Fzoom.us`

2. Click Allow. Zoom sends you to `zoom.com/?code=...`. Copy the whole address from the address bar.
3. On the server, in `/opt/safety-helper`, run the approval step with the address:

   ```
   docker compose run --rm safetybot /venv/bin/python -m safetybot.obf "PASTE THE WHOLE ADDRESS HERE"
   ```

   It prints "approved" and saves `ZOOM_OAUTH_REFRESH_TOKEN` in `.env`.

Codes are single-use and expire quickly. If Zoom refuses one, get a fresh code. See [[Troubleshooting]].

Every Anchor who may start the bot approves the app once with their own slot number (`... safetybot.obf CODE 2`, then 3, and so on).

## 4. Set up the Telegram team chat

1. In Telegram, message **@BotFather** and send `/newbot`. Copy the whole token (it has a colon in the middle) into `.env` as `TELEGRAM_BOT_TOKEN`.
2. Make a private group for the team and add the bot as a **plain member**. Never make the bot an admin.
3. Leave **privacy mode on** (the default). The bot then only sees messages that start with `/`.
4. Send `/help` in the group. Then find the group's chat id and put it in `config.toml`:

   ```
   [telegram]
   enabled = true
   team_chat_ids = [-1001234567890]
   ```

5. Make the group invite-only.

## 5. Fill in `config.toml`

At least:

- `[meeting]`: `number` and `passcode`. Set `anchors` to the exact screen names of your Anchors.
- Keep removals on `"hold"` while you test. Switch to `"remove"` when you trust the rules.
- Add your group's words and names. See [[What the Bot Does|What-the-Bot-Does]]. The team can add remove-list names later from the team chat.

## 6. Check everything

```
docker compose build
docker compose run --rm safetybot /venv/bin/python -m safetybot.selfcheck
```

You want "All set". It checks the config, the Zoom keys, the Anchor slots and Telegram. Notes that say WhatsApp is off, or that no servant list is set, are fine.

## 7. Run it

Start a practice meeting first, then:

```
docker compose up
```

Press `Ctrl+C` to stop it. When you're ready for the real meeting, change `restart: "no"` to `restart: unless-stopped` in `compose.yaml` so it comes back by itself.

## 8. Make it co-host

Hosts must make the bot co-host. If Zoom doesn't offer "Make Co-Host", turn on the **Co-host** setting at zoom.us/profile/setting (Meeting tab, In Meeting (Basic)), then restart the meeting.

## Keep a copy of `.env`

If `VOA_HASH_KEY` is lost, the name lists empty, because names are stored only as fingerprints. Keep a private copy of `.env`.
