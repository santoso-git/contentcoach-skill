# GPT Image 2.5 — Flare and Sunburst (OpenAI, via Crun, Kie AI and fal.ai)

The one to reach for when **text inside the picture has to be readable** —
signs, packaging, posters, UI mockups, lettering. Letterforms hold, and Swedish
å ä ö come back intact. Also the model for **transparent backgrounds**.

OpenAI ships 2.5 in two variants. **Flare** is faster and the default.
**Sunburst** is slower and holds finer detail; see *Sunburst* below. The two
share every request field on both providers (schemas compared 27 Sep 2026), so
switching is only a change of id.

Send the body with the patterns in SKILL.md, *Running a job*.

| Field | Kie AI | fal.ai (first — cheaper at every size) |
|---|---|---|
| Text → image | `gpt-image-2-5-flare-text-to-image` | `openai/gpt-image-2.5/flare/text-to-image` |
| With references | `gpt-image-2-5-flare-image-to-image`, refs in **`input_urls`** | `openai/gpt-image-2.5/flare/edit`, refs in `image_urls` (max 16) |
| Size | `resolution`: `1K` `2K` `4K` | `image_size`: preset or `{width, height}` |
| Quality | none | `low` `medium` `high` `xhigh` `max` — **defaults to `high`**, always send `medium` |
| Background | `transparent` `opaque` `auto` | same |
| Seed | none | none |
| Cost 1K · 2K · 4K | **0.03 · 0.05 · 0.08 USD** (6 / 10 / 16 credits) | text only: **0.0136** at 1K · with one reference: **0.0207 · 0.0275 · 0.0389 USD**, all at `medium` |
| Docs | https://docs.kie.ai/market/gpt/gpt-image-2-5-flare-text-to-image | https://fal.ai/models/openai/gpt-image-2.5/flare/text-to-image/api |

**Confirmed on Kie, 26 Sep 2026:** image-to-image, one reference, 16:9 at 2K →
2736×1536 PNG, 10 credits = 0.05 USD as listed. It held the subject exactly
while replacing the whole background.

**Eight references** (by the ContentCoach app, 2 Dec 2026, base64, 1536×1024,
`medium`): fal's `/edit` took them for **0.0779 USD**. The same job on Kie
failed twice with `failCode` 500 and billed nothing. Many references go to
fal.

**Confirmed on fal, 27 Sep 2026**, all at `quality: medium`, measured from
`x-fal-billable-units` (one unit = 1 USD), Flare and Sunburst alike:

| Job | Size | Cost | Time |
|---|---|---|---|
| Text → image, 1:1 | 1K, 1024×1024 | **0.0136 USD** | about 21–26 s |
| `/edit`, one reference, 9:16 | 1K, 768×1360 | **0.0207 USD** | about 27–30 s |
| `/edit`, one reference, 9:16 | 2K, 1536×2736 | **0.0275 USD** | about 28 s |
| `/edit`, one reference, 9:16 | 4K, 2160×3840 | **0.0389 USD** | about 33 s |

**fal is the cheaper route at every size** — at 4K with a reference it is half
Kie's 0.08 — so start there when `FAL_KEY` is set. A reference adds about 0.007
USD at 1K. Text-to-image above 1K is not measured, but should sit below the edit
prices. Use the queue at every size: a synchronous `fal.run` call at 4K ran over
60 seconds and was cut off. fal's billing showed it was not charged, but the
image was lost and the run had to be repeated.

An edit can also move people into a new scene: "Use the people from the reference
image — same faces, … Make a new photograph of them, not an edit of this frame",
then the new scene, kept the faces and changed the camera angle entirely.

## Kie AI

**The model id is chosen by whether you have references**, and the references go
in **`input_urls`** — not Nano Banana's `image_input`. The wrong key is accepted
and silently ignored, so the run succeeds with an image that ignored the
references.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"gpt-image-2-5-flare-text-to-image",
  input:{prompt:$p, aspect_ratio:"1:1", resolution:"1K"}}' > "/tmp/cc-$NAME.req.json"
