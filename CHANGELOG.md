# Changelog

Changes to the skill, its recipes and its prices, newest first. Prices are in
USD and come from real runs unless marked as listed. To get the latest, run
`git -C ~/.contentcoach-skill pull`; the no-install route always reads `main`.

## 31 Dec 2026

- **Seedance 2.0 Mini on Crun** (`models/seedance-2-mini.md`): 4 s at 720p
  without sound, from a start and an end frame, billed 0.1353 USD against a
  quote of 0.126 in each of five runs on 30 Dec. Both frames came back close to
  the pictures, so clips can be chained into a loop. Watch for a hard cut when
  the two pictures differ in colour, and for the speed dipping near each one.
  The price lists now also show the 5 s 720p clip billed 0.166 on 27 Oct.
- **Homepage No. 11 is new:** those five clips joined into a 15-second loop
  through five photos, 0.68 USD in all. It replaces the five-shot bakery clip;
  the timed shot list it showed is still in the recipe.

## 30 Dec 2026

- **Suno V6.1 and V6.1 Wild** (`models/suno.md`), on Kie only: `V6_1` for
  clearer vocals, duets and long exact briefs, `V6_1_WILD` for narrow genres
  and takes that differ more. They work for songs, covers, extensions, added
  vocals or instrumentals, mashups and sounds, according to Kie's schemas; Crun
  has neither. Kie's price text names no version, so 0.06 USD a request and
  0.12 in Max Mode are listed. Unrun. V6 stays the default.

## 26 Dec 2026

- **Seedance 2.6 and 2.6 Flash** (`models/seedance-2.6.md`) replace Seedance
  2.5 for a hero shot or a long clip: 4–30 s with sound, up to 4K, up to 30
  likeness pictures (Flash 10). Crun first, then fal; not on Kie. Per second on
  Crun, about 0.20 at 720p, 0.50 at 1080p and 0.805 at 4K; Flash 0.03 / 0.065
  / 0.13 at 480p / 720p / 1080p (Crun's `estimate-credits`, checked 26 Dec
  2026: 200, 30 and 65 credits for 5 s). fal lists 0.505 / 1.244 / 2.022, Flash
  0.203 / 0.408. `direct_byteplus` on Crun costs about a quarter more: leave it
  out. Listed, unrun. `seedance-2.5.md` stays, marked replaced, with its
  measurements.
- **Muse Video 2** (Meta, `models/muse-video-2.md`): text, start frame or
  likeness to video, 4–30 s, 720p only, with sound. 0.015 USD a second on Crun
  (`estimated: false`), 0.03 on Kie (catalogue), 0.08 on fal. On Crun the sound
  field is `generate_audio`, not Seedance's `audio`; on Kie the ratio is
  `ratio` and there is no frame field. Best at about 10 s, per Meta's guide.
  Listed, unrun.
- **Muse Image 2** (Meta, `models/muse-image-2.md`): text to image and edits
  from up to 10 pictures, 0.005 USD at 1K or 2K on Kie (catalogue), 0.01 on
  fal; not on Crun. Refuses well-known people. Listed, unrun.
- **Suno style length** (`models/suno.md`, *Lyrics and style*): 80–140 words,
  never over 850 characters, and the sentence on how the song ends is kept
  when a style is shortened. From the ContentCoach app, 15 Dec 2026.
- Recipes adapted from the ContentCoach app's of 26 Dec 2026. The price list,
  README and SKILL.md cost table follow; the homepage's Nano Banana 3 note now
  says it is measured on Crun.

## 14 Dec 2026

- **New homepage examples, Nos. 19 and 20:** the author's own recording from
  2000 uploaded to Suno on Kie as a club cover (`upload-and-cover-audio`,
  0.06 USD, about a minute), then that cover sent to `add-vocals` with a soul
  style and no lyrics (0.06 USD). With no lyrics no voice came, as the recipe
  says, and it came back as the club track in a soul style.
- **Suno references** (`models/suno.md`, *Lyrics and style*): an artist or a
  song named as a reference is translated into era, genre, tempo, instruments,
  voice and production, without the name; "more like X" changes the sound and
  keeps singers, language, structure, ending, length and tempo; the language
  is never guessed from the artist's country. From the ContentCoach app.
