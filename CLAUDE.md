# Call Time

<!-- shared-preferences:start -->
## David's preferences (shared across all of David's apps)

This section is the same in every one of David's app repos. If David states a new general preference
(not specific to this app), add it here, in this file, and commit it. David's Mac copies it to the other repos.

**Who David is.** A guitar teacher and gigging guitarist (he/him) who builds personal and teaching apps with Claude.
Comfortable with tech but not a programmer: explain in plain words, skip jargon, keep replies short and
concrete. Likes to see things working: verify before saying "done".

**How the apps are built and hosted**
- Public web apps on GitHub Pages under the **davyrockett** GitHub account (never an Artifact or a hosted
  service). Live at `https://www.davyrockett.com/<repo>/` (since 2026-10-18; old
  `davyrockett.github.io` links redirect there). The website itself is the `davyrockett.github.io` repo.
- Each app: `index.html` (+ `app.js` / `styles.css` when bigger), `sw.js` service worker for offline use
  with an update banner, `manifest.webmanifest`, `icons/` drawn by `tools/make-icons.py`, a
  `Start <App>.command` for local testing on the Mac, and a README written for David.
- **`move.js`** (since 2026-10-17): every app loads `move.js` as its first script and lists it in `sw.js`
  `ASSETS`. It carries the app's settings over when the apps move from davyrockett.github.io to
  davyrockett.com (plan: `Claude Apps/move-to-davyrockett-com.md`; master copy `Claude Apps/tools/move.js`).
  Keep it; a new app gets a copy with `data-keep` set to its own localStorage key prefix.
- **`suite.js`** (since 2026-10-18): every app also loads `<script src="suite.js" defer></script>` (in `ASSETS` too).
  It shows an "All apps" button when the app was opened from David's app suite (www.davyrockett.com/apps, one Home
  Screen icon for everything; master copy `Claude Apps/tools/suite.js`). New apps get it too. If a new app syncs,
  add it to `SYNCED` in the website's `apps/launcher.js` so the suite's one access key reaches it.
- **`share.js`** (since 2026-10-19): Settings in every app has a **Share** section (the app's link, "Copy link",
  and "Share…" where the device can). Load `<script src="share.js" defer></script>` (in `ASSETS` too) and add a
  `data-share` block using the app's own classes (see `Claude Apps/tools/share.js`). First Frets has its own
  share section with a QR code instead.
- **Every change must bump the version** (`tools/bump.sh` where it exists, otherwise `VERSION` in `sw.js`
  and the matching app version). Without it, installed copies on phones never update.
- Settings (gear icon) always has **Appearance: Light / Dark / Auto** and **Check for updates**.
  Apps open in **Light** unless changed in Settings.
- Design follows David's First Frets app: warm off-white / dark-brown palette, bright orange accent (#F57C14; dark mode #FF9433; David tried his logo orange #E27039, too red) and
  davyrockett grey secondary text (#676767; dark mode #A3A3A3),
  Big Shoulders Display headings, Atkinson Hyperlegible body text, works well on a phone.
- Data lives on the device (localStorage / IndexedDB). Apps whose data must sync between phone and Mac
  use a separate `davyrockett/<app>-data` repo (`data.json`) and an access key pasted into Settings.
  Never commit keys, tokens or anything in `private/`.
- **Publish when done:** commit, push to `main`, and confirm the live site shows the new version.
  End with a brief summary of what changed. David's Mac pulls GitHub changes into its Dropbox copy
  automatically, so pushing is all that's needed.

**Taste**
- Labels and descriptions plain and descriptive. Jokes belong in names (e.g. "Page Fright"), not taglines.
- Keep screens uncluttered: show extra controls only when they're relevant.
- Nothing should jump around: when a control doesn't apply, grey it out in place rather than hiding it, and
  reserve space for things that appear, so other controls never shift.
- **Pop-ups close with a tap outside** (David, 2026-10-31): any settings sheet or pop-up closes when you tap or
  click outside it, and still keeps its own Close / Done button. Forms with typing ask "Discard your changes?" first.
- **No AI voices, ever:** no text-to-speech or synthesised singing in any app. Use written instructions on
  screen, and instrument or synth sounds for audio.
- Commit messages: a short, plain description of the change.
- When renaming or moving an app, keep the old address working with a redirect repo.

**New apps:** create the repo under davyrockett and turn on GitHub Pages; David's Mac downloads new
davyrockett repos into `~/Dropbox/Local/Claude Apps/` automatically. Give each new app its own CLAUDE.md
with this section (copy it from any other app) plus an "## This app" section.
Also add every new app to David's unlinked app list, **www.davyrockett.com/apps** (`apps/index.html` in the
website repo, `Claude Apps/website`): icon, name and one-line description, in the right group.
<!-- shared-preferences:end -->

## This app

Countdown of free time before an appointment (for ADHD "waiting mode": David kept recalculating when to start getting
ready). Live: https://www.davyrockett.com/call-time/ See README.md.