# references:  model "gpt-image-2-5-flare-image-to-image", add input.input_urls:["https://…"]
# cut-out:     add input.background:"transparent"
```

Aspect ratios: `auto 1:1 3:2 2:3 4:3 3:4 16:9 9:16 21:9 27:16 16:27 9:8 8:9`.
The last four are 1K only. There is no `4:5`.

## fal.ai

The prefix is **`openai/`, not `fal-ai/`**. `fal-ai/…` returns `model not found`.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{prompt:$p, image_size:{width:1360,height:768}, quality:"medium",
  output_format:"png", num_images:1}' > "/tmp/cc-$NAME.req.json"
# submit to openai/gpt-image-2.5/flare/text-to-image
# with references: add image_urls:["https://…"], submit to …/flare/edit
#   a local file goes in as base64 via --rawfile (SKILL.md, Reference images), never --arg
# cut-out: add background:"transparent"
```

- **Sizes by pixel budget:** about 1.05 MP for 1K, 4.2 MP for 2K and the
  8,294,400-pixel ceiling for 4K, edges in multiples of 16. Measured sizes: 1:1
  1024×1024; 9:16 768×1360, 1536×2736, 2160×3840 (16:9 is the same turned).
  For a square at 2K use 2048×2048, and at 4K 2880×2880.
- `image_size` presets: `square_hd` `square` `portrait_4_3` `portrait_16_9`
  `landscape_4_3` `landscape_16_9` `auto`. An explicit `{width, height}` must be
  multiples of 16, longest edge at most 3840, ratio at most 3:1, and total pixels
  between 655,360 and 8,294,400. That ceiling rules out a 4096 px square
  entirely; the largest square is 2880×2880.
- **One billable unit is one US dollar** on this model — not Nano Banana's 0.08.
- `quality` scales the price roughly fourfold per step. Draft at `medium` or
  `low`; rerun only the winner higher.

## Crun

**The cheapest route at 1K: 0.01 USD** (2 credits), against fal's 0.0136. At
2K and 4K Crun is 0.035 and 0.045 — fal stays cheaper there (0.0275, 0.0389
with a reference). Crun's free estimate, 6 Dec 2026. **Measured 6 Dec 2026**
(by the ContentCoach app): 1K, 1:1, one reference, 0.01 USD.

| Field | Crun |
|---|---|
| Model id | `openai/gpt-image-2-5` for both directions; `model_variant` `flare` (default) or `sunburst` — schema page `openai/gpt-image-2-5` |
| References | `img_urls`, up to 15 public URLs |
| Size | `resolution` **`1k` `2k` `4k` in lowercase**; `aspect_ratio` incl. `4:5` `21:9` `auto`, **default `1:1`, so always send it** |
| Background | **none.** A transparent background goes to Kie or fal |
| Other | `n`, send 1. No `quality` field |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"openai/gpt-image-2-5",input:{prompt:$p,
  model_variant:"flare", aspect_ratio:"1:1", resolution:"1k", n:1}}' > "/tmp/cc-$NAME.req.json"
