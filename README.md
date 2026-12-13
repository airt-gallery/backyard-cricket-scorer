# Backyard cricket scorer

A free, offline backyard cricket scorer for your phone. Name two teams, pick the overs and wickets, then tap big buttons for runs, wides and outs. It counts the overs, ends each innings, shows the target in the chase and tells you who won.

Built by MSTR BLDR on **AiRT Official**, to teach keeping a list of small events and working the totals out from it.

## What it does

- **Set up the match.** Batting first and bowling first team names (up to 24 characters, never the same name twice), 1 to 20 overs each and 1 to 10 wickets each. Start with the button or the Enter key.
- **Tip and run switch.** If the bat touches the ball, you must run. When it's on, the board shows the rule and the 0 button says "missed it".
- **Big buttons for every ball:** 0, 1, 2, 3, 4 and 6 runs, Wide (one run, not a fair ball, so it's bowled again) and OUT.
- **The board:** score and wickets, overs (fair balls only), wides, and this over's balls in a row. The end of each over is called.
- **The innings ends by itself** when the overs or the wickets run out, and the buttons lock so nobody scores by accident.
- **The chase:** the target, and runs needed from how many balls. The first innings score stays on screen.
- **The result:** win by wickets, win by runs, or a tie.
- **Undo last ball** (even back into the first innings), and **New match** needs two taps, disarms after 5 seconds and keeps the team names.
- **A sun-smart tip** credited to Cancer Council Australia (SunSmart), general guide only.
- Saved in this browser only (key `backyard-cricket-scorer-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, pictures, logos, trackers, accounts or Ai features. Anything you type is shown as plain text.

The team names in the video (The Possums and The Galahs) are made up. No players are named and no real people appear.

## A list of balls makes the score (today's skill)

- **Each ball is one small record:** "0" to "6" for runs off the bat, "wd" for a wide, "w" for an out. That list and the setup are all that's saved.
- **Everything else is worked out from the list:** runs, wickets, fair balls, overs (fair balls divided by six), this over's balls, whether the innings is done, and the result.
- **Undo is easy:** take the last ball off the list, and every number on the board works itself out again.

## How it was tested

Checked in headless Chrome with the internet blocked (63 automated checks, all pass). 600 random matches (1 to 20 overs, 1 to 10 wickets, random balls): every score, over count, this-over row, innings end and result matched a separate Python count, and saved data with extra balls after an innings ended is trimmed. A hand-checked match through the buttons: both team names needed and never the same (any capitals), the Enter key, runs and wides adding up, wides not counted as fair balls, the end of the over called, a new over row, Undo, all out ending the innings and locking the buttons, saved after a reload, the second innings target and runs needed, Undo back into the first innings, a chase won by wickets, a finished match reopened by Undo, a tie, a win by runs, the two-tap new match with its 5-second disarm (team names, overs and wickets kept), and tip and run (banner, "missed it", saved after a reload). Odd team names (like `<img ...>`, quotes and emoji) shown as plain text, long names cut at 24, odd or broken saved data falling back safely, every visible button and field at least 44 px, no sideways scroll at 320 px, 390 px and 1280 px, no console errors and no network requests.

## How to run

**Use it free:** https://airt-gallery.github.io/backyard-cricket-scorer/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

Your match stays in that browser on that device. Clearing your browser data clears it.

## The ASTARR prompt used

PROBLEM: Every summer our backyard cricket ends in an argument about the score. Nobody remembers how many runs we've got, how many balls are left in the over, or whether that wide counted. I want a simple scorer on my phone that anyone can tap between balls.

ASTARR PROMPT

ACT AS: A friendly Australian app builder who plays backyard cricket every summer and explains in plain words how apps keep a list of small events and work the totals out from it.

SPECIFIC TOPIC: A backyard cricket scorer for two teams. I set the team names, the overs and the wickets for each side, and switch on a simple tip and run rule if we're playing it, then tap each ball as it happens.

ACTIONS: Let me name both teams, pick the overs and wickets, and tick tip and run. Give me big buttons for 0, 1, 2, 3, 4 and 6 runs, a wide that adds one run and gets bowled again, and an out. Show the score, the overs and this over's balls, call the end of each over, and end the innings when the overs or wickets run out. In the second innings show the target and what's needed from how many balls, then say who won and by how much. Add Undo for the last ball, and a new match that needs two taps. Then test it: random matches checked against a separate count, every way an innings ends, odd names and a reload.

RESULT&RULES: I want one mobile web page with big buttons that work one-handed, saved on this phone only. No connections to the internet or Ai tools, no accounts, and no outside fonts, pictures or logos. Plain summery colours. Show anything I type as plain text. Made-up team names only in any example. Australian English, family-friendly, no personal details.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code and wording: MIT. See [LICENSE](LICENSE).

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
