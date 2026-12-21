# LLM Playground

A dark-theme three-column browser workbench for experimenting with Groq-hosted LLMs directly from the browser.

## Features
- **Bring your own key**: Paste a Groq API key (`gsk_...`) stored only in browser `sessionStorage` and sent directly to `api.groq.com`. Zero hardcoded keys and no backend server.
- **Model switching & capability routing**: Supports models such as `openai/gpt-oss-120b` and `openai/gpt-oss-20b` with per-model reasoning and web-search flags.
- **Insight panels**: Live **Prompt analysis**, **Speed**, and **Token usage** readouts alongside multi-turn conversation controls.
- **View code modal**: Generates sanitized `curl` and `Python` (OpenAI SDK + Groq base URL) snippets referencing `$GROQ_API_KEY` / `os.environ["GROQ_API_KEY"]`.

## Run Locally
Open `index.html` directly in any modern browser — no build step required.

## Live Demo
https://ayush882244-crypto.github.io/Ayush-portfolio/demos/llm-playground/
