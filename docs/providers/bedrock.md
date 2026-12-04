---
sidebar_label: AWS Bedrock
description: Use Amazon Bedrock with Zoo Code to access Claude, Llama, and other foundation models through AWS. Configure credentials and VPC endpoints.
keywords:
  - aws bedrock
  - amazon bedrock
  - zoo code
  - api provider
  - claude bedrock
  - llama bedrock
  - aws ai
  - foundation models
  - vpc endpoint
---

# Using AWS Bedrock With Zoo Code

Zoo Code supports accessing models through Amazon Bedrock, a fully managed service that makes a selection of high-performing foundation models (FMs) from leading AI companies available via a single API.

**Website:** [https://aws.amazon.com/bedrock/](https://aws.amazon.com/bedrock/)

---

## Prerequisites

*   **AWS Account:** You need an active AWS account.
*   **Bedrock Access:** You must request and be granted access to Amazon Bedrock.  See the [AWS Bedrock documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html) for details on requesting access.
*   **Model Access:** Within Bedrock, you need to request access to the specific models you want to use (e.g., Anthropic Claude).
*   **Install AWS CLI:** Use AWS CLI to configure your account for authentication
    ```bash
     aws configure
    ```

---

## Getting Credentials

You have two main options for configuring AWS credentials:

1.  **AWS Access Keys (Recommended for Development):**
    *   Create an IAM user with the necessary permissions (at least `bedrock:InvokeModel`).
    *   Generate an access key ID and secret access key for that user.
    *   *(Optional)* Create a session token if required by your IAM configuration.
2.  **AWS Profile:**
    *   Configure an AWS profile using the AWS CLI or by manually editing your AWS credentials file.  See the [AWS CLI documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html) for details.

---

## Available Models

Zoo Code supports all foundation models available through Amazon Bedrock.

The Anthropic Claude selection includes Claude Sonnet 5, Claude Opus 5, Claude Opus 5.5, and Claude Haiku 5.5. Each provides a 1M-token context window. Claude Haiku 5.5 and Claude Opus 5.5 support prompt caching with 512-token cache checkpoints. Prompt caching cuts the cost of repeated prompt prefixes, so select these models from the dropdown instead of typing a model ID by hand.

Claude Haiku 5.5 runs through cross-region or global inference. Enable "Use cross-region inference" or global inference when you select it.

The Amazon selection includes the Amazon Nova family and Amazon Ergo 1.0 (`amazon.ergo-1.0`). Select Amazon models from the dropdown.

Amazon Ergo 1.0 requires Global or US cross-region inference. When you select it from the dropdown, enable "Use Global inference (auto-select optimal AWS Region)", or select a US region and enable "Use cross-region inference". Zoo Code blocks Save until this requirement is met. The same rule applies to foundation-model ARNs. If you enter an inference-profile ARN, Zoo Code uses that ARN directly.

For the complete, up-to-date model list with IDs and capabilities, see [AWS Bedrock's supported models documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html).

**Important:** Use the *model ID* when configuring Zoo Code, not the model name.

### Model Selection Behavior

Zoo Code sends each request to the model you selected. Keep these rules in mind:

*   **No model selected:** Zoo Code uses the provider default model.
*   **Model selected from the dropdown:** Zoo Code sends the selected model ID.
*   **Model ID that is not in the Zoo Code model list:** Zoo Code stops the request with an error. The error names the model ID. No request leaves Zoo Code with a different model, so provider errors always point at the model you selected. Select a model from the dropdown, or wait for a Zoo Code update that adds the model to the list.
*   **Inference-profile model IDs:** An ID with a region prefix (for example `us.anthropic.claude-sonnet-4-5-20250929-v1:0`) resolves through its base model.
*   **Custom ARNs:** A non-foundation-model ARN (for example an inference-profile or provisioned-model ARN) is sent as-is, even when it is not in the model list. A foundation-model ARN names a foundation model, and Zoo Code resolves it like a dropdown selection. It fails with the error above when that model is not in the list.

---

## Configuration in Zoo Code

1.  **Open Zoo Code Settings:** Click the gear icon (<Codicon name="gear" />) in the Zoo Code panel.
2.  **Select Provider:** Choose "Bedrock" from the "API Provider" dropdown.
3.  **Select Authentication Method:**
    *   **AWS Credentials:**
        *   Enter your "AWS Access Key" and "AWS Secret Key."
        *   (Optional) Enter your "AWS Session Token" if you're using temporary credentials.
    *   **AWS Profile:**
        *   Enter your "AWS Profile" name (e.g., "default").
4.  **Select Region:** Choose the AWS region where your Bedrock service is available (e.g., "us-east-1").
5.  **(Optional) Cross-Region Inference:** Check "Use cross-region inference" if you want to access models in a region different from your configured AWS region.
6.  **(Optional) VPC Endpoint:** For enterprise environments:
    *   Check "Use VPC Endpoint" to route all Bedrock API calls through your VPC endpoint
    *   Enter your VPC endpoint URL in the text field that appears
    *   This ensures all LLM transactions remain within your corporate network
7.  **Select Model:** Choose your desired model from the "Model" dropdown.

---
---

## Reasoning Budget for Claude Models

Zoo Code supports using the reasoning budget (extended thinking) for Anthropic's Claude models on Bedrock. This allows the model to "think" more before responding, which can be useful for complex tasks.

To enable the reasoning budget:

1.  **Select a supported Claude model** that includes reasoning capabilities.
2.  **Enable Reasoning Mode** in the model settings.
3.  **Adjust the thinking budget** to control how much the model should "think".

This feature is only available for supported Claude models.

## Tips and Notes

*   **Permissions:**  Ensure your IAM user or role has the necessary permissions to invoke Bedrock models.  The `bedrock:InvokeModel` permission is required.
*   **Pricing:**  Refer to the [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) page for details on model costs.
*   **Cross-Region Inference:**  Using cross-region inference may result in higher latency.
*   **VPC Endpoints:**  When using VPC endpoints, ensure your endpoint is properly configured to handle Bedrock API calls. This feature is particularly useful for organizations with strict security requirements that mandate keeping all API traffic within their private network.
