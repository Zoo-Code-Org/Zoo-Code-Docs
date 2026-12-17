---
sidebar_label: Moonshot
description: Configure Moonshot AI's language models in Zoo Code. Access powerful AI models through Moonshot's OpenAI-compatible API.
keywords:
  - moonshot
  - moonshot ai
  - zoo code
  - api provider
  - openai compatible
---

# Using Moonshot With Zoo Code

Zoo Code supports accessing models through the Moonshot AI API, which provides an OpenAI-compatible interface.

**Website:** [https://platform.moonshot.cn/](https://platform.moonshot.cn/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [Moonshot Platform](https://platform.moonshot.cn/). Create an account or sign in.
2.  **Navigate to API Keys:** Find your API keys in the API keys section of the platform.
3.  **Create a Key:** Create a new API key. Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:**  **Important:** Copy the API key *immediately*.  You will not be able to see it again.  Store it securely.

---

## Available Models

Zoo Code supports all models available through the Moonshot API.

**Kimi K3.1 Pro** (`kimi-k3.1-pro`) is the default model: a 3T‑class flagship with native visual understanding, a 1M token context window, and always‑on thinking with configurable effort (low/high/max). Input $2.00, output $10.00, cache read $0.20 per million tokens. `kimi-k3.1-pro-highspeed` offers the same intelligence with roughly 2–3x faster output at $4.00/$20.00 per million tokens.

The K2 series (`kimi-k2-*`) is deprecated for new Moonshot accounts and is scheduled for retirement by the end of December 2026. Use the K3 series for new configurations.

For the complete, up-to-date model list, see [Kimi's model documentation](https://platform.kimi.ai/docs/models).

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Moonshot" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your Moonshot API key into the "Moonshot API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.

---

## Tips and Notes

*   **OpenAI-Compatible:** Moonshot uses an OpenAI-compatible API format, making it easy to integrate with Zoo Code.
*   **Pricing:** Refer to the Moonshot platform for details on model costs and pricing.
