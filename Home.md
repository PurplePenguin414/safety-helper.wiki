# Safety Helper (our fork)

Safety Helper is a rule-based Zoom co-host bot for large open meetings. It runs the waiting room and the chat by rules the group sets, and it tells hosts what it did. It is not AI: every action is a rule in a settings file.

This is a fork of [SafetyHelperProject/safety-helper](https://github.com/SafetyHelperProject/safety-helper) with two changes. See [[Changes in this Fork|Changes-in-this-Fork]].

## Pages

- [[What the Bot Does|What-the-Bot-Does]]: every rule and its setting
- [[Messages and Prompts|Messages-and-Prompts]]: everything the bot says, and where to change it
- [[Commands|Team-Chat-Commands]]: team chat and host commands
- [[Setup Guide|Setup-Guide]]: from a blank server to a running bot
- [[Testing Checklist|Testing-Checklist]]: what to try in a practice meeting
- [[Troubleshooting]]: problems we hit and the fixes
- [[Changes in this Fork|Changes-in-this-Fork]]: what we changed from the original

## The short version

- The bot joins the meeting and does nothing until a host makes it **co-host**.
- Once co-host, it admits people one at a time, removes or holds names on the lists, deletes spam and links, slows chat down when there's trouble, and protects Anchors from copycat names.
- Hosts get private notes in Zoom. The team gets a copy of every note in a Telegram group.
- The bot logs times and actions only. It never logs names or chat text.

## Keep these private

`.env` and `config.toml` hold keys, meeting details and names. Never put them in git, chat, screenshots, or this wiki.
