# HappyWan and HappyWan Prime (Alibaba, via Crun, Kie AI and fal.ai)

Alibaba's video model, with sound. Text, a start frame (and an end frame) or
likeness references to video, plus **editing and extending a video you
have**. 2–45 seconds, the longest clip in this skill, at 480p, 720p or 1080p.

**Prime** takes the same fields. Crun's docs say it is "significantly faster"
end to end. It costs about 40 % more a second and bills input video at its own
rate (below).

> **One route measured, 8 Dec 2026:** HappyWan on Crun, references to video
> (below). Everything else here — Kie, fal, Prime, text, frames, edit and
> extend — is read from the providers' schemas and price pages, unrun. Say so
> in the quote, and write what the run billed into the sidecar. A long clip is expensive: 45 s
> at 1080p is 8.10 USD on Crun. Quote every clip and wait for a yes
> (SKILL.md, rule 1).

Send the body with the patterns in SKILL.md, *Running a job*.

| | Crun | Kie AI | fal.ai |
|---|---|---|---|
| Model ids | `happywan-t2v` · `-i2v` · `-r2v`; Prime `happywan-prime-t2v` · `-i2v` · `-r2v` | `happywan/video` · `happywan/video-prime` | `alibaba/happy-wan/text-to-video` · `…/image-to-video` · `…/reference-to-video` · `…/edit-video` · `…/extend-video`; Prime `alibaba/happy-wan/prime/…` |
| Start (and end) frame | `img_urls`, 1–2 pictures, on i2v | `first_frame_url`, `last_frame_url` | `start_image_url`, `end_image_url` |
| Likeness | `reference_images`, `reference_videos`, `reference_audios` on r2v | `reference_image_urls`, `reference_video_urls`, `reference_audio_urls` | the same names as Kie, on reference-to-video |
| Edit, extend | r2v with `task_type` `edit` or `extend` | `reference_task_type` `edit` or `extend` | own endpoints, `video_url` required |
| Resolution | `480P` `720P` `1080P`, default `720P` | `480P` `720P` `1080P`, default **`1080P`** | `480p` `720p` `1080p` (lowercase), default **`1080p`** |
| Follow the picture's shape | `aspect_ratio: "auto"` | `aspect_ratio: "adaptive"` | `aspect_ratio: "adaptive"` |
| Sound | `audio`, default on | `audio`, default on | `audio`, default on |
| Seed | none | none | none |
| Prompt | up to 25,000 characters | up to 20,000 | — |
| Schema | `https://docs.crun.ai/models/happywan/text-to-video.json` (and `image-to-video`, `reference-to-video`, `prime-…`) | `GET /api/v1/models/happywan/video/schema` | fal's OpenAPI, see `providers.md` |

Ratios on all three: `21:9` `16:9` `4:3` `1:1` `3:4` `9:16`. References: up to
50 pictures, 10 videos (9 on fal's edit and extend) and 10 audio files.

**Always send `resolution` and `duration`.** Kie and fal default to 1080p, the
dearest.

## Cost

Per second of output, USD. Crun's 480p and 1080p rows checked with its free
`estimate-credits` on 8 Dec 2026 (5 s at 480p: 45 credits, not marked
"estimated"; Prime 70; 5 s at 1080p: 180). Kie's from its catalogue's
`pricingDesc`, fal's from its model pages, both 8 Dec.

| | 480p | 720p | 1080p |
|---|---|---|---|
| HappyWan, Crun | **0.045** | **0.09** | **0.18** |
| HappyWan, Kie and fal | 0.05 | 0.10 | 0.20 |
| Prime, Kie and fal | **0.068** | **0.14** | **0.28** |
| Prime, Crun | 0.07 | 0.14 | 0.28 |
| Prime input video, Kie and fal | 0.0408 | 0.084 | 0.168 |
| Prime input video, Crun | 0.0425 | 0.085 | 0.17 |

5 s at 480p: **0.225 USD on Crun**, 0.25 on Kie and fal; Prime 0.34 on Kie or
fal. So **HappyWan goes to Crun, Prime to Kie**.

- **Input video costs money too.** HappyWan bills every second of a reference,
  edited or extended video at the output rate; Prime at its input rate above.
  Add the input seconds to the quote.
- fal's pricing endpoint answers `unit_price 0.025` per "seconds" for every
  HappyWan endpoint, Prime included (8 Dec 2026). That is a billing unit, not
  the price: its model pages give the table above. Read
  `x-fal-billable-units` after a run and write what it means here.

## Duration

| | Default when left out | Model picks the length |
|---|---|---|
| Crun | `5` | `-1`, on r2v only |
| Kie | **`-1`** — the model picks, up to 45 s | `-1` |
| fal | `5` | `null` |

**Always send a whole number.** Left out on Kie, the price is unknown until
the job ends. Editing is the exception everywhere: the clip keeps the source
video's length (Kie and Crun require `duration: -1`; fal's edit endpoints have
no duration field). On Crun's reference-to-video, `duration` takes 2–45 or
`-1`, and `-1` is for an edit (the schema's `oneOf`; 5 ran on 8 Dec 2026).

## Crun (HappyWan first)

**Measured 8 Dec 2026** (by the ContentCoach app): `happywan-r2v`, one
likeness picture, `task_type: "reference"`, 5 s, `480P`, 16:9, sound on. 45
credits = 0.225 USD, exactly the estimate. 227 s from submit to file. The clip
was 5.04 s, 854×480 at 24 fps, with a sound track; the person was
recognisable by head, beard and jumper in a full-figure action scene.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"happywan-t2v",input:{prompt:$p,
  resolution:"480P", aspect_ratio:"16:9", duration:5, audio:true}}' > "/tmp/cc-$NAME.req.json"
