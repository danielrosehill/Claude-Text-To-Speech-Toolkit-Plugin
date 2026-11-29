---
name: complementary-plugins
description: List and install plugins that complement text-to-speech-toolkit: local-tts, tts-tools. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `text-to-speech-toolkit` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `local-tts` | `danielrosehill` | Local text-to-speech: Kokoro, NeuTTS Air, Chatterbox | https://github.com/danielrosehill/Local-TTS-Plugin |
| `tts-tools` | `danielrosehill` | TTS listening pages: compare clips side by side, save picks | https://github.com/danielrosehill/TTS-Tools |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install local-tts@danielrosehill
   claude plugins install tts-tools@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- text-to-speech-toolkit prepares the text, local-tts renders it, tts-tools compares voices side by side.
