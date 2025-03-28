# Getting Started with StellaChatbot

This guide walks you through setting up StellaChatbot locally for full functionality.

## Prerequisites
- **Browser**: Chrome, Firefox, Edge, or similar.
- **Ollama**: Install from [ollama.ai](https://ollama.ai/) and pull the `gemma3:1b` model:
  ```bash
  ollama pull gemma3:1b
  ollama run gemma3:1b
  ```

* Local Server: Use Python’s built-in server or any static file server.

## Installation
1. Clone the Repository: 
  ```bash
  git clone https://github.com/gkymak/stellaChatbot.git
  cd stellaChatbot
  ```

2. Serve the Project
  ```bash
  python -m http.server 8000
  ```
* Open http://localhost:8000/ in your browser.

3. Verify Ollama: Ensure it’s running at http://localhost:11434.
