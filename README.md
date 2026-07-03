# Higgsfield Seedance Auto-Queue

Keep Higgsfield's **Enhanced Seedance 2.0 (Fast, 720p)** generation queue full, automatically —
without your computer being on.

You curate a list of prompts + reference assets once. A cloud-dispatched Claude session then submits
them to Higgsfield, waits for each generation to finish (they can take anywhere from ~5 to 20+
minutes), and the instant a slot frees up it submits the next one — until the whole list is done.
Progress is stored in git, so it's fully resumable and survives reboots, disconnects, and closing
your laptop.

---

## Why it's built this way

Higgsfield's unlimited/ultra queue is effectively **serial**: once you hit *Generate*, the button
stays disabled until that job finishes, and finish time is unpredictable. A local script that sits in
a `while` loop dies the moment you close your machine. So the loop can't live on your computer.

Instead the loop lives in **git + a Claude Code Remote scheduled trigger** ("dispatch"):

```
┌─────────────────────────────────────────────────────────────────┐
│  git repo (source of truth)                                       │
│    config.json   — model + queue settings                         │
│    queue.json    — YOUR curated prompts + assets                  │
│    state/state.json — progress (which clips are done / in flight) │
└─────────────────────────────────────────────────────────────────┘
             ▲  reads + writes each tick
             │
┌────────────┴───────────────┐        fires hourly (durable),
│  cloud Claude session       │◄────── survives your computer being off
│  runs runner/RUNNER.md      │        (Claude Code Remote trigger)
│   1. refresh in-flight jobs │
│   2. if a slot is free →    │──────► Higgsfield MCP: generate_video
│      submit next prompt     │        (Enhanced Seedance 2.0 Fast, 720p)
│   3. commit new state       │
│   4. self-poll every ~5 min │        (fine-grained refill between hourly fires)
└─────────────────────────────┘
```

- **Durability / "computer off":** the trigger runs in Anthropic's cloud environment on a recurring
  schedule. Nothing runs on your machine.
- **Throughput:** the trigger's minimum cadence is hourly, but a job can finish in 5 minutes. So each
  fired session doesn't just run once — it *self-schedules a re-poll every `poll_interval_seconds`
  (default 5 min)* for up to `max_tick_minutes` (default 50), then hands off to the next hourly fire.
  Net effect: a freed slot is refilled within ~5 minutes, not up to an hour.
- **Resumable:** all progress is in `state/state.json`, committed after every change. Kill the session,
  reboot, come back tomorrow — the next tick picks up exactly where it left off. The `job_id` recorded
  per clip is the double-submit guard.
- **Distributable ("범용적"):** it's just three JSON files + one playbook. Fork the repo, drop in your
  own prompts/assets, point a trigger at it. Works for any Higgsfield account/model by editing
  `config.json`.

---

## What gets generated

Model: `seedance_2_0` with `mode: "fast"`, `resolution: "720p"` — this is exactly the
**"Enhanced Seedance 2.0 · Fast · 720p"** option in the Higgsfield video UI. Supports durations 4–15s.

By default, **each prompt produces 2 clips: one 8-second and one 15-second** (`durations: [8, 15]`,
`repeats: 1`). That is the default reading of "한 프롬프트당 2번씩 (8초·15초)". You can change it — see
"Tuning how many clips per prompt" below.

---

## Setup

### 1. Put in your prompts + assets — edit `queue.json`

Delete the `EXAMPLE-001` object and add one object per prompt:

```json
{
  "items": [
    {
      "id": "shot-001",
      "prompt": "A neon-lit rain-soaked Tokyo alley, slow cinematic dolly push-in.",
      "assets": [ { "role": "start_image", "ref": "5f0e...uuid" } ],
      "durations": [8, 15],
      "repeats": 1
    },
    {
      "id": "shot-002",
      "prompt": "Golden-hour drone shot over misty pine mountains, gentle forward glide.",
      "assets": []
    }
  ]
}
```

Fields (full docs also inline in `queue.json._field_docs`):

