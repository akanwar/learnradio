# Operation: Signals & Secrets

A hands-on tutorial on how radio works — learn by doing. Over a summer of
spy-themed missions, an agent (and their Handler) crack Caesar ciphers by hand
and in Python, see the radio spectrum with a $30 SDR, earn an FCC Technician
ham license, build a pair of LoRa radios, and run a field operation that uses
every skill at once — with Claude Shannon as the patron of the whole story.

**Live site:** https://akanwar.github.io/learnradio/

The site is completely self-contained: plain HTML pages sharing two small CSS
files, with no build step. You can open `index.html` straight from this folder
in a browser to try everything locally.

## What's in here

```
index.html ........................ Mission HQ (the home page — start here)
dossier.html ...................... The summer master plan + mind map
brief.css ......................... Shared styles for the mission briefs
caveat.css ........................ Shared style for the accuracy note
mission-00.html … mission-05.html,
mission-S.html .................... The seven mission briefs, one page each
                                    (01 has an interactive cipher wheel,
                                     02 has a tap-to-send Morse key)
mission-01-kit.html ............... Mission 01 printable Codebreaker's Kit
mission-01-caesar-cracker.ipynb ... Mission 01 Python notebook (opens in Colab)
mission-02-field-pack.html ........ Mission 02 SDR + Morse + range log
radio-primer.html ................. Illustrated primer: waves & antennas
mission-04-field-messenger.ino .... Mission 04 Arduino code for the LoRa radios
LICENSE ........................... CC BY 4.0 (content)
LICENSE-CODE ...................... MIT (code)
```

## Publishing to GitHub Pages

Free, about 10 minutes, one-time setup:

1. Make a free GitHub account at https://github.com (skip if you have one).
2. Create a new repository: click the **+** top-right → **New repository**,
   name it something like `signals-and-secrets`, set it to **Public**, do
   *not* add a README (this folder already has one), and click
   **Create repository**.
3. Upload these files: on the new repo page, click *uploading an existing
   file*, drag in **every** file from this folder (`index.html` and all the
   rest), and click **Commit changes**.
4. Turn on Pages: go to the repo's **Settings** tab → **Pages** (left
   sidebar). Under *Branch*, choose `main` and `/ (root)`, then **Save**.
5. Wait a minute or two, then refresh the Pages settings screen. It will show
   `Your site is live at https://YOUR-USERNAME.github.io/signals-and-secrets/`.
   That link is the home page — bookmark it on the agent's device.

## Good to know

- The two code files are linked from the home page so they open in the right
  viewer automatically:
  - `mission-01-caesar-cracker.ipynb` → opens directly in Google Colab
  - `mission-04-field-messenger.ino` → opens on GitHub with syntax
    highlighting (from there, copy it into the Arduino IDE)
- The home page has a *mark mission complete* circle on each mission card.
  Progress is saved in the browser (per device), so the agent can stamp
  missions done along the way.
- To **print** any sheet nicely (cipher wheel, briefs, primer), open it in the
  browser and use the browser's Print command. Set scale to **100%** (not
  "fit to page") so the cipher wheel stays round. The nav bar is automatically
  hidden when printing.
- To change anything later, just upload a new version of that file to the
  repo — the website updates within a minute.
- If you fork or republish under a different repo name, also update the two
  hardcoded links in `index.html` (the Colab notebook and the Arduino file
  both point at `akanwar/learnradio`) so they follow your copy.

## Accuracy note

This guide was drafted with AI assistance and reviewed by a human, but it will
contain mistakes. Treat it as a starting point, not gospel: verify anything
important against the linked references before you rely on it. Spotted an
inaccuracy? Please open an issue or pull request — corrections are exactly why
this lives on GitHub.

## Contributing

Issues and pull requests are welcome — fixes for factual errors, broken links,
and unclear instructions most of all.

## License

Dual-licensed:

- **Content** (HTML text, printables, diagrams): [CC BY 4.0](LICENSE)
- **Code** (the notebook, the Arduino sketch, and inline JavaScript such as
  the cipher wheel and progress stamps): [MIT](LICENSE-CODE)

Attribution example:

> Based on *learnradio* by Ansh Kanwar — github.com/akanwar/learnradio