# references: add img_urls:["https://…"]
```

## Sunburst

OpenAI's precision variant: extra fidelity on intricate detail, in exchange for
longer generation times. Reach for it when fine detail carries the image and
there is time to wait — a product close-up, dense small lettering, a hero image
that will be printed or shown large. For drafts and everyday text-in-image work,
stay on Flare.

| Field | Kie AI | fal.ai (first) |
|---|---|---|
| Text → image | `gpt-image-2-5-sunburst-text-to-image` | `openai/gpt-image-2.5/sunburst/text-to-image` |
| With references | `gpt-image-2-5-sunburst-image-to-image`, refs in `input_urls` | `openai/gpt-image-2.5/sunburst/edit`, refs in `image_urls` (max 16), optional `mask_url` |
| Everything else | as Flare | as Flare — `quality` also defaults to `high`; send `medium` |
| Cost 1K · 2K · 4K | **the same as Flare:** 0.03 · 0.05 · 0.08 USD (6 / 10 / 16 credits), with or without references | **0.0136 USD at 1K**, `medium`, 1:1 · 2K and 4K unmeasured |
| Docs | https://docs.kie.ai/market/gpt/gpt-image-2-5-sunburst-text-to-image | https://fal.ai/models/openai/gpt-image-2.5/sunburst/text-to-image/api |

**Confirmed on Kie, 27 Sep 2026:** text-to-image, 1:1 at 1K → 1254×1254 PNG,
6 credits = **0.03 USD, as listed**, in **62–97 seconds** over three runs —
expect to run the poll block once or twice. Small label lettering, including å
and ä, came back exactly as asked. **`background: "transparent"` works:** it
returned an RGBA PNG with a real alpha channel, the can cut out cleanly with no
floor or shadow — say "isolated on a transparent background, no floor, no
shadow" in the prompt as well.
**Confirmed on fal, 27 Sep 2026:** the same prices as Flare at every size, and
**not slower** there — about 26 s for text-to-image and 27–30 s for an edit. The
slowness is Kie's. Kie's price for 2K and 4K is from its pricing page, 27 Sep
2026 (search the table for the model name; the page loads prices in the browser,
so `curl` does not see them).

## GPT Image 2.6 — tried, not used

OpenAI's successor is on both providers (Kie `gpt-image-2-6/{flare,sunburst}-…`,
fal `openai/gpt-image-2.6/{flare,sunburst}/…`), with new fields such as
`mask_url`, `markup` and GIF or SVG output. Compared side by side on 10 Nov
2026 — one edit with two references at 1024×1280, `quality: medium`:

| Run | Cost (USD, actual) | Time |
|---|---|---|
| 2.5 Flare edit, fal | 0.0358 | 39 s |
| 2.6 Flare edit, fal | 0.0619 | 18 s |
| 2.6 Flare image-to-image, Kie | 0.0559 | 30 s |

2.6 cost about 1.6–1.7 times as much and was faster on fal. **2.5 on fal was
judged the best of the three, so 2.5 stays the model here** and 2.6 has no
recipe. Use it only if the user names it, and quote it first.

## How to prompt it

From 799 working GPT Image 2 prompts (a public CC0 collection), measured:

- **The text is the point.** Put the exact words in quotes — a hand-painted
  sign reading "NORTHSIDE BAKERY" — and name the lettering style next to them:
  carved, neon tube, letterpress, embroidered. Never paraphrase the words.
- **Only the words the user gave.** No invented tagline, subtitle or date; it
  looks finished and says something nobody approved. If the layout needs a
  second line that was not given, leave room and say so: "space below for a
  subtitle, no text there".
- **Don't compress.** The median working prompt is about 1,000 characters.
  Cut only words that carry no visual information.
- **Say where things sit** — top, lower left, centred, foreground — rather
  than describing a mood. The model follows placement better than atmosphere.
- **Light is the atmosphere control:** overcast daylight, hard rim light, a
  single softbox, sodium street light. Camera words land too (85mm, f/1.4).
- **Exclusions go in the prompt**, since there is no negative field: "no text
  anywhere else, no watermark".
- **An edit is a command:** "change only X", then what must stay identical
  (OpenAI's image prompting guide, read 8 Dec 2026).
- **Spell unusual words and brand names letter by letter** as well as in
  quotes: the word "KVARNEN", K-V-A-R-N-E-N (the same guide).
- Prose, not JSON, unless the subject is a labelled diagram.
- A word with diacritics: quote it and name them, `the word "TÄVLING" with an
  umlaut over the A`.
- For a cut-out, send `background: "transparent"` **and** say "isolated on a
  transparent background, no floor, no shadow".