- **Suno prompting** (`models/suno.md`, *Lyrics and style*): name an era
  with the genre and let it pick the gear and the room ("1970s classic hard
  rock", not "modern rock"); rephrase "the" + noun phrases that are band
  names ("the doors", "the police"), which Suno refuses at 0 credits. From the
  ContentCoach app's runs, 27 Oct and 2 Dec 2026.
- **Seedance 2.x paused on Kie.** Kie's catalogue no longer lists
  `bytedance/seedance-2`, `-2-fast`, `-2-mini`, `-2-5`, `-2-5-draft` or
  `-2-5-flash`; the schema lookup answers 404 "not supported" (checked 14 Dec
  2026). No reason given; it may come back, so the Kie parts stay in the
  recipes, marked paused. Seedance 2.0 Mini now runs on Crun only; Seedance
  2.5 on Crun, then fal. Reported by the ContentCoach app.
- **Suno Max Mode on Kie** (`max_mode: true`; measured the same day on a
  cover, 24 credits = 0.12 USD, two takes of 164 and 166 s): keeps the voice and the
  style even through the song and bills twice, 24 credits = 0.12 USD a
  request (Kie's price lookup and schemas, 14 Dec 2026). Generate in custom
  mode, extend, cover, add vocals, add instrumental and mashup. Crun has no
  such field. Reported by the ContentCoach app.

## 11 Dec 2026

- **Nano Banana 3 on Crun** (`google/nano-banana-3`), now the first route:
  0.012 · 0.014 · 0.018 · 0.020 USD at 1K · 2K · 4K · 8K (2.4 / 2.8 / 3.6 / 4
  credits), Crun's free estimate on 11 Dec 2026, marked `estimated`, so the
  bill may land a little above. Run on Crun at 1K the same day: 0.012 USD,
  as estimated, a 1344×756 JPEG in 21 s. Fields as Kie's, references in
  `img_urls`. Kie at 1K is measured at 0.02 USD (the ContentCoach app, 9 Dec
  2026).

## 9 Dec 2026

- **New recipe: Suno** (`models/suno.md`), music with or without vocals and
  short sounds, on Crun and Kie at the same price: 0.06 USD a request with
  two takes, 0.0125 a sound (Crun's free estimate and Kie's catalogue, 9 Dec
  2026). New songs, sounds, cover, extend and the add-vocals, add-instrumental
  and mashup jobs are measured on Kie (2 and 5 Oct 2026), a cover on Crun (8
  Dec 2026), all by the ContentCoach app; sounds on Crun are unrun. Crun wants `instrumental` in both modes. WAV, timed lyrics, add
  vocals, add instrumental and mashup are Kie only. Lyrics come from the user;
  no artist names in the style.
- **Suno on Crun, measured by this skill:** a new 60 s instrumental in custom
  mode, 0.06 USD (12 credits), two takes of 160 and 162 s in 36 s. It is the
  homepage's new example, No. 18, with the cover picture Suno returns.
- **New recipe: Nano Banana 3** (`models/nano-banana-3.md`), Google's newest
  (8 Dec 2026), on Kie and fal, **unrun**: transparent backgrounds, 8K, up to
  14 references. Kie 0.02 · 0.03 · 0.045 · 0.09 USD at 1K · 2K · 4K · 8K,
  read 9 Dec 2026; fal is token-priced. Crun does not carry it yet. Nano
  Banana 2 stays the default.

## 8 Dec 2026

- **Runs by the ContentCoach app since October, now in the recipes:**
  MiniMax H3 on Kie at 2K, 6 s from a picture with sound, 0.39 USD (20 Nov);
  H3 on Crun from a first and a last frame, 5 s at 768P, 0.10 USD (27 Oct);
  Nano Banana 2.1 edits on Kie with one reference, 1K, 0.02 USD each (9 Oct),
  and a 2K picture recorded at 0.03; GPT Image 2.5 with eight references on
  fal's `/edit`, 0.0779 USD, where Kie failed twice with `failCode` 500 and
  billed nothing (2 Dec); Grok Video 1.5 on Kie at 720p, 10 s from a picture,
  0.225 USD (31 Oct). The Grok recipe no longer says fal's image-to-video is
  unrun: it was measured at 0.41 USD on 21 Aug. Two of these (NB 2.1 at 2K,
  Grok at 720p) come from the app's sidecars and are not checked against
  Kie's bill.

- **Homepage No. 13 replaced** by a Crun picture with the same prompt and
  portrait, made by the ContentCoach app with `enhance_prompt: false` in its
  Kie-against-Crun series (task 831c40a9…, 1 credit = 0.005 USD). The sign
  now hangs above the door as asked; the Kie picture of 19 Nov (0.0115 USD)
  had it beside the door. The pocket total stays 1.84 USD (1.835).

- **BiRefNet v2:** poll with the `status_url` and `response_url` fal returns.
  They lack `/v2`; a hand-built address with `/v2` answers 405 (by the
  ContentCoach app). SKILL.md's fal block already does this.

- **MiniMax H3 Image, Crun against Kie:** twelve pictures with No. 13's prompt
  and portrait (by the ContentCoach app, 0.0925 USD) showed no clear
  difference; it looks like the same model. Crun reads `<Picture 1>`. Without
  Crun's `enhance_prompt` both pictures followed a written prompt, against one
  of four with it, and a tyre-change prompt lost its errors without it. The
  recipe now sends `enhance_prompt: false` on Crun, since the skill always
  writes the prompt out (Santoso's decision).

- **New recipe: HappyWan and HappyWan Prime** (`models/happywan.md`),
  Alibaba's video model with sound, on Crun, Kie and fal. 2–45 seconds,
  480p–1080p, text, frames or references to video, and editing or extending
  a video. **Unrun**: fields from the three schemas and prices from the price
  pages, 8 Dec 2026; Crun's checked with its free estimate (5 s at 480p, 45
  credits = 0.225 USD). HappyWan is cheapest on Crun (0.045 USD a second at
  480p), Prime on Kie and fal (0.068). Kie and fal default to 1080p and Kie's
  duration to "the model picks", so the recipe always sends both. Input video
  is billed too. fal's call path (`alibaba/happy-wan/…` or
  `fal-ai/happy-wan/…`) is unconfirmed. Prompt advice from Martini's tested
  guide (7 Dec 2026), with a link.
- **HappyWan measured on Crun** (by the ContentCoach app, 8 Dec 2026):
  `happywan-r2v`, one likeness picture, 5 s at 480P with sound, 45 credits =
  0.225 USD as estimated, 227 s. Crun's reference-to-video takes a duration
  of 2–45, or `-1` for an edit. Kie, fal and Prime are still unrun.
- **Grok Video 1.5 on Crun**, from a picture only, at Kie's price. Measured
  8 Dec 2026 by the ContentCoach app: 480p, 5 s, 0.06 USD, 70 s. Its audio
  track was nearly silent, so a clip that needs sound goes to Kie.
- **A failed Crun submit is read before the job moves.** 402, 422 and 429
  bill nothing and go to Kie. A 5xx, no answer or `code: 200` without a
  `task_id` may have been taken: check the Crun usage or balance before
  resubmitting anywhere, or it can be paid twice. A 429 or 5xx while polling
  means ask again; a failed job bills 0.
- **Eleven v4:** more on writing the script (few tags, voice not sound, no
  SSML `<break>`, pacing with punctuation) and the sound-effect prompt (one
  sound per run, no counts).
- **Prompt advice from the makers' own guides**, read 8 Dec 2026. Grok
  Imagine 2.0 (xAI) now opens with the subject, not the kind of asset, and an
  edit names one to three changes and then what stays. GPT Image 2.5
  (OpenAI) spells unusual words and brand names letter by letter, and edits
  as "change only X". Nano Banana (Google) names the language of text that
  is not in the prompt's language. Kling 3.0 writes "one continuous long take
  without any cuts" for a long action. MiniMax H3 describes a camera move by
  type, amplitude and speed. On Grok Video 1.5, xAI's claim of lip-synced
  speech is noted, unrun.

## 6 Dec 2026

- **New provider: Crun** (crun.ai), with the user's own `CRUN_API_KEY`.
  Submit to `POST https://api.crun.ai/api/v1/client/job/CreateTask` with
  `x-api-key`, poll `GET …/client/job/TaskInfo?task_id=`, read the file from
  `data.result.media_urls[0]` and the cost from `data.credits` (1 credit =
  0.005 USD). Free lookups: `account/balance`, `account/usage` and
  `job/estimate-credits`. Schemas at `https://docs.crun.ai/models/<page>.json`,
  and the schema check in SKILL.md now has a Crun branch.
- **Crun is first** for the models it has: Nano Banana 2 and 2.1, GPT Image
  2.5, Grok Imagine 2.0, MiniMax H3 Image, Kling 3.0, MiniMax H3, Seedance 2.0
  Mini and Seedance 2.5. Kie comes next, for everything Crun lacks (Grok Video,
  transparency, upscale, speech) and on a Crun 402 or 429. Each recipe has a
  Crun section with its id, fields and a body; prices are Crun's estimate of
  6 Dec. Measured by the ContentCoach app on 4 and 6 Dec: Nano Banana 2 1K
  0.025, Nano Banana 2.1 1K 0.015, GPT Image 2.5 1K 0.01, Grok Imagine 2.0
  0.02, MiniMax H3 Image 1K 0.005, Kling 3.0 5 s 720p with sound 0.50, MiniMax
  H3 5 s 768P 0.10, Seedance 2.0 Mini 5 s 480p 0.0785 (estimate 0.0725) and
  Seedance 2.5 10 s 480p 0.9668.
- **Crun takes reference images only as links.** The skill uploads a local
  file to Kie's temporary storage first.
- **Homepage:** a Crun column in the price list, Crun in the install steps,
  new examples Nos. 14–17 (one portrait put into three scenes — a volcano,
  a cargo plane, the sea floor — and a Kling clip, all through Crun; Grok
  took a second run after the first put a glowing disc across the body), and a viewer: click any print to see it large with
  its full prompt, and turn through them with the arrow keys.
- **Grok Video on fal has 21:9 and 5:2** on text- and reference-to-video
  (fal's schema, 6 Dec), run by the ContentCoach app: 896×384 and 880×352 at
  480p. Kie has neither, so those shapes cost fal's price, about seven times
  Kie's (0.40 USD for 5 s at 480p against 0.06). The recipe's Kie list now
  includes 4:3 and 3:4, which Kie's schema has.

## 3 Dec 2026

- **MiniMax H3 Image on fal is measured** (by the ContentCoach app): an edit
  at 1K, 16:9, with one reference cost 0.0295 USD — 2.6 times Kie's 0.0115.
  fal has no resolution word (`image_size` as width and height, default
  2048×2048), cites references as `Image 1`, has `enable_prompt_expansion` on
  text-to-image only, and bills `x-fal-billable-units` × 0.001 USD on this
  model. The recipe now has a fal body. Kie stays first.
- **Seedance 2.5 drafts:** fal's `draft: true` renders 480p and can be
  completed at 1080p or 4K within 14 days (schema, 3 Dec, unrun).

## 2 Dec 2026

- **New: speech and sound effects** with ElevenLabs' models on the user's own
  Kie or fal key (`models/eleven-v4.md`). Eleven v4 and v4 Turbo speech on Kie
  (`elevenlabs/text-to-speech-v4[-turbo]`, 0.056 and 0.028 USD per 1,000
  characters, 20 built-in voices, multi-speaker `dialogue`) and on fal
  (`elevenlabs/tts/eleven-v4[-turbo]`, 0.08 and 0.04); SFX v3 sound effects on
  fal (`elevenlabs/sound-effects/v3`, 0.002 USD per second, at most 450
  characters). Schemas and prices read 2 Dec. **Speech confirmed** the same
  day: 16 runs of "Hello there!" with v4 and v4 Turbo, four voices by name, on
  both providers, all MP3s, 4–11 s each. On fal, `x-fal-billable-units` counts
  thousands of characters here, not dollars. SFX v3 is unrun. Speech over 1,000
  characters and a sound effect without `duration_seconds` are quoted first.
- **Grok Video references are cited differently per provider:** fal's
  `reference-to-video` takes `<IMAGE_0>`, `<IMAGE_1>` (0-based), Kie `@image1`
  (1-based); the recipe's `@Image1` for fal was wrong. Kie's schema now allows
  one picture in `image_urls` (was seven). From the schemas, 2 Dec, unrun.
- **fal's download block reads `audio.url`** and saves an audio result as
  `.mp3` when the URL has no extension.
- **Grok Video on fal can end on a picture:** `xai/grok-imagine-video/v1.5/image-to-video`
  gained `end_image_url` (needs the required `image_url` start frame),
  `keyframes` (up to 4, each `{image_url, timestamp}`, unlike Kie's
  `{url, timestamp_s}`) and `generate_audio` (unset means sound on). The end
  image and each keyframe are billed as an extra input image, 0.01 USD on fal.
  Read from fal's schema on 2 Dec, unrun. A silent clip from text alone still
  means Kie. The first/last-frame table in `models/providers.md` now lists
  Kie's `first_frame_url` for Grok too.

## 19 Nov 2026

- **New model: MiniMax H3 Image** on Kie (`minimax-h3/text-to-image`,
  `minimax-h3/image-edit`), the cheapest image in the skill: 0.009 USD at 1K
  or 2K (the same price, so 2K needs no quote), 0.0275 at 4K, plus 0.0025 per
  reference image. Confirmed on three edits on 19 Nov, billed exactly as
  listed, about 45 s each. Good for photographic scenes and a person from a
  photo; it rewrites the prompt into English first (quoted words survive) and
  redraws logos and cartoon characters in its own style. fal prices it in
  tokens and is not run. Chosen after a side-by-side with Kling Image 4.0 and
  Nano Banana 2.1 in the ContentCoach app.
- **New: Recraft Crisp Upscale** doubles a picture's width and height and
  sharpens the detail already in it, with no prompt and no settings. Kie
  `recraft/crisp-upscale` (field `image`, a public URL, JPEG, PNG or WebP up
  to 10 MB) at 0.0025 USD, confirmed on two photos on 19 Nov, 7–13 s; fal
  `fal-ai/recraft/upscale/crisp` at 0.004, PNG input only, not run. It does
  not invent detail. The cheapest upscaler in either catalogue.
- **New homepage example, No. 13:** a man from one portrait walking into a
  brick house under an "MCP" sign, MiniMax H3 Image at 2K, 0.0115 USD.
- **README has a price list** per model and provider, each price marked as
  measured (with its date) or listed.

## 18 Nov 2026

- **New: BiRefNet v2 removes the background** of a picture you already have,
  on fal (`fal-ai/birefnet/v2`), returning a transparent PNG for about 0.001
  USD (0.000575 per compute second). Confirmed on 24 runs, three modes on
  eight photographed products with hooks and treble hooks: the default,
  `General Use (Light)` at 1024, kept every hook and left no background;
  `Heavy` at 2048 left stray background on 5 of 8, and `Matting` dropped
  treble hooks on 4. A product in its packaging comes back with the
  packaging. Kie has no BiRefNet. The recipe came from the ContentCoach app.
- **Seedance 2.5 at 1080p, listed:** Kie 0.79 USD per second (0.475 with a
  video as input), fal about 1.164; 5 s is 3.95 and 5.82 USD. Not run.
- **All other prices checked** against Kie's catalogue and fal's price list
  on 18 Nov; they match the recipes.
- **fal's download step also reads `image.url`**, the single-image field that
  BiRefNet returns, next to `images[0].url` and `video.url`.

## 11 Nov 2026

- **Kling 3.0 on Kie costs more.** Kie raised it by about 8–12 % by 10 Nov
  2026: 720p 0.0755 USD per second without sound and 0.1135 with, 1080p 0.101
  and 0.151, 4K 0.3775 (listed, read 11 Nov). Five seconds at 720p is now 0.38
  USD. Kie is still cheaper than fal at every tier. The recipe's duration row
  now says string, as the body already sent.
- **Kling 3.0 start frames go to Kie as JPG.** A 1080×1920 PNG failed with
  `failCode 400` "omni input upload failed" (not billed); the same frame as
  JPG ran, 10 s at 720p for 0.70 USD at the old price.
- **Grok Video 1.5 on Kie gained fields:** `enable_audio` (sound off),
  `1080p` at 0.04 USD per second (listed — Kie fixed the label that read
  "720p"), and `first_frame_url`, `last_frame_url`, `loop_url` and
  `keyframes`. First and last frame are measured: the clip opens on one and
  lands on the other, in the pictures' own shape. **Kie bills an empty frame
  URL as a text-to-video**, so the recipe checks both URLs before submitting.
  `image_urls` on Kie did not keep a person from a selfie frame; for a person
  who must survive, use Seedance 2.0 Mini or Kling 3.0. fal still always adds
  sound and has no end frame.
- **Seedance 2.0 Mini:** `first_frame_url` and `reference_image_urls` exclude
  each other on Kie (422, not billed). A selfie clip is written as "The camera
  itself is the phone; never show a phone in the frame" — describing the phone
  made Seedance draw one.
- **GPT Image 2.6 tried, not used.** One edit with two references: 2.6 cost
  about 1.6–1.7 times 2.5 and was faster on fal, but 2.5 on fal was judged the
  best, so 2.5 stays and 2.6 has no recipe.

These came from runs by the ContentCoach app between 31 Oct and 11 Nov.

## 2 Nov 2026

- **Seedance 2.5 on fal moved to `bytedance/seedance-2.5/us/…`.** The old
  ids are no longer listed in fal's catalogue; the `/us/` text-, image- and
  reference-to-video ids are active with the same schema and price. Not yet
  run through the new path.
- **Nano Banana 2 still runs.** Google's coverage said it would shut down on
  29 Oct; on 2 Nov Kie showed a 100 % success rate and fal listed it as
  active. It stays the default; the 2.1 recipe says to switch if it starts
  failing.
- **Grok Video at 1080p, listed:** 0.25 USD per second on fal, 1.25 for 5 s.
  Kie's price text labels its third rate "720p" (8 credits, 0.04 USD per
  second), so its 1080p price is not quoted until a run shows it.
- **The body is checked against the provider's schema before every paid
  submit.** Kie accepts a field it does not know, drops it and bills the run
  anyway, so a misnamed field (fal's `image_url` where Kie wants
  `first_frame_url`) returns a paid result without the picture. A new step in
  `SKILL.md`, *Running a job*, reads the model's published input schema from
  Kie or fal — free — and compares the body actually being sent, field by
  field, with plain `jq`. A field the schema lacks or a value outside its list
  stops the job; a missing required field or a wrong type only warns, since
  Kie over-declares required fields. The idea comes from the ContentCoach
  app, which took it from OpenMontage's fal adapter.
- **Every recipe body passed** against 17 endpoints except one: Kling 3.0 on
  Kie sent `duration: 5`, a number, where the schema lists strings `"3"` to
  `"15"`. The recipe now sends `"5"`.

## 15 Oct 2026

- **Prices checked against both providers' catalogues and model pages.** Every
  Kie price in the recipes matches Kie's list. On fal, **MiniMax H3 at 768P
  dropped from 0.08 to 0.06 USD per second** (listed): 0.30 USD for 5 seconds,
  0.90 for 15. Kie's 768P at 0.20 is still cheaper, so the route is unchanged.
  fal's catalogue lists Kling 3.0 at 0.14 USD per second, but its model page
  keeps 0.112 with sound off, the recipe's figure. `providers.md` now shows
  how to read a fal model page's own price text, free and without a key.

## 14 Oct 2026

From a review of the scripts by another model, each point checked against the
files:

- **A downscaled reference no longer overwrites the original.** `sips -Z 2048
  file.png` rewrote the user's file in place; it now writes a copy to
  `/tmp/cc-$NAME.ref.png` (`--out`), and Linux gets the same step with
  ImageMagick (`magick`, or `convert` on Debian and Ubuntu, with
  `-resize '2048x2048>'`).
- **Local references to fal always go through `--rawfile`.** A base64 string
  passed with `--arg` fails with "Argument list too long" once the picture
  passes about 100 KB on Linux. The pattern now sits in `SKILL.md`, *Reference
  images*, and the Kling 3.0 and GPT Image 2.5 recipes point to it.
- **Temporary files are removed** with the sidecar: `rm -f /tmp/cc-$NAME.*`.
  A request carrying base64 references runs to megabytes.
- **GPT Image 2.5 on fal at 1K needs no quote** when `quality` is `medium`
  (measured 0.0136–0.0207 USD, cheaper than Nano Banana 2's 0.04). The rule
  dated from before the price was measured. Above `medium` it is still quoted;
  fal defaults to `high`, roughly four times the price.

## 9 Oct 2026

- **New homepage example, No. 12:** the octopus barista from the Haiku test —
  six arms, six jobs, all six in the picture — shown with the one-line ask and
  the full prompt the agent wrote, as an example of spelling out every part.

- **Tested with a small agent model.** Claude Haiku, given only `SKILL.md` and
  the recipes, ran four requests end to end (three images, 0.12 USD, and one
  `prompt`). Two rules were added first, from the app's own Haiku tests: a
  reference image is either *edit this picture* or *put this person/product in
  a new scene* — the latter must open "Using the person (or product) in the
  reference image" — and every part of the brief must be in the prompt, with
  counts matching ("six arms" gets six jobs). Haiku followed both, invented no
  text and wrote a five-shot list. One gap it found is fixed: with a product
  whose label is part of the reference, keep the label and add no other text.

- **The docs are written for agents to read.** README gains *For agents: read
  the docs before you run* — which file holds what, how to read "confirmed",
  "measured", "listed" and "unrun", and that a run beats the docs. `SKILL.md`
  says the same under *Models*. Seedance 2.0 Mini's recipe compares it with
  2.5 (cheap and quick, less lifelike), and MiniMax H3 marks Kie's
  reference-to-video as not yet run.

- **No invented text.** When the user gave no words for the picture, a
  written-out prompt now ends with "No text, signs, labels or logos anywhere
  in the image." In a before/after test, Nano Banana 2 turned "the hero image
  for a landing page for my bakery" into a web page with a made-up bakery
  name, headline and button. A hero image is a photograph with room for a
  headline, never a page layout. In `SKILL.md`, *Writing the prompt*, and the
  Nano Banana 2 and 2.1 recipes.

## 8 Oct 2026

- **Prompt writing is opt-in.** By default the user's words are the prompt.
  The first time a short ask arrives, the agent asks once whether to write it
  out — yes this time, yes always, or no — and never again after a no; it then
  points to `prompt` and `auto on`. `auto on` / `auto off` save the choice in
  `generations/.contentcoach.json` in the project.
- **Commands.** Start a message with `prompt <brief>` (after `/contentcoach`
  in Claude Code) and the agent writes the full prompt and names the model,
  provider and price — **without running anything**. Edit it, then say run.
  Also `models`, `prices`, `balance` and `help`.
- **New model: Nano Banana 2.1**, Google's successor to Nano Banana 2 (released
  6 Oct). Same body under a new id: `nano-banana-2-1` on Kie AI,
  `google/nano-banana-2.1` on fal.ai. Measured on Kie at **0.02 USD for 1K**
  (2K 0.03 and 4K 0.045 listed), half Nano Banana 2's price there; 0.08 USD at
  1K on fal, which also takes a seed. Nano Banana 2 stays the default until the
  two have been compared side by side. Editing with references is not yet run.

## 7 Oct 2026

From a first run by an agent that knew only `SKILL.md` and the recipes:

- **Your agent can write the prompt.** A new section in `SKILL.md`, *Writing
  the prompt*, and a *How to prompt it* section in every recipe, from each
  model's own guide. A short ask ("a blog header about remote work") can be
  written out — subject, light, camera, motion, sound, a timed shot list for a
  short story — by the agent you already use: no extra model, call or key. The
  prompt is shown before anything paid runs, and the quote for a clip includes
  it. A finished prompt, pasted or marked "exactly", is sent untouched.
- **Full prompts on the homepage.** Every example has a "Full prompt" button and
  a "Copy prompt" button, so you can paste the same prompt into your agent.
- **New homepage example, No. 11:** five shots in one 15-second Seedance 2.0
  Mini clip from a single prompt with a timed shot list (720p, sound, text only,
  0.615 USD), with one frame per shot beside it.
- **Seedance 2.0 Mini keeps its price:** 0.21 USD for 5 seconds at 720p,
  measured again on 7 Oct, and Kie no longer calls it a discount. The recipe
  gains a text-to-video body and a section on **several shots in one clip**: up
  to 15 seconds, a timed shot list in one prompt plays in order, with no
  stitching (measured: 15 s at 720p with sound, 0.615 USD).
- **Safer job steps in `SKILL.md`:**
  - Each job is named once (`NAME`), and its temporary files are
    `/tmp/cc-$NAME.*`, so two agents on one machine no longer overwrite each
    other's request or result.
  - A failed submit stops at once instead of polling an empty task id.
  - A poll that is not finished says "run this block again".
  - The saved file takes its extension from the result URL, since Kie returns a
    JPEG for Grok Imagine 2.0.
  - Kie's cost is rounded.
  - `creditsConsumed` reads 0 while a job waits; it is not a free run.
- **A sidecar template**, built with `jq -n --arg`, with what goes in each
  field.
- Rule 2 says outright that a single 1K draft needs no quote.
- Grok Imagine 2.0 lists Kie's aspect ratios (`1:1 2:3 3:2 16:9 9:16`).
- `providers.md` gives the catalogue lookup as one pattern for every model id.

## 4 Oct 2026

- **New model: Seedance 2.0 Mini** (Kie AI). 4–15 seconds at 480p or 720p,
  with sound. Measured: 0.21 USD for 5 seconds at 720p. Kie calls this price a
  discount that ends on 7 Oct 2026 at 06:00 UTC, so it may rise after that.
- **MiniMax H3 now starts on Kie AI.** 768P costs 0.20 USD for 5 seconds
  (measured), half fal's price at the sizes both providers offer. fal is used
  only for 480P, 4K or a seed.
- **MiniMax H3 always returns sound**, on both providers. Neither has a switch
  for it, and it is not billed separately.
- Kie's upload host is `kieai.redpandaai.co`; uploaded files are kept for one
  to three days.

## 2 Oct 2026

- **Free catalogue lookups.** Between updates, the skill can check a
  provider's current price and fields in Kie AI's and fal.ai's free model
  catalogues: for a renamed id, a rejected field, a stale price or a model
  without a recipe.

## 27 Sep 2026

- **New model: GPT Image 2.5 Sunburst**, the slower variant with finer detail.
  Measured on Kie at 0.03 USD for 1K; a transparent background works.
- **GPT Image 2.5 now starts on fal.ai**, the cheaper route at every size:
  0.0136 USD for 1K from text, and 0.021, 0.028 and 0.039 USD for an edit at 1K,
  2K and 4K (measured, quality medium).
- More measured prices across the recipes: Seedance 2.5 on fal at 0.70 USD for
  5 seconds at 480p (listed at 1.10), Grok Imagine 2.0 on Kie at 0.02 USD.
- Kie's file upload for reference images is confirmed.
- Two new examples on the homepage, Nos. 9 and 10, made with the skill's own
  recipe.

## 26 Sep 2026

- **First release.** The skill calls Kie AI and fal.ai directly with your own
  key. Recipes for Nano Banana 2, GPT Image 2.5, Grok Imagine 2.0, Kling 3.0,
  MiniMax H3, Grok Video 1.5 and Seedance 2.5.
- Homepage at https://skill.contentcoach.se/ with a price list.
