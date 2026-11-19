# Recraft Crisp Upscale — 2× sharper (via Kie AI, fal as fallback)

Doubles a picture's width and height and sharpens the detail that is already
there — edges, faces, texture. No prompt, no settings. **0.0025 USD a picture
on Kie**, the cheapest upscaler in either catalogue: no quote needed (SKILL.md,
rule 2), say what it cost afterwards.

Send the body with the patterns in SKILL.md, *Running a job*.

| Field | Kie AI (first) | fal.ai (fallback) |
|---|---|---|
| Model id | `recraft/crisp-upscale` | `fal-ai/recraft/upscale/crisp` |
| Input | `image`: a **public URL**, JPEG, PNG or WebP, at most 10 MB — upload a local file first (SKILL.md, *Reference images*) | `image_url`: **PNG only**, URL or data URI |
| Output | the picture at 2×, a JPEG for a JPEG source | the picture at 2× |
| Cost | **0.0025 USD** (0.5 credits) | 0.004 USD |
| Docs | Kie catalogue (`models/providers.md`) | https://fal.ai/models/fal-ai/recraft/upscale/crisp |

**Confirmed on Kie, 19 Nov 2026**, two runs, 0.5 credits each:

| Source | Out | Time | What changed |
|---|---|---|---|
| Portrait photo, 1536×1171 | 3072×2342 | 13 s | Ears, lashes and skin texture visibly sharper; the face unchanged. A blurred wooden wall behind was smoothed a little, slightly painted |
| Food photo, 768×512 | 1536×1024 | 7 s | Edges of leaves, nuts and cake sharper; the background blur left alone |

Prices read 19 Nov 2026: Kie 0.0025 (measured), fal 0.004 (listed). fal is not
run here.

**It does not invent detail.** A blurred picture stays blurred, only larger.
A creative upscaler that redraws the picture also changes it (Recraft Creative
Upscale on fal, 0.25 USD, not covered here). For a bigger picture of something
you are still generating, ask the model for 2K or 4K instead.

## Body

```bash
NAME="NAME"   # the job name, see SKILL.md, Running a job
jq -n --arg u "https://…/photo.jpg" '{model:"recraft/crisp-upscale",input:{image:$u}}' > "/tmp/cc-$NAME.req.json"

# fal, a PNG only; submit to fal-ai/recraft/upscale/crisp
jq -n --arg u "https://…/photo.png" '{image_url:$u}' > "/tmp/cc-$NAME.req.json"
```

Kie's field is `image`, not `image_url`: Kie drops a field it does not know
and still bills the run, so let the schema check in SKILL.md catch it. For
fal, convert a JPEG to PNG first (`sips -s format png in.jpg --out
"/tmp/cc-$NAME.png"` on macOS).

In the sidecar, put the source file in `refs` and the new size in `params`.
