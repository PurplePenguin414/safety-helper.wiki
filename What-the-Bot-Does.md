Settings shown are the values we use for a large, open meeting. Defaults are in `config.example.toml`.

## The big picture

- It joins your meeting as a bot and does nothing until a host makes it **co-host**.
- Once co-host, it runs the waiting room and the chat by rules you set, and tells hosts what it did by private Zoom chat.
- It keeps a log of **times and actions only** (never names or chat text).
- If it stops or loses co-host, it posts a message to everyone and the meeting runs by hand.
- Nothing it does is AI. Every action is a rule from the config.

## What it does automatically

### At the door (waiting room)

| Rule | What it does | Current setting |
|---|---|---|
| Auto-admit | Admits people one at a time, in arrival order | Each waits at least 10 s; admits 6 s apart; slows to 20 s (stage 1) and 60 s (stage 2) |
| Welcome | Private welcome after admit | 10 s after admit |
| Generic names | "Zoom User", "iPhone", "iPad" renamed to "Zoom User 1", "2"... and told privately how to ask a co-host for a name | On |
| Duplicate names | Same name as someone present becomes "Pat S 1", "Pat S 2" | On |
| Remove list | Exact-name matches removed from the waiting room, hosts told | List empty; team adds names with `/remove_list_add` |
| Disruptor names | Names *containing* a listed phrase removed, hosts told | `zoom support`, `zoom admin` |
| No re-admit | Someone the bot removed who comes back is never auto-admitted; a host decides | On, hold |
| Trusted-name hold | A waiting-room name that is, or is very close to, an Anchor's or servant's name is never auto-admitted; a host decides | On (the fix we added) |
| Camera required | Sends people with camera off back | Off |
| Profile picture watch | Would alert or remove on a picture change | **Off, keep off.** Zoom doesn't send the event to bots, so it caused false removals |

### In chat

| Rule | What it does | Current setting |
|---|---|---|
| Slow mode | One message per person every N seconds; extras deleted | 30 s |
| Newly admitted wait | Can't post to everyone for N seconds after joining | 60 s |
| Links | Links to everyone deleted, except allowed sites; email addresses allowed | Allowed: aa.org, aa-intergroup.org |
| Text art | Deletes pictures made of symbols, very long messages | Over 6 lines or 500 characters |
| Banned words, tier 1 | Message deleted; person removed or held on first try | **List empty** |
| Banned words, tier 2 | Message deleted; removed or held on the 3rd try | **List empty** |
| Repeat chat | Same message 3 times within 30 s: copies deleted, person removed or held. Exception: a message containing "help", "ayuda", "auxilio" or "socorro" is never removed for repeating; hosts are asked to reach out | **Hold** (testing) |
| Hand spam | Raising and lowering a hand 3 times in 10 s | **Hold** (testing) |
| Early hands | A hand raised in the first 5 minutes after admit is lowered, with a private note | 300 s |
| Private messages to the bot | Same word and repeat rules apply. Messages that pass are forwarded to hosts (one per person per 30 s, emails and codes removed) | On |
| Auto slow-down | If 3 different people break chat rules within 60 s, or chat gets very busy (40 messages from 15+ people in 30 s), it moves to stage 1, then stage 2, and posts a notice. Returns to normal after 5 or 10 quiet minutes | See stages below |

Stages:
- Standard: slow mode 30 s, new-arrival wait 60 s, admits 6 s apart.
- Stage 1: slow mode 30 s, new-arrival wait 60 s, admits 20 s apart.
- Stage 2: slow mode 60 s, new-arrival wait 120 s, tier 2 strikes drop to 2, admits 60 s apart.

Hosts and co-hosts are never affected by chat rules.

### Other behavior

- **Renaming themselves:** when it becomes co-host it turns off "participants can rename themselves" and turns it off again if someone turns it back on (the name lists depend on it).
- **Anchors:** trusted by exact screen name. The bot never removes an Anchor or deletes their chat, and tells the team if the last Anchor leaves.
- **Handoff:** `/handoff NAME` lets another Anchor take over during the day.
- **Always on:** between meetings it keeps retrying to join every 60 seconds.
- **Co-host on request:** a servant sends `/cohost` in the team chat, with their exact Zoom name, and the bot makes them co-host (only when the bot is host).
- **Lanes:** servants take and pass lanes (waiting room, chat, video); the team is told if a lane goes uncovered.
- **Watch flags:** a host flags a name, and the bot alerts when that person renames, raises a hand, leaves, comes back to the waiting room.
- **Incident drafts:** after every removal, a draft with the time and the rule goes to the team chat (no names).
- **Hourly summary:** counts with no names, plus who holds which lane.
- **Chat closed:** hosts or servants can close chat (one message per person every 5 minutes) and open it again.
- **Chat drops:** scripted posts at set times. **None are set up yet.**
- **Attendance verification:** link mode or email mode. **Off.**
- **Monthly report:** counts only, by `/report`.
