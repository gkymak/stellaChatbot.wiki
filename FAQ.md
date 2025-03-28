# FAQ

Common questions and answers about StellaChatbot.

## Why doesn’t the chat work on GitHub Pages?
- The live site ([gkymak.github.io/stellaChatbot/](https://gkymak.github.io/stellaChatbot/)) is static and can’t connect to a local Ollama server. Run locally for full functionality.

## How do I install Ollama?
- Download from [ollama.ai](https://ollama.ai/), then run:
  ```bash
  ollama pull gemma3:1b
  ollama run gemma3:1b