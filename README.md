# Operation: Signals & Secrets — the website

This folder is a complete, self-contained website for a summer of missions. Every page
links to the others, with a "Mission HQ" button at the top of each one. `index.html`
is the home page.

You can open `index.html` on your own computer right now (double-click it) to try it
out. To get a real web address the agent can visit from any device, follow the steps below.

--------------------------------------------------------------------------------
PUBLISHING TO GITHUB PAGES (free, ~10 minutes, one-time setup)
--------------------------------------------------------------------------------

1. Make a free GitHub account at https://github.com  (skip if you have one).

2. Create a new repository:
   - Click the "+" top-right → "New repository".
   - Name it something like:  signals-and-secrets
   - Set it to "Public".
   - Do NOT add a README (this folder already has one).
   - Click "Create repository".

3. Upload these files:
   - On the new repo page, click "uploading an existing file".
   - Drag in EVERY file from this folder (index.html and all the rest).
   - Click "Commit changes".

4. Turn on Pages:
   - Go to the repo's "Settings" tab → "Pages" (left sidebar).
   - Under "Branch", choose "main" and "/ (root)", then "Save".

5. Wait about 1–2 minutes, then refresh the Pages settings screen. It will show:
       Your site is live at  https://YOUR-USERNAME.github.io/signals-and-secrets/
   That link is the home page. Bookmark it on the agent's device.

--------------------------------------------------------------------------------
GOOD TO KNOW
--------------------------------------------------------------------------------

- The two code files are linked from the home page so they open in the right
  viewer automatically:
    * mission-01-caesar-cracker.ipynb  → opens directly in Google Colab
    * mission-04-field-messenger.ino   → opens on GitHub with syntax highlighting
      (from there, copy it into the Arduino IDE)

- The home page has a "mark mission complete" circle on each mission card. Progress
  is saved in the browser (per device), so the agent can stamp missions done along the way.

- To PRINT any sheet nicely (cipher wheel, briefs, primer), open it in the browser
  and use the browser's Print command. Set scale to 100% (not "fit to page") so the
  cipher wheel stays round. The HQ nav bar is automatically hidden when printing.

- To change anything later, just upload a new version of that file to the repo —
  the website updates within a minute.

--------------------------------------------------------------------------------
WHAT'S IN HERE
--------------------------------------------------------------------------------

  index.html ........................ Mission HQ (the home page — start here)
  dossier.html ...................... The summer master plan + mind map
  brief.css ......................... Shared styles for all mission briefs
  mission-00.html ... mission-05.html, mission-S.html
                                      The seven mission briefs, one page each
                                      (01 has an interactive cipher wheel,
                                       02 has a tap-to-send Morse key)
  mission-01-kit.html ............... Mission 01 printable Codebreaker's Kit
  mission-01-caesar-cracker.ipynb ... Mission 01 Python notebook (for Colab)
  mission-02-field-pack.html ........ Mission 02 SDR + Morse + range log
  radio-primer.html ................. Illustrated primer: waves & antennas
  mission-04-field-messenger.ino .... Mission 04 Arduino code for the LoRa radios
