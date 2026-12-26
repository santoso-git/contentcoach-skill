# Crun, Kie AI and fal.ai — what differs

Three providers carrying the same model families, and almost no agreement
between them. Copying a value from one provider's recipe to the other's is the most
reliable way to break a call — often silently, with a billed result that
ignored part of the request.

## The compatibility table

| | Kie AI | fal.ai |
|---|---|---|
| Auth header | `Authorization: Bearer $KIE_API_KEY` | `Authorization: Key $FAL_KEY` — the word `Key` |
| Body | nested in `input` | flat |
| Method | always async: `jobs/createTask`, poll `jobs/recordInfo` | queue: submit to `queue.fal.run/<model>`, poll the returned `status_url` |
| Result | `data.resultJson` — **a JSON string**, parse twice | `images[0].url` or `video.url` |
| References | public HTTPS URLs only — upload first | URLs **or** base64 data URIs |
| Unknown fields | **ignored silently** | usually rejected |
| Seed | **accepted and ignored** | honoured where the model has one |
| Reports cost | `creditsConsumed`, 1 credit = 0.005 USD | `x-fal-billable-units` header — **unit differs per model** |
| Balance | `GET /api/v1/chat/credit` (needs `Content-Type`) | none for ordinary keys; empty shows as `403 TOP_UP` |
| Catalogue | https://kie.ai/market · free API, see below | https://fal.ai/explore/search · free API, see below |

**`x-fal-billable-units` is priced per model.** One unit is 0.08 USD on Nano
Banana 2, one second on Kling, 0.01 USD on Grok Imagine, and **one whole US
dollar on GPT Image 2.5**. Never carry a unit rate from one model to another.

**fal's queue strips the sub-path on polls.** Submit to
`queue.fal.run/fal-ai/kling-video/v3/pro/image-to-video`, but poll
`queue.fal.run/fal-ai/kling-video/requests/{id}/status`. Use the `status_url` and
`response_url` the submit returns rather than building them by hand.

**fal does not always report a cost.** `x-fal-billable-units` came back on
Grok Imagine and GPT Image 2.5, but a Kling queue job carried none. When it is
missing, record the quoted cost and say so.

**fal's `COMPLETED` does not mean it produced anything.** When a job fails for a
reason fal blames on the caller — usually a reference it could not download —
the body carries `detail` instead of `images` or `video`. Check `detail` before
reporting a missing URL.

**Kie's docs are readable as markdown** at `https://kie.ai/model/<model>.md`,
but kie.ai returns 403 to plain fetch tools. Use `curl -A 'Mozilla/5.0 …'`.
Those pages give field names but no prices; the reliable price is
`creditsConsumed` from a real run.

## Crun

