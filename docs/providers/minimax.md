---
sidebar_label: MiniMax
description: Configure MiniMax’s OpenAI‑compatible API in Zoo Code. Choose the right region base URL and start chatting.
keywords:
  - minimax
  - mini max
  - openai compatible
  - china region
  - api provider
---

# Using MiniMax With Zoo Code

MiniMax is an OpenAI‑compatible provider. Pick the correct region endpoint, add your API key, and you’re ready to chat.

MiniMax‑M4 is the default model. MiniMax‑M4‑Highspeed, MiniMax‑M3.1‑Flash, and MiniMax‑M3 are also available. All four appear in the model dropdown once a MiniMax API key is configured.

Model highlights:

- **MiniMax‑M4** – flagship multimodal coding model. 1M token context window. Input $0.80, output $3.10, cache read $0.05 per million tokens. Always‑on thinking.
- **MiniMax‑M4‑Highspeed** – same performance as M4 with roughly 2–3x faster output. Input $1.60, output $6.20, cache read $0.10 per million tokens. Pay‑as‑you‑go only.
- **MiniMax‑M3.1‑Flash** – cost‑efficient multimodal coding model. 1M token context window, tunable thinking depth. Input $0.15, output $0.60, cache read $0.015 per million tokens.
- **MiniMax‑M3** – previous generation multimodal model. Input $0.30, output $1.20, cache read $0.06 per million tokens (permanent 50% discount).

See [MiniMax pricing](https://platform.minimax.io/docs/guides/pricing-paygo) for details.

---

## Configuration in Zoo Code

1. Open Zoo Code Settings (gear icon).
2. Select Provider: “MiniMax”.
3. Choose Base URL (region):
   - International: https://api.minimax.io/v1
   - China (Mainland): https://api.minimaxi.com/v1
4. Enter your API key in “MiniMax API Key”.
5. Select a model from the dropdown.
6. Optional: adjust Temperature and Max Output Tokens in model settings.
