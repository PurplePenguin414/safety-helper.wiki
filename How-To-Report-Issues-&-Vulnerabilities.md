<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Security Policy</h1>
<p>This is a fork of <a href="https://github.com/SafetyHelperProject/safety-helper">Safety Helper</a>, a rule-based Zoom co-host bot for open recovery meetings. It is run by volunteers. Please report problems privately and give us a little time to fix them.</p>
<h2>Supported versions</h2>
<p>This project doesn't make numbered releases. Only the latest code on the <code>main</code> branch gets security fixes. If you run an older copy, update first (<code>git pull origin main</code>, then <code>docker compose build</code>) and check whether the problem is still there.</p>

Version | Supported
-- | --
Latest main | Yes
Anything older | No


<h2>Reporting a vulnerability</h2>
<p><strong>Please don't open a public issue or pull request for a security problem.</strong> A public report can let someone abuse the bot while a meeting is running.</p>
<p>Report it privately instead:</p>
<ol>
<li>Go to the <strong>Security</strong> tab of this repository.</li>
<li>Click <strong>Report a vulnerability</strong> and fill in the form.</li>
</ol>
<p>If that button isn't there, open a public issue that says only "I have a security report, please contact me." Don't put any details in it. We'll reply with a private way to reach us.</p>
<h3>What to include</h3>
<ul>
<li>What the problem is and what an attacker could do with it.</li>
<li>The steps to reproduce it, or a short description of how you found it.</li>
<li>The version (the commit you tested) and whether you used our settings or the defaults.</li>
<li>Any fix you suggest. It's welcome but not required.</li>
</ul>
<h3>Please never include</h3>
<ul>
<li>Real names of meeting participants or anyone in a meeting. Meetings are anonymous.</li>
<li>Meeting IDs or passcodes, Zoom Client Secrets, OAuth or refresh tokens, Telegram bot tokens, or the contents of <code>.env</code> or <code>config.toml</code>.</li>
<li>Recordings, screenshots of a live meeting, or chat text from real members.</li>
</ul>
<p>If you come across any of these in the code, a log, or a screenshot, tell us without copying them into the report.</p>
<h2>What to expect</h2>
<p>We are volunteers, so these are goals and not guarantees.</p>
<ul>
<li><strong>Within 7 days:</strong> we confirm we got your report.</li>
<li><strong>Within 14 days:</strong> we tell you whether we accept it as a vulnerability, and why.</li>
<li><strong>If accepted:</strong> we work on a fix and keep you updated at least every 14 days. Once the fix is released, we credit you in the notes if you'd like. Tell us if you'd rather stay unnamed.</li>
<li><strong>If declined:</strong> we explain our reasoning. You're welcome to reply with more information.</li>
</ul>
<p>Please give us 90 days to fix a problem before you share it publicly. If it is being used against meetings right now, tell us and we'll move faster.</p>
<h2>What counts</h2>
<p>These are examples of things we want to hear about:</p>
<ul>
<li>A way to make the bot trust, admit, or promote someone it shouldn't, such as getting around the Anchor name checks.</li>
<li>A way to make the bot remove, hold, or silence people it shouldn't.</li>
<li>A way to read the remove list, the hashed name lists, or any secret from the server, the logs, or the team chat.</li>
<li>A way to send commands to the bot without being on the team, through Zoom or Telegram.</li>
<li>Secrets, names, or chat text showing up in the logs or in team chat posts where they shouldn't.</li>
<li>Problems in how the bot handles Zoom, Telegram, or email credentials.</li>
</ul>
<p>These are generally not in scope: ordinary misuse by a host or co-host, a person making a new Zoom account to rejoin after being removed, and weaknesses in Zoom, Telegram, or Docker themselves (please report those to their makers).</p>
<h2>Known limitations</h2>
<p>We prefer to be open about what the bot doesn't protect against:</p>
<ul>
<li><strong>Names can be copied.</strong> The bot only trusts an exact match of an Anchor's or servant's screen name, and holds close lookalikes for a host to check. It can't see lookalikes made with unusual characters from other alphabets. A person still has to look.</li>
<li><strong>The Docker container runs as root.</strong></li>
<li><strong>Rewrites of <code>.env</code> aren't atomic.</strong> If the server stops at the wrong moment while a token is being saved, the file could be damaged. Keep a private copy of it.</li>
<li><strong>Losing the <code>VOA_HASH_KEY</code> in <code>.env</code> empties the name lists.</strong> The names are stored only as fingerprints, so they can't be recovered.</li>
<li><strong>Telegram copies of host notes include participants' names.</strong> Keep the team group limited to the people who should see them.</li>
</ul>
<h2>For people running the bot</h2>
<ul>
<li>Keep <code>.env</code> and <code>config.toml</code> out of git, and out of chat and screenshots.</li>
<li>Keep the Telegram bot's privacy mode <strong>on</strong>, and never make the bot a group admin.</li>
<li>Make the team group invite-only.</li>
<li>Rotate the Zoom Client Secret and the Telegram token if you think they leaked.</li>
</ul>
<h2>Upstream</h2>
<p>If a problem is in the original Safety Helper code and not in our changes, please also report it to the upstream project so everyone gets the fix.</p></body></html><!--EndFragment-->
</body>
</html>