# Suno (via Crun and Kie AI)

Music, with or without vocals, and short sounds: loops, ambiences, sound
effects. **One request returns two takes for 0.06 USD** on Crun and on Kie,
the same price. A sound costs 0.0125 USD, also two takes.

Music is cheap next to video, but quote it like any paid run (SKILL.md,
rule 2) and say that it returns two takes.

| Job | Crun | Kie AI | Cost |
|---|---|---|---|
| New song | `suno/music-generate` | `ai-music-api/generate` | **0.06 USD**, two takes |
| Sound, loop, effect | `suno/sounds-generate` | `ai-music-api/sounds` | **0.0125 USD**, two takes |
| Cover of an uploaded song | `suno/music-cover` | `ai-music-api/upload-and-cover-audio` | 0.06 |
| Extend an uploaded song | `suno/music-extend-upload` | `ai-music-api/upload-and-extend-audio` | 0.06 |
| Vocals and instruments apart | `suno/vocal-separatio` (sic) | `ai-music-api/separate-vocals` | 0.05 |
| Add vocals · add an instrumental · mashup | — | `ai-music-api/add-vocals` · `add-instrumental` · `mashup` | 0.06 |
| Any song job above in **Max Mode** | — | `max_mode: true` | **0.12**, twice (measured on a cover) |
| WAV of a take | — | `ai-music-api/convert-to-wav-format` | 0.002 |
| Timed lyrics of a take | — | `ai-music-api/timeStamped-lyrics` | 0.0025 |

Crun's prices are its free `estimate-credits` (9 Dec 2026: 12 credits a song or
cover, 2.5 a sound). Kie's are its catalogue.

**Measured.** On Kie, 2 Oct 2026: a 60 s instrumental in custom mode, 12
credits = 0.06 USD, 39 s; a sound loop, 2.5 credits = 0.0125 USD, 18 s. Cover,
extend, add vocals, add instrumental and mashup on Kie, 5 Oct 2026, 0.06 each.
On Crun, 8 Dec 2026: a cover of a 77 s upload with its own lyrics, 0.06 USD,
two 78 s takes in 50 s, by the ContentCoach app. On Crun, 9 Dec 2026, by this
skill: a new instrumental in custom mode, `v6`, 60 s asked, 12 credits = 0.06
USD, two takes of 160 and 162 s in 36 s (homepage No. 18). Crun's sounds are
unrun.

