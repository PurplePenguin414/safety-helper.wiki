
This fork of [Safety Helper](https://github.com/SafetyHelperProject/safety-helper) has two code changes on top of the original. Both are on `main`. The tuned settings for our meeting live in `config.toml` on the server and are not part of the code.

## 1. Anchor name-spoof fix

**Problem:** the bot decided someone was an Anchor or listed servant by their Zoom screen name. Anyone could copy that name (or something almost identical, like `Pat.S` or `PatS`) and be treated as a trusted person.

**What changed**

- A name only counts as an Anchor or servant when it matches **exactly**. A close lookalike is never trusted.
- A waiting-room name that is, or is very close to, an Anchor's or servant's name is **never auto-admitted**. A host looks at it and decides.
- Hosts and co-hosts get a warning when a lookalike name arrives ("very close to an Anchor's or a servant's name").
- Servant arrival alerts ("Sam S is in the meeting") fire on the exact name only.
- New setting in `[team]`: `hold_trusted_names = true` (default on). Set it to `false` to go back to the old behavior.
- 11 new tests. The full suite is 176 tests.

**Files:** `safetybot/team.py`, `safetybot/engine.py` (one line), `tests/test_team.py`, `README.md`, `config.example.toml`.

## 2. Host note routing and Telegram copies

**Problem:** every note the bot sends to hosts ("Removed a disruptor-list name...", "Admitted...", and so on) went as a private Zoom message to every host and co-host. Zoom's SDK only lets a bot message everyone or one person, so a shared host-only group isn't possible. In a busy hour the notes were noisy.

**What changed**

- **Telegram gets a copy of every host note.** If the same text is already going to the team chat in the same step, it isn't posted twice.
- **Each note now has a route** for its Zoom delivery:

| Route | Who gets it in Zoom |
|---|---|
| `all` (default) | Every host and co-host |
| `anchors` | Only Anchors in the meeting |
| `host` | Only the host who gave the command |
| `none` | Nobody in Zoom (Telegram and the log still have it) |

- **Current routing**

| Note | Route |
|---|---|
| "Safety bot is co-host and running." | anchors |
| "Someone turned on rename themselves..." | anchors |
| Default-name renames ("Renamed ... to Zoom User 3", "... is in (arrived as ...)") | none |
| "Admitted [name]" | none |
| "[host] reset the chat" / "set chat to stage N" | host |
| Everything else (removals, holds, help requests, deleted messages, private messages from members, hand spam, chat slow-down, lookalike names) | all |

**How to change a route:** in `safetybot/engine.py` or `safetybot/team.py`, add `route="anchors"` (or `host`, `none`) to the `act("notify_staff", ...)` call for that note. For `host`, also pass `user_id=host.user_id`. The delivery code is in `safetybot/zoombot.py`, in the `notify_staff` handler.

**Privacy note:** the Telegram copies include participants' names. Keep the Telegram group limited to the people who should see them.

**Files:** `safetybot/engine_base.py`, `safetybot/engine.py`, `safetybot/zoombot.py`.

## Settings we changed (config only, not in git)

Our meeting uses a tuned `config.toml`: slow mode 30 s, new-arrival chat wait 60 s, links limited to our allowed sites, removals set to **hold** instead of remove while testing, and automatic slow-down stages. Keep `config.toml` and `.env` out of git. They contain meeting and key details.

## Updating the server

```
cd /opt/safety-helper
git pull origin main
docker compose build
docker compose up
```
