# Architecture

Understand the technical structure of StellaChatbot.

## Components
- **Frontend Web**: HTML5, CSS3, JavaScript (no frameworks).
  - UI: Chat interface, input field, mode toggle.
  - Features: Markdown formatting, real-time streaming.
- **Ollama Server**: Local API at `http://localhost:11434/api/generate`.
  - Handles prompts and streams responses.
- **gemma3:1b Model**: Lightweight AI model.
  - Config: Temperature 0.7, Top-k 40, Top-p 0.9, Context 2048 tokens.

## Flow
User Input → Frontend → Ollama → gemma3:1b → Ollama → Frontend Response

## Limitations
- Requires local Ollama server.
- Context limited to ~2048 tokens.
- Basic error handling