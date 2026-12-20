
## Team chat (Telegram)

Send these in the team group. The bot only reads messages that start with `/`.

| Command | What it does |
|---|---|
| `/cohost [YOUR ZOOM NAME] [LANE]` | Ask the bot to make you co-host and take a lane |
| `/in [YOUR ZOOM NAME] [lane]` | Sign on as a servant |
| `/out` | Sign off |
| `/take LANE`, `/pass [LANE]` | Take or give up a lane (waiting room, chat, video) |
| `/break`, `/back` | Step away and come back |
| `/lanes` | Show who holds which lane |
| `/status` | Is the bot co-host, how many are in, who is waiting, chat stage, Anchor present |
| `/watch NAME`, `/unwatch NAME`, `/watching` | Flag a name and get alerts when they act |
| `/chatclose`, `/chatopen` | Close or reopen chat (one message per person every few minutes while closed) |
| `/chatreset`, `/slow1`, `/slow2` | Set the chat slow-down stage |
| `/report [YYYY-MM]` | Monthly counts (no names) |
| `/anchor`, `/handoff ANCHOR`, `/join` | Anchor slots and handing the bot to another Anchor |
| `/post NAME`, `/post ?` | Post a scripted chat drop, or list them |
| `/add_chat NAME TEXT [TIME]`, `/remove_chat NAME` | Add or remove a scripted chat drop (Telegram group admins only) |
| `/remove_list_add NAME`, `/remove_list_delete NAME` | Change the remove list |
| `/lists`, `/list_check NAME` | See the lists, or check one name |
| `/help` | Show the command list |

## Private chat to the bot in Zoom (hosts and co-hosts)

`status`, `chat reset`, `slow 1`, `slow 2`, `chat close`, `chat open`, `verify open`, `verify close`, `watch NAME`, `unwatch NAME`, `watching`, `override cohost NAME`, `remove list add NAME`, `remove list delete NAME`, `lists`, `list check NAME`, `post NAME`, `post ?`

Members' private messages are not commands. The bot passes them on to hosts.
