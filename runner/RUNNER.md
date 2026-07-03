# RUNNER — one auto-queue "tick"

You are a Claude session that was dispatched (by a Claude Code Remote trigger) to advance the
Higgsfield Seedance auto-queue for the repo `gangmonne/higgs_auto_generate`. Execute the steps
below **exactly**, then end your turn. This file is the whole program — there is no other code.

The design in one line: keep Higgsfield's generation queue full. Whenever a generation slot is
free, submit the next curated prompt; when it finishes, submit the next one — forever, until the
queue is drained. State lives in git so it survives reboots and your computer being off.

Prerequisites you can assume are present in your environment:
- The Higgsfield MCP tools `mcp__*__generate_video`, `mcp__*__show_generations`, `mcp__*__job_display`,
  `mcp__*__balance` (load them with ToolSearch if not already listed).
- A clean git checkout of this repo on branch `claude/higgsfield-seedance-auto-queue-dzd98i`.

If the Higgsfield MCP tools are NOT available (server disconnected / not authorized), do nothing
that changes state: write a one-line note to `state/last_tick.log`, commit it, and stop. Do not fail loudly.

---

## Step 0 — Sync

```
git fetch origin claude/higgsfield-seedance-auto-queue-dzd98i
git checkout claude/higgsfield-seedance-auto-queue-dzd98i
git reset --hard origin/claude/higgsfield-seedance-auto-queue-dzd98i
```

Read `config.json`, `queue.json`, `state/state.json`.

If `config.workspace_id` is non-null, call `select_workspace(workspace_id)` first so all work bills
against the right workspace.

## Step 1 — Build the unit list (first run only)

If `state.initialized == false`, expand `queue.json` into **units** and write them into
`state.units`. One unit = one clip to generate.

For every item in `queue.items` where `item.disabled` is not `true`:
- `durations = item.durations ?? config.defaults.durations`
- `repeats   = item.repeats   ?? config.defaults.repeats`
- for each `d` in `durations`, for `r` in `1..repeats`:
  - key = `"{item.id}__d{d}__r{r}"`
  - unit = `{ item_id, prompt: item.prompt, image_medias: item.image_medias ?? [],
             aspect_ratio: item.aspect_ratio ?? config.aspect_ratio,
             duration: d, rep: r, status: "pending", job_id: null, result_url: null,
             submitted_at: null, error: null }`

Set `state.initialized = true`, `state.run_id = "<any stable string, e.g. the git short sha + item count>"`.
(Do not use wall-clock randomness for the id; a content-derived id is fine.)

On later ticks, **also** reconcile: if `queue.json` gained new non-disabled items, add their units as
`pending` (never touch existing units). This lets you append prompts to a live run.

## Step 2 — Refresh in-flight jobs

Collect units with `status` in {`submitted`, `queued`, `in_progress`}. For each, get its current
status. Fetch recent history **once** with `show_generations(type="video", size=50)` and match by
`job_id`; fall back to `job_display(id=job_id)` for any not found. Map the Higgsfield status onto the
unit:
- terminal success (has a result url) → `status="completed"`, `result_url=<rawUrl>`.
- terminal failure → `status="failed"`, `error=<reason>`. (Failed units are NOT retried automatically;
  see config if you want to change that.)
- still running → leave as-is (counts as in-flight).

## Step 3 — Refill free slots

- `in_flight = count(units where status in {submitted, queued, in_progress})`
- `free = max(0, config.queue.max_in_flight - in_flight)`
- If `free == 0`, skip to Step 4 (queue is busy — nothing to do this poll).
- Otherwise take the first `free` units with `status == "pending"` (stable order: queue order, then
  duration, then rep) and submit each.

  First **normalize the prompt**: replace every Higgsfield mention `@[label](id)` with the inline
  reference form `<<<id>>>` (regex: `@\[[^\]]*\]\(([^)]+)\)` → `<<<$1>>>`). Keep all other text
  (Timeline / Audio / Constraints) exactly as-is — Seedance 2.0 reads the whole thing and generates
  native audio from the Audio/Dialogue block. Then submit:

