# Multimodelo — Chat UI

**A single-file, dependency-free web chat (`index.html`) for the [Multimodelo free-LLM gateway](https://github.com/Noobkiller89/multimodelo-free-llm-gateway).** Pick any model the gateway exposes (Gemini, Groq, NVIDIA, OpenRouter, local Ollama), chat with it, and start a new conversation with one click.

- Pure HTML/CSS/JS — no build step, no framework, no tracking; dark responsive layout.
- Loads the model list from the gateway's Ollama-compatible `/api/tags` and talks to `/api/chat`.
- Keeps the conversation history in memory only.

## Use

1. Run the gateway (`node proxy.js` in the gateway repo; it serves the Ollama-style facade on `:11435`).
2. Serve or open `index.html` from the same origin as the facade (or put it behind a tiny static server) and choose a model from the dropdown.

## License

MIT
