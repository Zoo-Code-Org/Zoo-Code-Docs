---
description: Configure the Opencode Go plan in Zoo Code to reach GLM, Kimi, MiniMax, Qwen, DeepSeek, Claude, GPT and more through one subscription gateway.
keywords:
  - zoo code
  - opencode go
  - go plan
  - subscription gateway
  - openai compatible
  - anthropic messages
  - api configuration
sidebar_label: Opencode Go
---

# Using Opencode Go With Zoo Code

Opencode Go is a subscription plan from [OpenCode](https://opencode.ai) that gives you reliable access to a curated set of open coding models through one gateway. One API key reaches GLM, Kimi, MiniMax, Qwen, DeepSeek, Claude, GPT and more over a single endpoint.

**Website:** [https://opencode.ai/docs/go](https://opencode.ai/docs/go)

---

## Getting Access

1.  **Subscribe:** Sign in to the [OpenCode Console](https://opencode.ai/console), open **Go subscription**, and choose the Go, Go Plus, or Go Teams plan.
2.  **Get a Key:** Use your OpenCode account connection or a Console API key. The gateway is included with the subscription; usage above the plan allowance draws from your Console balance only if you turn that on.

---

## Available Models

Zoo Code fetches the available models from the Go `/v1/models` endpoint, so the model list stays current with the gateway. Zoo Code also keeps a curated catalog that supplies native capability flags (reasoning effort, reasoning preservation, image input) and per-model pricing, so cost reporting and reasoning controls stay accurate.

Models added in the December 2026 catalog refresh:

| Model | Context window | Input / Output per 1M tokens | Notes |
| --- | --- | --- | --- |
| Kimi K3.1 Pro | 1M | $2.00 / $10.00 | Always-on reasoning (low/high/max), image and video input |
| Kimi K3.1 Pro Fast | 1M | $4.00 / $20.00 | Same intelligence as K3.1 Pro, about 2-3x faster |
| GLM-5.4 | 1M | $1.40 / $4.40 | Zhipu flagship, multimodal input, always-on reasoning |
| MiniMax M4 | 1M | $0.80 / $3.10 | Flagship coding model with always-on interleaved thinking |
| MiniMax M3.1 Flash | 1M | $0.15 / $0.60 | Cost-efficient multimodal coding model |
| Claude Haiku 5.5 | 1M | $0.10 / $0.50 | Fast Claude model for high-volume agent work |

Prices are per 1M tokens and match the Go pricing table. Cache reads are billed at each model's cache-read rate.

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Opencode Go" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your OpenCode API key into the "Opencode Go API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.

---

## Tips and Notes

- **One subscription, many models:** The paid models share one monthly allowance. The Zoo Code model dropdown shows every model your plan can reach.
- **Automatic wire formats:** Some models (Qwen, MiniMax M3 and M2.x, Claude Haiku 5.5) are served through the Anthropic Messages shape and others through OpenAI-compatible shapes. Zoo Code routes each model through the correct format for you.
- **Pay-as-you-go beyond limits:** If you reach the plan allowance, you can enable balance usage in the OpenCode Console to keep working without interruption.

---

## Relevant resources

- [Opencode Go documentation](https://opencode.ai/docs/go)
- [OpenCode Console](https://opencode.ai/console)