| field | required | meaning |
|---|---|---|
| `id` | yes | Unique, **stable** id. It's the state key — never renumber once a run has started. |
| `prompt` | yes | The text prompt. |
| `assets` | yes (may be `[]`) | Reference media. Each `{ "role": ..., "ref": ... }`. `role` ∈ `start_image`, `end_image`, `image_references`, `video_references`, `audio_references`. `ref` is a Higgsfield **media_id** or a prior generation **job_id** — *not* an https URL. |
| `durations` | no | Per-item override of the global durations, e.g. `[8]`, `[15]`, `[8,15]`. |
| `repeats` | no | Per-item override of how many times each duration is generated. |
| `aspect_ratio` | no | Per-item override of the global aspect ratio. |
| `disabled` | no | `true` = runner skips this item. |

### 2. Preparing assets (turning an image/URL into a `ref`)

Seedance references must be Higgsfield media ids, not raw URLs. Two easy ways to get one:

- **Already-generated image in your Higgsfield history** → use its generation `job_id` directly as `ref`
  (this is what the example account already does — the nano-banana image jobs are reused as start frames).
- **An https URL or a local file** → import/upload it once and use the returned `media_id`:
  - URL: `media_import_url(url)` → returns a `media_id`.
  - Local file: `media_upload(...)` → PUT the bytes → `media_confirm(...)` → `media_id`.

  Ask Claude "import these asset URLs into Higgsfield and fill their media ids into queue.json" and it
  will do the round-trip for you.

### 3. Tune `config.json`

Most people only touch these:

- `defaults.durations` / `defaults.repeats` — clips per prompt (see below).
- `queue.max_in_flight` — leave at **1** for the standard serial unlimited queue. Raise only if your
  plan truly runs several generations at once; the runner auto-backs-off if the API refuses anyway.
- `queue.poll_interval_seconds` — how often to check for a freed slot (default 300 = 5 min).
- `on_complete.action` — `stop` (default), `idle`, or `loop` (regenerate forever).

**Tuning how many clips per prompt:**

| You want | Set in `config.defaults` (or per item) |
|---|---|
| one 8s + one 15s per prompt (default) | `"durations": [8, 15], "repeats": 1` |
| two clips, both 15s | `"durations": [15], "repeats": 2` |
| two clips, both 8s | `"durations": [8], "repeats": 2` |
| 8s×2 **and** 15s×2 (4 total) | `"durations": [8, 15], "repeats": 2` |

### 4. Commit your data

```
git add config.json queue.json && git commit -m "my prompts + settings" && git push
```

### 5. Activate the dispatch trigger

Ask Claude (in a session where the Higgsfield MCP and Claude Code Remote MCP are connected):

> "Activate the Higgsfield auto-queue trigger."

Claude will create a recurring Claude Code Remote trigger (hourly, fresh cloud session per fire) whose
prompt is: *"Run the Higgsfield auto-queue tick: follow `runner/RUNNER.md` in the higgs_auto_generate
repo."* It records the trigger id into `state/trigger.json` so it can stop itself on completion.

To stop early at any time: "Stop the auto-queue" (deletes the trigger). Your progress stays in git.

---

## Monitoring

- `state/state.json` → live progress: per-clip `status` (`pending` → `submitted`/`in_flight` →
  `completed`/`failed`), `job_id`, and `result_url` for finished clips.
- `state/last_tick.log` → one line per tick (in-flight count, done/total, credit balance).
- Ask Claude "show me the auto-queue status" any time.

## Files

| file | purpose |
|---|---|
| `config.json` | Model + queue behavior. Edit freely. |
| `queue.json` | **Your** curated prompts + assets. |
| `state/state.json` | Progress. Written by the runner; don't hand-edit during a run. |
| `state/last_tick.log` | Append-only tick log. |
| `state/trigger.json` | Stores the active trigger id (created on activation). |
| `runner/RUNNER.md` | The exact playbook a dispatched session executes each tick. This *is* the program. |

## Notes & limits

- Recurring Claude Code Remote triggers are durable but the **minimum cadence is hourly**; the in-tick
  self-poll (Step 5 of the runner) is what gives you ~5-minute refill latency between hourly fires.
- The runner never retries `failed` clips automatically. Flip them back to `pending` in `state.json`
  (or fix the prompt/asset and re-add with a new `id`) to retry.
- The whole loop depends on the Higgsfield MCP connector being available in the dispatched cloud
  session. If it isn't (server needs re-auth), the tick no-ops safely and logs it — re-authorize the
  connector and it resumes on the next fire.
