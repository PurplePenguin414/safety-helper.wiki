<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Changes in this fork</h1>
<p>This fork of <a href="https://github.com/SafetyHelperProject/safety-helper">Safety Helper</a> has two code changes on top of the original. Both are on <code>main</code>. The tuned settings for our meeting live in <code>config.toml</code> on the server and are not part of the code.</p>
<h2>1. Anchor name-spoof fix</h2>
<p><strong>Problem:</strong> the bot decided someone was an Anchor or listed servant by their Zoom screen name. Anyone could copy that name (or something almost identical, like <code>Pat.S</code> or <code>PatS</code>) and be treated as a trusted person.</p>
<p><strong>What changed</strong></p>
<ul>
<li>A name only counts as an Anchor or servant when it matches <strong>exactly</strong>. A close lookalike is never trusted.</li>
<li>A waiting-room name that is, or is very close to, an Anchor's or servant's name is <strong>never auto-admitted</strong>. A host looks at it and decides.</li>
<li>Hosts and co-hosts get a warning when a lookalike name arrives ("very close to an Anchor's or a servant's name").</li>
<li>Servant arrival alerts ("Sam S is in the meeting") fire on the exact name only.</li>
<li>New setting in <code>[team]</code>: <code>hold_trusted_names = true</code> (default on). Set it to <code>false</code> to go back to the old behavior.</li>
<li>11 new tests. The full suite is 176 tests.</li>
</ul>
<p><strong>Files:</strong> <code>safetybot/team.py</code>, <code>safetybot/engine.py</code> (one line), <code>tests/test_team.py</code>, <code>README.md</code>, <code>config.example.toml</code>.</p>
<h2>2. Host note routing and Telegram copies</h2>
<p><strong>Problem:</strong> every note the bot sends to hosts ("Removed a disruptor-list name...", "Admitted...", and so on) went as a private Zoom message to every host and co-host. Zoom's SDK only lets a bot message everyone or one person, so a shared host-only group isn't possible. In a busy hour the notes were noisy.</p>
<p><strong>What changed</strong></p>
<ul>
<li><strong>Telegram gets a copy of every host note.</strong> If the same text is already going to the team chat in the same step, it isn't posted twice.</li>
<li><strong>Each note now has a route</strong> for its Zoom delivery:</li>
</ul>

Route | Who gets it in Zoom
-- | --
all (default) | Every host and co-host
anchors | Only Anchors in the meeting
host | Only the host who gave the command
none | Nobody in Zoom (Telegram and the log still have it)


<p><strong>How to change a route:</strong> in <code>safetybot/engine.py</code> or <code>safetybot/team.py</code>, add <code>route="anchors"</code> (or <code>host</code>, <code>none</code>) to the <code>act("notify_staff", ...)</code> call for that note. For <code>host</code>, also pass <code>user_id=host.user_id</code>. The delivery code is in <code>safetybot/zoombot.py</code>, in the <code>notify_staff</code> handler.</p>
<p><strong>Privacy note:</strong> the Telegram copies include participants' names. Keep the Telegram group limited to the people who should see them.</p>
<p><strong>Files:</strong> <code>safetybot/engine_base.py</code>, <code>safetybot/engine.py</code>, <code>safetybot/zoombot.py</code>.</p>
<h2>Settings we changed (config only, not in git)</h2>
<p>Our meeting uses a tuned <code>config.toml</code>: slow mode 30 s, new-arrival chat wait 60 s, links limited to our allowed sites, removals set to <strong>hold</strong> instead of remove while testing, and automatic slow-down stages. Keep <code>config.toml</code> and <code>.env</code> out of git. They contain meeting and key details.</p>
<h2>Updating the server</h2>
<pre><code>cd /opt/safety-helper
git pull origin main
docker compose build
docker compose up
</code></pre></body></html><!--EndFragment-->
</body>
</html>