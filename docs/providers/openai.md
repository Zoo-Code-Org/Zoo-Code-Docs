---
sidebar_label: OpenAI
description: Connect Zoo Code to OpenAI's official API for access to GPT and reasoning models with advanced capabilities and verbosity control.
keywords:
  - OpenAI
  - GPT models
  - reasoning models
  - Zoo Code
  - AI integration
  - API key
  - official OpenAI API
  - verbosity
  - reasoning effort
  - custom deployment name
  - Azure AI Foundry
---

# Using OpenAI With Zoo Code

Zoo Code supports accessing models directly through the official OpenAI API, including the latest GPT-6 family (for example, GPT-6.3 Astra) with reasoning effort control and verbosity settings.

:::info Want to use a ChatGPT Plus/Pro subscription instead?
Use the **OpenAI – ChatGPT Plus/Pro** provider to sign in via OAuth (no API key): [OpenAI – ChatGPT Plus/Pro](/providers/openai-chatgpt-plus-pro).
:::

**Website:** [https://openai.com/](https://openai.com/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [OpenAI Platform](https://platform.openai.com/). Create an account or sign in.
2.  **Navigate to API Keys:** Go to the [API keys](https://platform.openai.com/api-keys) page.
3.  **Create a Key:** Click "Create new secret key". Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:** **Important:** Copy the API key *immediately*. You will not be able to see it again. Store it securely.

---

## Available Models

Zoo Code supports all models available through OpenAI's API.

For the complete, up-to-date model list and capabilities, see [OpenAI's models documentation](https://platform.openai.com/docs/models).

### Daybreak Cyber Models

OpenAI's Daybreak program serves two cybersecurity models for authorized security work:

- **GPT-6 Cyber** (`gpt-6-cyber`): Investigates vulnerabilities, reproduces them in an authorized test environment, and verifies fixes. It accepts text and image input, has a 1.05M context window with a 128K output limit, and costs $20 / $100 per million input / output tokens ($40 / $150 above 272K input tokens). It is available to API organizations with Daybreak Red access. It is a Responses API model.
- **GPT-6.2 Cyber** (`gpt-6.2-cyber`): Investigates vulnerabilities in code and binaries and verifies patches. It accepts text input only, has the same 1.05M context window and 128K output limit, and costs $40 / $200 per million input / output tokens ($80 / $300 above 272K input tokens). It requires Daybreak Red access and approval. It is a Responses API model.

Both models support reasoning tokens. OpenAI does not document a configurable reasoning-effort control for them, so Zoo Code does not send one. Sources: [GPT-6 Cyber](https://developers.openai.com/api/docs/models/gpt-6-cyber) and [GPT-6.2 Cyber](https://developers.openai.com/api/docs/models/gpt-6.2-cyber) model pages.

---

## Configuration in Zoo Code

### Setup

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "OpenAI" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your OpenAI API key into the "OpenAI API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.
5.  **(Optional) Base URL:** If you need to use a custom base URL, enter the URL. Most people won't need to adjust this.

### Custom Deployment Name

If your endpoint addresses models by deployment name — for example, gateways such as Azure AI Foundry — enable **"Use custom deployment name"** and enter the deployment name. Zoo Code sends the deployment name as the model in API requests instead of the selected model, while capabilities and pricing still come from the selected model.

<img src="/img/openai/deployment-name-light.png" alt="OpenAI provider settings with Use custom deployment name enabled and a deployment name entered" width="480" />

This setting is optional. Leave it off when your endpoint accepts model names directly.

---

## Advanced Features

### Reasoning Effort Control

For models that support reasoning (GPT-5, GPT-6, o1, o3, o4 families), you can control how deeply the model thinks:

**GPT-6 Models:**
- `low` - Quick responses with light reasoning
- `medium` (default) - Balanced reasoning and response time
- `high` - Deep reasoning for complex problems
- `xhigh` - Extra deep reasoning
- `max` - Maximum reasoning for the hardest problems

GPT-6 Astra models always send a reasoning effort. If you select Disable, Zoo Code keeps the model default.

**GPT-5 Models:**
- `minimal` - Fastest responses with basic reasoning
- `low` - Quick responses with light reasoning
- `medium` (default) - Balanced reasoning and response time
- `high` - Deep reasoning for complex problems

**o1/o3/o4 Models:**
- `low` - Minimal thinking time
- `medium` - Balanced approach
- `high` - Maximum thinking for complex problems

Some models have preset reasoning levels that cannot be changed.

### Verbosity Control

Available for GPT-5 and GPT-6 models and select others, verbosity controls the detail level of responses:

- `low` - Concise, direct responses
- `medium` (default) - Balanced detail
- `high` - Comprehensive, detailed responses

### Temperature Settings

Temperature controls output randomness (0.0 to 2.0):

- **GPT-5 models:** Default 1.0 for balanced creativity
- **Other models:** Default 0.0 for deterministic output
- **Note:** Not available for o1/o3 reasoning models

### Conversation Continuity (GPT-5)

GPT-5 models maintain conversation context efficiently through response IDs, reducing token usage while preserving context. This happens automatically - no configuration needed.

---

## Tips and Notes

*   **Pricing:** Refer to the [OpenAI Pricing](https://openai.com/pricing) page for current model costs and discounts, including prompt caching.
*   **Azure OpenAI Service:** If you'd like to use the Azure OpenAI service, please see our section on [OpenAI-compatible](/providers/openai-compatible) providers.
*   **Context Optimization:** For GPT-5-Codex, leverage prompt caching by maintaining consistent context across requests to reduce costs significantly.
