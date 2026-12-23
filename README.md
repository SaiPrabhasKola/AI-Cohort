llm_chat.py — Sends a single prompt to Claude using ANTHROPIC_API_KEY from .env (supports --model, --system, --temperature, and --max-tokens), prints the text response, and logs token usage, latency, and stop reason to stderr.

Run: python llm_chat.py "Explain a hash map in two sentences." --model claude-haiku-5-5 --system "You are a terse senior engineer."
