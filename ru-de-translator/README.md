# ru-de-translator

Single-page call translator. Status: untested skeleton.

- Doctor/agent audio (German) -> Whisper on Groq -> LLM translation -> Russian text.
- Push-to-talk (Russian) -> Whisper -> German translation -> Cartesia TTS in a cloned voice -> chosen output device (e.g. a PipeWire virtual sink).
- Keys: Groq and Cartesia, pasted on the page, stored in localStorage only.
- TODO: local Whisper via WebAssembly/WebGPU instead of Groq (replace `transcribe()`).

Microphone needs localhost or https. Run: `python3 -m http.server`, open `/ru-de-translator/`.
