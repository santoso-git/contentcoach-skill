# Muse Image 2 (Meta, via Kie AI and fal.ai)

Meta's image model. Text to image, and new pictures from up to 10 reference
images. **0.005 USD an image at 1K or 2K on Kie**, the same as MiniMax H3
Image on Crun (`minimax-h3-image.md`), which takes three references where
this takes ten. Crun does not carry it (26 Dec 2026).

> **Unrun.** Fields and prices were read on 26 Dec 2026 (Kie's catalogue
> confirmed 1 credit an image at any resolution). Treat the first run as the
> confirmation and correct this file from it.

Send the body with the patterns in SKILL.md, *Running a job*. 1K and 2K cost
the same, so a single image needs no quote (SKILL.md, rule 2).

| | Kie AI (first) | fal.ai |
|---|---|---|
| Id | `muse/image-2-0` | `meta/muse-image-2` · `meta/muse-image-2/edit` |
| Cost per image | **0.005 USD** (1 credit), 1K or 2K | 0.01 USD |
| Pictures | `images`, up to 10 | `image_urls`, up to 10 |
| Size | `aspect_ratio` + `resolution` (`1K`, `2K`), or `image_size` `"1280x720"` | `image_size` `{width, height}`, or `aspect_ratio` alone at about 2.4 MP |
| Format | `webp` by default: ask for `png` | `webp` by default: ask for `png` |

- Ratios on Kie: `auto` `1:1` `2:3` `3:2` `3:4` `4:3` `4:5` `5:4` `9:16`
  `16:9` `21:9` `1:4` `4:1`. With `auto`, `resolution` has no effect.
- Exact sizes: 262,144–4,608,000 pixels after rounding each side up to 16.
- One image per request on Kie. An unknown field, `n` included, is answered
  422.
- **It refuses** well-known people, national politicians and characters from
  the big film studios, in words or in pictures. A refused job is not
  charged.
- No memory between requests: for another change, send the new picture back.
- Kie says 30–65 seconds per image.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
# without references, drop images
jq -n --arg p "PROMPT" '{model:"muse/image-2-0",input:{prompt:$p,
  aspect_ratio:"4:5", resolution:"2K", output_format:"png",
  images:["https://…"]}}' > "/tmp/cc-$NAME.req.json"
```

## How to prompt it

From Kie's schema page and Runware's guide
(https://runware.ai/docs/models/meta-muse-image-2/guides/prompting), read
26 Dec 2026. Unrun by us.

- Say where in the picture the subject stands, which way it moves and what
  should stay empty.
- Quote text line by line. Size, colour and placement go outside the quotes.
- Name the pictures `@Image1`, `@Image2` and give each one job.
