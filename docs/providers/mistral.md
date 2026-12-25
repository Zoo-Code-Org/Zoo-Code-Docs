---
sidebar_label: Mistral AI
description: Configure Zoo Code to use Mistral AI models including Mistral 5 Flash and Codestral for code generation, with support for function calling and vision.
keywords:
  - Mistral AI
  - Mistral 5 Flash
  - Codestral
  - Zoo Code
  - AI models
  - code generation
  - Pixtral
  - Ministral
  - function calling
  - La Plateforme
---

# Using Mistral AI With Zoo Code

Zoo Code supports accessing models through the Mistral AI API, including both standard Mistral models and the code-specialized Codestral model.

**Website:** [https://mistral.ai/](https://mistral.ai/)

---

## Getting an API Key

1.  **Sign Up/Sign In:** Go to the [Mistral Platform](https://console.mistral.ai/). Create an account or sign in.  You may need to go through a verification process.
2.  **Create an API Key:**  
    - [La Plateforme API Key](https://console.mistral.ai/api-keys/) and/or 
    - [Codestral API Key](https://console.mistral.ai/codestral)

---

## Available Models

Zoo Code supports all models available through Mistral AI's API. The default model is `mistral-5-flash`, Mistral's open-weight flagship for agentic and coding workloads with a 1M context window.

For the complete, up-to-date model list and capabilities, see [Mistral's model documentation](https://docs.mistral.ai/getting-started/models/models_overview/).

> **Note:** Codestral was deprecated by Mistral on November 30, 2026 and will be retired on December 31, 2026. Use Mistral 5 Flash for new configurations.

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Mistral" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your Mistral API key into the "Mistral API Key" field if you're using a `mistral` model.  If you intend to use `codestral-latest`, see the "Codestral" section below.
4.  **Select Model:** Choose your desired model from the "Model" dropdown. 

---

## Using Codestral

> **Deprecated:** Codestral retires on December 31, 2026 and is no longer the default model. Switch to Mistral 5 Flash for new configurations.

[Codestral](https://docs.mistral.ai/capabilities/code_generation/) is a model specifically designed for code generation and interaction. 
Only for Codestral you could use different endpoints (Default: codestral.mistral.ai). 
For the La Platforme API Key change the **Codestral Base Url** to: https://api.mistral.ai 

To use Codestral:

1.  **Select "Mistral" as the API Provider.**
2.  **Select a Codestral Model**
3.  **Enter your Codestral (codestral.mistral.ai) or La Plateforme (api.mistral.ai) API Key.** 
