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
