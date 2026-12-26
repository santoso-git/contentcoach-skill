# Seedance 2.6 and 2.6 Flash (ByteDance, via Crun and fal.ai)

Replaced Seedance 2.5 on 26 Dec 2026 as the model for a hero shot or a long
clip. 4–30 seconds with sound, up to 4K, and more references than 2.5.
**Flash** is the cheaper tier, with the same fields and modes.

> **Unrun.** Fields and prices were read on 26 Dec 2026 (Crun's free
> `estimate-credits`, fal's model pages and pricing). Treat the first run as
> the confirmation: check the result and the bill against this file and
> correct it. Seedance 2.0 Mini (`seedance-2-mini.md`) stays the cheapest
> Seedance. Kie has carried no Seedance 2.x since 14 Dec 2026.

Send the body with the patterns in SKILL.md, *Running a job*. Long clips take
minutes; expect to run the poll block several times.

## Cost — quote one of these

Per second of video, in USD:

| | 480p | 720p | 1080p | 4K |
|---|---|---|---|---|
| **2.6, Crun** | — | **0.20** | **0.50** | **0.805** |
| 2.6, fal | — | 0.505 | 1.244 | 2.022 |
| **2.6 Flash, Crun** | **0.03** | **0.065** | **0.13** | — |
| 2.6 Flash, fal | — | 0.203 | 0.408 | — |

A 5-second clip on Crun:

| | 480p | 720p | 1080p |
|---|---|---|---|
| 2.6 | — | 1.00 USD | 2.50 USD |
| 2.6 Flash | 0.15 USD | 0.325 USD | 0.65 USD |

- Crun's figures are its `estimate-credits` (200, 30 and 65 credits for 5 s
  of 2.6 at 720p and Flash at 480p and 720p, checked 26 Dec 2026), marked
  `estimated: true`: Seedance settles on tokens afterwards. Quote them as
  "about".
- `direct_byteplus: true` on Crun costs about a quarter more (255 credits
  against 200 for 5 s at 720p). Leave it out; the default is the cheaper
  channel.
- fal charges per 1,000 tokens, tokens = `height × width × seconds × 24 / 1024`:
  0.0234 / 0.0256 / 0.0104 USD at 720p / 1080p / 4K, Flash 0.0094 / 0.0084.
  The table above is worked out for 16:9.
- Sound does not change the price. A reference video is priced differently
  and its seconds may be billed too: read fal's page before using one.
- **Quote every clip and wait for a yes.** 30 seconds of 2.6 at 1080p is
  about 15 USD on Crun.

## Crun (first)

Auth, polling and errors: SKILL.md, *Running a job*, Crun.

| | 2.6 | 2.6 Flash |
|---|---|---|
| Text | `bytedance/seedance2-6-t2v` | `bytedance/seedance2-6-flash-t2v` |
| Start (and end) frame | `bytedance/seedance2-6-i2v` | `bytedance/seedance2-6-flash-i2v` |
| Likeness from pictures | `bytedance/seedance2-6-r2v` | `bytedance/seedance2-6-flash-r2v` |
| Schema pages | `seedance/2-6/text-to-video`, `…/image-to-video`, `…/reference-to-video` | `seedance/2-6-flash/…`, the same three |

| Field | Notes |
|---|---|
| `duration` | integer 4–30. Always send it |
| `resolution` | 2.6 `720p` `1080p` `4k` · Flash `480p` `720p` `1080p`. Default `720p` |
| `audio` | default `true`. Always send it (Muse Video 2 on Crun calls it `generate_audio`) |
| `aspect_ratio` | `16:9` `9:16` `1:1` `4:3` `3:4` `21:9` `auto`. With frames only `auto`: the picture decides |
| `img_urls` | frames: `[first]` or `[first, last]`. A last frame needs a first |
| `reference_images` | likeness: up to 30 (Flash 10). Also `reference_videos` and `reference_audios`, 10 each (Flash 5) |
| `task_type` | on r2v: send `reference`. `edit` and `extend` need a reference video |
| `output_format` | `mp4` (default) or `mov` |

**Frames and likeness cannot share a job on Crun.** Crun's schema cites a
picture as `[Image1]`; ByteDance's and fal's form is `@Image1`. Which binds
better on Crun is untested.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
# likeness, Flash, 5 s at 720p; for text only use bytedance/seedance2-6-flash-t2v
# and drop task_type and reference_images
jq -n --arg p "PROMPT" '{model:"bytedance/seedance2-6-flash-r2v",input:{prompt:$p,
  duration:5, resolution:"720p", aspect_ratio:"16:9", audio:true,
  task_type:"reference", reference_images:["https://…"]}}' > "/tmp/cc-$NAME.req.json"
```

## fal.ai (fallback)

```
POST https://queue.fal.run/bytedance/seedance-2.6/{text,image,reference}-to-video
POST https://queue.fal.run/bytedance/seedance-2.6/flash/{text,image,reference}-to-video
GET  https://queue.fal.run/bytedance/seedance-2.6/requests/{request_id}[/status]
```

Submit keeps the sub-path; polls strip it (SKILL.md, *Running a job*, fal).

- `duration` is a **string**, `"4"`–`"30"`, default `"auto"`. Always set it,
  or the price is unknown.
- `generate_audio` (default true), `resolution`, `aspect_ratio`, `seed`.
- Frames: `image_url` (required on image-to-video) and `end_image_url`.
- References: `image_urls`, `video_urls`, `audio_urls` and `task: "reference"`,
  cited `@Image1`, `@Video1`, `@Audio1`.
- No 480p on fal.

## How to prompt it

ByteDance has no prompting guide of its own for 2.6. These come from its 2.6
documentation as retold by eachlabs.ai (read 26 Dec 2026) and from the 2.5
guide in `seedance-2.5.md`, whose structure still applies. Unrun.

- **Order:** subject, action, place, style, camera or cut, and sound last.
- **One reference, one job and a limit**, such as "use its street and light,
  not its people".
- **With a start frame, write only what happens next.** Describing the
  picture again can make the model redraw it.
- **Over 8 seconds, give a timeline with no gaps.** Too little in a block is
  filled with inventions; too much gives extra cuts.
- **Lines of dialogue** go in double quotes after the speaker, language and
  feeling, followed by "No subtitles."
