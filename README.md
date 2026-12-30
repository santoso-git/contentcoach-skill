# ContentCoach 🎬 — an image, video and sound skill for your AI agent

[Homepage with examples](https://skill.contentcoach.se/) · [Give it to your agent](#-give-this-to-your-agent) · [Install](#-3-or-install-it-as-a-skill) · [Prices](#-what-it-costs) · [Changelog](CHANGELOG.md) · [Issues](https://github.com/santoso-git/contentcoach-skill/issues)

A lightweight skill specialised in one thing: making images, short videos
and sound from your AI agent. It is plain text — one `SKILL.md` and a recipe per model —
run with `curl` and `jq`. No server, no package to install, no account
anywhere but the provider's.

It covers Nano Banana 2, 2.1 and 3, GPT Image 2.5, MiniMax H3 Image, Muse Image 2 and Grok Imagine for images,
BiRefNet v2 for removing a background, Recraft Crisp Upscale for making a
picture 2× larger, Kling 3.0, MiniMax H3, Grok Video,
Seedance 2.0 Mini, Seedance 2.6 and 2.6 Flash, Muse Video 2 and HappyWan for video, Suno for music, and ElevenLabs' Eleven v4 for
speech and SFX v3 for sound effects,
from Cursor, Codex, Claude Code or any agent that can run `curl`. It calls the
providers **Crun**, **Kie AI** and **fal.ai** directly with your own API keys. You pay
them directly; nothing goes through anyone else.

**Instead of a generation app.** You don't need a subscription to Higgsfield,
Runway or a similar app. The skill runs the same kind of models through your own
Crun, Kie AI or fal.ai account, and you pay per image, clip or song at the provider's price.

**Alongside your other skills.** Your agent can use it in the same task as its
other skills. A design skill builds a landing page, and this one makes the hero
image, the product shots and a short clip for it, saved straight into the project.

## 🚀 Give this to your agent

> Install the ContentCoach skill from https://github.com/santoso-git/contentcoach-skill: clone it to ~/.contentcoach-skill and link its contentcoach folder into your skills folder. Then check whether CRUN_API_KEY, KIE_API_KEY or FAL_KEY is set in my shell, without showing the value. If none is, tell me where to create one and how to add it to my shell profile. Never ask me to paste a key into the chat.

Paste it into Claude Code, Cursor or Codex. The sections below do the same by
hand.

## 🤖 For agents: read the docs before you run

Everything learned from real runs is written down here, so an agent that reads
the files knows what we know. Read them; don't call a provider from memory.

| File | What it holds |
|---|---|
| [`contentcoach/SKILL.md`](contentcoach/SKILL.md) | The rules (quote before video, one yes per run), routing, the commands, *Writing the prompt*, the job steps to copy, the sidecar, the cost table, errors |
| [`contentcoach/models/*.md`](contentcoach/models/) | One recipe per model: exact ids and fields, the traps that bill a broken job, measured prices and timings, *How to prompt it*, and what is not yet tested |
| [`contentcoach/models/providers.md`](contentcoach/models/providers.md) | How Kie and fal differ, what a still means to each video model, and free catalogue lookups for a price or field that looks stale |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed and why, with the test behind it |

- **Read `SKILL.md` and the model's recipe before every job**, and
  `CHANGELOG.md` after an update.
- **Trust what is marked confirmed or measured.** "Listed" is the provider's
  price, not a run; "unrun" or "not yet run" means nobody has tested it — say
  so when you quote it.
- **When a run disagrees with the docs, the run wins.** Tell the user, and if
  you can, open an issue or a pull request so the recipe can be fixed.

## 💬 Things to ask for

- *Make a 16:9 blog header about remote work: a small desk in a Nordic cabin,
  rain outside.*
- *Animate that image: a slow push-in, rain running down the window. Five
  seconds.*
- *Put our logo from logo.png on a square post announcing the autumn menu, with
  the words "Autumn menu" readable.*
- *Build a landing page for my bakery with your design skill, and make the hero
  image and three product shots for it with ContentCoach.*

Your words are sent as you wrote them. If you like, your agent writes a short
ask out into a full prompt the way each model's guide wants it, and shows it to
you before anything paid runs — no extra model, call or key. The first time you
ask in a short sentence it offers this once: yes this time, yes always (auto
mode), or no. A pasted, finished prompt is always sent as it is.

### Commands

Start a message with one of these — after `/contentcoach` in Claude Code, or on
its own in any agent:

| Command | Does |
|---|---|
| `prompt <what you want>` | Writes the full prompt and names the model and price, **without running anything**. Edit it, then say "run it". |
| `auto on` · `auto off` | Writes out every short ask from now on, or stops. Saved in `generations/.contentcoach.json`. |
| `models` | Lists the models and which of them your keys can run. |
| `prices` | Shows the price table. |
| `balance` | Shows your Kie balance. |
| `help` | Lists the commands. |

For example: `/contentcoach prompt a 15-second ad for a wooden chair`.

## 🔑 1. Get a key

One is enough. With more, the skill takes the cheapest route that can do the
job and falls back to the next.

- **Crun** — the cheapest for most image and video models since December
  2026: Nano Banana, GPT Image 2.5 at 1K, MiniMax H3 Image, Kling 3.0, MiniMax
  H3 and Seedance. Create a key at https://crun.ai and top up some credits.
- **Kie AI** — every model, and first where Crun is missing or cannot do the
  job (a transparent background, Grok Video from text, speech). Create a key at
  https://kie.ai/api-key and top up some credits.
- **fal.ai** — the fallback, plus a few things only fal does (a seed on Nano
  Banana, Grok Imagine edits, MiniMax H3 at 480P, 4K or with a seed). Create a key at
  https://fal.ai/dashboard/keys and add a payment method.

Put them in your shell profile (`~/.zshrc` on a Mac, `~/.bashrc` on Linux) —
not in a project, and never in git:

```bash
export CRUN_API_KEY="your-crun-key"
export KIE_API_KEY="your-kie-key"
export FAL_KEY="your-fal-key"
```

Open a new terminal, and restart your editor or agent so it picks them up.

The skill runs `curl` and `jq`. Both come with most systems; if `jq` is
missing, install it (`brew install jq` on a Mac, your package manager on
Linux).

## ▶️ 2. Use it — no install needed

Tell your agent:

> Read https://raw.githubusercontent.com/santoso-git/contentcoach-skill/main/contentcoach/SKILL.md and make a 16:9 image of a
> coffee cup on a windowsill in morning light.

It reads the instructions and the recipe for the model it picks, and does the
rest. The image lands in `generations/` in the project you have open, with a
`.json` beside it recording the prompt, model, provider and cost.

In Codex, allow network access for the `curl` calls.

## 📦 3. Or install it as a skill

Installed, the agent knows the tool exists and you never need the link again —
*"make a blog header about remote work"* is enough.

The skill is a folder: [`contentcoach/SKILL.md`](contentcoach/SKILL.md) and one
recipe per model in [`contentcoach/models/`](contentcoach/models/). Clone it
once and link it into your agent's skills folder:

```bash
git clone --depth 1 https://github.com/santoso-git/contentcoach-skill ~/.contentcoach-skill
```

If `~/.contentcoach-skill` already exists, you have it — run the update command
below instead. The same goes for the link: if it exists, leave it.

Then, for your tool:

| Tool | Link | Then |
|---|---|---|
| Claude Code | `mkdir -p ~/.claude/skills && ln -s ~/.contentcoach-skill/contentcoach ~/.claude/skills/contentcoach` | Start a new session. Ask in plain words, or type `/contentcoach`. |
| Cursor | `mkdir -p ~/.cursor/skills && ln -s ~/.contentcoach-skill/contentcoach ~/.cursor/skills/contentcoach` | Restart Cursor. The skill is used by Agent mode. |
| Codex | `mkdir -p ~/.agents/skills && ln -s ~/.contentcoach-skill/contentcoach ~/.agents/skills/contentcoach` | Restart Codex, and allow network access for the `curl` calls. |

Or ask your agent: *"Install the skill from
https://github.com/santoso-git/contentcoach-skill"*.

### Updating

```bash
git -C ~/.contentcoach-skill pull
```

The recipes are kept up to date. Models and prices change every month: when a
provider renames a model or changes a field or a price, the recipe is fixed, and
new models get a recipe of their own as they come out. Pull to get them. The
no-install route always reads the latest version.
What changed, and when, is in [CHANGELOG.md](CHANGELOG.md).

## 💰 What it costs

You pay Crun, Kie and fal at their own prices. A draft image is 0.005–0.08 USD; a
five-second video clip is 0.06–10.11 USD depending on model, resolution and provider; a
song, or a cover of a track you already have, is 0.06 USD for two takes. **Video
costs roughly ten times an image, so the skill quotes every clip and waits for
your yes before it runs**, and it does the same before anything at 2K or 4K. The full
table is in [`SKILL.md`](contentcoach/SKILL.md). Most prices are measured from
real runs, and the rest are marked as the provider's list price. Before anything
paid is sent, the agent checks the request against the model's published
schema, free, so a misspelt field cannot bill a run that ignored it. When a
price looks stale, the skill can look up the provider's current
list price and fields in the providers' free catalogues before it spends
anything.

### Prices per model

What one image or one five-second clip costs, in USD, at each provider. **M**
is measured in a real run, with its date where the recipe records one; **L**
is the provider's list price. Kie's and fal's prices were checked against their
catalogues on 18–19 Nov 2026, Crun's with its free estimate on 6 Dec 2026;
Crun's Seedance is settled on tokens and can land up to a tenth higher.
Providers change prices
from time to time: the recipe in [`contentcoach/models/`](contentcoach/models/)
is the source, and the skill can read the current list price for free before
it spends anything.

**Images**, one picture:

| Model | Crun | Kie AI | fal.ai |
|---|---|---|---|
| Nano Banana 2 | 1K 0.025 (M, 6 Dec) · 2K 0.03 · 4K 0.04 (L) | 1K 0.04 · 2K 0.06 · 4K 0.09 (M, 26 Sep) | 1K 0.08 · 2K 0.12 · 4K 0.16 (M) |
| Nano Banana 2.1 | 1K 0.015 (M, 4 Dec) · 2K 0.025 · 4K 0.035 (L) | 1K 0.02 (M, 8 Oct) · 2K 0.03 · 4K 0.045 (L) | 1K 0.08 (M, 6 Oct) |
| Nano Banana 3 | 1K 0.012 (M, 11 Dec) · 2K 0.014 · 4K 0.018 · 8K 0.020 (L, 11 Dec) | 1K 0.02 (M, 9 Dec) · 2K 0.03 · 4K 0.045 · 8K 0.09 (L) | priced in tokens, about 0.04 at 1K (estimate) |
| GPT Image 2.5 | 1K 0.01 (M, 6 Dec) · 2K 0.035 · 4K 0.045 (L), no transparency | 1K 0.03 · 2K 0.05 · 4K 0.08 (2K M, 26 Sep) | 1K 0.0136 from text; with a reference 1K 0.021 · 2K 0.028 · 4K 0.039 (M, 27 Sep, `medium`) |
| MiniMax H3 Image | 1K 0.005 (M, 4 Dec) · 2K 0.005 · 4K 0.01 (L), references free | 1K or 2K 0.009 (M, 19 Nov) · 4K 0.0275 (L), plus 0.0025 a reference | priced in tokens: 1K with a reference 0.0295 (M, 3 Dec) |
| Muse Image 2 | — | 1K or 2K 0.005 (L, 26 Dec) | 0.01 (L, 26 Dec) |
| Grok Imagine 2.0 | 0.02 (M, 6 Dec), references free | 0.02 (M, 27 Sep) | 1K 0.04 `low` (M, 26 Sep) · 0.06 `medium` (L) |
| BiRefNet v2, remove a background | — | — | about 0.001 (M, 18 Nov) |
| Recraft Crisp Upscale, 2× | — | 0.0025 (M, 19 Nov) | 0.004 (L, PNG in only) |

**Video**, five seconds:

| Model | Crun | Kie AI | fal.ai |
|---|---|---|---|
| Kling 3.0, no sound | 720p 0.35 · 1080p 0.45 (L) | 720p 0.38 · 1080p 0.505 (L, raised 10 Nov) | 1080p 0.56 (L) |
| Kling 3.0, sound | 720p 0.50 (M, 6 Dec) · 1080p 0.675 (L) | 720p 0.57 · 1080p 0.755 (L, raised 10 Nov) | 1080p 0.84 (L) |
| MiniMax H3, always sound | 480P 0.0625 · 768P 0.10 (M, 6 Dec) · 2K 0.1625 (L) | 768P 0.20 (M, 4 Oct) · 2K 0.33 (L) | 480P 0.25 · 768P 0.30 (L, 15 Oct) |
| Grok Video 1.5 | 480p 0.06 (M, 8 Dec), from a picture only | 480p 0.06 (M, 21 Aug) · 720p 0.11 · 1080p 0.20 (L) | 480p 0.41 (M, 21 Aug) · 720p 0.70 · 1080p 1.25 (L) |
| Seedance 2.0 Mini, sound | 480p 0.0725 (L; 0.0785 M, 4 Dec) · 720p 0.1575 (L; 0.166 M, 27 Oct) | paused since 14 Dec (was 480p 0.10 · 720p 0.21) | — |
| Seedance 2.6, sound | 720p 1.00 · 1080p 2.50 · 4K 4.025 (L, 26 Dec) | — | 720p 2.525 · 1080p 6.22 · 4K 10.11 (L, 26 Dec) |
| Seedance 2.6 Flash, sound | 480p 0.15 · 720p 0.325 · 1080p 0.65 (L, 26 Dec) | — | 720p 1.015 · 1080p 2.04 (L, 26 Dec) |
| Muse Video 2, 720p, sound | 0.075 (L, 26 Dec) | 0.15 (L, 26 Dec) | 0.40 (L, 26 Dec) |
| HappyWan | 480p 0.225 (M, 8 Dec) · 720p 0.45 · 1080p 0.90 (L); Prime 0.35 · 0.70 · 1.40 (L) | 480p 0.25 · 720p 0.50 · 1080p 1.00 (L); Prime 0.34 · 0.70 · 1.40 | as Kie (L) |

**Music**, one request, two takes:

| Model | Crun | Kie AI |
|---|---|---|
| Suno V6, a song | 0.06 (M, 9 Dec) | 0.06 (M, 2 Oct); Max Mode 0.12 (M, 14 Dec) |
| Suno V6.1 and V6.1 Wild, a song | — | 0.06; Max Mode 0.12 (L, 30 Dec) |
| Suno V6, a sound or loop | 0.0125 (L, 9 Dec) | 0.0125 (M, 2 Oct) |

**Sound**, per 1,000 characters of speech or per second of sound effect:

| Model | Kie AI | fal.ai |
|---|---|---|
| Eleven v4 speech, per 1,000 characters | 0.056 (M, 2 Dec) | 0.08 (M, 2 Dec) |
| Eleven v4 Turbo speech, per 1,000 characters | 0.028 (M, 2 Dec) | 0.04 (M, 2 Dec) |
| SFX v3 sound effect, per second | — | 0.002 (L) |

## 💡 Tips

- **Logos, products, faces:** give the agent the file and ask it to use it as a
  reference. A logo described in words comes out wrong every time.
- **Editing an image:** give the agent the image and say what to change —
  *"swap the background for a bright studio, keep everything else"*.
- **Text inside the image** (signs, packaging, posters): ask for GPT Image 2.5.
- **Video:** ask it to animate an image you already like — *"animate that, a
  slow push-in, five seconds"*.
- **Draft first:** everything is made at 1K by default. Ask for 2K or 4K once
  you have a favourite.
- **Any agent model will do.** The prompt is written by the agent you already
  use, following the skill's rules — no extra model or key. Smaller, cheaper
  models such as Claude Haiku handle it well (tested), and every improvement in
  your agent improves your prompts too.
- **A short ask or a full prompt?** A written-out prompt gives you control —
  the layout you asked for, no invented brand names or signs — more than a
  prettier picture; for a simple scene the difference is small. Try
  `prompt <what you want>` to see it before paying.

## 🔒 What goes where

Your prompt and any reference images go straight from your machine to Crun, Kie AI or
fal.ai, under your own account. Crun takes reference images only as public
links; the skill uploads them through Kie when you have a Kie key. For Kie, reference images are uploaded to Kie's
temporary file storage, which deletes them within one to three days; fal receives them inline.
Results are downloaded into your project straight away, because the providers'
links expire within hours. Your keys stay in your shell; the skill never writes
them anywhere.

## 🤝 Help improve it

Models and prices change every month, and the recipes are only as good as the
last real run. If a run disagrees with the docs — a renamed id, a rejected
field, a different bill — [open an issue](https://github.com/santoso-git/contentcoach-skill/issues)
with the model, the provider, the request body (without your key) and what
came back, or send a pull request that fixes the recipe. Note in it whether
the figure is measured from a run or read from the provider's list.

## 📄 License

The skill, its recipes and the homepage code are released under the
[MIT License](LICENSE).

Not covered by that license:

- **The ContentCoach name and logo** (`docs/contentcoach-logo.png`). Please don't
  use them to present your own fork as this project.
- **The fonts** in `docs/fonts/` — Sofia Sans, Sofia Sans Extra Condensed and
  JetBrains Mono, under the [SIL Open Font License 1.1](docs/fonts/OFL.txt).
- **The example images, clips and songs** in `docs/examples/`. They were generated with
  the AI models named in their `.json` sidecars and are shown as examples of
  output; reuse them at your own discretion.
- **The original recording of "Vanilla Part II"**
  (`docs/examples/contentcoach-skill_vanilla-part-ii_original.mp3`). It is the skill
  author's own recording from 2000, not generated, and shown only as the source of
  the two covers. All rights reserved.

ContentCoach is not affiliated with or endorsed by Crun, Kie AI, fal.ai, Google,
OpenAI, xAI, Meta, Kuaishou (Kling), MiniMax, ByteDance, Suno, Higgsfield or Runway. Model
and product names belong to their owners. You use the providers under their
own terms and pay them directly; the skill quotes prices from their pages and
real runs, but the provider's bill is what counts.