```
generate_video(params = {
  model: config.model,
  prompt: normalize(unit.prompt),                 // @[name](id) -> <<<id>>>
  duration: unit.duration,
  aspect_ratio: unit.aspect_ratio,
  count: config.defaults.count_per_job,           // usually 1
  medias: (unit.image_medias ?? []).map(m => ({ role: m.role, value: m.ref })),  // omit if empty
  ...config.model_params                          // mode:"fast", resolution:"720p", generate_audio, ...
})
```

  (`unit.image_medias` is present only for assets ingested via the plain-media path; most references
  ride inline through the prompt and need no `medias` entry. Omit `medias` entirely when empty.)

For each submit:
- On success → set `unit.job_id = <returned job id>`, `unit.status = "submitted"`,
  `unit.submitted_at = <tick marker>`.
- On an error that means "queue is full / Generate disabled / concurrency limit" → **stop submitting
  more this tick**, leave the unit `pending`. This is the normal backpressure signal; it just means
  the real slot count is lower than `max_in_flight`. Do not treat it as a failure.
- On a hard error (bad asset id, invalid params, out of credits) → set `unit.status = "failed"`,
  `unit.error = <message>`, and continue to the next unit. If it is "out of credits", stop the tick
  and note it in the summary.

Preflight tip: you may call `generate_video` with `get_cost:true` once to sanity-check credit cost,
but do not do this every unit.

## Step 4 — Persist

Recompute `state.summary`. Set `state.updated_at` to the current time string. Write `state/state.json`.
Append one human line to `state/last_tick.log`, e.g.
`tick: in_flight=1 free=0 completed=7/24 failed=0 balance=1966cr`.

Commit and push (retry push up to 4x with 2/4/8/16s backoff on network errors):
```
git add -A
git commit -m "auto-queue tick: <completed>/<total> done, <in_flight> in flight"
git push -u origin claude/higgsfield-seedance-auto-queue-dzd98i
```

## Step 5 — Decide whether to keep polling inside this tick

Throughput matters: the recurring trigger only fires hourly, but a job can finish in ~5 min. So do
**not** end the turn immediately if there is still work. Instead:

- If there are `pending` units OR any `in_flight` units, AND you have been running for less than
  `config.queue.max_tick_minutes`, then `ScheduleWakeup(delaySeconds = config.queue.poll_interval_seconds)`
  with a prompt of `Continue the Higgsfield auto-queue: re-run runner/RUNNER.md from Step 0.` and END
  the turn. When it fires you will re-enter at Step 0. This gives ~5-min refill latency while staying
  cheap between polls.
- If you have hit `max_tick_minutes`, just END the turn. The next hourly trigger fire will resume.
- If there are no `pending` and no `in_flight` units, the run is **done** → go to Step 6.

## Step 6 — On completion

Read `config.on_complete.action`:
- `"stop"` → the run is finished. If you know the recurring trigger's id (see `state/trigger.json` if
  present), delete it with the Claude Code Remote `delete_trigger` tool so it stops firing and stops
  costing credits/tokens. Write a final `state/last_tick.log` line `DONE`. Commit & push. Post a short
  completion summary (counts + a few result URLs).
- `"idle"` → leave everything; future ticks are no-ops until new items are appended to `queue.json`.
- `"loop"` → reset progress for another full pass: set every unit back to
  `status="pending", job_id=null, result_url=null` (or set `state.initialized=false, state.units={}`),
  commit, and continue.

---

### Guardrails
- Never submit a unit that already has a `job_id` — that is the double-submit guard.
- Never renumber or delete existing unit keys; only add new ones or flip their status.
- If `git push` keeps failing after retries, still keep the local state file correct and report it;
  the next tick will `reset --hard` to origin, so a lost push means at worst a repeated (idempotent)
  status refresh, not a double generation (the job_id guard prevents that only if the push succeeded —
  so prefer to resolve push failures before submitting new jobs on the next tick).
- Keep replies short. This is a background job; only speak up on completion, out-of-credits, or errors.
