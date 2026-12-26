# Seedance 2.5 (ByteDance, via Crun and fal.ai; Kie AI paused)

> **Replaced by Seedance 2.6 on 26 Dec 2026** (`seedance-2.6.md`), a little
> cheaper at 720p on Crun (about 0.20 USD a second against 0.215), with a
> Flash tier for the cheap end. Use
> 2.6 unless the user asks for 2.5 by name. This file keeps 2.5's
> measurements.

> **Paused on Kie since 14 Dec 2026.** Kie's catalogue no longer lists the
> Seedance 2.x ids (`bytedance/seedance-2`, `-2-fast`, `-2-mini`, `-2-5`,
> `-2-5-draft`, `-2-5-flash`); the schema lookup answers 404 "The model name
> you specified is not supported". Kie has not said why, and it may come
> back. The Kie parts below are kept for that day: read the schema lookup
> (`models/providers.md`) before sending to Kie, and use Kie again once it
> answers. **Until then: Crun first, then fal.**

High-end video with native sound, up to 30 seconds (HappyWan, unrun, goes to
45). Use it when asked for, or when the clip must be long.

> **The most expensive thing in this skill by far.** A 5-second 720p clip is
> 1.58 USD on Kie and listed at 2.37 on fal; 30 seconds at 720p is 9.45 USD on
> Kie and listed at 14.19 on fal. Quote it in full every time. Never route here to be helpful, and
> never assume an earlier yes carries over.

Send the body with the patterns in SKILL.md, *Running a job*; long clips take
many minutes, so expect to run the poll block several times.

| Field | Kie AI (paused 14 Dec 2026) | fal.ai |
|---|---|---|
| Model id | `bytedance/seedance-2-5` | `bytedance/seedance-2.5/us/text-to-video` · `…/us/image-to-video` · `…/us/reference-to-video` |
| Body | nested in `input` | flat |
| Duration | a number, up to 30 | `"4"`–`"30"`, a string; default `"auto"` — **always set it**, or the price is unknowable |
| Resolution | `480p` `720p` | `480p` `720p`, default `720p` |
| Start frame | `first_frame_url`, optional | `image_url`, **required** on image-to-video |
| End frame | `last_frame_url` — works **without** a start frame | `end_image_url` |
| Likeness | `reference_image_urls[]` — never appears as a frame | not supported |
| Aspect "follow the image" | `adaptive` | `auto` |
| Sound | `generate_audio`, default true | `generate_audio`, default true |
| Seed | none | none — reports the one it used |
| Docs | https://kie.ai/model/bytedance/seedance-2-5.md | https://fal.ai/models/bytedance/seedance-2.5/us/text-to-video |

Sound does not change the price on either route. **1080p is listed, not run**
(read 18 Nov 2026): Kie 0.79 USD per second, 0.475 with a video as input; fal
about 1.164 per second. Five seconds at 1080p is 3.95 USD on Kie and 5.82 on
fal — say it is unrun when you quote it.

**Confirmed on both** for text-to-video, 5 s at 480p: **0.70 USD actual on
each** (18 Aug 2026). On fal that is 0.14 USD/s, well below the 0.2205 its page
listed, so fal's 720p price is probably lower than listed too — quote the listed
figure until a 720p run is measured. Start frames, end frames and references are
unrun on both.

## Cost — quote one of these

| Duration | Kie 480p | Kie 720p | fal 480p | fal 720p |
|---|---|---|---|---|
| 5 s | 0.70 USD | 1.58 USD | 0.70 USD | 2.37 USD (listed) |
| 10 s | 1.40 USD | 3.15 USD | 1.40 USD | 4.73 USD (listed) |
| 30 s | 4.20 USD | 9.45 USD | 4.20 USD | **14.19 USD** (listed) |
| 5 s at 1080p, listed | 3.95 USD | | 5.82 USD | |

Duration and resolution are the only levers. Draft at 480p. fal's schema
also has `draft: true`: a 480p preview that returns a `draft_id`, completed at
1080p or 4K within **14 days** (read 3 Dec 2026, unrun). The rows past 5 s
are the measured per-second rate multiplied out.

## Kie AI

Kie ignores unknown fields, so fal's `image_url` here would bill a clip that
quietly dropped the image. Use Kie's names.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" --arg f "https://…first-frame.png" '{model:"bytedance/seedance-2-5",
  input:{prompt:$p, duration:5, resolution:"480p", first_frame_url:$f}}' > "/tmp/cc-$NAME.req.json"
```

For "keep this character, new motion", pass the photo in `reference_image_urls`
instead of as a frame — only Kie can do that.

## fal.ai

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{prompt:$p, resolution:"480p", duration:"5", aspect_ratio:"16:9"}' > "/tmp/cc-$NAME.req.json"
# submit to bytedance/seedance-2.5/us/text-to-video
```

**The ids moved under `/us/`** (seen 2 Nov 2026). The old
`bytedance/seedance-2.5/text-to-video` has no status in fal's catalogue, so it
is no longer a listed model; the `/us/` ids are active, with the same input
schema and the same price. No run has gone through `/us/` yet: poll at the
`status_url` and `response_url` the submit returns, as for every fal app, and
the first paid run confirms the path.

Image-to-video takes `image_url` (one image, max 30 MB) and optional
`end_image_url`, and only `aspect_ratio: "auto"`. Record the returned `seed` in
the sidecar. fal prices Seedance on a token formula, so a billable unit may not
be a second — check before trusting it.

## Crun

**About 30 % under Kie:** per 5 s with sound, 0.50 USD at 480p, 1.075 at 720p,
2.65 at 1080p and 4.25 at 4K (Crun's free estimate, 6 Dec 2026, marked
"estimated": settled on tokens afterwards). **Measured 6 Dec 2026** (by the
ContentCoach app): 10 s at 480p with sound and a portrait as likeness
reference, 0.9668 USD against a quote of 1.00.

| Field | Crun |
|---|---|
| Model ids | `bytedance/seedance2-5-t2v` · `-i2v` · `-r2v` — schema pages `seedance/2-5/text-to-video`, `…/image-to-video`, `…/reference-to-video` |
| Sound | `audio` — always send it |
| Frames | i2v: `img_urls` `[first]` or `[first, last]`; `aspect_ratio` only `auto` |
| Likeness | r2v: `reference_images`, up to 30, with **`task_type: "reference"`** |
| Other | `resolution` `480p` `720p` `1080p` `4k`; `duration`, an integer |

**Frames and likeness pictures cannot share a job on Crun** — Kie takes both
in one. Such a job goes to Kie.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"bytedance/seedance2-5-t2v",input:{prompt:$p,
  duration:5, resolution:"480p", aspect_ratio:"16:9", audio:true}}' > "/tmp/cc-$NAME.req.json"
```

## How to prompt it

- **Bind references first:** "@Image1 is the woman: face, hair and red coat.
  @Image2 is the café." An unbound reference leaves the model guessing.
- Then **one summary sentence**: subject, place, event, style, camera move.
- **Longer than 8 seconds: a timeline** of whole-second blocks with no gaps —
  "[0–6s] … [6–12s] … [12–15s] …". A gap is left ungoverned, not filled in.
  Beats of 6–8 seconds; a long beat may carry more than one camera move.
- Repeat the fixed traits (clothes, hair, colours) briefly at each beat, and
  end with one sentence on what stays constant.
- Sound beat by beat; dialogue only if the user gave it, as
  `Dialogue (name): "line"`.
- Negatives only for sound and subtitles ("no music", "no subtitles").
