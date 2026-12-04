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

If you select a model ID that is not in the Zoo Code model list, Zoo Code stops the request with an error. The error names the model ID, and no request leaves Zoo Code with a different model. Select a model from the dropdown instead.
