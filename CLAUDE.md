# Freedom — instructions for Claude

Freedom is a single-page app: `index.html` (served by GitHub Pages from `main`), plus `how.html` (the "How Freedom works" document), `doc/` (images) and icons.

## Workflow
- Reply in the user's language (French or English).
- One change per branch, created from `main`. Test with Playwright (WebGL: `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`), push, open a PR, then wait.
- Merge (squash) only when the user says "Push". Then check the live site (https://bolotaure.github.io/freedom/) until the change appears. Never force-push.

## Keep the documentation up to date
Every PR that changes what Freedom does or how it looks also updates, in the same PR:
- **Info popups** (`INFO` in `index.html`, French): the text of the settings concerned, and their illustration in `doc/info/<key>.jpg` (listed in `INFO_IMG_LIST`) when the visible effect changes. Add a popup and an image for any new setting. The popups exist in three languages: French (`INFO` in `index.html`), English (`i18n-info-en.js`) and Japanese (`i18n-info-ja.js`): change all three.
- **Interface texts** are written in English in `index.html`; every new or changed text shown to the user needs its row `[English, French, Japanese]` in `i18n.js` (or a rule in `I18N_RULES` when it has a variable part). Bump the `?v=` of the i18n scripts in `index.html` when they change.
- **`how.html`** (English): the steps and annexes concerned (add an annex if needed and link it from the steps and the annex index).

After each "Push", republish the claude.ai copy of the document (artifact "How Freedom draws 3D", slug `cc269f45-089c-40a8-8f3c-7dae10b8ddcc`): `how.html` with the `doc/*.jpg` images inlined as data URIs, so the copy matches the live site.
