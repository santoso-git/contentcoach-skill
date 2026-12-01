# Eleven v4 speech and SFX v3 sound effects (ElevenLabs, via Kie AI and fal.ai)

ElevenLabs' voice models, run by Kie and fal on the user's own keys and billed
in dollars there — no ElevenLabs account needed. Speech from a script, with
audio tags for delivery, and short sound effects from a description.
**Not run yet** on either provider: fields and prices read 2 Dec 2026 from
Kie's schema and price endpoints and fal's OpenAPI and pricing endpoints.

Send the body with the patterns in SKILL.md, *Running a job*. The fal queue
works as for images; the download block reads `audio.url`.

| Route | Model id | Price (listed, 2 Dec 2026) |
|---|---|---|
| Kie, speech | `elevenlabs/text-to-speech-v4` | **0.056 USD per 1,000 characters** (11.2 credits) |
| Kie, speech, faster | `elevenlabs/text-to-speech-v4-turbo` | **0.028 USD per 1,000 characters** (5.6 credits) |
| fal, speech | `elevenlabs/tts/eleven-v4` | 0.08 USD per 1,000 characters |
| fal, speech, faster | `elevenlabs/tts/eleven-v4-turbo` | 0.04 USD per 1,000 characters |
| fal, sound effect | `elevenlabs/sound-effects/v3` | **0.002 USD per second** of output |

Kie is the cheaper speech route and bills the actual character count, audio
tags included. Kie has no sound-effect model (catalogue 2 Dec 2026), so sound
effects go to fal. A 1,000-character script is about a minute of speech.

**Quoting:** speech up to 1,000 characters and a sound effect with
`duration_seconds` set are below 0.10 USD and need no quote (SKILL.md, rule 2);
say what it cost afterwards. Quote a longer script, and a sound effect with no
duration, whose price is known only afterwards.

## Speech on Kie

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg t "TEXT" '{model:"elevenlabs/text-to-speech-v4",
  input:{text:$t, voice:"Liam", language_code:"sv"}}' > "/tmp/cc-$NAME.req.json"
```

| Field | Notes |
|---|---|
| `text` | Up to 10,000 characters. Required unless `dialogue` is sent |
| `voice` | One of 20 built-in voices, by name or id: Adam, Alice, Bill, Brian, Callum, Charlie, Chris, Daniel, Eric, George, Harry, Jessica, Laura, Liam, Lily, Matilda, River, Roger, Sarah, Will. Previews at `https://static.aiquickdraw.com/elevenlabs/voice/<voice_id>.mp3`; the ids are in Kie's schema. No custom or cloned voices |
| `dialogue` | Several speakers in one file: an array of `{text, voice}`, spoken in order, 10,000 characters in all. `text` and `voice` are then ignored |
| `language_code` | ISO 639-1, `sv` included. Leave it out for automatic detection; set it when the text is short or mixes languages |
| `stability` | 0–1, default 0.5. Lower is more expressive and varied, higher steadier |
| `similarity_boost` | 0–1, default 0.75 |
| `audio_effects` | Filter, noise, space and distance effects, at no extra cost. Leave the whole object out when not needed; its shape is in Kie's schema |

Kie's schema marks nothing as required, so the schema check cannot warn about
a missing `text` or `voice`. Check both are set before submitting.

## Speech on fal

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg t "TEXT" '{text:$t, voice:"Liam", language_code:"sv"}' > "/tmp/cc-$NAME.req.json"
# submit to elevenlabs/tts/eleven-v4 (or …/eleven-v4-turbo)
```

- `text` up to 5,000 characters, the same audio tags.
- `voice` is a free string, default `Rachel`. Names work; whether fal also
  takes voice ids is not documented.
- Also `stability`, `similarity_boost`, `seed`, `apply_text_normalization`,
  `output_format` (default `mp3_44100_128`) and `timestamps`.

## Sound effects on fal

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg t "DESCRIPTION" '{text:$t, duration_seconds:3, prompt_influence:0.3, loop:false}' > "/tmp/cc-$NAME.req.json"
# submit to elevenlabs/sound-effects/v3
```

- `text` at most **450** characters.
- `duration_seconds` 0.5–30. Leave it out and the model picks the length —
  and the price is known only afterwards. Always send it.
- `prompt_influence` 0–1, default 0.3: higher follows the text more closely.
- `loop`, default `false`, for a sound that repeats seamlessly.

In the sidecar, put the voice, language and character count (speech) or the
duration (sound effect) in `params`. Kie's cost comes from `creditsConsumed`
as for any Kie job; on fal, compute it from the character count or duration.

## How to write the text

- **Write the script exactly as it should be spoken**, in the language it is
  spoken in: numbers, dates and abbreviations spelled out the way they are
  said ("tjugo procent", not "20 %").
- **Only the words the user gave.** Do not add a greeting, a sign-off or a
  call to action.
- **Tone goes in a leading tag** in square brackets — `[calm]`, `[warm]`,
  `[excitedly]`, `[whispers]`, `[laughs]`, `[sighs]` — not in prose. Tags
  count as characters.
- **A sound effect is described in English:** the action, the material, the
  space and the distance — "heavy wooden door creaks open and slams shut in a
  stone vault".
