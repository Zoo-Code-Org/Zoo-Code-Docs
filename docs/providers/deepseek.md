---
sidebar_label: DeepSeek
description: Configure DeepSeek's chat and reasoning models in Zoo Code. Access deepseek-flash and deepseek-v4-pro for coding, vision, and complex reasoning tasks.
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

Zoo Code supports accessing models through the DeepSeek API. The current models are `deepseek-flash` and `deepseek-v4-pro`. DeepSeek still accepts the retired names `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp`. Requests with those names run on DeepSeek-V4.1-Flash-1214 and bill at the Flash price. Use `deepseek-flash` for new configurations.

**Website:** [https://platform.deepseek.com/](https://platform.deepseek.com/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [DeepSeek Platform](https://platform.deepseek.com/). Create an account or sign in.
2.  **Navigate to API Keys:** Find your API keys in the [API keys](https://platform.deepseek.com/api_keys) section of the platform.
3.  **Create a Key:** Click "Create new API key".  Give your key a descriptive name (e.g., "Zoo Code").
4.  **Copy the Key:**  **Important:** Copy the API key *immediately*.  You will not be able to see it again.  Store it securely.

---

## Available Models

Zoo Code supports all models available through the DeepSeek API.

For the complete, up-to-date model list, see [DeepSeek's API documentation](https://api-docs.deepseek.com/quick_start/pricing).

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "DeepSeek" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your DeepSeek API key into the "DeepSeek API Key" field.
4.  **Select Model:** Choose your desired model from the "Model" dropdown.

---

## Tips and Notes
*   **Pricing:** Refer to the [DeepSeek Pricing](https://api-docs.deepseek.com/quick_start/pricing/) page for details on model costs.
