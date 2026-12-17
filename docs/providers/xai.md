---
description: Configure xAI's Grok models in Zoo Code. Access Grok 4.7, Grok 4.6, Grok 4.5, Grok Code Fast, and vision models with large context windows, reasoning capabilities, and prompt caching.
keywords:
  - xAI
  - Grok
  - Zoo Code
  - AI models
  - reasoning AI
  - vision models
  - large context
  - Grok Code Fast
  - Grok-4
  - Grok-3
  - Grok-2
  - prompt caching
sidebar_label: xAI (Grok)
---

# Using xAI (Grok) With Zoo Code

xAI is the company behind Grok, a large language model known for its conversational abilities and large context window. Grok models are designed to provide helpful, informative, and contextually relevant responses.

**Website:** [https://x.ai/](https://x.ai/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [xAI Console](https://console.x.ai/). Create an account or sign in.
2.  **Navigate to API Keys:** Go to the API keys section in your dashboard.
3.  **Create a Key:** Click to create a new API key. Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:** **Important:** Copy the API key *immediately*. You will not be able to see it again. Store it securely.

---

## Available Models

Zoo Code supports all Grok models available through xAI's API.

**Grok 4.7** (`grok-4.7`) is xAI's current flagship for coding, agentic tasks, and knowledge work, with a 500K token context window, image input, and configurable reasoning. Input $2.00 and output $6.00 per million tokens below 200K prompt tokens; requests at or above 200K prompt tokens bill at $4.00/$12.00 with cache reads at $1.00. `grok-4.6` carries the same specifications and pricing.

For the complete, up-to-date model list and capabilities, see [xAI's documentation](https://docs.x.ai/docs).


---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "xAI" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your xAI API key into the "xAI API Key" field.
4.  **Select Model:** Choose your desired Grok model from the "Model" dropdown.

---

## Reasoning Capabilities

Several Grok models can reason before responding. The current Grok 4.5, 4.6, and 4.7 models expose configurable reasoning effort control:

* `grok-4.7` - reasoning effort `low`, `medium`, `high`, or `xhigh` (default `high`)
* `grok-4.6` - reasoning effort `low`, `medium`, `high`, or `xhigh` (default `high`)
* `grok-4.5` - reasoning effort `low`, `medium`, or `high` (default `high`)

Older models (`grok-code-fast-1`, `grok-4-1-fast`, `grok-4`, `grok-3`, `grok-3-fast`) are reasoning-capable but don't expose the `reasoning_effort` parameter. Only `grok-3-mini` and `grok-3-mini-fast` among the older models support effort control.

### Key Features

* **Step-by-Step Problem Solving**: The model thinks through problems methodically before delivering an answer
* **Math & Quantitative Strength**: Excels at numerical challenges and logic puzzles
* **Reasoning Trace Access**: The model's thinking process is available via the `reasoning_content` field in the response completion object

---

## Prompt Caching

Prompt caching is available for the current Grok 4.5, 4.6, and 4.7 models and for select older models including `grok-code-fast-1`, `grok-4`, `grok-3`, `grok-3-fast`, `grok-3-mini`, and `grok-3-mini-fast`. Cached input on Grok 4.6 and 4.7 costs $0.50 per million tokens below 200K prompt tokens. This feature can reduce costs and improve response times.

---

## Pricing

Pricing varies by model. Refer to the [xAI documentation](https://console.x.ai/) for current pricing information.
