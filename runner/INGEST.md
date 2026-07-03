# INGEST — turn a prompt collection + asset folder into a ready queue.json

Run this ONCE (with a human, in a session where the Higgsfield MCP is connected) before starting a
run, and again whenever you add new prompts. It resolves every `@[name](id)` mention in your prompts
to a real Higgsfield id and validates that Seedance will accept them. Output: a filled `queue.json`.

## Inputs you need
1. The prompt collection (pasted text, or a file). Each prompt in Higgsfield's `@[name](id)` format.
2. The asset folder for the "Image N" (or otherwise not-yet-in-Higgsfield) references — either local
   file paths or https URLs, with a mapping of which file is which label per prompt.

## Steps

### 1. Load the account's existing reference elements
Call `show_reference_elements(action="list", size=100)`, paginating with `next_cursor`, and build a
name→id map. These are your reusable characters/environments/props (e.g. `Helmet_Hector`,
`Achilles_Armor`, `act2-troy-city`, ...). Names are the reliable key; pasted ids can be stale.

### 2. Parse each prompt's mentions
Find every `@[label](id)` token. For each, resolve to a canonical Higgsfield id:
- **id is a real element id** (present in the step-1 map) → keep it.
- **id is stale/unknown but label matches an element name** (normalize: lowercase, strip spaces/`_`/`-`,
  and treat word-order variants like `Hector_Helmet` ≈ `Helmet_Hector` as equal) → replace the id with
  the matched element's id.
- **label is a folder image** (e.g. `Image 1`, `Image 2`, or any label you mapped to a file/URL) →
  resolve via step 3.
- **no match** → STOP and report the unresolved `label`/`id`; do not guess.

### 3. Bring folder images into Higgsfield
For each distinct folder asset:
- https URL → `media_import_url(url)` → returns a `media_id`.
- local file → `media_upload(...)` → PUT the bytes to the presigned url → `media_confirm(...)` →
  `media_id`.
Then decide how Seedance should consume it (pick per the validation in step 5):
- **as an inline reference** (recommended, uniform with elements): register it once with
  `show_reference_elements(action="create", name=<short label>, medias=[{id: media_id, url: <upload url>}])`
  → returns an **element id** → substitute into the mention so it becomes `@[label](element_id)`.
- **as a plain image_references media**: keep the `media_id` and instead of an inline mention, add it to
  the item as `"image_medias": [{ "role": "image_references", "ref": media_id }]` and remove that
  mention from the prompt text (leave the prose describing it).

Keep a small `assets/manifest.json` mapping local file/URL → media_id/element_id so re-ingests are idempotent
and never re-upload the same asset.

### 4. Write queue.json
For each prompt, write an item: `{ id, prompt (with all mentions now resolved), durations?, repeats? }`
(plus `image_medias` only if you chose the plain-media path in step 3). Give each a stable `id`
(e.g. `s03-hector-plea`). Leave `disabled:true` on any item still missing an asset.

### 5. Validate BEFORE the mass run (do this once)
Pick one fully-resolved item and confirm Seedance accepts the references two ways:
- `generate_video(params={ model:"seedance_2_0", prompt:<mentions→<<<id>>>>, duration:8,
  aspect_ratio:"16:9", mode:"fast", resolution:"720p", get_cost:true })` → confirms params/cost.
- Then a single real submit of that one item; poll it to `completed` and eyeball that the characters/
  scene actually appear. If the inline `<<<id>>>` path doesn't bind an asset, switch that asset to the
  `image_medias` path (step 3, option 2) and re-validate. Lock in whichever binding works, then remove
  the `disabled` flags and start the run.

### 6. Commit
`git add queue.json assets/manifest.json && git commit -m "ingest: resolve N prompts" && git push`

---

Rule of thumb: **elements → inline `<<<element_id>>>`; freshly uploaded loose images → either register
as elements (uniform) or pass as `image_medias` role `image_references`.** The runner (RUNNER.md Step 3)
handles both: it converts `@[name](id)` mentions to `<<<id>>>` and passes any `image_medias` through.