- **Publish:** run `tools/bump.sh` (bumps `sw.js` VERSION and `window.APP_VERSION` in index.html), commit, push,
  confirm the live `sw.js` shows the new version.
- **Offline copy fetches `?sw=<version>`** (2026-11-14): GitHub's servers cache files for 10 min (`max-age=600`), and
  David's phone once saved the old v3 page inside the v4 offline copy. Keep the query in `sw.js` install.
- **Test locally:** `python3 -m http.server 8783` here, open http://localhost:8783/.
- Files: `index.html`, `styles.css`, `app.js`. localStorage keys start with `ct.` (`plans`, `routines`, `theme`, `headsup`).
- David's choices (2026-11-14): name "Call Time" (the gig term); biggest thing on screen = free time left, with
  "Free until 10:45" under it; reminders as **Clock app alarms** (changed from calendar files the same day,
  "This calendar function just doesn't seem to work well"); saved routines; NO automatic cushion; a list of upcoming plans; device only, no sync (changed 2026-11-17, see below).
- Claude's choices, not yet confirmed by David: countdown updates once a minute (no seconds); alarm heads-up
  10 min before free time ends (Settings: Off/5/10/15); starter routines Shower + shave 45, Get dressed 10,
  Pack gear 20; a plan disappears once its "be there" time passes.
- **Alarms (v6, 2026-11-14):** a web app can't make Clock alarms, so "Set alarms" opens
  `shortcuts://run-shortcut?name=Call%20Time%20Alarms&input=text&text=…`, one alarm per line, time first
  ("9:45 AM Get ready for Idlewild: Shower + shave"). David builds the shortcut once from the steps in Settings:
  Split Text (Shortcut Input, New Lines) → Repeat with Each → Get Dates from Input (Repeat Item) → Add Alarm
  (Time = Dates, Name = Repeat Item). iOS 27 names (from the iOS 27.2 simulator runtime): the Clock action is "Add Alarm"
  (MobileTimerSupport.CreateAlarmIntent: Time, Name, Repeat, Snooze); Clock's alternative names are "Alarm"/"Timer";
  a new shortcut opens in "Describe a Shortcut" and the action editor is behind Edit. The simulator has no Clock app.
- **Picture guide** `help/guide.html` (linked from Settings > Alarms setup): iPhone 17 / iOS 27.2 Simulator screenshots, orange outlines;
  the Add Alarm card is drawn (no Clock in the Simulator). Raw screenshots in `help/raw/` (gitignored). Gotchas found:
  Repeat with Each and Get Dates don't link up by themselves; Get Dates lands below End Repeat and must be dragged in.
  sw.js only serves the cached app page for `/` and `index.html`, so help pages load as themselves. Alarms: heads-up (Settings, "Free time almost over"), start getting ready,
  leave. Clock alarms have no date, so the button is greyed until 24 h before leaving; old alarms stay in Clock
  (turned off once rung). If the page never goes to the background within 2.5 s, a pop-up says Shortcuts
  didn't open. Confirmed working on David's iPhone 2026-11-14 (test alarm appeared in Clock).
- **Calendar files, dropped (tested by David 2026-11-14):** in iPhone Safari only a downloaded Blob file opened
  Calendar; in a Home Screen app nothing did (data: links, real .ics URLs, SW-made .ics, share sheet).
- **Syncing + iPhone widget (2026-11-17, David: "Is it possible to make an ios widget for it?", then "Go ahead";
  "This idea really does seem to be helping my time anxiety").** Plans and routines also go to the PRIVATE repo
  `davyrockett/call-time-data` (`plans.json`: `{updated, plans, routines}`), newest change wins (`syncNow` in app.js).
  Key: `ct.sync-token` (Apps screen's "Save for every app"), else another app's key on the same site. Pruning past
  plans is not a change to save. The widget is a **Scriptable** script, master copy `widget/Call Time.js`, copied
  into Scriptable's iCloud Drive folder (`~/Library/Mobile Documents/iCloud~dk~simonbs~Scriptable/Documents/`).
  "Connect the widget" (main screen, under Set alarms, since v12) opens `scriptable:///run/Call%20Time?key=…`; the script keeps
  the key in Keychain. Saving a plan (new or edit, v13, David) saves to GitHub first, then opens the same link with
  `&quiet=1` (no pop-up, no preview).
  Widget: relative countdown (no seconds), small/medium/Lock Screen; iOS decides refresh times, so new plans can
  take ~15 min to show. Test it in node with stand-ins for Scriptable's objects (no Scriptable on the Mac).
  The Apps screen's Call Time card + header line read `ct.plans` from the same site's storage.
  Tapping the widget opens Call Time in **Safari** (a widget can't open the Home Screen app), whose storage is
  separate, so the widget's link carries the key after `#k=`; app.js saves it as `ct.sync-token` and wipes it from the
  address (2026-11-17, David: test plan "not showing ... in the browser that it opens"). David keeps the widget on
  the **Lock Screen** only (rectangular, beside weather), not the Home Screen.
