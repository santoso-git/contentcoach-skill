# contentcoach-skill

The public ContentCoach skill and its homepage. Public repository — anything
committed here is published.

## Layout

- `contentcoach/SKILL.md` and `contentcoach/models/*.md` — the skill and one
  recipe per model. **These files are the source**; they are not generated from
  anywhere. Installs clone or fetch them raw from `main`, so a push here is a
  release to everyone who updates.
- `docs/` — the homepage at https://skill.contentcoach.se/, served by GitHub
  Pages from `docs/` on `main`. `docs/CNAME` holds the domain; keep it. The old
  github.io address redirects there.
  Static, no build step, fonts self-hosted in `docs/fonts/`.
- `docs/examples/` — real generations with a `.json` sidecar each. Never show an
  image without its sidecar, and never caption it with words the prompt did not say.
- `LICENSE` — MIT, for the skill, recipes and homepage code. The logo, the
  fonts (`docs/fonts/OFL.txt`) and the example generations are outside it; the
  README's License section says so.
- `PRODUCT.md`, `DESIGN.md`, `.impeccable/` — design context for the homepage,
  **local only**: git-ignored and not on GitHub, since they are not part of the
  skill. Change the page through the `impeccable` skill, which reads them here.

## The boundary

The skill calls **Crun**, **Kie AI** and **fal.ai** directly, with keys the user
creates and pays for themselves (`CRUN_API_KEY`, `KIE_API_KEY`, `FAL_KEY`). It has nothing to do with the
ContentCoach web app or its API at create.contentcoach.se: no shared keys, no
shared code, no calls. Users are not guests of anything; they are customers of
the providers. When a provider changes a model id, a field or a price, fix the
recipe in `contentcoach/models/` from a real run.

## Working here

- **Local only, git-ignored:** `.env` (copies of `CRUN_API_KEY`, `KIE_API_KEY`
  and `FAL_KEY` from the app repo, for test runs: `set -a; source .env; set +a`) and
  `generations/` (test outputs with sidecars). Never commit either.
- **Pushing is a release.** Santoso approves each push explicitly; commit
  locally and ask.
- **Route tests are run by the "ContentCoach app" session** (the contentcoach
  repo), with Santoso's yes per paid run. It sends results here as commit id,
  file paths, call (endpoint, id, fields), measured price (actual or estimated)
  and size/length. Its open backlog is in
  `~/.claude/projects/-Users-santoso-Documents-contentcoach/memory/route-test-backlog.md`.
- **Adapting a recipe from the app** (`skills/generate/models/`): keep only Kie
  and fal, drop private paths, `.env`, the web app and WaveSpeed/Google, read
  keys from the user's shell, save to `generations/` in the user's project,
  write prices as `0.08 USD`. Nano Banana has one combined recipe here.
- **Prices live in three places that do not update each other:** the recipe,
  the cost table in `SKILL.md`, and the price-list dialog in `docs/index.html`
  (ticked box = measured). Change all three together. To check them all, use
  the free lookups in `models/providers.md`: Kie's catalogue, fal's pricing
  endpoint and fal's model pages (last full check 15 Oct 2026).
- **The docs are for agents.** Every learning from a run or test — a field, a
  price, a timing, a prompt rule, a trap — goes into `SKILL.md` or the recipe
  (and `CHANGELOG.md`), not only the homepage or a session's memory. Mark
  what is unverified as "unrun" or "listed". README's *For agents* section
  tells readers to trust the docs this way.
- **Hand over every result.** After a test run or generation, send the output
  files to Santoso in the conversation (SendUserFile in Claude Code) with what
  was run, before summarising prices and timings. A path alone is not enough.
- **Testing the docs:** give a cheap subagent (Claude Code `haiku`) only
  `SKILL.md` and the recipes, a scratch project with `generations/` and the
  `.env` keys, and a few briefs; then read what it guessed. Paid runs need
  Santoso's yes like any other.
- **Every user-facing change gets a dated entry** in `CHANGELOG.md` and in the
  "What changed" log at the bottom of `docs/index.html`, and moves the dates on
  the homepage: the stamp ("Updated"), the log's "Last updated" line and the
  price list's docket. The homepage log keeps short entries; CHANGELOG.md has
  the full ones.
- **Homepage examples:** Nos. 1–8 were made through the app on 26 Sep; Nos. 9
  and 10 with this skill's own recipe on 27 Sep; No. 11 (a 15 s loop of five
  Seedance 2.0 Mini clips on Crun, start and end frames from five of Santoso's
  own photos, which are not published) through the app on 30 Dec, replacing the
  five-shot bakery clip of 7 Oct on 31 Dec — never publish a prompt copied from another product's examples; No. 12
  (octopus barista, six arms) with this skill on 9 Oct, its prompt written by
  a Claude Haiku agent from a one-line brief (the sidecar keeps both); No. 13
  (Santoso himself at an "MCP" door, MiniMax H3 Image from his portrait)
  first through the app on Kie on 19 Nov, replaced on 8 Dec by the app's Crun
  run of the same prompt with `enhance_prompt` off — the portrait is not published, the sidecar's
  `refs` says `portrait.jpg`; Nos. 14–17 (Santoso
  from one photo in three scenes, by Nano Banana 2, Grok Imagine 2.0 and GPT
  Image 2.5, and a Kling 3.0 clip from the same photo) through the app via Crun
  on 6 Dec, prompts written by the app session that day. No. 18 (Suno
  instrumental "Cabin Rain", both takes and the cover Suno returned) with this
  skill on Crun on 9 Dec, the style written by this session. Nos. 19 and 20 (Vanilla Part II)
  through the app on Kie on 5 Oct: Santoso's own unchanged recording from 2000
  (collection Unwind Me, once on mp3.com; shown as "Original", not generated),
  a club cover of it, then add-vocals without lyrics on that cover's take B,
  which gave no voice and is shown as a soul style, not as vocals; styles
  written by Santoso. The app's house
  presets (`web/lib/house-presets.js`) are not its own: Santoso pasted them in
  on 19 Aug and does not know their source, so never publish them either.
  The app's Seedance and Nano Banana preset libraries
  (`data/…`) are scraped from elsewhere: never publish those prompts. Update the
  pocket total ("14 frames, three clips and three songs · 2.08 USD") and the intro count
  when adding one.
- GitHub settings (not in the repo): `main` is protected against force-push and
  deletion, the wiki is off, the description and homepage field name
  skill.contentcoach.se and the user's own Crun, Kie AI or fal.ai key.

## Rules

- Never commit a key. The skill reads `CRUN_API_KEY`, `KIE_API_KEY` and `FAL_KEY` from the environment.
- In the skill files, write prices as `0.08 USD`: a dollar sign followed by a digit is
  substituted away when Claude Code loads a skill.
- Video costs roughly ten times an image. The skill must keep the rule that the
  agent quotes every clip and waits for an explicit yes.
