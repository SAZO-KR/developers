# SAZO Developer Documentation

Public developer documentation for SAZO partner integrations.

## Available Guides

| Guide | Audience | URL |
|-------|----------|-----|
| [Webhook Integration Guide](./webhook/) | Partners sending events to SAZO via HMAC-signed webhooks | https://sazo-kr.github.io/developers/webhook/ |

## How to Use

1. Read the guide relevant to your integration.
2. The SAZO operations team will deliver per-partner credentials (e.g. `PARTNER_CODE`, `SIGNING_SECRET`) over a secure channel (1Password, GPG-encrypted message, etc.).
3. Substitute the placeholders shown in the guide with the credentials you received.

## Support

- **Onboarding / credentials / rotation**: contact your SAZO integration manager.
- **Suspected security incident** (leaked secret, anomalous traffic): contact SAZO operations immediately.
- **Integration questions**: reach out via the channel agreed during onboarding.

## Repository

This repository contains only public-facing partner documentation. Implementation code lives in private SAZO repositories.
