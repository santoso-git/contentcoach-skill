# MiniMax H3 Image (via Crun, Kie AI and fal.ai)

MiniMax's image model, the image sibling of MiniMax H3 video. Text to image,
or a new picture from up to 16 reference images. **The cheapest image model
in this skill: 0.009 USD at 1K or 2K on Kie**, plus 0.0025 per reference.
Photographic scenes and people from a photo are its strength.

Send the body with the patterns in SKILL.md, *Running a job*. A single image
at 1K or 2K needs no quote, since both cost the same (SKILL.md, rule 2). 4K is
quoted first.

| Field | Kie AI |
|---|---|
| Model id | `minimax-h3/text-to-image` · `minimax-h3/image-edit` (with references) |
| References | `image_urls`, 1–16 public URLs, each ≤ 20 MB; cite them in the prompt as `<Picture 1>`, `<Picture 2>` in the order sent |
| Size | `resolution`: `1K` (~1 MP) · `2K` (~4 MP, default) · `4K` (~16 MP); `aspect_ratio` `auto` `1:1` `5:4` `4:3` `3:2` `16:9` `21:9` `4:5` `3:4` `2:3` `9:16` |
| Cost | **0.009 USD up to 2K · 0.0275 at 4K**, plus **0.0025 per reference image**, the first included |
| Time | about 45 s from submit to result |
| Docs | Kie catalogue (`models/providers.md`, *Checking a price or a field live*) |

**Confirmed on Kie, 19 Nov 2026:** three edits at 2K, 4:3, billed exactly as
listed (1.8 credits per image plus 0.5 per reference):

| Job | References | Cost | Result |
|---|---|---|---|
| A man from a portrait walking into a brick house under a sign reading "MCP" | 1 photo | 0.0115 USD | Photographic, likeness close, sign spelled right — it hung beside the door, not above it |
| Cartoon characters behind a shop window with a sign in Swedish | 4 drawings | 0.019 USD | The Swedish sign right letter for letter; the characters **redrawn in the model's own cartoon style** |
| A logo inlaid in gold in black granite | 1 logo | 0.0115 USD | Letters right, but heavy letterforms lost — the logo **redrawn** |

**Use it for** photographic scenes, a person from a photo and short quoted
text, where the price makes drafts nearly free. **Not for** a logo or a drawn
character that must stay exactly as drawn: use Nano Banana 2 or 2.1 there.

**fal also has it** (`minimax/h3-image/text-to-image` · `…/edit`, and a
faster `…/highspeed/…`), priced in tokens: 2.30 USD per million input text
tokens, 1.50 per million input image tokens and 3.80 per million output image
tokens. So no price can be quoted before a run. **Measured on fal, 3 Dec 2026**
(by the ContentCoach app): an edit at 1360×768, 16:9, one reference — 4,083 text and
3,074 image tokens in, 4,080 out — cost **0.0295 USD**, 2.6 times Kie's 0.0115
for the same job. 2K and 4K are unmeasured. Use Kie; fal is the fallback.

| fal | Value |
|---|---|
| Size | no resolution word: `image_size` as `{width, height}`, 655,360–20,000,000 pixels, ratio 1:3 to 3:1. Left out it is 2048×2048. `edit` also takes `"auto"`, the first image's ratio |
| References | `edit` only: `image_urls`, required, 1–16, each side 128–8192 px. Cite them as **`Image 1`, `Image 2`** — not Kie's `<Picture 1>` |
| Prompt rewrite | `enable_prompt_expansion` on `text-to-image`, default on; `edit` has no such field |
| Cost | `x-fal-billable-units` × **0.001 USD** on this model (29.5059 units for the job above); the result's `usage` lists the tokens |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "The man from Image 1 …" --arg r "https://…" '{prompt:$p, image_urls:[$r],
  image_size:{width:1360,height:768}, output_format:"png"}' > "/tmp/cc-$NAME.req.json"
