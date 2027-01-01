---
sidebar_label: OpenCode Go
description: Use the OpenCode Go plan in Zoo Code for reliable access to a curated set of open coding models through one subscription.
keywords:
  - opencode
  - opencode go
  - go plan
  - open coding models
  - zoo code
  - api provider
---

# Using OpenCode Go With Zoo Code

OpenCode Go is a subscription from OpenCode that gives reliable access to a curated set of popular coding models through one gateway. One Go key covers models from many labs, including Zhipu GLM, Moonshot Kimi, DeepSeek, MiniMax, Qwen, Xiaomi MiMo, Tencent Hunyuan, Meituan LongCat, StepFun, xAI, Anthropic, OpenAI, Meta, and more.

**Website:** [https://opencode.ai/go](https://opencode.ai/go)

---

## Getting an API Key

1.  **Subscribe to a plan:** Sign in at the [OpenCode Console](https://opencode.ai/console), open **Go subscription**, and choose Go, Go Plus, or Go Teams.
2.  **Create a Key:** Create an API key in the console. Give your key a descriptive name (e.g., "Zoo Code").
3.  **Copy the Key:** **Important:** Copy the API key *immediately*. You will not be able to see it again. Store it securely.

---

## Available Models

The model list is fetched live from the Go gateway, so new models appear as OpenCode adds them. Zoo Code also ships a curated catalog for the Go plan that carries each model's context window, pricing, reasoning controls, and prompt-cache settings.

Recent additions to the curated catalog include:

*   `glm-5.4` and `glm-5.3-fast` (Zhipu)
*   `kimi-k3.1-pro-fast` and `kimi-k3.2-flash` (Moonshot)
*   `minimax-m4` and `minimax-m3.1-flash` (MiniMax)
*   `claude-haiku-5-5` (Anthropic)
*   `grok-4.7` (xAI)
*   `longcat-2.5` (Meituan), `hy4` and `hy4-flash` (Tencent), `step-5` (StepFun)
*   `muse-ember-1.1` (Meta) and `subq-savant-1.4` / `subq-savant-1.5`
*   Free contributor tiers: `beam-contributor` and `iceman-contributor-free`

For the current full list with monthly usage per model, see the [Go model table](https://opencode.ai/console/go#models).

:::note
Some models are free because they train on your request data. Each model's training and retention terms are listed in [Go's privacy table](https://opencode.ai/docs/go/#privacy). LongCat 2.5 and DeepSeek models need the Global region enabled in workspace privacy settings.
:::

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Opencode Go" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your Go API key into the "Opencode Go API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.

---

## Tips and Notes

*   **Wire formats:** Zoo Code selects the request format for each model. It uses Anthropic Messages for Claude Haiku 5.5, Qwen 3.6 Plus, Qwen 3.7 Plus and Max, Qwen 3.8 Flash and Max, Qwen4 Max, and MiniMax M2.5, M2.7, and M3. It uses OpenAI Responses for GPT Luna, Grok, Muse, and SubQ Savant models in the Responses routing set. It uses OpenAI-compatible chat completions for the other models, including MiniMax M4 and M3.1 Flash.
*   **Usage limits:** Go plans share one monthly allowance across paid models, with 5-hour and weekly windows. See [usage limits](https://opencode.ai/docs/go/#usage-limits).
*   **Pricing:** Token prices per model are listed on the [Go pricing table](https://opencode.ai/console/go#pricing). Zoo Code shows these prices in model cost estimates.
