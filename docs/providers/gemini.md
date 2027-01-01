---
sidebar_label: Google Gemini
description: Use Google's Gemini AI models with Zoo Code. Configure Gemini Flash, Pro, and experimental models for your development workflow.
keywords:
  - google gemini
  - gemini ai
  - zoo code
  - api provider
  - gemini flash
  - gemini pro
  - google ai
  - gemini models
  - ai studio
---

# Using Google Gemini With Zoo Code

Zoo Code supports Google's Gemini family of models through the Google AI Gemini API.

**Website:** [https://ai.google.dev/](https://ai.google.dev/)

---

## Getting an API Key

1.  **Go to Google AI Studio:** Navigate to [https://ai.google.dev/](https://ai.google.dev/).
2.  **Sign In:** Sign in with your Google account.
3.  **Create API Key:** Click on "Create API key" in the left-hand menu.
4.  **Copy API Key:** Copy the generated API key.

---

## Available Models

Zoo Code supports all Gemini models available through Google's API and automatically tracks Google's latest stable releases.

For the complete, up-to-date model list and capabilities, see [Google's Gemini models documentation](https://ai.google.dev/models/gemini).

### Gemini 4 Argon

[Gemini 4 Argon](https://cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-argon) (`gemini-4-argon`) is a flagship reasoning model and the first model in the Gemini 4 family.

> **Deprecated on the Gemini API:** Effective December 15, 2026, requests to `gemini-4-argon` route to [`gemini-4-carbon`](#gemini-4-carbon) at Carbon rates, and new projects cannot select the model. The model stays generally available on Vertex AI. Prefer `gemini-4-carbon` for new configurations.

*   **Context window:** 1,048,576 tokens, shared across input, thinking, and output tokens.
*   **Max output:** 65,536 tokens per streaming request (long decodes up to 1,048,576 tokens are handled via continuation).
*   **Thinking levels:** Low, Medium (default), and High.
*   **Caching:** Implicit caching applies automatically to prompt prefixes of 6,144 tokens or more; explicit context caching is not supported.
*   **Availability:** Paid tier only (not available on the Free tier or the Google AI Pro plan).
*   **Pricing (per 1M tokens):** Input $4.00, output (including thinking tokens) $20.00, cached input $0.20 — the intro pricing ended December 1, 2026. See the [Gemini API pricing page](https://ai.google.dev/gemini-api/docs/pricing) for details.

### Gemini 4 Carbon

[Gemini 4 Carbon](https://aistudio.google.com/docs/models/gemini-4-carbon) (`gemini-4-carbon`) is Google's strongest reasoning model for complex software engineering, multimodal knowledge work, and science workloads, and the successor to `gemini-4-argon` on the Gemini API.

*   **Context window:** 1,048,576 tokens, shared across input, thinking, and output tokens.
*   **Max output:** 65,536 tokens per streaming request.
*   **Thinking levels:** Low, Medium (default), and High.
*   **Caching:** Implicit caching only; explicit context caching is not supported.
*   **Availability:** Paid tier only (not available on the Free tier).
*   **Pricing (per 1M tokens):** Input $4.00, output (including thinking tokens) $20.00, cached input $0.20 — the intro pricing ended December 1, 2026. See the [Gemini API pricing page](https://ai.google.dev/gemini-api/docs/pricing) for details.

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Google Gemini" from the "API Provider" dropdown.
3.  **Enter API Key:** Paste your Gemini API key into the "Gemini API Key" field.
4.  **Select Model:** Choose your desired Gemini model from the "Model" dropdown.

By default, Zoo Code selects a stable Pro model with a temperature of **1.0** where your provider supports it. This keeps suggestions more expressive and natural while still staying on task. If you need highly deterministic output (for example, for code generation in CI), you can lower the temperature toward `0.0`.

---

## Advanced Features

### URL Context

Gemini models can now access and analyze web content directly through URL context. This feature allows Zoo to:

- Read and understand web pages in real-time
- Analyze documentation from URLs
- Review online code repositories
- Access current information from websites

#### Enabling URL Context

1. Open Zoo Code Settings
2. Navigate to the Gemini provider settings
3. Enable "URL Context" option
4. Save your settings

#### Usage Example

```
Please analyze the documentation at https://example.com/api-docs and create a TypeScript client library based on the API specification.
```

### Google Search Grounding

Enable Google Search grounding to enhance Gemini's responses with real-time search results. This provides:

- Up-to-date information from web searches
- Fact-checking capabilities
- Current event awareness
- Enhanced accuracy for technical queries

#### Enabling Search Grounding

1. Open Zoo Code Settings
2. Navigate to the Gemini provider settings
3. Enable "Google Search Grounding" option
4. Save your settings

#### Usage Example

```
What are the latest best practices for React Server Components in 2025? Please search for the most recent information.
```

### Combined Usage

Both features can be used together for powerful workflows:

```
Search for the latest Node.js security vulnerabilities and then analyze my package.json file to see if I'm affected. Also check the official Node.js security page for recommendations.
```

---

## Tips and Notes

*   **Pricing:**  Gemini API usage is priced based on input and output tokens. URL context and search grounding may incur additional costs. Some experimental models are available for free. Refer to the [Gemini pricing page](https://ai.google.dev/pricing) for detailed information.
*   **Model Selection:** Choose models based on your needs:
    - **Flash models:** Faster and more cost-effective for most tasks
    - **Pro models:** Better for complex reasoning and analysis
    - **Thinking models:** Best for tasks requiring step-by-step reasoning (requires reasoning budget)
    - **Experimental models:** Latest features, may be free but less stable
*   **Context Windows:** Most Gemini models support large context windows up to 1,048,576 tokens, allowing for extensive code analysis and documentation processing.
*   **Rate Limits:** URL context and search grounding features may have separate rate limits. Monitor your usage to avoid hitting limits.
*   **Privacy:** When using URL context, be mindful of accessing private or sensitive URLs. Ensure you have permission to analyze the content.
*   **Search Quality:** Google Search grounding works best with specific, well-formed queries. Be clear about what information you need.
