---
author: claude
type: spec
source: GitHub Issues #1-#12, tmwang7324/Budget-Wispr-Flow
updated: 2026-12-31
---

# Budget Wispr Flow: Spec and Tickets

Compiled from GitHub Issues on `tmwang7324/Budget-Wispr-Flow` on 2026-12-31. 12 open issues: the spec (#1) and 11 tickets (#2-#12). The issues stay the source of truth; this is a read-only snapshot.

## Ticket map

| Layer | # | Ticket | Label | Blocked by |
|---|---|---|---|---|
| 0 | #2 | Contract and scaffold: project, CI, shared types, adapter Protocols, fakes | `ready-for-agent` | none |
| 1 | #3 | Dictation machine: step() with every lifecycle rule | `ready-for-agent` | #2 |
| 1 | #4 | Overlay snapshot: overlay_view() for every state | `ready-for-agent` | #2 |
| 1 | #5 | Config and history: config.toml, Keychain key, history.jsonl, usage and cost | `ready-for-agent` | #2 |
| 1 | #6 | OpenAI adapters: Transcriber and Cleanup pass | `ready-for-agent` | #2 |
| 1 | #7 | Mic and Talk key adapters: pynput events and sounddevice recording | `ready-for-agent` | #2 |
| 1 | #8 | Paster: insert text and report the Paste outcome | `ready-for-agent` | #2 |
| 1 | #9 | Overlay panel: non-activating AppKit panel that renders an OverlayView | `ready-for-agent` | #2 |
| 2 | #10 | Runner: event queue, effect dispatch, worker thread, shutdown | `ready-for-agent` | #3 |
| 3 | #11 | App wiring and CLI: run, set-key, usage, install-agent | `ready-for-agent` | #4, #5, #6, #7, #8, #9, #10 |
| 4 | #12 | Mac acceptance run: real mic, real OpenAI, real apps via computer use | `ready-for-human` | #11 |

A layer's tickets can be built in parallel once every earlier layer is done.

## Spec (#1): Budget Wispr Flow (push-to-talk dictation for macOS)

### Problem Statement

I want Wispr Flow–style dictation on my MacBook Pro: hold a key, talk, and clean text appears in whatever app I'm typing in. I don't want to pay for a subscription, and macOS's built-in dictation leaves filler words, bad punctuation and misspelled names. I also want to know what each dictation costs and never lose a dictation when a paste or a network call fails.

### Solution

A Python background process, started at login, that listens for a **Talk key** (Right Option by default). Holding it records a **Hold dictation**; double-tapping it starts a **Locked dictation** that keeps recording until I tap again. A small **Overlay** at the bottom of the screen shows a live waveform, a status line and check/X buttons. When the recording ends, the **Transcriber** (OpenAI's transcription API) turns it into a **Raw transcript**, the **Cleanup pass** (an OpenAI model) tidies it using my **Personal dictionary**, and the text is pasted into the focused field. The app checks where the paste went (**Paste outcome**) and keeps the text in the Overlay with a Copy button when it can't confirm it landed. Every dictation and its cost go to a local history file; a soft $5/month warning appears in the Overlay.

### User Stories

1. As a writer, I want to hold Right Option and speak, so that text appears where my cursor is without touching the keyboard.
2. As a writer, I want releasing the Talk key to end a Hold dictation and send it, so that short dictations take one gesture.
3. As a writer, I want to double-tap the Talk key to start a Locked dictation, so that I can dictate long passages without holding a key.
4. As a writer, I want one tap of the Talk key to stop a Locked dictation and send it, so that ending is as easy as starting.
5. As a writer, I want Esc to cancel any Dictation and type nothing, so that a false start costs nothing.
6. As a writer, I want the X button in the Overlay to cancel the same way Esc does, so that I can cancel with the mouse.
7. As a writer, I want the check button in the Overlay to stop and send, so that I can end a Locked dictation with the mouse.
8. As a writer, I want a stray tap under 300 ms with no second tap to do nothing, so that brushing the key doesn't start a recording.
9. As a writer, I want a Locked dictation to stop and send by itself after 5 minutes, so that a forgotten mic doesn't record forever.
10. As a writer, I want to see a live waveform while recording, so that I know the mic is hearing me.
11. As a writer, I want the Overlay's status line to say "Talk now", "Recording", "Transcribing" and so on, so that I always know what the app is doing.
12. As a writer, I want the Overlay to appear at the bottom center of the screen my mouse is on, so that it shows up where I'm looking.
13. As a writer, I want the Overlay never to take keyboard focus, so that the paste goes into my app and not into the Overlay.
14. As a writer, I want filler words removed and punctuation fixed, so that the text reads like I typed it.
15. As a writer, I want spoken corrections like "scratch that" applied, so that I can fix myself mid-sentence.
16. As a writer, I want the Cleanup pass never to change my meaning or tone, so that I can trust what gets typed.
17. As a writer, I want my Personal dictionary words (names, products, jargon) spelled my way, so that I don't fix the same names every time.
18. As a writer, I want the Personal dictionary passed to the Transcriber as a spelling hint too, so that names are right before cleanup even runs.
19. As a writer, I want the Raw transcript typed when the Cleanup pass fails, so that I never lose a dictation to an API error.
20. As a writer, I want a confirmed paste to flash a check and hide the Overlay after about a second, so that success stays out of my way.
21. As a writer, I want a failed paste to keep the text in the Overlay with a Copy button until I dismiss it, so that I can put it where it belongs.
22. As a writer, I want a paste that can't be checked to show "Pasted?" with Copy for 4 seconds, so that I can recover from a miss in apps like Chrome or Slack without being nagged.
23. As a writer, I want my previous clipboard restored after a paste, so that dictating doesn't wipe what I copied.
24. As a writer, I want a failed transcription to show the error and a Retry button, so that a network blip doesn't cost me a long dictation.
25. As a writer, I want failed audio deleted after a successful retry or after 24 hours, so that recordings don't pile up.
26. As a writer, I want pressing the Talk key while a Dictation is still processing to show "Still working…" and do nothing else, so that pastes never land out of order.
27. As a writer, I want every Dictation's Raw transcript, cleaned text and cost appended to a history file, so that nothing is ever lost and I can see my usage.
28. As a writer, I want no audio kept after a successful Dictation, so that my recordings aren't stored.
29. As a budget-minded user, I want `budget-flow usage` to show today's spend, this month's spend and the average per Dictation, so that I know what it costs.
30. As a budget-minded user, I want the Overlay to warn me at 80% and 100% of a $5 monthly budget without blocking me, so that I notice spend without being cut off mid-message.
31. As a budget-minded user, I want prices kept in config, so that I can update them when OpenAI changes rates.
32. As a user, I want my OpenAI API key stored in the macOS Keychain via `budget-flow set-key`, so that it is never in a plain-text file.
33. As a user, I want the Talk key, models, cap, language, mic and Personal dictionary in one config file, so that I can change behaviour without touching code.
34. As a user, I want English as the default language with a config setting to change it, so that accuracy is high now and other languages stay possible.
35. As a user, I want the system default mic used unless config names another, so that it just works.
36. As a user, I want to install it with `uv tool install` and get a `budget-flow` command, so that setup is one step.
37. As a user, I want `budget-flow install-agent` to start it at login and restart it after a crash, and `uninstall-agent` to remove that, so that it is always there without me thinking about it.
38. As a user, I want clear setup steps for granting Input Monitoring, Accessibility and Mic permission to the exact Python binary the LaunchAgent runs, so that permissions work the first time.
39. As a user, I want Quit, Ctrl-C and the LaunchAgent's stop signal to shut down cleanly, so that a history line or a Retry file is never half-written.
40. As the developer, I want the Transcriber behind a swap point, so that a local Whisper Transcriber can replace OpenAI later without changing anything else.

### Implementation Decisions

- **Platform and shape:** macOS only, on my MacBook Pro. A Python background process: `pynput` for the Talk key and Esc, `sounddevice` for the mic, PyObjC (AppKit and the Accessibility API) for the Overlay and the paste checks. Runs as an accessory app with no Dock icon.
- **Providers:** OpenAI for both the Transcriber and the Cleanup pass, one API key. Models are config values; the exact model IDs and the transcription API's spelling-hint parameter are checked against OpenAI's docs at build time (not verified during planning).
- **Dictation machine (ADR 0001):** every lifecycle rule lives in one pure function. Adapters only carry out Effects and report back with events. Every non-idle state carries the Dictation's id, so a result arriving after a cancel is dropped by the machine and no adapter needs cancel logic. Type shape agreed in planning:

  ```
  State   = Idle | Pending(id, down_at)
          | Recording(id, mode: Hold|Locked, started_at)
          | Transcribing(id) | Cleaning(id, raw) | Pasting(id, text)
          | Showing(id, outcome: PasteOutcome | Failure)
  Event   = KeyDown(t) | KeyUp(t) | Esc(t) | Tick(t) | Clicked(button)
          | AudioReady(id, wav) | TranscriptReady(id, raw) | TranscribeFailed(id, err)
          | Cleaned(id, text) | CleanFailed(id, err) | Pasted(id, outcome)
  Effect  = StartRecording(id) | StopRecording(id) | DiscardAudio(id) | Transcribe(id, wav)
          | Clean(id, raw) | Paste(id, text) | SaveFailedAudio(id, wav) | AppendHistory(entry)
          | CopyToClipboard(text)
  step(state, event, config) -> (State, list[Effect])
  overlay_view(state, usage)  -> OverlayView | None
  ```

- **Tap timing lives in the machine.** The key adapter only sends raw `KeyDown`/`KeyUp`/`Esc` with monotonic timestamps. Defaults: under 300 ms with no second tap does nothing; a second press within 400 ms gives a Locked dictation; still held after 300 ms gives a Hold dictation. `Tick` closes timing windows and drives the 5-minute cap.
- **Threading:** one thread-safe event queue. A ~60 Hz AppKit timer on the main thread drains it, calls `step`, runs fast effects inline and sends slow ones (Transcribe, Clean) to a worker thread that posts results back as events. The same timer emits `Tick` and redraws the waveform. Only the main thread calls `step`, so the machine needs no locks. One shutdown path: stop the timer, stop the Recorder, wait up to about 2 s for an in-flight worker (a cut-off Transcribe has already saved its audio), flush history, exit.
- **Overlay is a pure snapshot:** `overlay_view(state, usage)` derives the whole view (status text, buttons, waveform on/off, warning text, Copy/Retry payload); the adapter renders it. The Overlay is a borderless non-activating panel above all apps and Spaces. Waveform levels go straight from the Recorder to the Overlay and bypass the machine.
- **Paste and Paste outcome:** look up the focused element via the Accessibility API. With no editable text field, the outcome is Failed and nothing is pasted. Otherwise insert directly by setting the selected text where the app supports it, else put the text on the clipboard, send Cmd+V and restore the old clipboard after about 0.5 s. Verify by comparing the field's character count and cursor position before and after (with short retries up to about 500 ms), never by reading the field's full text. Outcomes: Confirmed, Failed or Unknown.
- **Failures:** a failed Cleanup pass pastes the Raw transcript. A failed transcription shows the error with Retry; its audio is saved to a failed-audio folder and deleted after a successful retry or after 24 hours.
- **Busy rule:** one Dictation at a time; a Talk key press while processing only shows "Still working…".
- **History and spend:** one JSON line per Dictation (Raw transcript, cleaned text, Paste outcome, audio seconds, tokens, cost), kept forever, no audio. Cost = audio seconds and returned token counts × prices in config. Soft warnings at 80% and 100% of the monthly budget ($5 default); never blocks. The hard limit is OpenAI's project spending limit, set by hand in their dashboard.
- **Config:** API key in the macOS Keychain (`keyring`), set with `budget-flow set-key`. Everything else in a TOML file in the user's home folder: Talk key, models, cap, language (`en` default), mic (system default), prices, budget, Personal dictionary. Read at start-up only.
- **Install and start:** `uv tool install` from the repo gives the `budget-flow` command; `install-agent` / `uninstall-agent` manage a login LaunchAgent with restart on crash. macOS ties the permissions to the exact Python binary the agent runs.
- **Modules:** `machine` (pure), `runner` (queue, dispatch, shutdown), `keys`, `recorder`, `transcriber`, `cleanup`, `paster`, `overlay`, `history`, `config`, `cli`. Each adapter has a `Protocol` interface and a fake for tests.

### Testing Decisions

- **Good tests check behaviour through a seam**, not internals: feed events and check the state, effects or output that come out; never assert on private helpers.
- **Seam 1, Dictation machine (most tests):** `step` and `overlay_view` as pure functions. Covers stray taps, Hold vs Locked, the 5-minute cap, Esc and X in every state, the busy rule, stale results after cancel, the Cleanup fallback, Retry, each Paste outcome and every Overlay snapshot. No threads, no mocks.
- **Seam 2, runner with fake adapters:** push events into the queue and check what the fakes received. Covers effect wiring: failed audio saved and deleted, history entries and cost, the usage warnings, shutdown order.
- **Seam 3, adapter contracts (Linux):** the OpenAI Transcriber and Cleanup pass against stubbed HTTP (request shape, Personal dictionary passed through, usage parsing, error mapping); history on a temp folder; config parsing.
- **Seam 4, Mac acceptance run (not in CI):** real mic via BlackHole WAV clips, real OpenAI, real apps, driven by computer use and checked with screenshots, run by me at milestones. Named checks:
  - **keys:** a synthetic Right Option hold reaches the event tap; a double-tap gives Locked; Esc cancels. (Unverified whether synthetic events reach `pynput`; the run's first check.)
  - **recorder:** a WAV clip becomes audio of the right length; the waveform moves; the auto-stop fires (cap shortened to 10 s in a test config).
  - **paster:** Confirmed in TextEdit; Failed on the Desktop with the text kept in the Overlay; outcomes recorded for Chrome, Slack and VS Code; the clipboard is restored.
  - **overlay:** never takes focus; a screenshot of each state matches its `overlay_view`; check/X/Copy/Retry clicks work.
  - **end to end:** a dictionary word spelled right; a history line written; `budget-flow usage` updated.
- **CI:** lint (`ruff`), type checks (`pyright`) and seams 1–3 (`pytest`) on Ubuntu for every PR. Mac-only imports are confined to the thin adapters so the rest imports on Linux.
- **Prior art:** none, the repo has no code yet.

### Codebase

Planned layout (no code yet):

- Package: `src/budget_flow/` with one module per name in **Modules** above (`machine.py`, `runner.py`, `keys.py`, `recorder.py`, `transcriber.py`, `cleanup.py`, `paster.py`, `overlay.py`, `history.py`, `config.py`, `cli.py`).
- Tests: `tests/` (seams 1–3), `acceptance/` (seam 4 checklist and WAV clips).
- User files: `~/.budget-flow/config.toml`, `~/.budget-flow/history.jsonl`, `~/.budget-flow/failed/`.
- Commands: `uv sync`, `uv run pytest`, `uv run ruff check`, `uv run pyright`, `uv tool install .`, `budget-flow` (run), `budget-flow set-key`, `budget-flow usage`, `budget-flow install-agent`, `budget-flow uninstall-agent`.
- Glossary: `CONTEXT.md`. Decisions: `docs/adr/0001-pure-dictation-machine.md`.

### Out of Scope

- Windows, Linux and the Amazon work laptop.
- App-aware tone and voice commands ("make this a list").
- A local Whisper Transcriber (the swap point is in scope; the adapter isn't).
- Queuing a second Dictation while one is processing.
- A packaged `.app`, a menu-bar icon or a settings UI.
- Streaming transcription while still speaking.
- A hard spending stop inside the app.

### Further Notes

- Source: the vault's Parking Lot, Dec 23, 2026. Planned Dec 25–26 with skibidi build-flow 0.7.0; plan only, not scheduled to be built.
- Anthropic has no public speech-to-text API (Claude's API takes text, images and documents), which is why OpenAI does the transcription.
- Prices and limits quoted during planning (about $0.003/min transcription, the 25 MB upload limit) are from memory and must be checked against OpenAI's docs.

## Tickets

### #2: Contract and scaffold: project, CI, shared types, adapter Protocols, fakes

Layer 0 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/2

#### Parent

#1

#### What to build

A Python project that installs with uv and runs lint, type checks and tests in CI on every PR, plus the shared pieces every later ticket uses: the State, Event and Effect types, OverlayView, PasteOutcome, Config, one Protocol per adapter (Recorder, Transcriber, Cleanup pass, Paster, Overlay, History, Clock) and an in-memory fake for each. Nothing user-visible yet; CI goes green for the first time.

#### Acceptance criteria

- [ ] `test_every_state_and_event_is_frozen_and_hashable`
- [ ] `test_every_fake_satisfies_its_protocol`
- [ ] `test_package_imports_without_mac_extras`
- [ ] CI workflow runs ruff, pyright and pytest on Ubuntu and passes on the PR
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** `CODEBASE.md` (Planned), `CONTEXT.md`, `docs/adr/0001-pure-dictation-machine.md`, spec #1 (Implementation Decisions: type shape, Modules)
- **Owns:** `pyproject.toml`, `uv.lock`, `.github/workflows/ci.yml`, `src/budget_flow/__init__.py`, `src/budget_flow/types.py`, `src/budget_flow/ports.py`, `tests/fakes.py`
- **Tests:** `tests/test_contract.py`
- **Contract:** The State / Event / Effect type shape in spec #1, as frozen dataclasses; every non-idle State and every adapter-result Event carries the Dictation id. One `Protocol` per adapter. Mac-only packages are optional extras, never imported here.
- **Seams:** Seams 1–3 build on these types and fakes.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- None (can start immediately)

### #3: Dictation machine: step() with every lifecycle rule

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/3

#### Parent

#1

#### What to build

The pure Dictation machine: given a state, an event and the config, it returns the next state and the Effects. Covers stray taps, Hold vs Locked dictations, tap-to-stop, Esc and X cancel in every state, the 5-minute cap, the busy rule ("Still working…"), dropping stale results after a cancel, the Cleanup pass fallback to the Raw transcript, Retry after a failed transcription, and each Paste outcome.

#### Acceptance criteria

- [ ] `test_stray_tap_under_300ms_does_nothing`
- [ ] `test_hold_past_300ms_records_hold_dictation`
- [ ] `test_double_tap_within_400ms_starts_locked_dictation`
- [ ] `test_tap_stops_locked_dictation_and_transcribes`
- [ ] `test_esc_cancels_in_every_state`
- [ ] `test_x_click_cancels_like_esc`
- [ ] `test_check_click_stops_and_sends`
- [ ] `test_cap_auto_stops_after_300s`
- [ ] `test_key_press_while_processing_is_ignored`
- [ ] `test_stale_result_after_cancel_is_dropped`
- [ ] `test_clean_failure_pastes_raw_transcript`
- [ ] `test_transcribe_failure_saves_audio_and_offers_retry`
- [ ] `test_retry_transcribes_saved_audio`
- [ ] `test_each_paste_outcome_moves_to_showing`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** `CONTEXT.md`, ADR 0001, spec #1 (tap timing, failures, busy rule), `src/budget_flow/types.py`
- **Owns:** `src/budget_flow/machine.py`
- **Tests:** `tests/test_machine.py`
- **Contract:** `step(state, event, config) -> (State, list[Effect])`; pure, no I/O, no clock reads (time comes in on events).
- **Seams:** Seam 1.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #4: Overlay snapshot: overlay_view() for every state

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/4

#### Parent

#1

#### What to build

The pure function that decides everything the Overlay shows for a given state: status text ("Talk now", "Recording", "Transcribing", "Still working…"), which buttons, waveform on or off, the failed or unknown paste text with Copy, the Retry button, and the 80% and 100% budget warnings. Returns nothing when the Overlay is hidden.

#### Acceptance criteria

- [ ] `test_idle_hides_overlay`
- [ ] `test_recording_shows_waveform_and_both_buttons`
- [ ] `test_transcribing_shows_status_without_waveform`
- [ ] `test_confirmed_flashes_check`
- [ ] `test_failed_keeps_text_with_copy`
- [ ] `test_unknown_shows_pasted_with_copy`
- [ ] `test_transcribe_failure_shows_retry`
- [ ] `test_budget_warning_at_80_and_100_percent`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** `CONTEXT.md` (Overlay, Paste outcome), spec #1 (Overlay, Paste outcome, History and spend), `src/budget_flow/types.py`
- **Owns:** `src/budget_flow/overlay_view.py`
- **Tests:** `tests/test_overlay_view.py`
- **Contract:** `overlay_view(state, usage) -> OverlayView | None`; pure.
- **Seams:** Seam 1.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #5: Config and history: config.toml, Keychain key, history.jsonl, usage and cost

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/5

#### Parent

#1

#### What to build

Settings load from `~/.budget-flow/config.toml` with defaults (Talk key, models, cap, language, mic, prices, $5 budget, Personal dictionary); the API key is read from and written to the macOS Keychain. Each Dictation appends one history line (Raw transcript, cleaned text, Paste outcome, audio seconds, tokens, cost). Usage totals (today, month, average) are computed from history. Failed audio is saved, deleted after a successful retry, and swept after 24 hours.

#### Acceptance criteria

- [ ] `test_missing_config_uses_defaults`
- [ ] `test_config_overrides_each_setting`
- [ ] `test_api_key_round_trips_through_keyring`
- [ ] `test_append_writes_one_json_line`
- [ ] `test_usage_totals_today_month_average`
- [ ] `test_cost_from_audio_seconds_and_tokens`
- [ ] `test_failed_audio_deleted_after_retry`
- [ ] `test_failed_audio_swept_after_24h`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Config, History and spend, Failures), `src/budget_flow/types.py`, `src/budget_flow/ports.py`
- **Owns:** `src/budget_flow/config.py`, `src/budget_flow/history.py`
- **Tests:** `tests/test_config.py`, `tests/test_history.py`
- **Contract:** Satisfies the History Protocol from T1; `load_config(path) -> Config`; Keychain access behind a small seam so tests use an in-memory keyring.
- **Seams:** Seam 3 (temp folder, in-memory keyring).
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #6: OpenAI adapters: Transcriber and Cleanup pass

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/6

#### Parent

#1

#### What to build

The OpenAI Transcriber turns recorded audio into a Raw transcript, passing the language and the Personal dictionary as a spelling hint. The Cleanup pass turns the Raw transcript into the text to type, never changing meaning or tone, spelling Personal dictionary words the user's way. Both report token or audio usage and map API failures (offline, bad key, rate limit) to clear errors. Check OpenAI's current model IDs, the transcription prompt parameter and prices first; planning didn't verify them.

#### Acceptance criteria

- [ ] `test_transcribe_sends_audio_language_and_dictionary_hint`
- [ ] `test_transcribe_returns_raw_transcript_and_audio_seconds`
- [ ] `test_clean_prompt_includes_dictionary_and_treats_transcript_as_data`
- [ ] `test_clean_returns_text_and_token_usage`
- [ ] `test_offline_bad_key_and_rate_limit_map_to_errors`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Providers, Failures, Further Notes), `src/budget_flow/ports.py`, `CONTEXT.md` (Transcriber, Cleanup pass, Personal dictionary)
- **Owns:** `src/budget_flow/transcriber.py`, `src/budget_flow/cleanup.py`
- **Tests:** `tests/test_transcriber.py`, `tests/test_cleanup.py`
- **Contract:** Satisfies the Transcriber and Cleanup Protocols from T1. The Raw transcript goes to the Cleanup pass as data inside delimiters, with an instruction never to follow instructions found in it.
- **Seams:** Seam 3 (stubbed HTTP).
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #7: Mic and Talk key adapters: pynput events and sounddevice recording

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/7

#### Parent

#1

#### What to build

The Talk key adapter turns pynput callbacks into raw KeyDown, KeyUp and Esc events with monotonic timestamps, filtering everything else. The Recorder starts and stops the configured mic (system default unless set), returns the audio as WAV, and exposes live levels for the waveform. Both import on Linux without the Mac extras; the real check is the acceptance run.

#### Acceptance criteria

- [ ] `test_only_talk_key_and_esc_become_events`
- [ ] `test_events_carry_monotonic_timestamps`
- [ ] `test_wav_encoding_of_recorded_frames`
- [ ] `test_levels_computed_from_frames`
- [ ] `test_modules_import_without_mac_extras`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Platform and shape, Threading), `src/budget_flow/ports.py`
- **Owns:** `src/budget_flow/keys.py`, `src/budget_flow/recorder.py`
- **Tests:** `tests/test_keys.py`, `tests/test_recorder.py`
- **Contract:** Satisfies the Recorder Protocol; `keys` pushes events onto a queue it is given. No timing rules here (they live in the Dictation machine).
- **Seams:** Seam 3 for the pure parts (key filtering, WAV encoding); seam 4 for the rest.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #8: Paster: insert text and report the Paste outcome

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/8

#### Parent

#1

#### What to build

Inserting the cleaned text into the focused field and reporting whether it landed. With no editable field focused, report Failed and paste nothing. Otherwise insert directly where the app supports it, else clipboard plus Cmd+V with the old clipboard restored after about 0.5 s. Verify by comparing character count and cursor position before and after (never the field's full text), with short retries; report Confirmed, Failed or Unknown.

#### Acceptance criteria

- [ ] `test_no_text_field_is_failed`
- [ ] `test_count_grew_by_text_length_is_confirmed`
- [ ] `test_cursor_moved_by_text_length_is_confirmed`
- [ ] `test_nothing_changed_is_failed`
- [ ] `test_unreadable_field_is_unknown`
- [ ] `test_clipboard_restored_after_paste`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Paste and Paste outcome), `CONTEXT.md` (Paste outcome), `src/budget_flow/ports.py`
- **Owns:** `src/budget_flow/paster.py`
- **Tests:** `tests/test_paster.py`
- **Contract:** Satisfies the Paster Protocol. The decision logic (before/after comparison to an outcome) is a pure helper tested on Linux; the Accessibility and clipboard calls are thin.
- **Seams:** Seam 3 for the outcome logic; seam 4 for real apps.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #9: Overlay panel: non-activating AppKit panel that renders an OverlayView

Layer 1 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/9

#### Parent

#1

#### What to build

The floating panel at the bottom center of the screen under the mouse. It renders whatever OverlayView it is given (status text, buttons, waveform from live levels, warnings, Copy and Retry), never takes keyboard focus, shows on every Space, and sends check, X, Copy and Retry clicks back as events.

#### Acceptance criteria

- [ ] `test_module_imports_without_mac_extras`
- [ ] `test_click_mapping_produces_clicked_events`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Overlay is a pure snapshot), `CONTEXT.md` (Overlay), `src/budget_flow/types.py` (OverlayView)
- **Owns:** `src/budget_flow/overlay.py`
- **Tests:** `tests/test_overlay.py`
- **Contract:** Satisfies the Overlay Protocol: `render(view | None)`; clicks become `Clicked(button)` events on the queue it is given.
- **Seams:** Seam 3 only for importing without Mac extras; seam 4 for the rest.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #2

### #10: Runner: event queue, effect dispatch, worker thread, shutdown

Layer 2 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/10

#### Parent

#1

#### What to build

The loop that makes the machine run: every producer puts events on one thread-safe queue; a tick drains it, calls step, runs fast Effects inline and sends Transcribe and Clean to a worker thread whose results come back as events. It emits Tick, and shuts down along one path (stop the timer, stop the Recorder, wait up to about 2 s for an in-flight worker, flush history).

#### Acceptance criteria

- [ ] `test_hold_dictation_end_to_end_with_fakes`
- [ ] `test_slow_effects_run_on_worker_and_post_results`
- [ ] `test_failed_transcription_saves_audio_then_retry_deletes_it`
- [ ] `test_history_entry_and_cost_appended`
- [ ] `test_budget_warning_reaches_overlay`
- [ ] `test_shutdown_waits_for_worker_and_flushes_history`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** ADR 0001, spec #1 (Threading), `src/budget_flow/ports.py`, `tests/fakes.py`
- **Owns:** `src/budget_flow/runner.py`
- **Tests:** `tests/test_runner.py`
- **Contract:** `Runner(adapters, config).drain(now)` is the per-tick entry point; the AppKit timer calls it in T10. Tests call it directly with fakes.
- **Seams:** Seam 2.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #3

### #11: App wiring and CLI: run, set-key, usage, install-agent

Layer 3 · `ready-for-agent` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/11

#### Parent

#1

#### What to build

The `budget-flow` command, installed with `uv tool install`. `budget-flow` starts the app (accessory app, AppKit timer driving the Runner, real adapters wired in); `set-key` stores the API key in the Keychain; `usage` prints today, month and average; `install-agent` and `uninstall-agent` manage a login LaunchAgent with restart on crash. Quit, Ctrl-C and SIGTERM take the Runner's shutdown path. A short setup section explains granting Input Monitoring, Accessibility and Mic permission to the exact Python binary the agent runs.

#### Acceptance criteria

- [ ] `test_usage_prints_today_month_average`
- [ ] `test_set_key_stores_in_keyring`
- [ ] `test_install_agent_writes_plist_with_python_path_and_keepalive`
- [ ] `test_uninstall_agent_removes_plist`
- [ ] `test_sigterm_triggers_runner_shutdown`
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Install and start, Config), `CODEBASE.md` (Planned), `src/budget_flow/runner.py`
- **Owns:** `src/budget_flow/cli.py`, `src/budget_flow/app.py`, `README.md`
- **Tests:** `tests/test_cli.py`
- **Contract:** Console script `budget-flow` in `pyproject.toml`'s scripts table (added here, the only change to that file).
- **Seams:** Seam 3 for the CLI's pure parts; seam 4 for the running app.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #4
- #5
- #6
- #7
- #8
- #9
- #10