# submit to minimax/h3-image/edit (or text-to-image, without image_urls)
```

## Crun

**Cheapest of all: 0.005 USD up to 2K, 0.01 at 4K, references free** (1 · 1 · 2
credits, Crun's free estimate 6 Dec 2026). **Measured 4 Dec 2026** (by the
ContentCoach app): 1K, 0.005 USD.

| Field | Crun |
|---|---|
| Model id | `minimax/h3-image`, one id with or without references — schema page `minimax/h3-image` |
| References | `img_urls`, **at most 3** public URLs. Crun documents no citation syntax; write "the man in the first reference image" |
| Prompt | **at most 2,000 characters**; `enhance_prompt` — **send `false`** for a prompt written out by the skill (always, here), `true` only for a bare brief passed on unchanged. Crun's docs contradict themselves on the default, so always send it |
| Size | `resolution` `1K` `2K` `4K`; `aspect_ratio` `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `3:1` `1:3` `21:9` — **no `4:5`, no `auto`** |

More than three references, a longer prompt, 4:5 or `auto` go to Kie.

**Same model as Kie, judging by a side-by-side on 8 Dec 2026** (by the
ContentCoach app): No. 13's prompt with the same portrait, 2K, 4:3, twelve
pictures, 0.0925 USD in all. At two or three pictures a variant, neither route
was clearly better; a poor Crun picture earlier that day was chance. Crun has
no "-official" channel for H3 Image. Kie sends references to its edit model
(1–16 references, paid each); Crun has one id with at most 3, free. Crun took
20–47 s, Kie 22–85 s.

- **`<Picture 1>` works on Crun** as well as "the man in the first reference
  image" did; neither did better.
- **`enhance_prompt: false` for a written prompt** (Santoso's decision, 8 Dec
  2026). On the door prompt, both pictures without the rewrite followed it
  (open door, glance back, sign above), against one of four with it. On a
  tyre-change prompt, two with the rewrite came back with a tyre without a
  rim and an extra wheel; two without it had the wheel, hub, calliper and
  overall right (8 Dec, this skill). A lean from a few pictures, not a
  finding. Kie's `expand_prompt: false` changed nothing visible in two.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"minimax/h3-image",input:{prompt:$p,
  aspect_ratio:"4:3", resolution:"2K", enhance_prompt:false}}' > "/tmp/cc-$NAME.req.json"
# references: add img_urls:["https://…"]
```

## The prompt is rewritten into English first

`expand_prompt` is on by default: the model turns the prompt into "a detailed
English description" before it draws, and MiniMax recommends leaving it on.

- Quoted words survive: a Swedish sign in quotes came back letter for letter
  (19 Nov 2026). Other exact wording may not.
- With expansion on, the rewrite differs on every call, so a `seed` only
  repeats a picture with `expand_prompt: false`.
- With expansion off, `aspect_ratio: "auto"` means 1:1. Send a ratio.

## Body

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"minimax-h3/text-to-image",input:{
  prompt:$p, aspect_ratio:"4:3", resolution:"2K", output_format:"png"}}' > "/tmp/cc-$NAME.req.json"

# with references: model "minimax-h3/image-edit", add image_urls:["https://…"]
# (upload local files first, SKILL.md) and cite them as <Picture 1> in the prompt
```

Draft at 2K: it costs the same as 1K. `output_format` is `png` or `jpeg`; a 4K
PNG is very large. `width` and `height` set a custom size instead of
`resolution` and `aspect_ratio` (655,360 to 20,000,000 pixels, ratio 1:3 to
3:1). Transparency in a reference is filled with white. Record the returned
`seed` in the sidecar.

## How to prompt it

- **Say what the reference is for:** "the man from `<Picture 1>`", "the
  product in `<Picture 2>` on the table". Repeat the features that must stay —
  "same face, bald head and short beard as in `<Picture 1>`".
- **Put exact words in quotes**, and say where they go. Placement is a
  suggestion: the "MCP" sign asked for above the door went beside it.
- Photographic language works: light, lens, time of day ("warm low sun from
  the left, long shadows, 35 mm lens").
- With no words from the user, end with "No text, signs, labels or logos
  anywhere in the image." (SKILL.md, *Writing the prompt*).
