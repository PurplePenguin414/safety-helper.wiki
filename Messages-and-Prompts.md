
Every message the bot sends, and where to change it.

## How to change things

- **Rules and numbers:** edit `config.toml`, then restart the bot (`docker compose up`).
- **Everything members see:** the `[messages]` section of `config.toml` (English) and `[messages.es]` (Spanish). Spanish only goes out if `languages = ["en", "es"]` under `[meeting]`. It is `["en"]` right now.
- **Scripted posts to everyone** (readings, openers, reminders): chat drops. Add them in `config.toml`, or from the team chat with `/add_chat`.
- **Notes to hosts and co-hosts, and team chat replies:** built into the code (listed in sections 4 and 5). To change them, tell me the new wording and I'll make the edit.

## What members see (editable in `[messages]`)

`{seconds}`, `{minutes}`, `{url}` and similar are filled in by the bot. An empty message means it says nothing.

| Key | When it's sent | Current text |
|---|---|---|
| `welcome` | Private, 10 s after admit | Welcome to the meeting. If you have questions, please ask the host. |
| `generic_name` | Private, after welcome, to anyone with a default name | To change your screen name, send a private chat message to a co-host. We suggest first name, last initial, and state, like Pat S - OH. |
| `slowdown_stage1` | To everyone, entering stage 1 | Chat is slowed down for a few minutes: one message every {seconds} seconds. |
| `slowdown_stage2` | To everyone, entering stage 2 | Chat is slowed down further: one message every {seconds} seconds. |
| `slowdown_standard` | To everyone, back to normal | Chat is back to normal. Thank you for your patience. |
| `banned_deleted` | Private, after a banned-word deletion | Decorum tool is running. |
| `slow_mode_deleted` | Private, posted too fast | Chat is limited to one message every {seconds} seconds. |
| `chat_closed_deleted` | Private, posted while chat is closed | Chat is closed for now: one message every {minutes} minutes. Private messages to hosts and co-hosts are always fine. |
| `newly_admitted_deleted` | Private, posted too soon after joining | Welcome. Chat opens for you {seconds} seconds after you arrive. |
| `link_deleted` | Private, link deleted | Decorum tool is running. Links aren't allowed in chat. |
| `text_art_deleted` | Private, text art deleted | Decorum tool is running. |
| `early_hand` | Private, hand raised too soon | Welcome. You just got here, so take some time to listen for the meeting's topic and the discussion, then feel free to raise your hand to share. If you're in distress or need help right away, send a private chat message to a co-host. |
| `private_passed_on` | Private, after forwarding a member's message | Thank you. I passed your message to the hosts and co-hosts. |
| `stopped` | To everyone, if the bot stops being co-host | Safety bot is no longer co-host and has stopped. Hosts are on their own until it's made co-host again. |
| `handoff` | To everyone, during an Anchor handoff | Safety Helper is switching over and will be back in about 2 minutes. Hosts, please cover. |
| `chat_closed` | To everyone, when chat is closed | Chat is closed for now because of disruptions. You can post once every {minutes} minutes. Private messages to hosts and co-hosts are always fine. |
| `chat_opened` | To everyone, when chat reopens | (empty: says nothing) |
| `verify_open`, `verify_link`, `verify_late`, `verify_closed` | Verification, link mode | Only used if verification is turned on |
| `voa_open`, `voa_check_email`, `voa_confirmed`, `voa_reminder`, `voa_code_email`, `voa_subject`, `voa_email` | Verification, email mode | Only used if verification is turned on |

Spanish versions of all of these are in `[messages.es]`. They go out only when Spanish is turned on.

## What hosts and co-hosts see (built into the code)

These are in `safetybot/engine.py` and `safetybot/team.py`. Not editable from the config.

- Safety bot is co-host and running.
- Someone turned on "rename themselves." It stays off while the Safety Helper runs; that's a condition of using it. I turned it off again. Hosts can still rename people.
- Removed a remove-list name from the waiting room: {name}.
- Remove-list name in the waiting room: {name}. Don't admit. Please remove them. *(if set to alert only)*
- Removed a disruptor-list name from the waiting room: {name}.
- Disruptor-list name in the waiting room: {name}. *(if set to alert only)*
- Someone arrived in the waiting room as "{name}", and that name is already here, so I renamed them "{new}".
- {name} was moved back to the waiting room. I won't admit them on my own; a host decides.
- Renamed "{name}" to {new}. I told them privately they can message a co-host to change their name.
- {name} is in (arrived as "{old}"). I told them privately they can message a co-host to change their name.
- Admitted {name} at {time}.
- {name} used a tier 1 word (slur, hate or threat). I deleted it and removed/held them on the first try.
- {name} used tier 2 words {n} times... I deleted the chat ones and removed/held them.
- {name} (repeated the same message). I deleted every copy and removed/held them.
- {name} keeps asking for help in chat. They may need someone: please reach out privately. I won't remove them for repeating.
- Deleted a message from {name}: {reason}. Reasons: posted right after being admitted / text art or a very long message / a link / slow mode (posting too fast) / a banned word / chat is closed.
- {name} sent me this privately: {their message}
- {name} sent me {...}, so I removed them. The repeats weren't passed on.
- {name} raised their hand {n} times in a few seconds, so I removed/held them.
- Chat moved to {stage} at {time}: {reason}.
- {host} reset the chat / set chat to stage {n}.
- A close-lookalike warning when someone arrives with a name very close to an Anchor's or servant's. *(added by our fix)*
- When a held lookalike is waiting: "...I won't admit them on my own; a host decides."

**Commands hosts can send the bot by private Zoom chat:** `status`, `chat reset`, `slow 1`, `slow 2`, `chat close`, `chat open`, `verify open`, `verify close`, `watch NAME`, `unwatch NAME`, `watching`, `override cohost NAME`, `remove list add NAME`, `remove list delete NAME`, `lists`, `list check NAME`, `post NAME`, `post ?`.

Who receives each host note in Zoom is set by its route. See [[Changes in this Fork|Changes-in-this-Fork]].

## What the team chat sees (Telegram, built into the code)

- Safety Helper is in the meeting through {Anchor} and waiting to be made co-host.
- Back in the meeting through {Anchor}. Hosts, please make me co-host. *(after a handoff)*
- Safety Helper left the meeting: it was stopped on its computer. Hosts are on their own until it's started again.
- Status reply: running as co-host, how many in the meeting and waiting, chat stage, whether an Anchor is here, watch list, lanes.
- Incident drafts after each removal, hourly summaries, arrival alerts ("Sam S is in the meeting").
- Replies like: "I only take commands in the team group chat." / "Which Zoom screen name is yours?" / "I don't know that one." plus the command list.

**Team chat commands:** `/cohost`, `/in`, `/out`, `/take LANE`, `/pass`, `/break`, `/back`, `/lanes`, `/status`, `/watch NAME`, `/unwatch NAME`, `/watching`, `/chatclose`, `/chatopen`, `/chatreset`, `/slow1`, `/slow2`, `/report`, `/anchor`, `/handoff NAME`, `/join`, `/post NAME`, `/add_chat NAME TEXT [TIME]`, `/remove_chat NAME`, `/remove_list_add NAME`, `/remove_list_delete NAME`, `/lists`, `/list_check NAME`, `/help`.