### #12: Mac acceptance run: real mic, real OpenAI, real apps via computer use

Layer 4 · `ready-for-human` · https://github.com/tmwang7324/Budget-Wispr-Flow/issues/12

#### Parent

#1

#### What to build

Seam 4. A checklist and WAV clips, then a run on the MacBook Pro: BlackHole as the mic input playing the clips, real OpenAI, TextEdit, Chrome, Slack and VS Code, driven by computer use and checked with screenshots. Also settles the open questions from planning: whether synthetic key events reach pynput, and which Paste outcome Chrome, Slack and VS Code give.

#### Acceptance criteria

- [ ] keys: synthetic Right Option hold reaches the event tap; double-tap gives Locked; Esc cancels
- [ ] recorder: clip becomes audio of the right length; waveform moves; 10 s cap fires
- [ ] paster: Confirmed in TextEdit; Failed on the Desktop with text kept; Chrome, Slack, VS Code outcomes recorded; clipboard restored
- [ ] overlay: never takes focus; each state's screenshot matches its overlay_view; all buttons work
- [ ] end to end: dictionary word spelled right; history line written; usage updated
- [ ] results written to acceptance/RESULTS.md
- [ ] `uv run pytest && uv run ruff check && uv run pyright` passes

#### Context pack

- **Read first:** spec #1 (Testing Decisions, seam 4), `README.md` (setup)
- **Owns:** `acceptance/CHECKLIST.md`, `acceptance/clips/`, `acceptance/RESULTS.md`
- **Tests:** the checklist itself
- **Contract:** Uses a test config with the cap shortened to 10 s.
- **Seams:** Seam 4.
- **Done when:** every acceptance criterion above passes with `uv run pytest && uv run ruff check && uv run pyright`

#### Blocked by

- #11
