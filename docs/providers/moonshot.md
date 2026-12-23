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

For the complete, up-to-date model list, see [Moonshot's API documentation](https://platform.moonshot.cn/docs).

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
*   **Kimi K3.2 Flash:** This model is Kimi's first Flash model for high-volume, latency-sensitive work. It always uses thinking with five reasoning effort levels (low, medium, high, xhigh, and max), gives a 1M token context window, and accepts image and video input. Flat pay-as-you-go pricing applies: $0.30/$1.20 per million input/output tokens, $0.006 per million cached input tokens. Access is not self-serve yet; you must contact Kimi sales. See [Kimi's K3.2 Flash documentation](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart).
