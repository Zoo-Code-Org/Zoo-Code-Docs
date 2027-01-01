---
sidebar_label: Telemetry and Privacy
description: Zoo Code telemetry is opt-in. No usage or error data is sent until you allow it.
keywords:
  - telemetry
  - privacy
  - consent
  - opt-in
  - usage data
  - error reports
---

# Telemetry and Privacy

Zoo Code collects optional usage and error data. This data helps us find and fix problems. Telemetry is **off** until you allow it.

## What is collected

When you allow telemetry, Zoo Code sends feature usage events and error reports to PostHog. Each event carries a salted hash of your VS Code machine ID. This hash is a per-install identifier. It is not your name or your account. Telemetry does not collect your code or your prompts.

Read the [Privacy Policy](https://github.com/Zoo-Code-Org/Zoo-Code/blob/main/PRIVACY.md) for the full details.

## Telemetry is opt-in

Zoo Code sends no telemetry until you turn it on. On first use, Zoo Code shows a consent banner:

<img src="/img/telemetry-and-privacy/telemetry-consent-banner.png" alt="Telemetry consent banner with Accept and Decline buttons" width="600" />
*Image: The consent banner shown on first use.*

*   **Accept** turns telemetry on.
*   **Decline** keeps telemetry off.
*   The banner stays visible until you choose **Accept** or **Decline**. Telemetry stays off while you decide.

## Change your choice later

Open **Settings** and go to the **About** section. Use the **Allow error and usage reporting** checkbox:

*   Checked: telemetry is on.
*   Clear: telemetry is off. A new install starts clear.

Users who already picked **Accept** or **Decline** keep their choice.

## VS Code global telemetry

Zoo Code also follows the telemetry setting of VS Code itself. If you turn off telemetry in VS Code, Zoo Code stops sending telemetry right away, even when the Zoo Code setting is enabled.
