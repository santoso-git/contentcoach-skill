# BiRefNet v2 — remove the background (via fal.ai)

Takes one picture and returns it with the background removed, as a
transparent PNG. No prompt, no generation: the picture itself is cut out, so a
product or a logo keeps every detail. **About 0.001 USD a picture** — no quote
needed (SKILL.md, rule 2), say what it cost afterwards.

Send the body with the patterns in SKILL.md, *Running a job* — the fal blocks,
including the schema check.

| Field | Value |
|---|---|
| Provider | **fal.ai only.** Kie has no BiRefNet; its `recraft/remove-background` is not tested here |
| Endpoint | `fal-ai/birefnet/v2` |
| Polling | the queue, with the `status_url` and `response_url` the submit returns. They sit under `fal-ai/birefnet/requests/{id}`, **without `/v2`**; a hand-built address with `/v2` answers 405 with an empty body (ContentCoach app, 8 Dec 2026) |
| Input | `image_url` — a public URL or a base64 data URI (SKILL.md, *Reference images*) |
| Output | `image.url`, a PNG with transparency, the same size as the source |
| Cost | **0.000575 USD per compute second** (fal's price list, 18 Nov 2026) — about 0.001 USD a picture |
| Docs | https://fal.ai/models/fal-ai/birefnet/v2 |

**Confirmed on fal, 18 Nov 2026:** 24 runs, three modes on eight photographed
products with fine detail (fishing lures with hooks and treble hooks, a metal
spoon, one in its blister pack):

| Mode | Inference, mean | Submit to result, mean | Cost a picture | Result |
|---|---|---|---|---|
| `General Use (Light)` at 1024 | 1.96 s | 3.48 s | 0.0011 USD | **Best.** Every hook kept, no background left |
| `General Use (Heavy)` at 2048 | 1.63 s | 2.91 s | 0.0009 USD | Hooks kept, but stray pieces of background on 5 of 8 |
| `Matting` at 2048 | 1.71 s | 3.19 s | 0.0010 USD | Treble hooks dropped on 4 of 8, partly on 2 more |

The cost column is inference time × the unit price, not read from fal's bill.
**A product in its packaging comes back with the packaging**: the model treats
the whole pack as the object, in every mode. In an earlier test on
illustrations, `Heavy` removed parts of dark glass that resembled the
background in five of ten pictures — check transparent and dark parts by eye.

## Body

Light at 1024 is the default for a reason: start there and leave the other
fields out.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg u "https://…/photo.jpg" '{image_url:$u, output_format:"png"}' > "/tmp/cc-$NAME.req.json"
# submit to fal-ai/birefnet/v2
# a local file: --rawfile b64 <(base64 < photo.jpg | tr -d '\n') and
#   image_url:("data:image/jpeg;base64,"+$b64) — a single string, never --arg
```

| Field | Default | Notes |
|---|---|---|
| `image_url` | — | **Required.** One picture, as a string |
| `model` | `General Use (Light)` | also `General Use (Light 2K)`, `General Use (Heavy)`, `Matting`, `Portrait`, `General Use (Dynamic)` |
| `operating_resolution` | `1024x1024` | `2048x2048`, `2304x2304` |
| `output_format` | `png` | `webp`, `gif` |
| `refine_foreground` | `true` | refines the edge with the estimated mask |
| `mask_only` · `output_mask` | `false` | return only the mask, or the mask as well (`mask_image`) |

The download block in SKILL.md reads `.image.url` like any fal image. For a
white background instead of transparency, flatten the PNG yourself afterwards,
for example `magick in.png -background white -flatten out.jpg` with ImageMagick.

In the sidecar, put the source file in `refs`, the mode and resolution in
`params`, and the cost as `x-fal-billable-units` × 0.000575 when fal reports
compute seconds there; otherwise say it is about 0.001 USD.

## When to use it

- A product, a logo or a person that must stay exactly as photographed, on a
  new background: cut it out here, then place it.
- Not for changing what is in the picture. To put a product into a new scene,
  give it to Nano Banana 2 as a reference (SKILL.md, *Writing the prompt*); for
  a generated picture with a transparent background, GPT Image 2.5 can make
  one directly (`background: "transparent"`).
