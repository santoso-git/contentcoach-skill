# Muse Video 2 (Meta, via Crun, Kie AI and fal.ai)

Meta's video model, on the providers since mid-December 2026. Text, a start
frame or likeness pictures to video, 4–30 seconds, **720p only**, with sound.
On Crun it costs **0.015 USD a second**: a 5-second 720p clip is 0.075 USD,
about what Seedance 2.0 Mini costs at 480p.

> **Unrun.** Fields, prices and Meta's prompting guide were read on 26 Dec
> 2026. Treat the first run as the confirmation and correct this file from it.

Send the body with the patterns in SKILL.md, *Running a job*. Quote every
clip and wait for a yes, as with all video.

## Cost — quote one of these

| | Per second | 5 s | 10 s |
|---|---|---|---|
| **Crun** | **0.015** (3 credits) | 0.075 USD | 0.15 USD |
| Kie | 0.03 (6 credits) | 0.15 USD | 0.30 USD |
| fal | 0.08 | 0.40 USD | 0.80 USD |

Crun's price is the same with and without sound and is not an estimate
(`estimate-credits` answers `estimated: false`, 15 credits for 5 s, 26 Dec
2026). Kie's catalogue lists 6 credits a second. fal's model page says 0.08 a
second and its pricing endpoint 0.04 per "seconds": quote 0.08 until a run
settles it.

## What each route can do

| | Crun | Kie | fal |
|---|---|---|---|
| Start frame | yes | only in words, see *Kie* | yes |
| End frame | with a start frame | only in words | no |
| Likeness pictures | up to 20 | up to 20 | up to 20 |
| Sound off | `generate_audio: false` | no | no |
| 21:9 | no | yes | yes |
| Video or sound references | 5 + 5 | 5 + 5 | sound, 5, on reference-to-video |
| Continue or edit a clip | `task_type` `edit`, `extend` | `previous_video` | own endpoints |

## Crun (first)

Ids `muse-video-2-t2v`, `muse-video-2-i2v`, `muse-video-2-r2v`; schema pages
`meta/muse-video-2-text-to-video`, `…-image-to-video`, `…-reference-to-video`.

- `duration` integer 4–30, `resolution: "720p"`.
- **`generate_audio`**, not `audio` as on Crun's Seedance.
- `aspect_ratio`: `16:9` `9:16` `4:3` `3:4` `1:1` `auto`. Send `auto` with
  frames.
- Frames in `img_urls`: `[first]` or `[first, last]`.
- Likeness in `reference_images` on r2v with `task_type: "reference"`. Left on
  `auto`, the first picture can become the opening frame.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
# likeness; for text only use muse-video-2-t2v and drop task_type and reference_images
jq -n --arg p "PROMPT" '{model:"muse-video-2-r2v",input:{prompt:$p,
  duration:5, resolution:"720p", aspect_ratio:"16:9", generate_audio:true,
  task_type:"reference", reference_images:["https://…"]}}' > "/tmp/cc-$NAME.req.json"
```

## Kie AI

Id `muse/video-2-0`, one endpoint; the mode follows from the fields sent.

- **`ratio`**, not `aspect_ratio`. `aspect_ratio`, `images` and `watermark`
  are answered 422.
- `duration` 4–30. Left out, it becomes about 10 s: always send it.
- Pictures in `reference_images`, cited `@Image1`. There is **no frame
  field**: a start frame is a reference plus "use @Image1 as the first frame"
  in the prompt. Send a job that must start or end on a given picture to Crun
  or fal instead.
- Kie reports 142 s at the median and 385 s at the 90th percentile for a
  finished job (26 Dec 2026).

## fal.ai

```
POST https://queue.fal.run/meta/muse-video-2/{text,image,reference}-to-video
GET  https://queue.fal.run/meta/muse-video-2/requests/{request_id}[/status]
```

- `duration` integer, `resolution` `720p`, `aspect_ratio`.
- `image_url` for the start frame; without `aspect_ratio` the ratio follows
  the picture.
- `reference_image_urls`, `reference_audio_urls`. No seed and no sound switch.

## How to prompt it

From Meta's own guide (https://dev.meta.ai/docs/skills/muse-video-2-guide.md,
read 26 Dec 2026). Unrun by us.

- **About 10 seconds is its best length.** Longer clips drop beats and add
  cuts.
- **Do not over-rewrite.** Meta says heavy rewriting makes results worse:
  translate, order and fill gaps, but do not embroider.
- **One idea per clip**, written like a shot in a script: who, where, what
  happens, camera and sound.
- **Name references at first mention**, "the man from @Image1". A picture of
  a place needs "the whole scene takes place in @Image3", or it can end up as
  a poster on a wall.
- **People may speak without being asked.** Write "No speech." when nobody
  should.
- **Text in the picture** is quoted exactly, with the surface it is on.
- **Write what you want**, not what to avoid: a named object can appear
  anyway.
