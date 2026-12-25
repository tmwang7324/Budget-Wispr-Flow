# Budget Wispr Flow

A personal push-to-talk dictation tool: hold a key, speak, and cleaned-up text is typed into whatever app has focus, using an LLM provider's speech-to-text API instead of a paid Wispr Flow subscription.

## Language

**Transcriber**:
The swappable part that turns recorded speech into raw text. The first one calls OpenAI's transcription API; a local Whisper one can replace it without changing anything else.
_Avoid_: STT engine, recognizer, speech service

**Raw transcript**:
The text exactly as the Transcriber returns it, before any cleanup.
_Avoid_: draft, output

**Cleanup pass**:
One LLM call that turns the Raw transcript into the text that gets typed: drops filler words, fixes punctuation, applies spoken corrections like "scratch that". If it fails, the Raw transcript is typed instead.
_Avoid_: post-processing, polish, rewrite

**Dictation**:
One recording from start to typed text. It is either a Hold dictation or a Locked dictation.
_Avoid_: session, take, utterance

**Hold dictation**:
A Dictation that records while the Talk key is held and ends when it is released.

**Locked dictation**:
A Dictation started by double-tapping the Talk key. It keeps recording after the key is released.

**Talk key**:
The single key that starts every Dictation. Right Option by default, set in config.
_Avoid_: hotkey, trigger

**Overlay**:
The small floating panel at the bottom of the screen during a Dictation: a live waveform, a status line ("Talk now", "Recording", "Transcribing"), a check button that stops and sends, and an X button that cancels. It never takes keyboard focus.
_Avoid_: popup, HUD, widget

**Paste outcome**:
What the app could tell about where the cleaned text went: Confirmed (the focused field changed by the dictation's length), Failed (no text field, or nothing changed), or Unknown (the app could not be checked). Failed keeps the text in the Overlay with a Copy button; Unknown shows "Pasted?" with Copy for 4 seconds.
_Avoid_: paste result, insert status

**Personal dictionary**:
The user's list of words that must be spelled their way (names, products, jargon). Both the Transcriber and the Cleanup pass are given it.
_Avoid_: vocabulary, glossary, word list

**Dictation machine**:
The single place that decides what a Dictation does next. It takes the current state and one event and returns the new state and the effects to carry out.
_Avoid_: controller, manager, orchestrator

**Effect**:
A command the Dictation machine returns for an adapter to carry out, such as start recording or paste text. Adapters report back only through events.
_Avoid_: action, side effect, task
