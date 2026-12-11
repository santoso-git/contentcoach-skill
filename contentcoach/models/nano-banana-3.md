# Nano Banana 3 (Google, via Crun, Kie AI and fal.ai)

Google's newest Nano Banana, released 8 Dec 2026. The same family as 2.1,
plus a **transparent background**, **8K**, up to 14 references and, on fal,
mask editing. **Cheapest on Crun: 0.012 USD at 1K**, against 0.02 on Kie.

> **Two runs so far, both at 1K.** Crun, 11 Dec 2026, by this skill: 16:9,
> text only, 2.4 credits = 0.012 USD as estimated, a 1344×756 JPEG in 21 s.
> Kie, 9 Dec 2026, by the ContentCoach app: 0.02 USD as listed. Larger sizes,
> references, transparency and fal are read from schemas and price lookups. Say so when you offer
> it, and write what the run billed into the sidecar. Nano Banana 2 stays the
> default until the two are compared.

Send the body with the patterns in SKILL.md, *Running a job*.

| Field | Crun | Kie AI | fal.ai |
|---|---|---|---|
| Model id | `google/nano-banana-3` | `nano-banana-3` — no `google/` prefix | `google/nano-banana-3` · with refs `google/nano-banana-3/edit` — **`google/`, not `fal-ai/`** |
| Body | nested in `input` | nested in `input` | flat |
| References | `img_urls`, up to 14 **public URLs** | `image_input`, up to 14 **public URLs**, JPEG, PNG or WEBP | `image_urls`, up to 14, public URLs or base64 data URIs |
| Size | the same as Kie | `resolution` `1K` (default) · `2K` · `4K` · `8K`, uppercase K | the same |
| Transparent background | the same as Kie | `background: "transparent"` (PNG); also `opaque`, default `auto` | the same, with `output_format: "png"` |
| Output format | none, as Kie | **no `output_format` field**: take the extension from the result URL | `output_format` `png` (default) · `jpeg` · `webp` |
| Seed | none | none | `seed` |
| Cost 1K · 2K · 4K · 8K | **0.012 · 0.014 · 0.018 · 0.020 USD** (2.4 / 2.8 / 3.6 / 4 credits, estimate) | 0.02 · 0.03 · 0.045 · 0.09 USD** (4 / 6 / 9 / 18 credits) | token-priced, about 0.04 · 0.06 · 0.13 · 0.40 at 1K · 2K · 4K · 8K (estimate) |

Ratios on all three: `auto` (follows the first reference, else 1:1), `1:1` `2:3`
`3:2` `3:4` `4:3` `4:5` `5:4` `9:16` `16:9` `21:9`, and the extremes `1:4`
`4:1` `1:8` `8:1`. The size tiers are pixel areas, so 16:9 at 8K is
10880×6120. An 8K PNG is about 100 MB.

**fal bills tokens**, `unit_price: 1` per "units" on its pricing endpoint, so
`x-fal-billable-units` on the result reads as US dollars. Its listed token
rates (input 1.764, text and reasoning 8.823, image 35.294 USD per million)
give the estimate above. Thinking adds a little on top. **Use Crun, then
Kie**; fal is for a seed, base64 references, a mask or when only `FAL_KEY` is
set.

**Crun's price is an estimate.** Its free `estimate-credits` answers
`estimated: true` for this model (11 Dec 2026), the same at every ratio and
with transparency, so the bill is settled after the run. At 1K the bill matched
the estimate exactly; the larger sizes are unrun. Read the cost from `TaskInfo` and
write it in the sidecar. Crun also lists `google/nano-banana-3-official`,
billed in tokens, with `thinking_level` and `n` (1–4); the skill does not use
it.

## Crun

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"google/nano-banana-3",input:{prompt:$p,
  aspect_ratio:"16:9", resolution:"1K"}}' > "/tmp/cc-$NAME.req.json"
# references: add img_urls:["https://…"] (Crun takes links only; upload local files first, SKILL.md)
# transparency: add background:"transparent"
```

- Fields from Crun's schema (`docs.crun.ai/models/google/nano-banana-3.json`):
  `prompt` up to 20,000 characters, `img_urls` up to 14, `resolution`,
  `aspect_ratio` (default `auto`), `background` `auto` · `transparent` ·
  `opaque`.
- No `output_format`: the poll block in SKILL.md takes the extension from the
  result URL. Expect JPEG unless the background is transparent.

## Kie AI

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"nano-banana-3",input:{prompt:$p,
  aspect_ratio:"16:9", resolution:"1K"}}' > "/tmp/cc-$NAME.req.json"
# references: add image_input:["https://…"] (upload local files first, SKILL.md)
# transparency: add background:"transparent"; references must then be PNG or JPEG
```

- `prompt` up to 20,000 characters. Refer to references by order: "the first
  image", "the second image".
- References: up to 10 objects at high fidelity and up to 4 characters, 50 MB
  each.

## fal.ai

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{prompt:$p, aspect_ratio:"16:9", resolution:"1K",
  output_format:"png", num_images:1}' > "/tmp/cc-$NAME.req.json"
# submit to google/nano-banana-3, or google/nano-banana-3/edit with image_urls
```

- Poll with the `status_url` and `response_url` fal returns. They drop the
  `/edit` sub-path, and a hand-built address can answer 405.
- Also: `thinking_level` `minimal` · `medium` (default) · `high`, more
  thinking for dense layouts at a higher cost; `safety_tolerance` "1"–"6"
  (default "4"); `num_images` 1–4. `/edit` takes `mask_url`, a black and
  white PNG where white is the area to change.
- fal has the special tasks as their own endpoints, all unrun:
  `google/nano-banana-3/upsample`, `/layer-decomposition`, `/segment` and
  `/svg-layering`.

## How to prompt it

The Nano Banana advice in SKILL.md, *Writing the prompt*, applies. From
Google's docs for this model:

- **For a transparent background**, describe only the subject. Leave out
  background words such as "white background" and add "zero outer glow, zero
  drop shadow" for clean edges.
- **Text** that must read exactly still goes to GPT Image 2.5 until a run here
  shows otherwise.
- A new scene from a reference opens as for 2.1: "Using the person in the
  first image, …".
