
Use a practice meeting, never the real one. Keep removals on `hold`.

| Try this | You should see |
|---|---|
| Start the bot, then the meeting | The bot joins and waits. Telegram says it is waiting to be made co-host |
| Make it co-host | "Safety bot is co-host and running." to Anchors. Telegram `/status` shows co-host |
| Join with a default name (iPhone, Zoom User) | Renamed "Zoom User N", a private note on how to change it |
| Join with a listed disruptor name (exactly) | Removed from the waiting room, host notified |
| Join with the same name twice | The second becomes "Name 1" |
| Post in chat right after being admitted | The message is deleted, a private note says chat opens after the wait |
| Send the same message 3 times quickly | Copies deleted, sent back to the waiting room, not re-admitted |
| Post a link | Deleted, unless the site is allowed |
| Raise your hand right after being admitted | Hand lowered, a private note |
| Join with a name very close to an Anchor's | Held in the waiting room, hosts warned |
| Send the bot a private message | Hosts get it, you get a thank-you |
| Telegram `/status`, `/chatclose`, `/chatopen` | Replies in the group, chat behaves as asked |
| Stop the bot (`Ctrl+C`) | "Safety bot is no longer co-host and has stopped." |

Still to test before the real meeting: hand spam, an Anchor leaving, handing over each hour, and more people.
