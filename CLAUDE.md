# Claude gift page: hosting setup

## What this is
A one-page, just-for-fun "unwrap your gift" experience for 4As staff, announcing that everyone is getting Claude.
Staff get an email with an "Unwrap your gift" button that links here. They tap the red 4As-patterned present a few
times to tear the paper off, a card pops out ("Claude is on the way") with the Claude logo, and an orange cat jumps out of
the box, bats a paper ball around, then comes back and naps in the box. No tracking, no backend, no forms.

The goal of this session is only to **put `index.html` online** and give Kevin the link. Do not redesign the page.

## Files
- `index.html`: the whole page in one self-contained file (styles, script, images and the bundled Preact + htm
  library are all inside it). Only outside request: Google Fonts (Manrope). Already has
  `<meta name="robots" content="noindex, nofollow, noarchive">` so search engines skip it.
- `apps-script/`: the same page packaged as a Google Apps Script web app (`Code.gs`, `appsscript.json`, `index.html`).
  Keep `apps-script/index.html` identical to the top-level `index.html` (copy it over after any change).

## Two ways to host it (ask Kevin which, if he hasn't said)

### Option A: GitHub Pages (public link, simplest)
Anyone with the link can open it; the repo is public. Kevin already started a repo named `pmi-team/claudegift`
(public, empty, no README) in the GitHub web UI. It may or may not exist yet, so check first.

1. Check tools: `gh --version` and `gh auth status`. If not signed in, ask Kevin to run `gh auth login` himself.
2. Does the repo exist? `gh repo view pmi-team/claudegift`
   - Exists: `git init -b main`, `git add index.html CLAUDE.md`, commit, `git remote add origin https://github.com/pmi-team/claudegift.git`, `git push -u origin main`.
   - Doesn't exist: `gh repo create pmi-team/claudegift --public --source=. --remote=origin --push` (after `git init -b main` and a commit).
   - Only `index.html` needs to be on the site. It's fine to leave `apps-script/` out of the repo.
3. Turn on Pages from `main` / root:
   `gh api -X POST repos/pmi-team/claudegift/pages -f "source[branch]=main" -f "source[path]=/"`
   (If it says Pages already exists, use `-X PUT` with the same fields.)
   If the org blocks Pages, tell Kevin an org admin has to allow it. Don't work around it.
4. Get the link: `gh api repos/pmi-team/claudegift/pages --jq .html_url`
   Expected: https://pmi-team.github.io/claudegift/. The first build takes 1 to 2 minutes; check
   `gh api repos/pmi-team/claudegift/pages/builds/latest --jq .status` until it says `built`.
5. Open the link and confirm it loads (the red present and "a little something for you" heading).

### Option B: Google Apps Script web app (only people at the 4As can open it)
Anyone signed in with a 4As Google account can open it; everyone else gets a Google sign-in wall. Free, no tracking.
Needs `clasp` (Google's command-line tool for Apps Script) and Kevin's Google sign-in.

1. `npm install -g @google/clasp`, then have Kevin run `clasp login` himself (it opens a browser).
   He must also turn on the Apps Script API once at https://script.google.com/home/usersettings.
2. From `apps-script/`: `clasp create --type webapp --title "Claude gift"`. This makes `.clasp.json`; keep the
   existing `appsscript.json` (if clasp overwrote it, restore the version in this folder).
3. `clasp push -f`, then `clasp deploy --description "v1"`.
4. The web app link is `https://script.google.com/a/macros/<domain>/s/<deploymentId>/exec`, or open the project with
   `clasp open` → Deploy → Manage deployments and copy the Web app URL.
5. `"access": "DOMAIN"` only works for a Google Workspace account. If Kevin's account isn't Workspace, or his admin
   blocks it, say so and offer Option A.
6. To update later: change `index.html`, copy it into `apps-script/`, `clasp push -f`, then
   `clasp deploy -i <deploymentId>` so the link stays the same.

## After it's live
- Give Kevin the link; it goes on the email's "Unwrap your gift" button.
- Suggest he opens it on his phone and laptop once before sending.

## Notes
- The Claude logo in the card's badge came from a third-party logo site (seeklogo), stacked as spark over the word
  "Claude". If Kevin gets the official file from Anthropic, swap the two `<img src="data:image/svg+xml;base64,...">`
  in the `.badge` div (spark first, wordmark second). Check Anthropic's partner brand guidelines before a wide send.
- Write in American English for Kevin.
- Brand: 4As red #b80000, Night Sky #003d5c, Manrope font. The design lives in a Claude design canvas;
  big visual changes are easier there than in this file.
