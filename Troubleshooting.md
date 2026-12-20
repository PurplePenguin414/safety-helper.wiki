## Zoom refuses the approval code ("invalid_request")

The most common cause is an empty `ZOOM_SDK_CLIENT_ID` in `.env`. Check both Zoom lines are filled in, then get a fresh code and try again. Codes are single-use and short-lived.

## The Telegram bot doesn't work

- The token must be the whole thing, including the part before the colon.
- The bot sees nothing until someone sends a `/` command in the group. Send `/help` first.
- Keep privacy mode on and the bot as a plain member. The self-check warns if it is an admin.

## "Make Co-Host" isn't in the participant menu

Turn on the Co-host setting at zoom.us/profile/setting (Meeting tab, In Meeting (Basic)), then restart the meeting. Co-host also needs a paid Zoom license on the account that owns the meeting.

## The bot joins but nothing happens

It does nothing until a host makes it co-host. Check `/status` in the team chat.

## A name on the disruptor list wasn't removed

Names must match the list. Disruptor names match by words inside the name, remove-list names match exactly (ignoring spaces, case and punctuation). Check spelling.

## The self-check says "no Anchors listed"

Set `anchors = ["Exact Screen Name"]` in `[meeting]`.

## The name lists are empty after a rebuild

`VOA_HASH_KEY` in `.env` was lost or changed. Names are stored only as fingerprints, so they can't be recovered. Keep a private copy of `.env`.

## The meeting restarts at midnight and the bot can't rejoin

The person who approved the app has to be in the meeting for the bot to join. Options: put the app on the account that owns the meeting, or get the app through Zoom's review so each host can approve with their own account.