**Route:** Crun first when `CRUN_API_KEY` is set, else Kie. WAV, timed lyrics,
add vocals, add instrumental, mashup and **V6.1** are on Kie only. A take made on Crun
has no Kie id, so a Kie follow-up uploads the file instead (SKILL.md,
*Reference images*; Kie's upload takes audio too).

## V6.1 and V6.1 Wild (Kie only, unrun)

Suno released both on 14 Dec 2026. Every Kie song model and `sounds` lists them
in its schema (read 30 Dec 2026). **Crun does not have them**: its schemas stop
at `v6`, `v6_mini` and `v6_wild`, so a V6.1 job goes to Kie and needs
`KIE_API_KEY`. Kie's price text names no version, so quote the listed 0.06 USD
a request, 0.12 in Max Mode, and check `creditsConsumed` on the first run.

| `input.model` on Kie | Choose it for | What Suno says |
|---|---|---|
| `V6` | **the default**; every measurement in this file is V6 | |
| `V6_1` | sung words, duets, a long exact brief, or when the user asks for it | clearer vocals and pronunciation, follows long detailed prompts and instructions for one part of the song better, holds its quality to the end |
| `V6_1_WILD` | narrow genres, many takes to choose from, or when asked for | the same improvements, less predictable, melodies vary more between takes |

- **V6.1:** tie the important events to a named section ("the choir enters in
  the last chorus only"). In a duet, say who sings which part.
- **V6.1 Wild:** name the subgenre narrowly, keep its rough edges ("gritty
  shouted vocal") and leave the instruments nobody asked about open.
- **Cues in square brackets** at a given moment of the song work better, says
  Suno. Put them among the lyrics, not in the style. That placement is our
  reading; Suno gives no example. The lyrics are the user's, so ask before
  adding a cue.
- Suno gives no style lengths for V6.1, so the 850-character rule below stands.

Source: https://suno.com/blog/v6-1-and-v6-1-wild-crisper-vocals-more-control-and-bigger-exploration

## Lyrics and style

- **Lyrics come from the user.** In custom mode `lyrics` is sung word for
  word. Without the user's own words, make it instrumental, or use simple mode
  and tell the user Suno writes the words. Never write lyrics yourself unasked.
- **The style is a description of the sound**: genre, era, tempo, instruments,
  voice. "warm lo-fi hip hop, soft Rhodes, vinyl crackle, 80 BPM".
- **Name an era with the genre**, "1970s classic hard rock" rather than
  "modern rock", and let the era pick the gear and the room: valve amps,
  Hammond organ, drums recorded in the room, analogue tape. If the user gives
  no era, choose the one the genre points to and say which. The same brief came
  out much better in its 1970s version (the ContentCoach app, 27 Oct 2026).
- **No artist or band names.** Suno refuses a style that names one, and an
  ordinary phrase can match a band: "when the doors open" failed with "Your
  tags contain artist name the doors" (0 credits, 2 Dec 2026). Rephrase
  "the" + noun phrases that are also band names: "the doors", "the police",
  "the cure", "the who". In the user's own lyrics, point it out and ask
  rather than change their words.
- **An artist or a song as a reference** ("like Kent", "more like Euphoria"):
  translate it into what makes it recognisable (era, genre, tempo,
  instruments, the character of the voice, the production) and drop the name
  and the title. Give a key or a BPM only if the user did.
- **"More like X" on a style you already have** moves the sound and keeps the
  rest: the singers and who sings what, the language, the structure, the
  ending, the length and the tempo.
- **Never guess the language from the artist's country.** A test on 14 Dec
  2026 wrote "sung in Swedish" for English lyrics because the reference was
  Swedish (the ContentCoach app). Lyrics that quote a known
  song fail too, and an uploaded song that matches a released work is
  refused.
- **The length is a wish.** Asked for 60 s, new songs came back 60 to 164 s.
  A cover keeps the source's length better. Trim when the length matters.
- **Keep the style to 80–140 words, never over 850 characters** (the field
  holds 1,000). End it with how the song ends, "ends cold at about one
  minute". When a style runs long, shorten the instrument and production
  sentences, never the ending; a user's own long style gets tighter wording,
  not more of it. From the ContentCoach app, 15 Dec 2026.

## Crun

Fields are not Kie's: the style is `tags`, the mode is a word.

| Field | Crun, `suno/music-generate` |
|---|---|
| `mode` | `simple`: only `prompt` (an idea, up to 3,000 characters) is read, and Suno writes the words. `custom`: `title` (≤100) and `tags` (the style, ≤1,000), plus `lyrics` (≤5,000) unless `instrumental: true` |
| `instrumental` | **required in both modes** (the estimate answers "Field required" without it) |
| `model` | `v6` · `v6_mini` (faster) · `v6_wild` (bolder). Older values are accepted and quietly run as `v6` |
| `duration` | 1–360 s, custom mode only |
| Custom only | `vocal_gender` `m`/`f` (a nudge), `style_weight` and `weirdness_constraint` 0–1, `variety` 0–4 (how far the takes may stray), `negative_tags` (only the first 200 characters are used) |

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg t "Morning Coffee" --arg s "warm lo-fi hip hop, soft Rhodes, vinyl crackle, 80 BPM" \
  '{model:"suno/music-generate",input:{mode:"custom", model:"v6", title:$t,
    tags:$s, instrumental:true, duration:60}}' > "/tmp/cc-$NAME.req.json"
# a song with the user's words: instrumental:false, add lyrics:$l (--arg l "…")
```

- **Sounds:** `{model:"suno/sounds-generate",input:{prompt:"rain on a tin
  roof, distant thunder", model:"v6", sound_loop:true}}`. Also `sound_tempo`
  (BPM) and `sound_key` (`C`, `Am`, `F#m` …); `v5` and `v5.5` work here.
- **Cover and extend** take `audio_url`, a public file of at most 8 minutes,
  `mode: "custom"`, `title`, `tags`, `lyrics` or `instrumental: true`, and
  `duration` (send the source's length). Extend also needs `continue_at`, in
  seconds. `audio_weight` 0–1 sets how much of the source is kept.

Submit and poll as in SKILL.md, *Running a job*, Crun, but **poll every 15–30
s for up to ten minutes**. That block ends with "no result URL", since the
takes are at `data.result.suno_data[]`; download them with this one:

```bash
NAME="NAME"; REC="/tmp/cc-$NAME.rec.json"
mkdir -p generations
jq -r '.data.result.suno_data[] | .suno_audio_url' "$REC" | head -2 | {
  for L in a b; do read -r U || break; curl -sS -o "generations/${NAME}_$L.mp3" "$U" && echo "saved: generations/${NAME}_$L.mp3"; done; }
jq -r '.data.result.suno_data[] | "\(.suno_id)  \(.duration) s  \(.title)"' "$REC"
jq -r '"cost: \(.data.credits) credits = \(.data.credits * 0.005) USD"' "$REC"
```

Keep `task_id` and each take's `suno_id` in the sidecar: stems and the music
video name a take by them.

## Kie AI

| Field | Kie, `ai-music-api/generate` |
|---|---|
| `custom_mode` | `false`: `prompt` is the idea (≤3,000), and **a prompt alone is rejected**, so send `style` too. `true`: `title` (≤80) and `style`; **`prompt` is sung as lyrics**, so put lyrics there or leave it out |
| `instrumental` | required |
| `model` | `V6` (default) · `V6_1` · `V6_1_WILD` · `V6_MINI` · `V6_WILD`, uppercase |
| `duration` | 10–360 s, custom mode only, **default 20 s**: always send it |
| Custom only | `negative_tags`, `vocal_gender`, `style_weight`, `weirdness_constraint`, `audio_weight`, `variety` |

**Max Mode** (Kie only; measured 14 Dec 2026 on a cover through the
ContentCoach app: 24 credits = 0.12 USD as listed, two takes of 164 and 166 s):
`max_mode: true` spends more compute to keep the voice and the style even from
the start of the song to the end, and **bills twice**: 24 credits = 0.12 USD a
request. Generate takes it in custom mode only; extend, cover, add vocals, add
instrumental and mashup take it too, on every V6 and V6.1 version. Crun's
Suno schemas have no such field, so a Max job goes to Kie. Offer it for a song
with vocals where a long take drifts; quote the 0.12 before running.

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg t "Morning Coffee" --arg s "warm lo-fi hip hop, soft Rhodes, vinyl crackle, 80 BPM" \
  '{model:"ai-music-api/generate",input:{custom_mode:true, instrumental:true,
    model:"V6", title:$t, style:$s, duration:60}}' > "/tmp/cc-$NAME.req.json"
```

- **Sounds:** `{model:"ai-music-api/sounds",input:{model:"V6", prompt:"…",
  sound_loop:true}}`, prompt up to 500 characters; also `sound_tempo`,
  `sound_key`. There is no length field.
- **On an uploaded song**, every model takes `upload_url` (at most 8
  minutes). A cover's `duration` defaults to 20 s: send the source's length.
  Extend needs `continue_at`, and the result includes the source up to that
  point. **Add vocals needs `lyrics`**: without them both takes came back
  with no voice. Add instrumental wants a dry vocal; a finished song comes
  back as a new cover. A mashup takes `upload_url_list` (two), works when the
  sung song goes first with its `lyrics` and the style says which song gives
  the vocals and which the beat.

Submit as in SKILL.md, *Running a job*, Kie. **The takes are not at
`resultUrls`**; poll every 8 s for up to ten minutes and download with this
block (the poll block in SKILL.md will say "no result URL"):

```bash
NAME="NAME"; REC="/tmp/cc-$NAME.rec.json"
mkdir -p generations
jq -r '.data.response.data[] | .audio_url' "$REC" | head -2 | {
  for L in a b; do read -r U || break; curl -sS -o "generations/${NAME}_$L.mp3" "$U" && echo "saved: generations/${NAME}_$L.mp3"; done; }
jq -r '.data.response.data[] | "\(.id)  \(.duration) s  \(.title)"' "$REC"
jq -r '"cost: \(.data.creditsConsumed) credits = \(.data.creditsConsumed * 0.005) USD"' "$REC"
```

- Write the poll result to a file, never through `echo`: it carries JSON
  inside JSON, and the shell can break it.
- Keep `taskId` and each take's `id` in the sidecar. WAV, timed lyrics and
  stems name a take by them, and **Kie deletes both, and the files, after 14
  days**.
- A WAV is made once per take; a second call fails "Wav record already
  exists".

## Sidecar

Save **both takes**, `NAME_a.mp3` and `NAME_b.mp3`, with one sidecar each
(`NAME_a.json`, `NAME_b.json`). Put the style in `prompt`, the lyrics, title,
mode, model and duration in `params`, the provider's task id and the take's id
in `params` too, and split the request's cost across the two sidecars. MP3 at
48 kHz stereo is what came back.
