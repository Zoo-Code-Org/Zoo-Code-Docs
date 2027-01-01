---
sidebar_label: MiMo
description: Configure Xiaomi MiMo models in Zoo Code. Access MiMo V2.6 Pro, V2.6 Flash, and V2.6 Pro Ultraspeed for deep reasoning and tool calling with 1M context windows.
keywords:
  - mimo
  - xiaomi
  - mimo v2.6 pro
  - mimo v2.6 flash
  - zoo code
  - api provider
  - reasoning ai
  - coding ai
  - tool calling
---

# Using MiMo With Zoo Code

Zoo Code supports accessing models through the Xiaomi MiMo API, including `mimo-v2.6-pro`, `mimo-v2.6-flash`, and `mimo-v2.6-pro-ultraspeed`. MiMo models are designed for deep reasoning, tool calling, and structured output with support for up to 1 million tokens of context.

**Website:** [https://mimo.mi.com/](https://mimo.mi.com/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [MiMo Platform](https://mimo.mi.com/). Create an account or sign in.
2.  **Navigate to API Keys:** Find your API keys in the platform dashboard.
3.  **Create a Key:** Click "Create new API key". Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:** **Important:** Copy the API key *immediately*. You will not be able to see it again. Store it securely.

---

## Available Models

Zoo Code supports the following MiMo models:

| Model | Context Window | Max Output | Images | Description |
|-------|---------------|------------|--------|-------------|
| `mimo-v2.6-pro` (default) | 1M tokens | 131K tokens | Yes | Flagship omni-modal reasoning model with deep thinking and tool calling |
| `mimo-v2.6-flash` | 1M tokens | 131K tokens | Yes | Low-cost full-modal reasoning model for high-frequency calls and large-scale tasks |
| `mimo-v2.6-pro-ultraspeed` | 1M tokens | 131K tokens | Yes | V2.6 Pro performance with up to 20x faster output for latency-sensitive workloads. Token Plan access requires Pro or Max. |

For the complete, up-to-date model list and capabilities, see [MiMo's API documentation](https://mimo.mi.com/docs/en-US/quick-start/summary/model).

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Xiaomi MiMo" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your MiMo API key into the "MiMo API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.
5.  **(Optional) Base URL:** If you need to use a custom base URL for the MiMo API, enter it in the "Base URL" field. The default is `https://token-plan-sgp.xiaomimimo.com/v1`. Other regional endpoints are also available (e.g., `https://token-plan-cn.xiaomimimo.com/v1` for China, `https://token-plan-ams.xiaomimimo.com/v1` for Europe).

---

## Tips and Notes

*   **Pricing:** MiMo offers competitive pricing. See the [MiMo pricing page](https://mimo.mi.com/docs/en-US/price/pay-as-you-go) for current rates.
*   **Thinking Mode:** MiMo models support deep thinking mode which is enabled by default. The model reasons through complex problems step by step, improving accuracy on coding and reasoning tasks.
*   **Tool Calling:** MiMo models support tool calling for agentic workflows. Reasoning content is preserved across multi-turn conversations with tool calls for consistent results.
*   **Cache Pricing:** Cache reads are available at a discounted rate. Cache writes are currently free for a limited time.
*   **Retired Models:** Xiaomi retired the V2.5 generation (`mimo-v2.5-pro`, `mimo-v2.5`) on October 21, 2026, and those model IDs no longer work. Zoo Code uses `mimo-v2.6-pro` for saved `mimo-v2.5-pro` selections and `mimo-v2.6-flash` for saved `mimo-v2.5` selections.
