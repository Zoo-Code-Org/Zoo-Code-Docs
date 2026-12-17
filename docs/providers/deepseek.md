---
sidebar_label: DeepSeek
description: Configure DeepSeek models in Zoo Code. Access deepseek-flash, served by DeepSeek-V4.1-Flash-1214, and deepseek-v4-pro for coding, reasoning, and agentic tasks.
keywords:
  - deepseek
  - deepseek flash
  - deepseek v4 pro
  - zoo code
  - api provider
  - reasoning ai
  - coding ai
---

# Using DeepSeek With Zoo Code

Zoo Code supports accessing models through the DeepSeek API, including `deepseek-flash`, served by DeepSeek-V4.1-Flash-1214, and `deepseek-v4-pro`.

**Website:** [https://platform.deepseek.com/](https://platform.deepseek.com/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [DeepSeek Platform](https://platform.deepseek.com/). Create an account or sign in.
2.  **Navigate to API Keys:** Find your API keys in the [API keys](https://platform.deepseek.com/api_keys) section of the platform.
3.  **Create a Key:** Click "Create new API key".  Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:**  **Important:** Copy the API key *immediately*.  You will not be able to see it again.  Store it securely.

---

## Available Models

Zoo Code supports the following DeepSeek models:

| Model | Context Window | Max Output | Images | Description |
|-------|---------------|------------|--------|-------------|
| `deepseek-flash` (default) | 1M tokens | 384K tokens | Yes | Fast multimodal model with stronger agentic capabilities and parallel tool calls for long-horizon tasks |
| `deepseek-v4-pro` | 1M tokens | 384K tokens | No | Strongest V4 model for reasoning, coding, long-context, and agentic workloads |

Both models support thinking and non-thinking modes. Thinking mode is the default.

The legacy model names `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` still work, but the models behind them are retired. DeepSeek serves their requests with DeepSeek-V4.1-Flash-1214 and bills them at the Flash price. Use `deepseek-flash` for new configurations.

For the complete, up-to-date model list, see [DeepSeek's API documentation](https://api-docs.deepseek.com/quick_start/pricing).

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "DeepSeek" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your DeepSeek API key into the "DeepSeek API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.

---

## Tips and Notes
*   **Pricing:** Prices are per 1M tokens. At peak rates, `deepseek-flash` costs $0.30 for input tokens (cache miss), $0.006 for cache hits, and $1.20 for output tokens. `deepseek-v4-pro` costs $1.32 for input tokens (cache miss), $0.044 for cache hits, and $3.96 for output tokens. Off-peak rates are 50% lower. See the [DeepSeek Pricing](https://api-docs.deepseek.com/quick_start/pricing/) page for current rates.
*   **Peak Hours:** Peak hours are 01:00 - 04:00 and 06:00 - 10:00 UTC, Monday through Friday. All other hours, including weekends, use off-peak rates.
*   **Thinking Mode:** DeepSeek models support thinking and non-thinking modes, and thinking is the default. See DeepSeek's [Thinking Mode guide](https://api-docs.deepseek.com/guides/thinking_mode/) for how to switch modes.
*   **Vision:** `deepseek-flash` accepts image input. `deepseek-v4-pro` does not.
*   **Legacy Names:** The retired `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` names still work. Requests are served by DeepSeek-V4.1-Flash-1214 and billed at the Flash price.
