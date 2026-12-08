# Grok Imagine Image 2.0 (xAI, via Crun, Kie AI and fal.ai)

A different look from Nano Banana, and the cheapest image here. Reach for it when
Nano Banana's reading of the brief is wrong, or when asked for.

Send the body with the patterns in SKILL.md, *Running a job*.

| Field | Kie AI (text → image) | fal.ai (text → image, and edits) |
|---|---|---|
| Model id | `grok-imagine-image-2-0/text-to-image` | `xai/grok-imagine-image/v2.0/text-to-image` · `xai/grok-imagine-image/v2.0/edit` |
| References | **none** — Kie's edit takes a Kie task id, not your image | `/edit`: up to **3** via `image_urls`, +0.01 USD each |
| Seed | none | none |
| Cost | **0.02 USD** (4 credits) | 1k: 0.04 `low` · 0.06 `medium`; 2k: 0.06 · 0.08 |
| Docs | https://kie.ai/model/grok-imagine-image-2-0/text-to-image.md | https://fal.ai/models/xai/grok-imagine-image/v2.0/text-to-image |

Both confirmed by real runs: fal text-to-image (`1k` / `low`, 0.04 USD, 26 Sep
2026) and `/edit` with references (0.05–0.09 USD); Kie text-to-image at **0.02
USD** measured. Kie's body has no resolution field — one size, one price.

**Edits go to fal regardless of price.** Kie's `image-edit` endpoint takes a
`task_id` and edits a previous Kie job; it cannot see an image you supply.

## Kie AI

| Field | Notes |
|---|---|
| `aspect_ratio` | `1:1` `2:3` `3:2` `16:9` `9:16`, default `1:1` — fewer than fal; no `4:3`, `3:4` or `4:5` |
| Output | **JPEG**: Kie has no format field, and the result URL ends in `.jpg`. The poll block in SKILL.md names the file from the URL |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"grok-imagine-image-2-0/text-to-image",
  input:{prompt:$p, aspect_ratio:"1:1"}}' > "/tmp/cc-$NAME.req.json"
```

## fal.ai

| Field | Notes |
|---|---|
| `aspect_ratio` | `2:1` `20:9` `19.5:9` `16:9` `4:3` `3:2` `1:1` `2:3` `3:4` `9:16` `9:19.5` `9:20` `1:2`. **No `4:5`** — the job is rejected |
| `resolution` | **lowercase** `1k` / `2k`. Nano Banana uses uppercase |
| `quality` | `low` or `medium`, default **`medium`** — send `low` for drafts |
| `output_format` | default **`jpeg`** — send `png` |
| `num_images` | 1–4, each billed |
| `image_urls` | `/edit` only, up to 3 |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{prompt:$p, aspect_ratio:"1:1", resolution:"1k", quality:"low",
  output_format:"png"}' > "/tmp/cc-$NAME.req.json"
# submit to xai/grok-imagine-image/v2.0/text-to-image
```

- Record `revised_prompt` from the response in the sidecar when it is not `null`.
- **One billable unit is 0.01 USD** on this model: a `1k`/`low` image bills 4.

## Crun

**0.02 USD, the same as Kie, and it takes your own pictures:** `img_urls`, up
to 5 public URLs, at no extra cost — fal charges 0.04 plus 0.01 per picture.
So Crun is the route for an edit or a picture from references. Crun's free
estimate, 6 Dec 2026, says 4 credits and marks it "estimated". **Measured
6 Dec 2026** (by the ContentCoach app): 1:1 with one reference, 0.02 USD.

| Field | Crun |
|---|---|
| Model id | `grok-imagine-image-2.0` — schema page `grok-imagine/image-2-0` |
| References | `img_urls`, up to 5 public URLs, with `n: 1` |
| Size | `aspect_ratio` `1:1` `2:3` `3:2` `3:4` `4:3` `9:16` `16:9` — **no `auto`**, no resolution or quality field |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"grok-imagine-image-2.0",input:{prompt:$p,
  aspect_ratio:"16:9", n:1}}' > "/tmp/cc-$NAME.req.json"
# your own pictures: add img_urls:["https://…"]
```

## How to prompt it

From xAI's own Image prompting guide (docs.grok.com, Imagine, read 8 Dec 2026):

- **The subject first,** with its form, what carries it and where it is. Then
  detail and focus, art direction with two or three named props, light
  (source, direction, hardness), colour and composition. One paragraph,
  30–70 words.
- **An edit names one to three changes, then what stays,** concretely: "same
  wrist, same angle". An edit that opens with "keep everything" barely
  touches the picture; a whole new prompt resets the scene.
- **Style words come last.** A prompt that opens with "cinematic" or
  "premium" gives an attractive picture with no focus.
- For photorealism, exact nouns and visible details, and state what generators
  break: scale, hands, faces, reflections.
- At most one short text element, in quotes, with where it sits.
