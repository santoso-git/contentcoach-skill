# Kling 3.0 (via Crun, Kie AI and fal.ai)

General-purpose short video with optional native sound, and the default video
route. Best results come from animating a still the user already likes: make it
with Nano Banana 2, pick a winner, then animate it.

**Quote before running** (SKILL.md, rule 1). Send the body with the patterns in
SKILL.md, *Running a job*; poll every 10–15 s, a clip takes 1–5 minutes.

| Field | Kie AI (first) | fal.ai (fallback) |
|---|---|---|
| Model id | `kling-3.0/video` — one id for text and image | `fal-ai/kling-video/v3/pro/text-to-video` · `…/v3/pro/image-to-video` |
| Resolution | `mode`: `std` = 720p, `pro` = 1080p | 1080p only |
| Duration | `"3"`–`"15"`, **a string** | `"3"`–`"15"`, **a string** |
| Sound | `sound`, **default true** — always send it | `generate_audio`, **default true** — always send it |
| Frames | `image_urls`: `[first]` or `[first, last]` | `start_image_url`, `end_image_url` |
| Aspect | `16:9` `9:16` `1:1`; ignored when a frame is given | same; image-to-video has none |
| Negative prompt | none | `negative_prompt` |
| Seed | none | none |
| Docs | https://docs.kie.ai/market/kling/kling-3-0 | https://fal.ai/models/fal-ai/kling-video/v3/pro/image-to-video/api |

**Confirmed on Kie, 26 Sep 2026:** `std`, 3 s, no sound, one start frame →
1284×716 at 24 fps, no audio track, **0.21 USD — exactly the quote**.
**Run on fal, 27 Sep 2026:** text-to-video, 3 s at 1080p without sound →
1920×1080, 24 fps, no audio track. fal's queue reported no billable units for it,
so its price is still the published one. fal's image-to-video is unrun.
**Measured on Kie, 31 Oct 2026:** `std`, 10 s, no sound, one start frame,
140 credits = 0.70 USD, exactly the quote at the old 0.07 per second.

## Cost — quote one of these

**Kie raised Kling 3.0 by about 8–12 % by 10 Nov 2026.** The rates below are
Kie's new list (read 11 Nov 2026), not yet run; the measured clips above were
billed at the old 0.07 per second.

| Per second | Sound off | Sound on |
|---|---|---|
| Kie 720p (`std`) | 0.0755 USD | 0.1135 USD |
| Kie 1080p (`pro`) | 0.101 USD | 0.151 USD |
| fal 1080p | 0.112 USD | 0.168 USD |

| 5 s clip | Sound off | Sound on |
|---|---|---|
| Kie 720p | 0.38 USD | 0.57 USD |
| Kie 1080p | 0.505 USD | 0.755 USD |
| fal 1080p | 0.56 USD | 0.84 USD |

Kie is still cheaper at every tier.

## Kie AI

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" --arg img "https://…first-frame.jpg" '{model:"kling-3.0/video",input:{
  prompt:$p, duration:"5", mode:"std", sound:false, multi_shots:false, image_urls:[$img]}}' > "/tmp/cc-$NAME.req.json"
```

- `sound`, `duration`, `mode` and `multi_shots` are all required.
  `duration` is a string, `"3"` to `"15"`, in Kie's schema (2 Nov 2026). Send
  `multi_shots: false` explicitly, and `sound: false` unless sound was quoted.
- Without a frame, send `aspect_ratio` and drop `image_urls`.
- A last frame alone is not possible: index 0 is always the first frame.
- Frames must be public URLs — upload local files first (SKILL.md).
- **Send the start frame as JPG on Kie.** A 1080×1920 PNG failed on 31 Oct
  2026 with `failCode 400` "omni input upload failed" (no charge); the same
  frame saved as JPG ran. Convert first: `sips -s format jpeg frame.png --out
  "/tmp/cc-$NAME.frame.jpg"` on macOS, `magick frame.png -quality 92
  "/tmp/cc-$NAME.frame.jpg"` on Linux.

## fal.ai

Submit to `fal-ai/kling-video/v3/pro/image-to-video`:

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" --arg img "https://…" '{prompt:$p,
  start_image_url:$img, duration:"5", generate_audio:false,
  negative_prompt:"blur, distort, low quality"}' > "/tmp/cc-$NAME.req.json"
# a local frame: --rawfile b64 <(base64 < frame.png | tr -d '\n') and
#   start_image_url:("data:image/png;base64,"+$b64) — never --arg (SKILL.md, Reference images)
```

One billable unit is one second.

## Crun

**The cheapest route for Kling 3.0** when `CRUN_API_KEY` is set, by about a
tenth. Per 5 s, Crun's free estimate on 6 Dec 2026:

| Mode | No sound | With sound |
|---|---|---|
| `std` (720p) | **0.35 USD** (0.07/s) | **0.50** (0.10/s) |
| `pro` (1080p) | 0.45 (0.09/s) | 0.675 (0.135/s) |
| `4K` | 1.75 (0.35/s) | not estimated |

**Measured 6 Dec 2026** (by the ContentCoach app): 5 s, `std`, sound on, a
portrait as start frame, 0.50 USD.

| Field | Crun |
|---|---|
| Model id | `kling/v3` — schema page `kling/v3-0` |
| Sound | `audio`, default **false** (Kie calls it `sound`) |
| Duration | `duration`, an **integer** (Kie wants a string) |
| Frames | `img_urls`: `[first]` or `[first, last]` — an end frame needs a start frame. With a frame, leave `aspect_ratio` out; the picture sets it |
| Aspect | `1:1` `16:9` `9:16` only |
| Required | `multi_shots` — send `false` for one shot |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg p "PROMPT" '{model:"kling/v3",input:{prompt:$p,
  mode:"std", duration:5, audio:false, multi_shots:false, aspect_ratio:"16:9"}}' > "/tmp/cc-$NAME.req.json"
# from a start frame: drop aspect_ratio, add img_urls:["https://…first.png"]
```

## How to prompt it

- **A fuller description than most:** subject, visible action, scene, camera,
  light and mood, 40–70 words.
- **Describe what is visible.** Not "magic" but "swirling blue particles";
  not an inner state but the movement that shows it.
- **Camera in ordinary words:** close-up, wide shot, low angle, slow push-in,
  pan, tracking shot — and the pacing ("a slow push-in as she thinks").
- **With a start frame**, the picture already says what is there: spend the
  prompt on what happens, and keep the person's clothes and props as they are.
- **One continuous shot**, no shot markers: Kie's body sends
  `multi_shots: false`. For a long action, Kling's own 3.0 guide (read 8 Dec
  2026) writes "one continuous long take without any cuts".
- With sound on, one short line of ambience tied to the action.
- Describe what should be there rather than what should not; only fal has a
  `negative_prompt` field.