# from a start frame: model "happywan-i2v", aspect_ratio "auto", add img_urls:["https://…start.jpg"]
```

- References go on `happywan-r2v`, with `task_type` (not Kie's
  `reference_task_type`). `edit` and `extend` need `aspect_ratio: "auto"`.
- No watermark and no NSFW field.

## Kie AI (Prime first)

One id per tier; the mode follows from the fields you fill.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"happywan/video-prime",input:{prompt:$p,
  resolution:"480P", aspect_ratio:"16:9", duration:5, audio:true}}' > "/tmp/cc-$NAME.req.json"
# from a start frame: aspect_ratio "adaptive", add first_frame_url:"https://…start.jpg"
```

- **A frame and references do not mix.** `first_frame_url` (and
  `last_frame_url`, which needs it) cannot go with any `reference_*` field.
- `edit` and `extend` need `reference_video_urls` and `aspect_ratio:
  "adaptive"`; `edit` needs `duration: -1`.
- Also `output_format` (`mp4`, `mov`), `watermark`, `return_last_frame`,
  `nsfw_checker` (off by default).

## fal.ai

Flat body, queue, as every fal video. The result is `video.url`.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{prompt:$p, resolution:"480p", aspect_ratio:"16:9",
  duration:5, audio:true}' > "/tmp/cc-$NAME.req.json"
# submit to alibaba/happy-wan/text-to-video (Prime: alibaba/happy-wan/prime/text-to-video)
```

- **The path is unconfirmed.** The endpoint id starts `alibaba/`, but the
  OpenAPI schema's own paths read `/fal-ai/happy-wan/…`. Submit to the
  endpoint id first, as for other fal models. **Never resubmit an accepted job
  on the other path**: each one is billed.
- Edit has no `duration` and no `aspect_ratio`.
- `enable_safety_checker` is on by default.

## How to prompt it

From Martini's tested HappyWan guide (7 Dec 2026, 41 prompts, mostly two takes
each): https://www.martini.film/models/happy-wan/prompting-guide. Its tests ran
through Martini's own app, not through these three routes.

- **Time ranges set the cuts.** Longer than one shot: open with a tone line
  (genre, voices, room tone, music or "no music") and a cast line (one
  sentence per person, with a short label such as "the man"). Then one line
  per beat headed by its seconds, `0–7s: …`, `7–12s: Cut to …`, covering the
  whole clip without gaps. In the tests the cuts landed within about half a
  second; without ranges the beats kept their order but drifted by seconds. A
  clip of 8 seconds or less is one beat, with no ranges.
- **Each place once,** where it first appears; "Hard cut to …" for a new one.
- **Dialogue:** only the lines the user gave, in double quotes, with who says
  them, one per beat. With more than one person in frame, add "Only the person
  speaking moves their lips." to the tone line.
- **References by position:** "@Image1 is the man, @Image2 is the hotel bar",
  in the order sent, one per person and one per place, then "Keep each
  person's face, hair and clothing exactly as in their reference." Never
  describe a face again. **Unverified** on Crun, Kie and fal: a run shows
  whether they read `@ImageN` the same way.
- **It adds extras and audiences.** When the room must stay empty, end with
  its own line: "No other people in the room. No audience. No extras."
- **Sound:** name the room tone and say "no music" unless music is wanted. An
  uploaded voice recording comes back re-voiced; music uploaded on its own
  plays as it is, less reliably next to picture references.
- No quality filler (stunning, epic, 8k), and one main action per beat.

## Sidecar

Put the tier, mode, duration, resolution and any input-video seconds in
`params`. After the first run on a route, write here what it billed, how long
it took and, on fal, which path answered.
