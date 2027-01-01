---
description: Access Google Gemini and Anthropic Claude models through GCP Vertex AI in Zoo Code. Configure authentication and start using enterprise AI.
keywords:
  - Vertex AI
  - GCP
  - Google Cloud
  - Zoo Code
  - Gemini
  - Claude
  - AI models
  - machine learning
  - cloud AI
sidebar_label: GCP Vertex AI
---

# Using GCP Vertex AI With Zoo Code

Zoo Code supports accessing models through Google Cloud Platform's Vertex AI, a managed machine learning platform that provides access to various foundation models, including Anthropic's Claude family.

**Website:** [https://cloud.google.com/vertex-ai](https://cloud.google.com/vertex-ai)

---

## Prerequisites

*   **Google Cloud Account:** You need an active Google Cloud Platform (GCP) account.
*   **Project:** You need a GCP project with the Vertex AI API enabled.
*   **Model Access:** You must request and be granted access to the specific Claude models on Vertex AI you want to use. See the [Google Cloud documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude#before_you_begin) for instructions.
*   **Application Default Credentials (ADC):**  Zoo Code uses Application Default Credentials to authenticate with Vertex AI. The easiest way to set this up is to:
    1.  Install the Google Cloud CLI: [https://cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install)
    2.  Authenticate using: `gcloud auth application-default login`
*   **Service Account Key (Alternative):** Alternatively, you can authenticate using a Google Cloud Service Account key file. You'll need to generate this key in your GCP project. See the [Google Cloud documentation on creating service account keys](https://cloud.google.com/iam/docs/creating-managing-service-account-keys).

---

## Available Models

Zoo Code supports all models available through Google Cloud Vertex AI, including Anthropic Claude, Google Gemini, and MAAS (Model as a Service) offerings.

For the complete, up-to-date model list and IDs, see [Vertex AI's models documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/models).

### Gemini 4 Argon

[Gemini 4 Argon](https://cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-argon) (`gemini-4-argon`) is Google's flagship reasoning model and the first model in the Gemini 4 family.

*   **Context window:** 1,048,576 tokens, shared across input, thinking, and output tokens.
*   **Max output:** 65,536 tokens per streaming request (long decodes up to 1,048,576 tokens are handled via continuation).
*   **Thinking levels:** Low, Medium (default), and High.
*   **Caching:** Implicit caching applies automatically to prompt prefixes of 6,144 tokens or more; explicit context caching is not supported.
*   **Locations:** `global`, `us`, and `eu`.
*   **Pricing (Standard tier, Global, per 1M tokens):** Input $4.00, output (including thinking tokens) $20.00, cached input $0.20 — the intro pricing ended December 1, 2026. Non-global locations are 10% higher. See the [Vertex AI pricing page](https://cloud.google.com/vertex-ai/generative-ai/pricing) for details.
*   **Availability note:** `gemini-4-argon` stays generally available on Vertex AI. Only the Google Gemini API deprecated this model ID; on the Gemini API, requests route to `gemini-4-carbon` at Carbon rates.

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "GCP Vertex AI" from the "API Provider" dropdown.
3.  **Configure Authentication:**
    
    Zoo Code uses the following authentication priority:
    1. **Google Cloud Credentials (JSON):** If provided, this takes precedence
    2. **Google Cloud Key File Path:** If provided and no JSON credentials, this is used
    3. **Application Default Credentials (ADC):** Used as fallback when neither above is provided
    
    **Option 1 - Using ADC (Simplest):**
    *   Install the Google Cloud CLI and run `gcloud auth application-default login`
    *   No further configuration needed in Zoo Code
    
    **Option 2 - Using Service Account Key:**
    *   Either paste the JSON content directly into **Google Cloud Credentials** field
    *   Or provide the file path in **Google Cloud Key File Path** field

4.  **Enter Project ID:** Enter your Google Cloud Project ID.
5.  **Select Region:** Choose the region where your Vertex AI resources are located (e.g., `us-east5`).
6.  **Select Model:** Choose your desired model from the "Model" dropdown.

---

## Advanced Features

### Gemini-Specific Features

When using Gemini models through Vertex AI, additional grounding features become available:

#### URL Context

Enable URL context to allow Gemini models to access and analyze web content directly. This feature allows Zoo to:

- Read and understand web pages in real-time
- Analyze documentation from URLs
- Review online code repositories
- Access current information from websites

**Enabling URL Context:**
1. Select a Gemini model in your Vertex AI configuration
2. Enable the "URL Context" option that appears
3. Save your settings

#### Google Search Grounding

Enable Google Search grounding to enhance Gemini's responses with real-time search results. This provides:

- Up-to-date information from web searches
- Fact-checking capabilities
- Current event awareness
- Enhanced accuracy for technical queries

**Enabling Search Grounding:**
1. Select a Gemini model in your Vertex AI configuration
2. Enable the "Google Search Grounding" option that appears
3. Save your settings

:::note
URL Context and Google Search Grounding options only appear when a Gemini model is selected. These features may incur additional costs.
:::

---

## Tips and Notes

*   **Claude Fable 5.2 and Claude Mythos 5.2:** Vertex AI serves these Claude models with the `claude-fable-5-2` and `claude-mythos-5-2` model IDs. Mythos 5.2 requires verification from Anthropic. Both models keep adaptive thinking on. Zoo Code sends the thinking binding beta header with the setting that drops thinking blocks when the conversation prefix changes.
*   **Claude Opus 5.6 and Claude Sonnet 5.6:** Select `claude-opus-5-6` or `claude-sonnet-5-6`. Set the Vertex AI region to `global`, `us`, or `eu`. The default `us-east5` region does not serve these models. Both models use adaptive thinking and have a 1M-token context window. Zoo Code uses the provider's default effort level. See the [Claude availability and quotas](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/quotas) for supported locations.
*   **Claude Opus 5.6 data sharing:** Enable data sharing for the model and location in your Google Cloud project, or obtain zero data retention approval. If Vertex AI returns HTTP 403, check these settings for the selected location. See the [Opus 5.6 enablement instructions](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/opus-5-6) and [zero data retention](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention).
*   **Permissions:** Ensure your Google Cloud account has the necessary permissions to access Vertex AI and the specific models you want to use.
*   **Pricing:** Refer to the [Vertex AI pricing](https://cloud.google.com/vertex-ai/pricing) page for details. 
