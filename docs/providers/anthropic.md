---
sidebar_label: Anthropic
description: Configure Anthropic's Claude AI models in Zoo Code. Access Claude Opus, Sonnet, and Haiku models with prompt caching and large context windows.
keywords:
  - anthropic
  - claude
  - claude ai
  - zoo code
  - api provider
  - claude opus
  - claude sonnet
  - claude haiku
  - prompt caching
  - ai models
---

# Using Anthropic With Zoo Code

Anthropic is an AI safety and research company that builds reliable, interpretable, and steerable AI systems.  Their Claude models are known for their strong reasoning abilities, helpfulness, and honesty.

**Website:** [https://www.anthropic.com/](https://www.anthropic.com/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [Anthropic Console](https://console.anthropic.com/). Create an account or sign in.
2.  **Navigate to API Keys:**  Go to the [API keys](https://console.anthropic.com/settings/keys) section.
3.  **Create a Key:** Click "Create Key". Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:**  **Important:** Copy the API key *immediately*.  You will not be able to see it again.  Store it securely.

---

## Available Models

Zoo Code supports all Claude models available through Anthropic's API.

For the complete, up-to-date model list and capabilities, see [Anthropic's model documentation](https://docs.anthropic.com/en/docs/about-claude/models).

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Anthropic" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your Anthropic API key into the "Anthropic API Key" field.
4.  **Select Model:** Choose your desired Claude model from the "Model" dropdown.
5.  **(Optional) Custom Base URL:** If you need to use a custom base URL for the Anthropic API, check "Use custom base URL" and enter the URL. Most people won't need to adjust this.

---

## Tips and Notes

*   **Claude Opus 5.6 and Sonnet 5.6:** The newest Claude models use a 1M-token context window with adaptive thinking always on. Zoo Code sends effort-based adaptive thinking for these models and omits manual budget tokens and sampling parameters.
*   **Claude Fable 5.2:** This model keeps adaptive thinking always on, and it enforces Anthropic's prefix binding rules. Zoo Code sends the documented block binding handling for this model. When Zoo Code truncates or condenses the conversation, Anthropic drops the affected thinking blocks, and the task continues. For details, see [Anthropic's Fable 5.2 documentation](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2).
*   **Claude Mythos 5.2:** Claude Mythos 5.2 is Claude Fable 5.2 under a gated model ID (`claude-mythos-5-2`). It has the same specifications and pricing as Fable 5.2, and Zoo Code sends the same adaptive thinking and block binding handling. Access requires approval through an Anthropic verification program, so the model appears in the Model dropdown but works only for approved organizations. See [Anthropic's Mythos 5.2 documentation](https://platform.claude.com/docs/en/models/mythos-5-2/overview).
*   **Prompt Caching:** Claude models support [prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching), which can significantly reduce costs and latency for repeated prompts.
*   **Context Window:** Current Claude models (Opus 4.6 and later, Sonnet 4.6 and later, and the Fable, Mythos, and Haiku 5.5 models) provide a 1M-token context window. Older models provide 200,000 tokens.
*   **Pricing:** Refer to the [Anthropic Pricing](https://www.anthropic.com/pricing) page for the latest pricing information.
*   **Rate Limits:** Anthropic has strict rate limits based on [usage tiers](https://docs.anthropic.com/en/api/rate-limits#requirements-to-advance-tier). If you're repeatedly hitting rate limits, consider contacting Anthropic sales or accessing Claude through a different provider like [OpenRouter](/providers/openrouter) or [Requesty](/providers/requesty).