crun.ai resells the same upstream models as Kie, cheaper on most of them (prices
in the recipes, from Crun's free `estimate-credits`, 6 Dec 2026). Its flow is
Kie's under other names:

| | Crun |
|---|---|
| Auth header | `x-api-key: $CRUN_API_KEY` |
| Submit | `POST https://api.crun.ai/api/v1/client/job/CreateTask`, body `{model, input}` as on Kie; answer `data.task_id` |
| Poll | `GET …/client/job/TaskInfo?task_id=` (not "GetTaskInfo"); `data.status` `pending` `running` `success` `failed` |
| Result | `data.result.media_urls[0]`; an error in `data.result.message` |
| Reports cost | `data.credits` — the reservation while running, **what was consumed** once finished; 1 credit = 0.005 USD |
| References | public HTTPS URLs only, in `img_urls` (images, frames) or `reference_images` (likeness) |
| Schema | one OpenAPI page per model at `https://docs.crun.ai/models/<page>.json`; **the page path is not the model id** — each recipe names it |
| Free reads | `GET …/client/account/balance`, `GET …/client/account/usage`, `POST …/client/job/estimate-credits` |
| Limits | at most 20 new jobs per 10 s, answered 429; 402 is an empty balance. Results are kept 14 days. Crun recommends polling every 15–30 s |

**`estimate-credits` takes the exact body you would submit** and returns
`{credits, estimated}` without creating a job. `estimated: true` (Seedance,
Grok Imagine) means Crun settles the real cost on tokens afterwards; a run has
landed up to a tenth above the estimate.

```bash
curl -sS -X POST https://api.crun.ai/api/v1/client/job/estimate-credits \
  -H "x-api-key: $CRUN_API_KEY" -H "Content-Type: application/json" \
  --data @"/tmp/cc-$NAME.req.json" | jq -c '.data | {credits, estimated, usd: (.credits * 0.005)}'
```

**Field names differ from Kie on every model** — `img_urls` where Kie has
`image_input` or `first_frame_url`, `audio` where Kie has `sound` or
`generate_audio`, lowercase `1k` on GPT Image, an integer `duration`. Video
models split into `-t2v`, `-i2v` and `-r2v` ids where Kie has one. Copy the
body from the recipe's *Crun* section, never from its Kie section.

**What Crun cannot do**, so the job goes to Kie or fal: a transparent
background (GPT Image), a seed (every model), an end frame without a start
frame, frames and likeness pictures in one job, more than 3 references or
2,000 prompt characters on H3 Image, `4:5` or `auto` on H3 Image, and Grok
Video 1.5 from text, to an end frame or with a sound switch (Crun takes it
from a picture only, at Kie's price).

**A failed submit is either a refusal or uncertain.** 402, 422 and 429 bill
nothing; move the job. A 5xx, no answer or `code: 200` without a `task_id`
may have been taken: read `…/client/account/usage` before resubmitting
anywhere (SKILL.md, *Running a job*).

## Checking a price or a field live

The recipes hold measured prices and field names; use those to quote. When
something looks off — a `model not found`, a field the provider rejects, a price
that seems stale, or a model the user names that has no recipe — both providers
have **free catalogue lookups**. They never generate anything and never bill.

**Kie** (`Authorization: Bearer $KIE_API_KEY`). The four lookups share **one
request per second** per account; over that, the reply is `code: 429` inside an
HTTP 200. Fetch the catalogue once and filter locally.

```bash
K="Authorization: Bearer $KIE_API_KEY"
curl -sS -H "$K" "https://api.kie.ai/api/v1/models?q=kling" -o /tmp/cc-cat.json   # also taskType=Text%20to%20Video, provider=
jq -r '.data.models[] | "\(.model)\t\(.pricingDesc | split("\n")[0])"' /tmp/cc-cat.json
M="bytedance/seedance-2-mini"   # the recipe's Kie model id, as sent in the body
curl -sS -H "$K" "https://api.kie.ai/api/v1/models/$M/price" | jq -r '.data.pricingDesc'
sleep 1
curl -sS -H "$K" "https://api.kie.ai/api/v1/models/$M/schema" | jq '.data.openapi'
```

SKILL.md's schema check (*Running a job*) reads these same schemas before every
paid submit. The pattern is `/api/v1/models/{model id}/price` (or `/schema`,
`/success-rate`) for every model: take the id exactly as the recipe sends it in
`"model"` — `nano-banana-2`, `grok-imagine-image-2-0/text-to-image`,
`bytedance/seedance-2-mini` — and put it in **unencoded**, slashes and all.
`pricingDesc` is prose that matches what Kie bills. The schema can be `null`
for a model Kie has not synced (Grok Imagine 2.0 was, on 7 Oct 2026); then read
the model's docs page as above.
`/success-rate` on the same path shows the last 24 hours, null meaning no
traffic.

**fal** (`Authorization: Key $FAL_KEY`). The id must be the full endpoint path —
`openai/gpt-image-2.5/sunburst/text-to-image`, not `…/sunburst`.

```bash
F="Authorization: Key $FAL_KEY"
curl -sS -H "$F" "https://api.fal.ai/v1/models/pricing?endpoint_id=fal-ai/nano-banana-2" | jq '.prices'
curl -sS -H "$F" "https://api.fal.ai/v1/models?endpoint_id=fal-ai/nano-banana-2&expand=openapi-3.0" \
  | jq '.models[0] | {status: .metadata.status, openapi}'
# search: https://api.fal.ai/v1/models?q=kling
```

Four traps in fal's catalogue:

- **It answers any well-formed id**, real or invented, with a stub priced per
  "compute second". Only an entry whose `metadata.status` is set is a real model.
- **Token-billed models are useless here.** GPT Image 2.5 comes back as
  `unit_price: 1` per "units" — one dollar per unit, no quote possible — and
  Seedance 2.5 and 2.6 are priced per 1,000 tokens. Use the recipe's measured prices.
- **A burst is throttled with an error reply.** Wait and retry; it does not mean
  there is no price.

- **The catalogue can disagree with the model page.** On 15 Oct 2026 it listed
  Kling 3.0 pro at 0.14 USD per second while the page said 0.112 with sound
  off. The page's own wording is the `pricingInfoOverride` string in its HTML,
  which also gives per-resolution prices the catalogue flattens (MiniMax H3);
  free to read, no key:

```bash
curl -sSL "https://fal.ai/models/minimax/h3/text-to-video" \
  | grep -oE 'pricingInfoOverride\\?":\\?"[^\\"]*' | head -1
```

A catalogue price is a list price. When a run reports a different figure,
`creditsConsumed` or `x-fal-billable-units` wins, and the recipe should be fixed
from it.

## A still means three things to a video model

| Route | First frame | Last frame alone | Likeness reference |
|---|---|---|---|
| Kling 3.0 · Kie | `image_urls[0]` | no | no |
| Kling 3.0 · fal | `start_image_url` | no | no |
| MiniMax H3 · fal | `image_url`, optional | **yes** | no |
| MiniMax H3 · Kie | `first_frame_url`, optional | **yes** | `reference-to-video` endpoint |
| Seedance 2.0 Mini · Kie | `first_frame_url`, optional | **yes** | `reference_image_urls[]` |
| Seedance 2.5 · fal | `image_url`, required | no | no |
| Seedance 2.5 · Kie | `first_frame_url`, optional | **yes** | `reference_image_urls[]` |
| Seedance 2.6 / Flash · Crun | `img_urls[0]` on i2v | no — `[first, last]` | `reference_images[]` on r2v, `task_type: "reference"` |
| Seedance 2.6 / Flash · fal | `image_url` on image-to-video, required | no — `end_image_url` needs `image_url` | `reference-to-video`, `image_urls[]` |
| Muse Video 2 · Crun | `img_urls[0]` on i2v | no — `[first, last]` | `reference_images[]` on r2v, `task_type: "reference"` |
| Muse Video 2 · Kie | no field — a reference plus "use @Image1 as the first frame" | no | `reference_images[]` |
| Muse Video 2 · fal | `image_url` on image-to-video | no end frame | `reference_image_urls[]` |
| Grok Video 1.5 · Kie | `first_frame_url`, optional | not documented, unrun | `image_urls[]`, up to 7 (did not keep a person) |
| Grok Video 1.5 · fal | `image_url` on `image-to-video`, required | no — `end_image_url` needs `image_url` | `reference-to-video` |

**A first frame is not a reference.** It is rendered as literal frame one. Pass a
subject photo as a frame and the clip opens on that exact photograph. When the
user wants "this person, new scene", use a likeness route.

**An end frame needs the image-to-video endpoint.** `text-to-video` has no
end-frame field and drops it silently while billing in full.

## The same name is not always the same model

A provider can carry an older version under the family name — Kie's `hailuo/…`
are Hailuo 02 and 2.3, not MiniMax H3. And a model can look absent because of a
spelling difference. Check the version on the provider's own model page before
routing.

## Adding a model

1. Copy the id fresh from the provider's model page. Ids churn.
2. Write `models/<name>.md` in the shape of an existing recipe: table, endpoint,
   fields, a full `curl`, cost, notes.
3. Add a row to the model table in `SKILL.md`.
4. Run it once and correct the recipe from what actually came back.

**Never probe candidate model ids in a loop.** Every accepted submit is billed.
